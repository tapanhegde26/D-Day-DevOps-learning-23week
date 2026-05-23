# Week 24: RAG for Operations

## Overview

This week covers Retrieval-Augmented Generation (RAG) for operational use cases. You'll learn how to build systems that combine LLMs with your organization's operational knowledge—runbooks, postmortems, and documentation—to provide contextual, accurate assistance during incidents.

## Learning Objectives

By the end of this week, you will be able to:

1. **Explain RAG architecture** and why it's preferred over fine-tuning for operational knowledge
2. **Design chunking strategies** appropriate for different document types
3. **Implement vector search** using pgvector
4. **Build a complete RAG system** for operational knowledge retrieval
5. **Evaluate and improve** RAG system quality

## Prerequisites

- Completed Week 23 (Bedrock setup, basic LLM usage)
- PostgreSQL with pgvector extension
- Understanding of embeddings concepts

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-rag-fundamentals.md](theory/01-rag-fundamentals.md) | RAG vs fine-tuning, embeddings, vector databases | 45 min |
| [02-operational-knowledge-base.md](theory/02-operational-knowledge-base.md) | Indexing runbooks, postmortems, chunking strategies | 45 min |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-rag-system.md](labs/lab-01-rag-system.md) | Build RAG with pgvector, index runbooks, query interface | 120 min |

## Key Concepts

### Why RAG for Operations?

```
Fine-tuning vs RAG Comparison
─────────────────────────────────────────────────────────────
                    Fine-tuning              RAG
─────────────────────────────────────────────────────────────
Update frequency    Requires retraining     Real-time updates
Cost               High (training)          Low (embedding only)
Accuracy           Can hallucinate          Cites sources
Transparency       Black box                Shows retrieved docs
Best for           Style/behavior           Factual knowledge
─────────────────────────────────────────────────────────────
```

### RAG Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    RAG Pipeline                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                          │
│  │   Runbooks   │──┐                                       │
│  └──────────────┘  │     ┌──────────────┐                  │
│  ┌──────────────┐  │     │   Chunking   │                  │
│  │ Postmortems  │──┼────▶│   Strategy   │                  │
│  └──────────────┘  │     └──────┬───────┘                  │
│  ┌──────────────┐  │            │                          │
│  │    Docs      │──┘            ▼                          │
│  └──────────────┘        ┌──────────────┐                  │
│                          │  Embedding   │                  │
│                          │    Model     │                  │
│                          └──────┬───────┘                  │
│                                 │                          │
│                                 ▼                          │
│                          ┌──────────────┐                  │
│                          │   pgvector   │                  │
│                          │   Database   │                  │
│                          └──────┬───────┘                  │
│                                 │                          │
│  ┌──────────────┐               │                          │
│  │    Query     │───────────────┤                          │
│  └──────────────┘               │                          │
│         │                       ▼                          │
│         │              ┌──────────────┐                    │
│         │              │   Retrieve   │                    │
│         │              │   Top-K      │                    │
│         │              └──────┬───────┘                    │
│         │                     │                            │
│         ▼                     ▼                            │
│  ┌─────────────────────────────────────┐                   │
│  │           LLM Generation            │                   │
│  │   Query + Retrieved Context → Answer │                   │
│  └─────────────────────────────────────┘                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Document Types for Operations RAG

| Document Type | Update Frequency | Chunking Strategy |
|--------------|------------------|-------------------|
| Runbooks | Weekly | By section/procedure |
| Postmortems | Per incident | By section (timeline, RCA, actions) |
| Architecture docs | Monthly | By component/service |
| Alert definitions | Daily | Per alert with context |
| Change logs | Continuous | Per change with metadata |

## Hands-On Project

### Operational Knowledge Base

Build a complete RAG system that:
- Indexes runbooks from your wiki/docs
- Stores postmortem learnings
- Provides natural language query interface
- Cites sources for all answers
- Integrates with Slack for on-call queries

## Assessment Criteria

| Criteria | Weight |
|----------|--------|
| Chunking strategy appropriateness | 20% |
| Embedding and indexing implementation | 25% |
| Query accuracy and relevance | 30% |
| Source citation and transparency | 15% |
| Performance and scalability | 10% |

## Resources

### Documentation
- [pgvector Documentation](https://github.com/pgvector/pgvector)
- [Amazon Titan Embeddings](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html)
- [LangChain RAG](https://python.langchain.com/docs/tutorials/rag/)

### Research
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)

## Next Week Preview

Week 25 covers Agentic AIOps:
- ReAct pattern for operational agents
- Tool calling and bounded action spaces
- Self-healing systems with guardrails
- Incident triage automation

---

**Key Insight**: RAG transforms your operational knowledge from static documents into an interactive, queryable system that helps engineers find answers faster during incidents.
