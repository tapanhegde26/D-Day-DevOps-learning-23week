# RAG Fundamentals for Operations

## Introduction

Retrieval-Augmented Generation (RAG) combines the power of large language models with your organization's specific knowledge. For operations teams, this means LLMs can answer questions using your actual runbooks, postmortems, and documentation rather than relying solely on their training data.

---

## Why RAG Over Fine-Tuning?

### The Fine-Tuning Approach

Fine-tuning modifies the model's weights to incorporate new knowledge:

```
Base Model + Training Data → Fine-tuned Model
```

**Problems for Operations:**
1. **Stale knowledge** - Model doesn't know about yesterday's incident
2. **High cost** - Each update requires expensive retraining
3. **No citations** - Can't point to source documents
4. **Hallucination risk** - May confidently state incorrect procedures

### The RAG Approach

RAG retrieves relevant documents and includes them in the prompt:

```
Query → Retrieve Relevant Docs → Prompt with Context → LLM → Answer with Citations
```

**Benefits for Operations:**
1. **Always current** - New docs are immediately searchable
2. **Low cost** - Only embedding costs, no training
3. **Transparent** - Shows which documents informed the answer
4. **Grounded** - Answers based on actual documentation

### When to Use Each

| Scenario | Approach | Reason |
|----------|----------|--------|
| Company runbooks | RAG | Frequently updated, need citations |
| Coding style | Fine-tuning | Behavioral, not factual |
| Incident response | RAG | Need accurate, current procedures |
| Tone/personality | Fine-tuning | Style preference |
| Architecture decisions | RAG | Need to cite ADRs |

---

## Understanding Embeddings

### What Are Embeddings?

Embeddings are numerical representations of text that capture semantic meaning. Similar concepts have similar embeddings.

```python
# Conceptual example
embed("How do I restart the payment service?")
# → [0.12, -0.34, 0.56, ..., 0.78]  # 1536 dimensions

embed("What's the procedure to reboot payments?")
# → [0.11, -0.33, 0.55, ..., 0.77]  # Very similar!

embed("What's the weather today?")
# → [-0.45, 0.22, -0.18, ..., 0.33]  # Very different
```

### Embedding Models for Operations

| Model | Dimensions | Best For | Cost |
|-------|------------|----------|------|
| Amazon Titan Embed | 1536 | General purpose | $0.0001/1K tokens |
| Cohere Embed | 1024 | Multilingual | $0.0001/1K tokens |
| OpenAI ada-002 | 1536 | High quality | $0.0001/1K tokens |

### Using Amazon Titan Embeddings

```python
import boto3
import json

class EmbeddingClient:
    """Client for Amazon Titan Embeddings."""
    
    def __init__(self, region: str = 'us-east-1'):
        self.client = boto3.client('bedrock-runtime', region_name=region)
        self.model_id = 'amazon.titan-embed-text-v1'
    
    def embed(self, text: str) -> list[float]:
        """Generate embedding for text."""
        
        response = self.client.invoke_model(
            modelId=self.model_id,
            body=json.dumps({"inputText": text}),
            contentType='application/json',
            accept='application/json'
        )
        
        result = json.loads(response['body'].read())
        return result['embedding']
    
    def embed_batch(self, texts: list[str]) -> list[list[float]]:
        """Generate embeddings for multiple texts."""
        return [self.embed(text) for text in texts]


# Usage
client = EmbeddingClient()
embedding = client.embed("How do I restart the payment service?")
print(f"Embedding dimensions: {len(embedding)}")  # 1536
```

---

## Vector Databases

### Why Vector Databases?

Traditional databases search by exact match or keyword. Vector databases search by semantic similarity:

```sql
-- Traditional: Exact keyword match
SELECT * FROM docs WHERE content LIKE '%restart payment%';

-- Vector: Semantic similarity
SELECT * FROM docs ORDER BY embedding <-> query_embedding LIMIT 5;
```

### Vector Database Options

| Database | Type | Best For | Ops Complexity |
|----------|------|----------|----------------|
| pgvector | PostgreSQL extension | Existing Postgres users | Low |
| Pinecone | Managed service | Quick start, scale | Very Low |
| Weaviate | Self-hosted/cloud | Advanced features | Medium |
| Milvus | Self-hosted | Large scale | High |
| ChromaDB | Embedded | Development/testing | Very Low |

### pgvector Overview

pgvector adds vector similarity search to PostgreSQL:

