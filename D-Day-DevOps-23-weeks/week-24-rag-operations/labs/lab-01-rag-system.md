# Lab 01: Build RAG System with pgvector

## Objective

Build a complete RAG system for operational knowledge using PostgreSQL with pgvector, index sample runbooks, and create a query interface.

## Prerequisites

- PostgreSQL 15+ with pgvector extension
- Python 3.9+
- AWS Bedrock access (from Week 23)

## Duration

120 minutes

---

## Part 1: Database Setup (20 minutes)

### Install pgvector

```bash
# macOS with Homebrew
brew install pgvector

# Ubuntu/Debian
sudo apt install postgresql-15-pgvector

# Or compile from source
git clone https://github.com/pgvector/pgvector.git
cd pgvector
make && sudo make install
```

### Create Database and Enable Extension

```sql
-- Connect to PostgreSQL
psql -U postgres

-- Create database
CREATE DATABASE ops_knowledge;
\c ops_knowledge

-- Enable pgvector
CREATE EXTENSION vector;

-- Verify
SELECT * FROM pg_extension WHERE extname = 'vector';
```

### Create Schema

```sql
-- Documents table
CREATE TABLE documents (
    id VARCHAR(32) PRIMARY KEY,
    content TEXT NOT NULL,
    embedding vector(1536),
    doc_type VARCHAR(50) NOT NULL,
    source VARCHAR(500),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create index for similarity search
CREATE INDEX ON documents 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Create index for metadata filtering
CREATE INDEX idx_documents_doc_type ON documents(doc_type);
CREATE INDEX idx_documents_metadata ON documents USING GIN(metadata);

-- Function to update timestamp
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER documents_updated_at
    BEFORE UPDATE ON documents
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

---

## Part 2: Project Setup (15 minutes)

### Project Structure

```
rag-system/
├── requirements.txt
├── config.py
├── db.py
├── embeddings.py
├── chunker.py
├── indexer.py
├── retriever.py
├── generator.py
├── api.py
└── sample_docs/
    ├── runbooks/
    └── postmortems/
```

### requirements.txt

```text
boto3>=1.34.0
psycopg2-binary>=2.9.0
pydantic>=2.0.0
fastapi>=0.100.0
uvicorn>=0.23.0
python-dotenv>=1.0.0
```

### config.py

```python
"""Configuration for RAG system."""

import os
from dataclasses import dataclass

@dataclass
class Config:
    # Database
    db_host: str = os.getenv('DB_HOST', 'localhost')
    db_port: int = int(os.getenv('DB_PORT', '5432'))
    db_name: str = os.getenv('DB_NAME', 'ops_knowledge')
    db_user: str = os.getenv('DB_USER', 'postgres')
    db_password: str = os.getenv('DB_PASSWORD', '')
    
    # AWS
    aws_region: str = os.getenv('AWS_REGION', 'us-east-1')
    embedding_model: str = 'amazon.titan-embed-text-v1'
    llm_model: str = 'anthropic.claude-3-sonnet-20240229-v1:0'
    
    # RAG settings
    chunk_size: int = 500
    chunk_overlap: int = 50
    top_k: int = 5
    similarity_threshold: float = 0.7

CONFIG = Config()
```

---

## Part 3: Core Components (40 minutes)

### db.py - Database Client

```python
"""PostgreSQL client with pgvector support."""

import psycopg2
from psycopg2.extras import RealDictCursor, Json
from typing import List, Dict, Optional
from contextlib import contextmanager

from config import CONFIG

