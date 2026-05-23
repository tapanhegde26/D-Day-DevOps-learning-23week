# Week 22: ML CI/CD and Drift Detection

## Overview

This week covers the final piece of the MLOps puzzle: continuous integration and deployment for ML systems, along with monitoring for data and model drift. You'll implement champion/challenger deployments, canary rollouts, and automated drift detection with Evidently AI.

## Learning Objectives

By the end of this week, you will be able to:

- Implement ML-specific CI/CD pipelines
- Deploy models using champion/challenger patterns
- Configure canary rollouts for ML models
- Set up drift detection with Evidently AI
- Create automated retraining triggers

## Prerequisites

- Weeks 19-21: ML Foundations, Training, Serving
- CI/CD fundamentals (Weeks 9-12)
- Kubernetes deployments and services
- Prometheus/Grafana basics

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-ml-cicd.md](theory/01-ml-cicd.md) | Champion/Challenger, Canary, Governance | 2 hours |
| [02-drift-detection.md](theory/02-drift-detection.md) | Data Drift, Model Drift, Evidently AI | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-ml-pipeline.md](labs/lab-01-ml-pipeline.md) | Full ML CI/CD: Train → Evaluate → Canary → Monitor | 4 hours |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ML CI/CD Architecture                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         CI Pipeline                                     │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐              │ │
│  │  │   Code   │─▶│   Test   │─▶│  Train   │─▶│ Validate │              │ │
│  │  │  Change  │  │   Code   │  │  Model   │  │  Model   │              │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         CD Pipeline                                     │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐              │ │
│  │  │ Register │─▶│  Canary  │─▶│ Promote  │─▶│  Full    │              │ │
│  │  │  Model   │  │  Deploy  │  │ Champion │  │ Rollout  │              │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                      Monitoring & Feedback                              │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐              │ │
│  │  │  Drift   │─▶│  Alert   │─▶│ Retrain  │─▶│  Deploy  │              │ │
│  │  │ Detect   │  │          │  │ Trigger  │  │   New    │              │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Concepts

### ML CI/CD vs Traditional CI/CD

| Aspect | Traditional CI/CD | ML CI/CD |
|--------|-------------------|----------|
| Artifacts | Code, containers | Code, data, models |
| Testing | Unit, integration | + Model validation |
| Versioning | Code only | Code + data + model |
| Deployment | Blue-green, canary | + Champion/challenger |
| Monitoring | Errors, latency | + Drift, accuracy |

### Deployment Patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| Champion/Challenger | Compare new vs current | A/B testing models |
| Canary | Gradual traffic shift | Safe rollouts |
| Shadow | Parallel inference | Risk-free testing |
| Blue-Green | Full cutover | Simple deployments |

## Tools Covered

| Tool | Purpose |
|------|---------|
| GitHub Actions | CI/CD orchestration |
| Evidently AI | Drift detection |
| Prometheus | Metrics collection |
| Grafana | Visualization |
| Argo Rollouts | Progressive delivery |

## Hands-On Components

1. **ML CI Pipeline**
   - Code testing
   - Model training
   - Model validation
   - Registry promotion

2. **ML CD Pipeline**
   - Canary deployment
   - Traffic splitting
   - Automated rollback

3. **Drift Detection**
   - Data drift monitoring
   - Model drift detection
   - Retraining triggers

## Assessment Criteria

- [ ] CI pipeline triggers on code/data changes
- [ ] Model validation gates deployment
- [ ] Canary deployment with traffic splitting
- [ ] Drift detection alerts configured
- [ ] Automated retraining pipeline working

## Resources

### Documentation
- [Evidently AI](https://docs.evidentlyai.com/)
- [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)
- [MLOps Principles](https://ml-ops.org/)

### Papers
- "Hidden Technical Debt in ML Systems" (Google)
- "Continuous Delivery for ML" (ThoughtWorks)

## Course Completion

Congratulations! After completing Week 22, you will have built a complete MLOps platform covering:
- ML foundations and experiment tracking
- Scalable training infrastructure
- Production model serving
- Continuous deployment and monitoring

This foundation prepares you for Week 23's capstone project.