```sql
-- Enable extension
CREATE EXTENSION vector;

-- Create table with vector column
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536),  -- 1536 dimensions
    metadata JSONB
);

-- Create index for fast similarity search
CREATE INDEX ON documents 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Query by similarity
SELECT content, 1 - (embedding <=> query_embedding) AS similarity
FROM documents
ORDER BY embedding <=> query_embedding
LIMIT 5;
```

### Similarity Metrics

| Metric | Operator | Best For |
|--------|----------|----------|
| Cosine | `<=>` | Normalized embeddings (most common) |
| L2 (Euclidean) | `<->` | Absolute distances |
| Inner Product | `<#>` | When magnitude matters |

```sql
-- Cosine similarity (recommended for text)
SELECT * FROM docs ORDER BY embedding <=> query_embedding LIMIT 5;

-- L2 distance
SELECT * FROM docs ORDER BY embedding <-> query_embedding LIMIT 5;
```

---

## RAG Pipeline Components

### 1. Document Ingestion

```python
from dataclasses import dataclass
from typing import List, Optional
import hashlib

@dataclass
class Document:
    """A document to be indexed."""
    id: str
    content: str
    source: str
    doc_type: str  # runbook, postmortem, architecture
    metadata: dict
    
    @classmethod
    def from_file(cls, path: str, doc_type: str) -> 'Document':
        with open(path, 'r') as f:
            content = f.read()
        
        return cls(
            id=hashlib.sha256(path.encode()).hexdigest()[:16],
            content=content,
            source=path,
            doc_type=doc_type,
            metadata={'path': path}
        )


class DocumentIngester:
    """Ingest documents into the RAG system."""
    
    def __init__(self, embedding_client, db_client):
        self.embedder = embedding_client
        self.db = db_client
    
    def ingest(self, document: Document) -> int:
        """Ingest a single document."""
        
        # Chunk the document
        chunks = self.chunk_document(document)
        
        # Embed and store each chunk
        for chunk in chunks:
            embedding = self.embedder.embed(chunk.content)
            self.db.store(chunk, embedding)
        
        return len(chunks)
    
    def chunk_document(self, doc: Document) -> List[Document]:
        """Split document into chunks."""
        # Implementation depends on doc_type
        # See next section for strategies
        pass
```

### 2. Chunking (Critical Step)

Chunking strategy significantly impacts RAG quality:

```python
class ChunkingStrategy:
    """Base class for chunking strategies."""
    
    def chunk(self, content: str, metadata: dict) -> List[dict]:
        raise NotImplementedError


class FixedSizeChunker(ChunkingStrategy):
    """Chunk by fixed token count with overlap."""
    
    def __init__(self, chunk_size: int = 500, overlap: int = 50):
        self.chunk_size = chunk_size
        self.overlap = overlap
    
    def chunk(self, content: str, metadata: dict) -> List[dict]:
        words = content.split()
        chunks = []
        
        start = 0
        while start < len(words):
            end = start + self.chunk_size
            chunk_words = words[start:end]
            
            chunks.append({
                'content': ' '.join(chunk_words),
                'metadata': {
                    **metadata,
                    'chunk_start': start,
                    'chunk_end': end
                }
            })
            
            start = end - self.overlap
        
        return chunks


class MarkdownSectionChunker(ChunkingStrategy):
    """Chunk by markdown sections."""
    
    def chunk(self, content: str, metadata: dict) -> List[dict]:
        import re
        
        # Split by headers
        sections = re.split(r'\n(#{1,3} .+)\n', content)
        
        chunks = []
        current_header = ""
        
        for i, section in enumerate(sections):
            if section.startswith('#'):
                current_header = section.strip('# ')
            elif section.strip():
                chunks.append({
                    'content': f"{current_header}\n\n{section}",
                    'metadata': {
                        **metadata,
                        'section': current_header
                    }
                })
        
        return chunks
```

### 3. Retrieval

```python
class Retriever:
    """Retrieve relevant documents for a query."""
    
    def __init__(self, embedding_client, db_client):
        self.embedder = embedding_client
        self.db = db_client
    
    def retrieve(
        self,
        query: str,
        top_k: int = 5,
        doc_type_filter: Optional[str] = None,
        similarity_threshold: float = 0.7
    ) -> List[dict]:
        """Retrieve relevant chunks for a query."""
        
        # Embed the query
        query_embedding = self.embedder.embed(query)
        
        # Search vector database
        results = self.db.similarity_search(
            query_embedding,
            top_k=top_k,
            filter={'doc_type': doc_type_filter} if doc_type_filter else None
        )
        
        # Filter by similarity threshold
        filtered = [
            r for r in results
            if r['similarity'] >= similarity_threshold
        ]
        
        return filtered
```

### 4. Generation

