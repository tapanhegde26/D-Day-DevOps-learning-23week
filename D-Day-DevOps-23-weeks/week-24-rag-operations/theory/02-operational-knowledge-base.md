# Building an Operational Knowledge Base

## Introduction

This module covers strategies for indexing operational documents—runbooks, postmortems, architecture docs, and alert definitions—into a RAG system. Each document type has unique characteristics that require tailored chunking and metadata strategies.

---

## Document Types in Operations

### Overview

| Document Type | Structure | Update Frequency | Key Metadata |
|--------------|-----------|------------------|--------------|
| Runbooks | Procedural, step-by-step | Weekly | Service, severity, last_tested |
| Postmortems | Narrative with sections | Per incident | Date, services, impact, RCA |
| Architecture Docs | Technical, diagrams | Monthly | Components, dependencies |
| Alert Definitions | Structured, short | Daily | Alert name, threshold, team |
| Change Logs | Chronological entries | Continuous | Date, author, services |

---

## Runbook Indexing Strategy

### Runbook Structure Analysis

Typical runbook structure:
```markdown
# Service: Payment Gateway

## Overview
Brief description of the service...

## Common Issues

### Issue: High Latency
**Symptoms**: Response times > 500ms
**Severity**: P2
**Steps**:
1. Check database connection pool
2. Verify downstream service health
3. Review recent deployments

### Issue: Connection Refused
**Symptoms**: 503 errors in logs
**Severity**: P1
**Steps**:
1. Verify service is running
2. Check port availability
3. Review firewall rules
```

### Chunking Strategy for Runbooks

```python
import re
from typing import List, Dict
from dataclasses import dataclass

@dataclass
class RunbookChunk:
    """A chunk from a runbook."""
    content: str
    service: str
    issue: str
    severity: str
    metadata: Dict

class RunbookChunker:
    """Chunk runbooks by issue/procedure."""
    
    def chunk(self, content: str, source: str) -> List[RunbookChunk]:
        """Split runbook into issue-based chunks."""
        
        chunks = []
        
        # Extract service name
        service_match = re.search(r'^#\s*Service:\s*(.+)$', content, re.MULTILINE)
        service = service_match.group(1).strip() if service_match else "Unknown"
        
        # Split by issue headers (### Issue:)
        issue_pattern = r'###\s*Issue:\s*(.+?)(?=###\s*Issue:|$)'
        issues = re.findall(issue_pattern, content, re.DOTALL)
        
        for issue_content in issues:
            # Extract issue name
            lines = issue_content.strip().split('\n')
            issue_name = lines[0].strip() if lines else "Unknown"
            
            # Extract severity
            severity_match = re.search(
                r'\*\*Severity\*\*:\s*(P[0-4])',
                issue_content
            )
            severity = severity_match.group(1) if severity_match else "Unknown"
            
            # Create chunk with full issue content
            chunk_content = f"Service: {service}\nIssue: {issue_name}\n\n{issue_content}"
            
            chunks.append(RunbookChunk(
                content=chunk_content,
                service=service,
                issue=issue_name,
                severity=severity,
                metadata={
                    'source': source,
                    'doc_type': 'runbook',
                    'service': service,
                    'issue': issue_name,
                    'severity': severity
                }
            ))
        
        return chunks
    
    def add_context(self, chunks: List[RunbookChunk], overview: str) -> List[RunbookChunk]:
        """Add service overview context to each chunk."""
        
        for chunk in chunks:
            chunk.content = f"Service Overview:\n{overview}\n\n---\n\n{chunk.content}"
        
        return chunks
```

### Runbook Metadata Schema

```python
RUNBOOK_METADATA_SCHEMA = {
    "source": str,           # File path or URL
    "doc_type": "runbook",
    "service": str,          # Service name
    "issue": str,            # Issue/procedure name
    "severity": str,         # P0-P4
    "last_updated": str,     # ISO date
    "last_tested": str,      # When procedure was last verified
    "owner_team": str,       # Responsible team
    "tags": List[str]        # Additional tags
}
```

---

## Postmortem Indexing Strategy

### Postmortem Structure Analysis