class VectorDB:
    """PostgreSQL vector database client."""
    
    def __init__(self):
        self.conn_params = {
            'host': CONFIG.db_host,
            'port': CONFIG.db_port,
            'dbname': CONFIG.db_name,
            'user': CONFIG.db_user,
            'password': CONFIG.db_password
        }
    
    @contextmanager
    def get_connection(self):
        conn = psycopg2.connect(**self.conn_params)
        try:
            yield conn
            conn.commit()
        except Exception:
            conn.rollback()
            raise
        finally:
            conn.close()
    
    def upsert(
        self,
        id: str,
        content: str,
        embedding: List[float],
        doc_type: str,
        source: str,
        metadata: Dict
    ):
        """Insert or update a document."""
        
        with self.get_connection() as conn:
            with conn.cursor() as cur:
                cur.execute("""
                    INSERT INTO documents 
                        (id, content, embedding, doc_type, source, metadata)
                    VALUES (%s, %s, %s, %s, %s, %s)
                    ON CONFLICT (id) DO UPDATE SET
                        content = EXCLUDED.content,
                        embedding = EXCLUDED.embedding,
                        doc_type = EXCLUDED.doc_type,
                        source = EXCLUDED.source,
                        metadata = EXCLUDED.metadata,
                        updated_at = CURRENT_TIMESTAMP
                """, (id, content, embedding, doc_type, source, Json(metadata)))
    
    def similarity_search(
        self,
        query_embedding: List[float],
        top_k: int = 5,
        doc_type: Optional[str] = None,
        metadata_filter: Optional[Dict] = None
    ) -> List[Dict]:
        """Search for similar documents."""
        
        with self.get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                # Build query with optional filters
                query = """
                    SELECT 
                        id, content, doc_type, source, metadata,
                        1 - (embedding <=> %s::vector) AS similarity
                    FROM documents
                    WHERE 1=1
                """
                params = [query_embedding]
                
                if doc_type:
                    query += " AND doc_type = %s"
                    params.append(doc_type)
                
                if metadata_filter:
                    for key, value in metadata_filter.items():
                        query += f" AND metadata->>'{key}' = %s"
                        params.append(value)
                
                query += """
                    ORDER BY embedding <=> %s::vector
                    LIMIT %s
                """
                params.extend([query_embedding, top_k])
                
                cur.execute(query, params)
                return cur.fetchall()
    
    def delete(self, id: str):
        """Delete a document."""
        with self.get_connection() as conn:
            with conn.cursor() as cur:
                cur.execute("DELETE FROM documents WHERE id = %s", (id,))
    
    def get_stats(self) -> Dict:
        """Get database statistics."""
        with self.get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute("""
                    SELECT 
                        doc_type,
                        COUNT(*) as count,
                        MIN(created_at) as oldest,
                        MAX(updated_at) as newest
                    FROM documents
                    GROUP BY doc_type
                """)
                return cur.fetchall()
```

### embeddings.py - Embedding Client

```python
"""Amazon Titan Embeddings client."""

import boto3
import json
from typing import List

from config import CONFIG

class EmbeddingClient:
    """Client for Amazon Titan Embeddings."""
    
    def __init__(self):
        self.client = boto3.client(
            'bedrock-runtime',
            region_name=CONFIG.aws_region
        )
        self.model_id = CONFIG.embedding_model
    
    def embed(self, text: str) -> List[float]:
        """Generate embedding for text."""
        
        # Truncate if too long (Titan limit is ~8K tokens)
        if len(text) > 25000:
            text = text[:25000]
        
        response = self.client.invoke_model(
            modelId=self.model_id,
            body=json.dumps({"inputText": text}),
            contentType='application/json',
            accept='application/json'
        )
        
        result = json.loads(response['body'].read())
        return result['embedding']
    
    def embed_batch(self, texts: List[str], batch_size: int = 10) -> List[List[float]]:
        """Generate embeddings for multiple texts."""
        embeddings = []
        for i in range(0, len(texts), batch_size):
            batch = texts[i:i + batch_size]
            for text in batch:
                embeddings.append(self.embed(text))
        return embeddings
```

### chunker.py - Document Chunking

```python
"""Document chunking strategies."""

import re
import hashlib
from typing import List, Dict
from dataclasses import dataclass

from config import CONFIG

@dataclass
class Chunk:
    id: str
    content: str
    doc_type: str
    source: str
    metadata: Dict

