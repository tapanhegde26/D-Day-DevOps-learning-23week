# Week 23: LLM Infrastructure + AIOps Foundations

## Overview

This week introduces AIOps (Artificial Intelligence for IT Operations) with a focus on practical LLM deployment for operational use cases. We'll cut through the hype to understand where LLMs genuinely help operations teams and where traditional approaches remain superior.

## Learning Objectives

By the end of this week, you will be able to:

1. **Define AIOps** and distinguish genuine use cases from marketing hype
2. **Deploy LLMs** using AWS Bedrock and SageMaker JumpStart
3. **Apply prompt engineering** techniques for operational tasks
4. **Build MCP servers** for custom AWS operations integration
5. **Implement cost controls** for LLM-powered operational tools

## Prerequisites

- AWS account with Bedrock access enabled
- Familiarity with Python and boto3
- Understanding of AWS services (EC2, Lambda, CloudWatch)
- Basic knowledge of REST APIs

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-aiops-fundamentals.md](theory/01-aiops-fundamentals.md) | AIOps definition, LLM use cases, avoiding hype | 45 min |
| [02-llm-deployment.md](theory/02-llm-deployment.md) | AWS Bedrock, SageMaker JumpStart, prompt engineering | 60 min |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-bedrock-setup.md](labs/lab-01-bedrock-setup.md) | Configure Bedrock, build cost optimization assistant | 90 min |
| [lab-02-mcp-server.md](labs/lab-02-mcp-server.md) | Build custom MCP server for AWS operations | 120 min |

## Key Concepts

### What AIOps Actually Means

```
Traditional Monitoring → AIOps Evolution
─────────────────────────────────────────
Threshold alerts      → Anomaly detection
Manual log analysis   → Pattern recognition
Runbook lookup        → Contextual recommendations
Human correlation     → Automated root cause analysis
```

### Where LLMs Help Operations

| Use Case | LLM Value | Traditional Alternative |
|----------|-----------|------------------------|
| Log summarization | High | Manual review |
| Runbook Q&A | High | Wiki search |
| Alert correlation | Medium | Rule-based systems |
| Root cause analysis | Medium | Experienced engineers |
| Automated remediation | Low (needs guardrails) | Scripts with human approval |

### AWS LLM Services Comparison

| Service | Best For | Cost Model |
|---------|----------|------------|
| Bedrock | Production APIs, managed models | Per-token |
| SageMaker JumpStart | Custom fine-tuning, self-hosted | Instance hours |
| SageMaker Endpoints | High-throughput inference | Instance hours |

## Architecture Preview

```
┌─────────────────────────────────────────────────────────────────┐
│                     AIOps Architecture                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │  CloudWatch  │    │   X-Ray      │    │  CloudTrail  │      │
│  │    Logs      │    │   Traces     │    │    Events    │      │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘      │
│         │                   │                   │               │
│         └───────────────────┼───────────────────┘               │
│                             ▼                                   │
│                   ┌──────────────────┐                          │
│                   │  Event Processor │                          │
│                   │    (Lambda)      │                          │
│                   └────────┬─────────┘                          │
│                            │                                    │
│              ┌─────────────┼─────────────┐                      │
│              ▼             ▼             ▼                      │
│     ┌────────────┐  ┌────────────┐  ┌────────────┐             │
│     │  Bedrock   │  │    RAG     │  │   MCP      │             │
│     │   Claude   │  │  (Week 24) │  │  Server    │             │
│     └────────────┘  └────────────┘  └────────────┘             │
│              │             │             │                      │
│              └─────────────┼─────────────┘                      │
│                            ▼                                    │
│                   ┌──────────────────┐                          │
│                   │  Response Layer  │                          │
│                   │  Slack/PagerDuty │                          │
│                   └──────────────────┘                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Hands-On Projects

### Project 1: Cost Optimization Assistant
Build an LLM-powered assistant that:
- Analyzes AWS Cost Explorer data
- Identifies optimization opportunities
- Generates actionable recommendations
- Tracks implementation status

### Project 2: MCP Server for AWS
Create a Model Context Protocol server that:
- Exposes AWS operations as tools
- Implements proper authentication
- Provides structured responses
- Includes rate limiting and cost controls

## Assessment Criteria

| Criteria | Weight |
|----------|--------|
| Bedrock configuration and security | 20% |
| Prompt engineering effectiveness | 25% |
| MCP server implementation | 30% |
| Cost controls and guardrails | 15% |
| Documentation and error handling | 10% |

## Resources

### AWS Documentation
- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/)
- [SageMaker JumpStart](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-jumpstart.html)
- [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

### Tools
- [MCP Specification](https://modelcontextprotocol.io/)
- [LangChain AWS](https://python.langchain.com/docs/integrations/platforms/aws/)
- [boto3 Bedrock Runtime](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime.html)

## Next Week Preview

Week 24 covers RAG (Retrieval-Augmented Generation) for operations:
- Building operational knowledge bases
- Indexing runbooks and postmortems
- Vector databases with pgvector
- Query interfaces for on-call engineers

---

**Remember**: LLMs are powerful tools, not magic solutions. The goal is augmenting human operators, not replacing human judgment for critical decisions.