Typical postmortem structure:
```markdown
# Incident: Payment Processing Outage
**Date**: 2024-01-15
**Duration**: 45 minutes
**Severity**: P1
**Services Affected**: payment-gateway, checkout-service

## Summary
Brief description of what happened...

## Timeline
- 14:00 - Alert fired for high error rate
- 14:05 - On-call acknowledged
- 14:15 - Root cause identified
- 14:45 - Service restored

## Root Cause
Database connection pool exhaustion due to...

## Impact
- 2,500 failed transactions
- $45,000 estimated revenue impact

## What Went Well
- Fast detection (5 minutes)
- Clear escalation path

## What Could Be Improved
- Connection pool monitoring
- Automated scaling

## Action Items
- [ ] Add connection pool metrics (owner: @alice)
- [ ] Implement circuit breaker (owner: @bob)
```

### Chunking Strategy for Postmortems

```python
class PostmortemChunker:
    """Chunk postmortems by section with full context."""
    
    SECTIONS = [
        'Summary',
        'Timeline',
        'Root Cause',
        'Impact',
        'What Went Well',
        'What Could Be Improved',
        'Action Items'
    ]
    
    def chunk(self, content: str, source: str) -> List[Dict]:
        """Split postmortem into section-based chunks."""
        
        chunks = []
        
        # Extract header metadata
        header = self._extract_header(content)
        
        # Create a summary chunk (always include)
        summary_chunk = self._create_summary_chunk(content, header, source)
        chunks.append(summary_chunk)
        
        # Create section-specific chunks
        for section in self.SECTIONS:
            section_content = self._extract_section(content, section)
            if section_content:
                chunks.append({
                    'content': self._format_section_chunk(
                        header, section, section_content
                    ),
                    'metadata': {
                        **header,
                        'source': source,
                        'doc_type': 'postmortem',
                        'section': section
                    }
                })
        
        return chunks
    
    def _extract_header(self, content: str) -> Dict:
        """Extract postmortem header metadata."""
        
        patterns = {
            'incident_name': r'^#\s*Incident:\s*(.+)$',
            'date': r'\*\*Date\*\*:\s*(.+)$',
            'duration': r'\*\*Duration\*\*:\s*(.+)$',
            'severity': r'\*\*Severity\*\*:\s*(P[0-4])',
            'services': r'\*\*Services Affected\*\*:\s*(.+)$'
        }
        
        header = {}
        for key, pattern in patterns.items():
            match = re.search(pattern, content, re.MULTILINE)
            if match:
                value = match.group(1).strip()
                if key == 'services':
                    value = [s.strip() for s in value.split(',')]
                header[key] = value
        
        return header
    
    def _extract_section(self, content: str, section: str) -> str:
        """Extract content of a specific section."""
        
        pattern = rf'##\s*{section}\s*\n(.*?)(?=\n##\s|\Z)'
        match = re.search(pattern, content, re.DOTALL)
        return match.group(1).strip() if match else ""
    
    def _format_section_chunk(
        self,
        header: Dict,
        section: str,
        section_content: str
    ) -> str:
        """Format a section chunk with context."""
        
        return f"""Incident: {header.get('incident_name', 'Unknown')}
Date: {header.get('date', 'Unknown')}
Severity: {header.get('severity', 'Unknown')}
Services: {', '.join(header.get('services', []))}

## {section}
{section_content}"""
    
    def _create_summary_chunk(
        self,
        content: str,
        header: Dict,
        source: str
    ) -> Dict:
        """Create a summary chunk for the entire postmortem."""
        
        summary = self._extract_section(content, 'Summary')
        root_cause = self._extract_section(content, 'Root Cause')
        
        return {
            'content': f"""Incident: {header.get('incident_name', 'Unknown')}
Date: {header.get('date', 'Unknown')}
Severity: {header.get('severity', 'Unknown')}
Services: {', '.join(header.get('services', []))}
Duration: {header.get('duration', 'Unknown')}

Summary: {summary}

Root Cause: {root_cause}""",
            'metadata': {
                **header,
                'source': source,
                'doc_type': 'postmortem',
                'section': 'full_summary'
            }
        }
```

### Postmortem Search Patterns

Common queries and how to optimize for them:

| Query Pattern | Metadata Filter | Example |
|--------------|-----------------|---------|
| "Similar incidents" | services, root_cause_category | "payment service outages" |
| "Past P1s" | severity = P1 | "P1 incidents last quarter" |
| "Service history" | services contains X | "checkout-service incidents" |
| "Action items" | section = action_items | "pending remediation work" |

---

## Alert Definition Indexing

### Alert Structure

```yaml
# alert: high-cpu-usage
name: High CPU Usage
service: api-gateway
metric: cpu_utilization
threshold: 80%
duration: 5m
severity: warning
runbook: /runbooks/api-gateway/high-cpu.md
description: |
  CPU usage has exceeded 80% for more than 5 minutes.
  This may indicate increased load or a resource leak.
escalation:
  - platform-team (5m)
  - sre-oncall (15m)
```