class RunbookChunker:
    """Chunk runbooks by issue/procedure."""
    
    def chunk(self, content: str, source: str) -> List[Chunk]:
        chunks = []
        
        # Extract service name
        service_match = re.search(r'^#\s*(?:Service:)?\s*(.+)$', content, re.MULTILINE)
        service = service_match.group(1).strip() if service_match else "Unknown"
        
        # Try to split by issue headers
        issue_sections = re.split(r'\n(?=###?\s*(?:Issue|Problem|Procedure):)', content)
        
        if len(issue_sections) > 1:
            # Has issue sections
            overview = issue_sections[0]
            for section in issue_sections[1:]:
                issue_match = re.search(r'^###?\s*(?:Issue|Problem|Procedure):\s*(.+)$', section, re.MULTILINE)
                issue_name = issue_match.group(1).strip() if issue_match else "General"
                
                chunk_content = f"Service: {service}\n\n{section}"
                chunk_id = self._generate_id(source, issue_name)
                
                chunks.append(Chunk(
                    id=chunk_id,
                    content=chunk_content,
                    doc_type='runbook',
                    source=source,
                    metadata={
                        'service': service,
                        'issue': issue_name
                    }
                ))
        else:
            # No issue sections, chunk by size
            chunks = self._chunk_by_size(content, source, service)
        
        return chunks
    
    def _chunk_by_size(self, content: str, source: str, service: str) -> List[Chunk]:
        """Fallback: chunk by token count."""
        words = content.split()
        chunks = []
        
        for i in range(0, len(words), CONFIG.chunk_size - CONFIG.chunk_overlap):
            chunk_words = words[i:i + CONFIG.chunk_size]
            chunk_content = ' '.join(chunk_words)
            chunk_id = self._generate_id(source, str(i))
            
            chunks.append(Chunk(
                id=chunk_id,
                content=f"Service: {service}\n\n{chunk_content}",
                doc_type='runbook',
                source=source,
                metadata={'service': service, 'chunk_index': i}
            ))
        
        return chunks
    
    def _generate_id(self, source: str, identifier: str) -> str:
        return hashlib.sha256(f"{source}:{identifier}".encode()).hexdigest()[:16]


class PostmortemChunker:
    """Chunk postmortems by section."""
    
    SECTIONS = ['Summary', 'Timeline', 'Root Cause', 'Impact', 'Action Items']
    
    def chunk(self, content: str, source: str) -> List[Chunk]:
        chunks = []
        header = self._extract_header(content)
        
        for section in self.SECTIONS:
            section_content = self._extract_section(content, section)
            if section_content:
                chunk_content = self._format_chunk(header, section, section_content)
                chunk_id = hashlib.sha256(f"{source}:{section}".encode()).hexdigest()[:16]
                
                chunks.append(Chunk(
                    id=chunk_id,
                    content=chunk_content,
                    doc_type='postmortem',
                    source=source,
                    metadata={
                        **header,
                        'section': section
                    }
                ))
        
        return chunks
    
    def _extract_header(self, content: str) -> Dict:
        header = {}
        patterns = {
            'incident': r'^#\s*(?:Incident:)?\s*(.+)$',
            'date': r'\*\*Date\*\*:\s*(.+)$',
            'severity': r'\*\*Severity\*\*:\s*(P[0-4])',
            'services': r'\*\*Services?\s*Affected\*\*:\s*(.+)$'
        }
        for key, pattern in patterns.items():
            match = re.search(pattern, content, re.MULTILINE)
            if match:
                header[key] = match.group(1).strip()
        return header
    
    def _extract_section(self, content: str, section: str) -> str:
        pattern = rf'##\s*{section}\s*\n(.*?)(?=\n##\s|\Z)'
        match = re.search(pattern, content, re.DOTALL | re.IGNORECASE)
        return match.group(1).strip() if match else ""
    
    def _format_chunk(self, header: Dict, section: str, content: str) -> str:
        return f"""Incident: {header.get('incident', 'Unknown')}
Date: {header.get('date', 'Unknown')}
Severity: {header.get('severity', 'Unknown')}

## {section}
{content}"""
```

### retriever.py - Document Retrieval

```python
"""RAG retrieval component."""

from typing import List, Dict, Optional

from db import VectorDB
from embeddings import EmbeddingClient
from config import CONFIG

class Retriever:
    """Retrieve relevant documents for queries."""
    
    def __init__(self):
        self.db = VectorDB()
        self.embedder = EmbeddingClient()
    
    def retrieve(
        self,
        query: str,
        top_k: int = None,
        doc_type: Optional[str] = None,
        service: Optional[str] = None,
        min_similarity: float = None
    ) -> List[Dict]:
        """Retrieve relevant chunks for a query."""
        
        top_k = top_k or CONFIG.top_k
        min_similarity = min_similarity or CONFIG.similarity_threshold
        
        # Embed query
        query_embedding = self.embedder.embed(query)
        
        # Build metadata filter
        metadata_filter = {}
        if service:
            metadata_filter['service'] = service
        
        # Search
        results = self.db.similarity_search(
            query_embedding=query_embedding,
            top_k=top_k,
            doc_type=doc_type,
            metadata_filter=metadata_filter if metadata_filter else None
        )
        
        # Filter by similarity threshold
        filtered = [r for r in results if r['similarity'] >= min_similarity]
        
        return filtered
