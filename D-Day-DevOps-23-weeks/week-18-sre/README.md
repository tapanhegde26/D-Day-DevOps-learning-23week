# Week 18: SRE Fundamentals

## Overview

This week introduces Site Reliability Engineering (SRE) principles and practices. You'll learn about Service Level Objectives (SLOs), error budgets, incident management, and chaos engineering to build and maintain reliable systems.

## Learning Objectives

By the end of this week, you will be able to:

- Define and implement SLIs, SLOs, and SLAs
- Calculate and manage error budgets
- Understand and apply DORA metrics
- Design effective on-call rotations
- Write actionable runbooks
- Conduct blameless postmortems
- Create SLO dashboards in Grafana
- Perform chaos engineering experiments with LitmusChaos

## Prerequisites

- Completed Weeks 1-17 (especially monitoring and Kubernetes content)
- Running Kubernetes cluster with Prometheus and Grafana
- Basic understanding of monitoring concepts
- Familiarity with incident response

## Content Structure

### Theory

| File | Topics Covered | Duration |
|------|----------------|----------|
| [01-sre-principles.md](theory/01-sre-principles.md) | SLI, SLO, SLA, Error Budgets, DORA Metrics | 2 hours |
| [02-incident-management.md](theory/02-incident-management.md) | On-call, Runbooks, Postmortems, Blameless Culture | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-slo-dashboards.md](labs/lab-01-slo-dashboards.md) | Define SLOs, Create Error Budget Dashboards | 2.5 hours |
| [lab-02-chaos-engineering.md](labs/lab-02-chaos-engineering.md) | LitmusChaos Experiments, War Room Simulation | 2.5 hours |

## Key Concepts

### SRE Hierarchy of Reliability

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SRE Hierarchy of Reliability                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                          ┌───────────────┐                                  │
│                          │   Product     │  ← User-facing features          │
│                          └───────┬───────┘                                  │
│                                  │                                          │
│                          ┌───────┴───────┐                                  │
│                          │  Release Eng  │  ← Safe deployments              │
│                          └───────┬───────┘                                  │
│                                  │                                          │
│                          ┌───────┴───────┐                                  │
│                          │  Simplicity   │  ← Reduce complexity             │
│                          └───────┬───────┘                                  │
│                                  │                                          │
│                    ┌─────────────┴─────────────┐                            │
│                    │    Testing + Release      │  ← Confidence in changes   │
│                    └─────────────┬─────────────┘                            │
│                                  │                                          │
│              ┌───────────────────┴───────────────────┐                      │
│              │     Postmortem / Root Cause Analysis  │  ← Learn from        │
│              └───────────────────┬───────────────────┘    failures          │
│                                  │                                          │
│        ┌─────────────────────────┴─────────────────────────┐                │
│        │           Incident Response                        │  ← Respond    │
│        └─────────────────────────┬─────────────────────────┘    quickly     │
│                                  │                                          │
│  ┌───────────────────────────────┴───────────────────────────────┐          │
│  │                    Monitoring                                  │  ← See   │
│  └───────────────────────────────────────────────────────────────┘    issues│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### The SLO Framework

| Term | Definition | Example |
|------|------------|---------|
| **SLI** | Service Level Indicator - A metric | Request latency, error rate |
| **SLO** | Service Level Objective - A target | 99.9% of requests < 200ms |
| **SLA** | Service Level Agreement - A contract | 99.9% uptime or credits |
| **Error Budget** | Allowed unreliability | 0.1% = 43.8 min/month |

## Tools Covered

| Tool | Purpose | Category |
|------|---------|----------|
| Prometheus | Metrics collection | Monitoring |
| Grafana | Visualization and dashboards | Monitoring |
| Alertmanager | Alert routing and management | Alerting |
| LitmusChaos | Chaos engineering platform | Reliability Testing |
| PagerDuty/Opsgenie | Incident management | On-call |
| Sloth | SLO generator for Prometheus | SLO Management |

## Study Schedule

| Day | Focus Area | Activities |
|-----|------------|------------|
| Day 1 | SRE Principles | Read theory/01, understand SLI/SLO/SLA |
| Day 2 | Incident Management | Read theory/02, explore runbooks |
| Day 3 | SLO Dashboards | Complete lab-01 |
| Day 4 | Chaos Engineering | Complete lab-02 |
| Day 5 | Review & Practice | Review concepts, refine SLOs |

## Quick Reference

### Error Budget Calculation

```
Error Budget = 1 - SLO

Example: 99.9% SLO
Error Budget = 1 - 0.999 = 0.001 = 0.1%

Monthly Error Budget (30 days):
0.001 × 30 × 24 × 60 = 43.2 minutes of allowed downtime
```

### DORA Metrics

| Metric | Elite | High | Medium | Low |
|--------|-------|------|--------|-----|
| Deployment Frequency | On-demand | Daily-Weekly | Weekly-Monthly | Monthly+ |
| Lead Time for Changes | < 1 hour | 1 day - 1 week | 1 week - 1 month | 1 month+ |
| Time to Restore | < 1 hour | < 1 day | 1 day - 1 week | 1 week+ |
| Change Failure Rate | 0-15% | 16-30% | 16-30% | 46-60% |

### Common SLIs

```yaml
# Availability SLI
availability = successful_requests / total_requests

# Latency SLI
latency = requests_under_threshold / total_requests

# Throughput SLI
throughput = requests_processed / time_period

# Error Rate SLI
error_rate = failed_requests / total_requests
```

## Resources

### Documentation
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [DORA Research](https://dora.dev/)
- [LitmusChaos Documentation](https://docs.litmuschaos.io/)

### Additional Reading
- [Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Incident Management at Google](https://sre.google/sre-book/managing-incidents/)
- [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)

## Assessment Checklist

- [ ] Can define SLIs, SLOs, and SLAs for a service
- [ ] Understand error budget concept and calculation
- [ ] Can explain DORA metrics and their significance
- [ ] Know how to structure an on-call rotation
- [ ] Can write effective runbooks
- [ ] Understand blameless postmortem process
- [ ] Successfully created SLO dashboards in Grafana
- [ ] Completed chaos engineering experiments
- [ ] Can facilitate a war room simulation