```python
class RAGGenerator:
    """Generate answers using retrieved context."""
    
    SYSTEM_PROMPT = """You are an SRE assistant answering questions using the provided documentation.

Rules:
1. Only answer based on the provided context
2. If the context doesn't contain the answer, say so
3. Always cite which document(s) you used
4. Be concise and actionable"""

    QUERY_TEMPLATE = """Context from documentation:
{context}

Question: {question}

Provide a helpful answer based on the context above. Cite your sources."""

    def __init__(self, llm_client):
        self.llm = llm_client
    
    def generate(
        self,
        question: str,
        retrieved_chunks: List[dict]
    ) -> dict:
        """Generate an answer using retrieved context."""
        
        # Format context
        context_parts = []
        for i, chunk in enumerate(retrieved_chunks, 1):
            source = chunk['metadata'].get('source', 'Unknown')
            context_parts.append(
                f"[{i}] Source: {source}\n{chunk['content']}"
            )
        
        context = "\n\n---\n\n".join(context_parts)
        
        # Generate answer
        prompt = self.QUERY_TEMPLATE.format(
            context=context,
            question=question
        )
        
        answer = self.llm.invoke(prompt, system=self.SYSTEM_PROMPT)
        
        return {
            'answer': answer,
            'sources': [c['metadata'].get('source') for c in retrieved_chunks],
            'chunks_used': len(retrieved_chunks)
        }
```

---

## Evaluation Metrics

### Retrieval Quality

| Metric | Description | Target |
|--------|-------------|--------|
| Recall@K | % of relevant docs in top K | > 80% |
| Precision@K | % of top K that are relevant | > 60% |
| MRR | Mean Reciprocal Rank | > 0.7 |

```python
def evaluate_retrieval(
    queries: List[str],
    expected_docs: List[List[str]],
    retriever: Retriever,
    k: int = 5
) -> dict:
    """Evaluate retrieval quality."""
    
    recalls = []
    precisions = []
    mrrs = []
    
    for query, expected in zip(queries, expected_docs):
        retrieved = retriever.retrieve(query, top_k=k)
        retrieved_ids = [r['id'] for r in retrieved]
        
        # Recall: how many expected docs were retrieved?
        hits = len(set(retrieved_ids) & set(expected))
        recall = hits / len(expected) if expected else 0
        recalls.append(recall)
        
        # Precision: how many retrieved docs were expected?
        precision = hits / len(retrieved_ids) if retrieved_ids else 0
        precisions.append(precision)
        
        # MRR: rank of first relevant result
        for i, rid in enumerate(retrieved_ids):
            if rid in expected:
                mrrs.append(1 / (i + 1))
                break
        else:
            mrrs.append(0)
    
    return {
        'recall@k': sum(recalls) / len(recalls),
        'precision@k': sum(precisions) / len(precisions),
        'mrr': sum(mrrs) / len(mrrs)
    }
```

### Answer Quality

| Metric | Description | How to Measure |
|--------|-------------|----------------|
| Faithfulness | Answer supported by context | LLM-as-judge |
| Relevance | Answer addresses the question | LLM-as-judge |
| Completeness | All aspects covered | Human review |

---

## Common Pitfalls

### 1. Chunks Too Large

**Problem**: Large chunks dilute relevance and waste context window.

**Solution**: Keep chunks 200-500 tokens with meaningful boundaries.

### 2. Chunks Too Small

**Problem**: Small chunks lose context needed for understanding.

**Solution**: Include surrounding context or use overlapping chunks.

### 3. No Metadata

**Problem**: Can't filter or cite sources properly.

**Solution**: Always store source, date, type, and section metadata.

### 4. Ignoring Updates

**Problem**: Stale documents return outdated information.

**Solution**: Implement document versioning and re-indexing pipeline.

---

## Summary

### Key Takeaways

1. **RAG > Fine-tuning** for operational knowledge that changes frequently
2. **Embeddings capture meaning** - similar questions find similar docs
3. **Chunking is critical** - wrong chunk size ruins retrieval quality
4. **Always cite sources** - transparency builds trust
5. **Measure and iterate** - track retrieval and answer quality

### RAG Pipeline Checklist

- [ ] Choose appropriate embedding model
- [ ] Design chunking strategy for each doc type
- [ ] Set up vector database with proper indexing
- [ ] Implement retrieval with filtering and thresholds
- [ ] Build generation with source citations
- [ ] Create evaluation dataset and metrics

---

## Next Steps

Continue to [02-operational-knowledge-base.md](02-operational-knowledge-base.md) to learn specific strategies for indexing runbooks and postmortems.