```

### generator.py - Answer Generation

```python
"""RAG generation component."""

import boto3
import json
from typing import List, Dict

from config import CONFIG

class Generator:
    """Generate answers using retrieved context."""
    
    SYSTEM_PROMPT = """You are an SRE assistant helping engineers during incidents.
Answer questions using ONLY the provided documentation context.

Rules:
1. Only use information from the provided context
2. If the context doesn't contain the answer, say "I don't have information about that in the documentation"
3. Always cite which document(s) you used with [Source: filename]
4. Be concise and actionable
5. For procedures, list steps clearly"""

    def __init__(self):
        self.client = boto3.client(
            'bedrock-runtime',
            region_name=CONFIG.aws_region
        )
    
    def generate(
        self,
        question: str,
        context_chunks: List[Dict]
    ) -> Dict:
        """Generate answer from retrieved context."""
        
        if not context_chunks:
            return {
                'answer': "I couldn't find relevant documentation for your question.",
                'sources': [],
                'confidence': 0.0
            }
        
        # Format context
        context = self._format_context(context_chunks)
        
        # Build prompt
        prompt = f"""Documentation Context:
{context}

Question: {question}

Provide a helpful, accurate answer based on the documentation above."""

        # Generate
        response = self._invoke_llm(prompt)
        
        return {
            'answer': response,
            'sources': [c['source'] for c in context_chunks],
            'confidence': sum(c['similarity'] for c in context_chunks) / len(context_chunks)
        }
    
    def _format_context(self, chunks: List[Dict]) -> str:
        parts = []
        for i, chunk in enumerate(chunks, 1):
            source = chunk.get('source', 'Unknown')
            content = chunk.get('content', '')
            parts.append(f"[{i}] Source: {source}\n{content}")
        return "\n\n---\n\n".join(parts)
    
    def _invoke_llm(self, prompt: str) -> str:
        body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1024,
            "temperature": 0,
            "system": self.SYSTEM_PROMPT,
            "messages": [{"role": "user", "content": prompt}]
        }
        
        response = self.client.invoke_model(
            modelId=CONFIG.llm_model,
            body=json.dumps(body)
        )
        
        result = json.loads(response['body'].read())
        return result['content'][0]['text']
```

---

## Part 4: Indexing Pipeline (15 minutes)

### indexer.py

```python
"""Document indexing pipeline."""

import os
import glob
from typing import List, Dict

from db import VectorDB
from embeddings import EmbeddingClient
from chunker import RunbookChunker, PostmortemChunker, Chunk

class Indexer:
    """Index documents into the RAG system."""
    
    def __init__(self):
        self.db = VectorDB()
        self.embedder = EmbeddingClient()
        self.chunkers = {
            'runbook': RunbookChunker(),
            'postmortem': PostmortemChunker()
        }
    
    def index_file(self, filepath: str, doc_type: str) -> int:
        """Index a single file."""
        
        with open(filepath, 'r') as f:
            content = f.read()
        
        chunker = self.chunkers.get(doc_type)
        if not chunker:
            raise ValueError(f"Unknown doc_type: {doc_type}")
        
        chunks = chunker.chunk(content, filepath)
        
        for chunk in chunks:
            embedding = self.embedder.embed(chunk.content)
            self.db.upsert(
                id=chunk.id,
                content=chunk.content,
                embedding=embedding,
                doc_type=chunk.doc_type,
                source=chunk.source,
                metadata=chunk.metadata
            )
        
        return len(chunks)
    
    def index_directory(self, directory: str, doc_type: str, pattern: str = "*.md") -> Dict:
        """Index all matching files in a directory."""
        
        files = glob.glob(os.path.join(directory, "**", pattern), recursive=True)
        
        stats = {'files': 0, 'chunks': 0, 'errors': []}
        
        for filepath in files:
            try:
                chunks = self.index_file(filepath, doc_type)
                stats['files'] += 1
                stats['chunks'] += chunks
                print(f"Indexed {filepath}: {chunks} chunks")
            except Exception as e:
                stats['errors'].append({'file': filepath, 'error': str(e)})
                print(f"Error indexing {filepath}: {e}")
        
        return stats