### Alert Chunking Strategy

```python
class AlertChunker:
    """Chunk alert definitions with full context."""
    
    def chunk(self, alert_config: Dict, source: str) -> Dict:
        """Create a single chunk per alert with rich context."""
        
        # Format alert as searchable text
        content = f"""Alert: {alert_config['name']}
Service: {alert_config['service']}
Severity: {alert_config['severity']}
Metric: {alert_config['metric']}
Threshold: {alert_config['threshold']}
Duration: {alert_config['duration']}

Description:
{alert_config.get('description', 'No description')}

Escalation Path:
{self._format_escalation(alert_config.get('escalation', []))}

Related Runbook: {alert_config.get('runbook', 'None')}"""
        
        return {
            'content': content,
            'metadata': {
                'source': source,
                'doc_type': 'alert',
                'alert_name': alert_config['name'],
                'service': alert_config['service'],
                'severity': alert_config['severity'],
                'metric': alert_config['metric'],
                'runbook': alert_config.get('runbook')
            }
        }
    
    def _format_escalation(self, escalation: List) -> str:
        return '\n'.join(f"  - {e}" for e in escalation)
```

---

## Indexing Pipeline

### Complete Pipeline Implementation

```python
import os
import glob
from datetime import datetime
from typing import List, Optional

class OperationalKnowledgeBase:
    """Complete pipeline for indexing operational documents."""
    
    def __init__(
        self,
        embedding_client,
        vector_db,
        chunkers: Dict = None
    ):
        self.embedder = embedding_client
        self.db = vector_db
        self.chunkers = chunkers or {
            'runbook': RunbookChunker(),
            'postmortem': PostmortemChunker(),
            'alert': AlertChunker()
        }
        self.stats = {
            'documents_processed': 0,
            'chunks_created': 0,
            'errors': []
        }
    
    def index_directory(
        self,
        directory: str,
        doc_type: str,
        pattern: str = "*.md"
    ) -> Dict:
        """Index all documents in a directory."""
        
        files = glob.glob(os.path.join(directory, pattern))
        
        for filepath in files:
            try:
                self.index_file(filepath, doc_type)
            except Exception as e:
                self.stats['errors'].append({
                    'file': filepath,
                    'error': str(e)
                })
        
        return self.stats
    
    def index_file(self, filepath: str, doc_type: str) -> int:
        """Index a single file."""
        
        with open(filepath, 'r') as f:
            content = f.read()
        
        chunker = self.chunkers.get(doc_type)
        if not chunker:
            raise ValueError(f"No chunker for doc_type: {doc_type}")
        
        # Chunk the document
        if doc_type == 'alert':
            # Alerts are YAML, need different handling
            import yaml
            alert_config = yaml.safe_load(content)
            chunks = [chunker.chunk(alert_config, filepath)]
        else:
            chunks = chunker.chunk(content, filepath)
        
        # Embed and store each chunk
        for chunk in chunks:
            chunk_content = chunk['content'] if isinstance(chunk, dict) else chunk.content
            chunk_metadata = chunk['metadata'] if isinstance(chunk, dict) else chunk.metadata
            
            embedding = self.embedder.embed(chunk_content)
            
            self.db.upsert(
                id=self._generate_chunk_id(filepath, chunk_metadata),
                content=chunk_content,
                embedding=embedding,
                metadata={
                    **chunk_metadata,
                    'indexed_at': datetime.utcnow().isoformat()
                }
            )
            
            self.stats['chunks_created'] += 1
        
        self.stats['documents_processed'] += 1
        return len(chunks)
    
    def _generate_chunk_id(self, filepath: str, metadata: Dict) -> str:
        """Generate unique ID for a chunk."""
        import hashlib
        
        unique_str = f"{filepath}:{metadata.get('section', '')}:{metadata.get('issue', '')}"
        return hashlib.sha256(unique_str.encode()).hexdigest()[:16]
    
    def reindex_stale(self, max_age_days: int = 7) -> int:
        """Reindex documents older than max_age_days."""
        
        cutoff = datetime.utcnow() - timedelta(days=max_age_days)
        stale_docs = self.db.find_stale(cutoff)
        
        reindexed = 0
        for doc in stale_docs:
            source = doc['metadata']['source']
            doc_type = doc['metadata']['doc_type']
            
            if os.path.exists(source):
                self.index_file(source, doc_type)
                reindexed += 1
        
        return reindexed
```

