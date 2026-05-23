# Week 25: Agentic AIOps + Self-Healing

## Overview

This week covers agentic AI systems for operations—LLM-powered agents that can reason about problems, use tools, and take bounded actions. We'll implement the ReAct pattern, build incident triage automation, and create self-healing systems with proper guardrails.

## Learning Objectives

By the end of this week, you will be able to:

1. **Implement the ReAct pattern** for operational reasoning
2. **Design bounded action spaces** that limit agent capabilities safely
3. **Build incident triage agents** that integrate with AlertManager and Slack
4. **Create self-healing systems** with detect-decide-act-verify loops
5. **Implement guardrails** including dry-run mode, approval workflows, and rollback

## Prerequisites

- Completed Weeks 23-24 (Bedrock, RAG system)
- Understanding of Kubernetes and AlertManager
- Familiarity with Lambda and event-driven architectures

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-agentic-architecture.md](theory/01-agentic-architecture.md) | ReAct pattern, tool calling, bounded actions | 45 min |
| [02-self-healing.md](theory/02-self-healing.md) | Detect-decide-act-verify, guardrails, dry-run | 45 min |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-incident-triage.md](labs/lab-01-incident-triage.md) | LLM agent for incident triage with Slack | 90 min |
| [lab-02-self-healing.md](labs/lab-02-self-healing.md) | Automated remediation with guardrails | 120 min |

## Key Concepts

### Agentic vs Non-Agentic LLM Usage

```
Non-Agentic (Weeks 23-24):
  User Query → LLM → Response
  - Single inference
  - No tool use
  - Human executes actions

Agentic (Week 25):
  Alert → Agent → [Reason → Act → Observe]* → Resolution
  - Multiple inference steps
  - Tool calling
  - Agent executes bounded actions
```

### The ReAct Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                    ReAct Loop                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐            │
│  │  REASON  │────▶│   ACT    │────▶│ OBSERVE  │            │
│  │          │     │          │     │          │            │
│  │ "I should│     │ Call tool│     │ Parse    │            │
│  │  check   │     │ to get   │     │ tool     │            │
│  │  logs"   │     │ logs     │     │ output   │            │
│  └──────────┘     └──────────┘     └────┬─────┘            │
│       ▲                                  │                  │
│       │                                  │                  │
│       └──────────────────────────────────┘                  │
│                    Loop until done                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Self-Healing Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 Self-Healing Pipeline                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐            │
│  │  DETECT  │────▶│  DECIDE  │────▶│   ACT    │            │
│  │          │     │          │     │          │            │
│  │ Alert    │     │ LLM      │     │ Execute  │            │
│  │ fires    │     │ analyzes │     │ remediation           │
│  └──────────┘     └──────────┘     └────┬─────┘            │
│                                          │                  │
│                                          ▼                  │
│                                    ┌──────────┐            │
│                                    │  VERIFY  │            │
│                                    │          │            │
│                                    │ Check if │            │
│                                    │ resolved │            │
│                                    └────┬─────┘            │
│                                          │                  │
│                        ┌─────────────────┼─────────────────┐│
│                        ▼                 ▼                 ▼│
│                   [Success]         [Retry]          [Escalate]
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Guardrail Layers

| Layer | Purpose | Example |
|-------|---------|---------|
| Action Allowlist | Limit what agent can do | Only restart, scale, not delete |
| Dry-Run Mode | Validate without executing | Show what would happen |
| Approval Workflow | Human confirmation | Slack approval for P1 actions |
| Blast Radius Limits | Bound impact | Max 1 pod restart per minute |
| Rollback Capability | Undo actions | Automatic rollback on failure |

## Hands-On Projects

### Project 1: Incident Triage Agent
Build an agent that:
- Receives alerts from AlertManager
- Gathers context (logs, metrics, recent changes)
- Queries RAG for relevant runbooks
- Posts triage summary to Slack
- Suggests remediation actions

### Project 2: Self-Healing System
Create a system that:
- Detects common failure patterns
- Decides on remediation using LLM
- Executes bounded actions (restart, scale)
- Verifies resolution
- Escalates if auto-remediation fails

## Assessment Criteria

| Criteria | Weight |
|----------|--------|
| ReAct implementation correctness | 20% |
| Guardrail completeness | 25% |
| Integration quality (AlertManager, Slack) | 20% |
| Error handling and rollback | 20% |
| Documentation and observability | 15% |

## Safety Principles

### The Golden Rules of Agentic AIOps

1. **Never trust LLM output for destructive actions** - Always validate
2. **Dry-run first** - Test actions before executing
3. **Bound the blast radius** - Limit what can be affected
4. **Human in the loop for P1** - Critical actions need approval
5. **Always have rollback** - Every action must be reversible
6. **Log everything** - Full audit trail of agent decisions

### Risk Matrix

| Action Type | Risk Level | Required Guardrails |
|-------------|------------|---------------------|
| Read-only (logs, metrics) | Low | Rate limiting |
| Restart single pod | Medium | Dry-run, cooldown |
| Scale deployment | Medium | Limits, approval for >2x |
| Modify configuration | High | Approval, backup, rollback |
| Delete resources | Critical | Never automated |

## Resources

### Documentation
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629)
- [LangChain Agents](https://python.langchain.com/docs/modules/agents/)
- [AlertManager Webhook](https://prometheus.io/docs/alerting/latest/configuration/#webhook_config)

### Tools
- [Slack Bolt for Python](https://slack.dev/bolt-python/)
- [Kubernetes Python Client](https://github.com/kubernetes-client/python)

## Course Completion

Congratulations! After completing Week 25, you will have built:

1. **LLM Infrastructure** - Bedrock setup with cost controls
2. **MCP Server** - Custom tools for AWS operations
3. **RAG System** - Operational knowledge base with pgvector
4. **Agentic Workflows** - Incident triage and self-healing

These components form a complete AIOps platform that augments your operations team while maintaining safety and human oversight.

---

**Final Reminder**: The goal of AIOps is to augment human operators, not replace human judgment. Always maintain appropriate guardrails and human oversight for production systems.