# CLI usage
if __name__ == '__main__':
    import sys
    
    indexer = Indexer()
    
    if len(sys.argv) < 3:
        print("Usage: python indexer.py <directory> <doc_type>")
        sys.exit(1)
    
    directory = sys.argv[1]
    doc_type = sys.argv[2]
    
    stats = indexer.index_directory(directory, doc_type)
    print(f"\nIndexed {stats['files']} files, {stats['chunks']} chunks")
    if stats['errors']:
        print(f"Errors: {len(stats['errors'])}")
```

---

## Part 5: API and Testing (30 minutes)

### api.py - FastAPI Interface

```python
"""FastAPI interface for RAG system."""

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Optional, List

from retriever import Retriever
from generator import Generator
from indexer import Indexer
from db import VectorDB

app = FastAPI(title="Ops Knowledge Base API")

retriever = Retriever()
generator = Generator()
indexer = Indexer()
db = VectorDB()

class QueryRequest(BaseModel):
    question: str
    doc_type: Optional[str] = None
    service: Optional[str] = None
    top_k: Optional[int] = 5

class QueryResponse(BaseModel):
    answer: str
    sources: List[str]
    confidence: float

class IndexRequest(BaseModel):
    filepath: str
    doc_type: str

@app.post("/query", response_model=QueryResponse)
async def query(request: QueryRequest):
    """Query the knowledge base."""
    
    # Retrieve relevant chunks
    chunks = retriever.retrieve(
        query=request.question,
        top_k=request.top_k,
        doc_type=request.doc_type,
        service=request.service
    )
    
    # Generate answer
    result = generator.generate(request.question, chunks)
    
    return QueryResponse(**result)

@app.post("/index")
async def index_document(request: IndexRequest):
    """Index a document."""
    
    try:
        chunks = indexer.index_file(request.filepath, request.doc_type)
        return {"status": "success", "chunks_created": chunks}
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.get("/stats")
async def get_stats():
    """Get knowledge base statistics."""
    return db.get_stats()

@app.get("/health")
async def health():
    return {"status": "healthy"}


if __name__ == '__main__':
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### Create Sample Documents

Create `sample_docs/runbooks/payment-service.md`:

```markdown
# Service: Payment Gateway

## Overview
The payment gateway handles all payment processing for the platform.

### Issue: High Latency
**Severity**: P2
**Symptoms**: Response times > 500ms

**Steps**:
1. Check database connection pool: `kubectl exec -it payment-db-0 -- psql -c "SELECT count(*) FROM pg_stat_activity"`
2. Verify downstream service health: `curl -s http://payment-processor:8080/health`
3. Review recent deployments: `kubectl rollout history deployment/payment-gateway`
4. Check for memory pressure: `kubectl top pods -l app=payment-gateway`

### Issue: Connection Refused
**Severity**: P1
**Symptoms**: 503 errors, connection timeouts

**Steps**:
1. Verify pods are running: `kubectl get pods -l app=payment-gateway`
2. Check service endpoints: `kubectl get endpoints payment-gateway`
3. Review pod logs: `kubectl logs -l app=payment-gateway --tail=100`
4. Restart if needed: `kubectl rollout restart deployment/payment-gateway`
```

### Test the System

```bash
# Start the API
python api.py

# In another terminal:

# Index sample documents
curl -X POST http://localhost:8000/index \
  -H "Content-Type: application/json" \
  -d '{"filepath": "sample_docs/runbooks/payment-service.md", "doc_type": "runbook"}'

# Query the knowledge base
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"question": "How do I fix high latency on the payment service?"}'

# Check stats
curl http://localhost:8000/stats
```

---

## Verification Checklist

- [ ] pgvector extension is installed and working
- [ ] Documents can be indexed successfully
- [ ] Similarity search returns relevant results
- [ ] Generated answers cite sources correctly
- [ ] API endpoints respond correctly

---

## Next Steps

- Week 25: Integrate this RAG system with agentic workflows
- Add Slack bot interface for on-call queries
- Implement automatic reindexing pipeline