### Scheduled Reindexing

```python
# reindex_job.py - Run via cron or Lambda

def reindex_knowledge_base():
    """Scheduled job to keep knowledge base current."""
    
    kb = OperationalKnowledgeBase(
        embedding_client=EmbeddingClient(),
        vector_db=PgVectorDB()
    )
    
    # Index runbooks
    kb.index_directory(
        '/docs/runbooks',
        doc_type='runbook',
        pattern='**/*.md'
    )
    
    # Index postmortems
    kb.index_directory(
        '/docs/postmortems',
        doc_type='postmortem',
        pattern='**/*.md'
    )
    
    # Index alerts
    kb.index_directory(
        '/alerts',
        doc_type='alert',
        pattern='**/*.yaml'
    )
    
    print(f"Indexed {kb.stats['documents_processed']} documents")
    print(f"Created {kb.stats['chunks_created']} chunks")
    
    if kb.stats['errors']:
        print(f"Errors: {len(kb.stats['errors'])}")
        for error in kb.stats['errors']:
            print(f"  - {error['file']}: {error['error']}")


if __name__ == '__main__':
    reindex_knowledge_base()
```

---

## Query Optimization

### Hybrid Search

Combine vector similarity with keyword filtering:

```python
class HybridRetriever:
    """Combine vector search with keyword/metadata filtering."""
    
    def __init__(self, embedding_client, vector_db):
        self.embedder = embedding_client
        self.db = vector_db
    
    def retrieve(
        self,
        query: str,
        top_k: int = 5,
        doc_types: Optional[List[str]] = None,
        services: Optional[List[str]] = None,
        severity: Optional[str] = None,
        keyword_boost: Optional[str] = None
    ) -> List[Dict]:
        """Retrieve with hybrid filtering."""
        
        # Build metadata filter
        filters = {}
        if doc_types:
            filters['doc_type'] = {'$in': doc_types}
        if services:
            filters['service'] = {'$in': services}
        if severity:
            filters['severity'] = severity
        
        # Vector search
        query_embedding = self.embedder.embed(query)
        results = self.db.similarity_search(
            query_embedding,
            top_k=top_k * 2,  # Get more, then rerank
            filter=filters if filters else None
        )
        
        # Keyword boost (optional)
        if keyword_boost:
            for result in results:
                if keyword_boost.lower() in result['content'].lower():
                    result['similarity'] *= 1.2  # Boost by 20%
        
        # Sort by adjusted similarity and return top_k
        results.sort(key=lambda x: x['similarity'], reverse=True)
        return results[:top_k]
```

### Query Expansion

Improve recall by expanding queries:

```python
class QueryExpander:
    """Expand queries to improve retrieval."""
    
    # Common operational synonyms
    SYNONYMS = {
        'restart': ['reboot', 'bounce', 'recycle'],
        'slow': ['latency', 'performance', 'lag'],
        'down': ['outage', 'unavailable', 'offline'],
        'error': ['exception', 'failure', 'fault'],
        'memory': ['OOM', 'heap', 'RAM'],
        'cpu': ['processor', 'compute', 'utilization']
    }
    
    def expand(self, query: str) -> List[str]:
        """Generate expanded query variants."""
        
        queries = [query]
        
        for word, synonyms in self.SYNONYMS.items():
            if word in query.lower():
                for syn in synonyms:
                    expanded = query.lower().replace(word, syn)
                    queries.append(expanded)
        
        return queries[:5]  # Limit expansions
```

---

## Summary

### Key Takeaways

1. **Different doc types need different chunking** - Runbooks by procedure, postmortems by section
2. **Rich metadata enables filtering** - Service, severity, date are essential
3. **Keep chunks self-contained** - Include enough context to be useful alone
4. **Automate reindexing** - Stale docs return stale answers
5. **Hybrid search improves results** - Combine vectors with metadata filters

### Chunking Decision Tree

```
Document Type?
├── Runbook
│   └── Chunk by: Issue/Procedure
│       └── Include: Service context, severity, steps
├── Postmortem
│   └── Chunk by: Section
│       └── Include: Incident header in each chunk
├── Alert
│   └── Chunk by: Single alert
│       └── Include: Full definition with escalation
└── Architecture
    └── Chunk by: Component/Service
        └── Include: Dependencies, interfaces
```

---

## Next Steps

Continue to [Lab 01: RAG System](../labs/lab-01-rag-system.md) to build a complete RAG system with pgvector.
