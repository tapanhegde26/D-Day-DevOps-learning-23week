# Week 19: ML Foundations for Platform Engineers

## Overview

This week introduces Machine Learning concepts from a platform engineering perspective. Rather than focusing on model development, we explore how to build and maintain the infrastructure that enables data scientists to train, deploy, and monitor ML models at scale.

## Learning Objectives

By the end of this week, you will be able to:

- Understand the ML lifecycle and where platform engineering fits
- Deploy and configure MLflow for experiment tracking and model registry
- Implement DVC for data versioning alongside Git
- Build reproducible ML environments with containerization
- Design infrastructure that supports ML workflows

## Prerequisites

- Kubernetes fundamentals (Weeks 1-8)
- CI/CD pipelines (Weeks 9-12)
- Observability basics (Week 15)
- Basic Python knowledge

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-ml-lifecycle.md](theory/01-ml-lifecycle.md) | ML Pipeline Stages & Platform Engineer's Role | 2 hours |
| [02-mlflow-dvc.md](theory/02-mlflow-dvc.md) | MLflow & DVC for Experiment/Data Versioning | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-mlflow-setup.md](labs/lab-01-mlflow-setup.md) | Deploy MLflow, Track Experiments, Promote Models | 4 hours |

## Key Concepts

### Platform Engineer vs Data Scientist

| Responsibility | Data Scientist | Platform Engineer |
|----------------|----------------|-------------------|
| Model Development | Primary | Support |
| Feature Engineering | Primary | Infrastructure |
| Training Infrastructure | Consumer | Provider |
| Model Deployment | Collaborate | Primary |
| Monitoring & Alerting | Define Metrics | Implement Systems |
| Data Pipelines | Define Logic | Build & Scale |

### The MLOps Maturity Model

```
Level 0: Manual ML
├── Manual data prep
├── Manual training
├── Manual deployment
└── No monitoring

Level 1: ML Pipeline Automation
├── Automated data validation
├── Automated training
├── Automated testing
└── Basic monitoring

Level 2: CI/CD for ML
├── Continuous training
├── Model versioning
├── A/B testing
└── Automated retraining

Level 3: Full MLOps
├── Feature stores
├── Model governance
├── Drift detection
└── Automated remediation
```

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ML Platform Architecture                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │   Data Lake  │───▶│   Feature    │───▶│   Training   │          │
│  │     (S3)     │    │    Store     │    │   Pipeline   │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│         │                   │                   │                   │
│         ▼                   ▼                   ▼                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │     DVC      │    │   MLflow     │    │   Model      │          │
│  │  Versioning  │    │   Tracking   │    │   Registry   │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│                             │                   │                   │
│                             ▼                   ▼                   │
│                      ┌──────────────┐    ┌──────────────┐          │
│                      │   Model      │───▶│   Serving    │          │
│                      │   Artifacts  │    │   Platform   │          │
│                      └──────────────┘    └──────────────┘          │
│                                                │                    │
│                                                ▼                    │
│                                         ┌──────────────┐           │
│                                         │  Monitoring  │           │
│                                         │   & Drift    │           │
│                                         └──────────────┘           │
└─────────────────────────────────────────────────────────────────────┘
```

## Tools Covered

| Tool | Purpose | Alternative |
|------|---------|-------------|
| MLflow | Experiment tracking, model registry | Weights & Biases, Neptune |
| DVC | Data versioning | LakeFS, Pachyderm |
| Docker | Environment reproducibility | Singularity |
| Kubernetes | Orchestration | - |

## Hands-On Components

1. **MLflow Server Deployment**
   - PostgreSQL backend for metadata
   - S3 artifact storage
   - Kubernetes deployment with Helm

2. **Experiment Tracking**
   - Log parameters, metrics, artifacts
   - Compare experiment runs
   - Organize with tags and experiments

3. **Model Registry**
   - Register models with versions
   - Stage transitions (Staging → Production)
   - Model lineage tracking

4. **DVC Integration**
   - Initialize DVC in Git repo
   - Track large datasets
   - Create reproducible pipelines

## Assessment Criteria

- [ ] MLflow deployed and accessible
- [ ] Successfully tracked 3+ experiments
- [ ] Model registered and promoted to production
- [ ] DVC configured with remote storage
- [ ] Data pipeline reproducible via `dvc repro`

## Resources

### Documentation
- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
- [DVC Documentation](https://dvc.org/doc)
- [MLOps Principles](https://ml-ops.org/)

### Books
- "Designing Machine Learning Systems" by Chip Huyen
- "Machine Learning Engineering" by Andriy Burkov

### Community
- [MLOps Community Slack](https://mlops.community/)
- [r/MLOps](https://reddit.com/r/mlops)

## Next Week Preview

Week 20 builds on these foundations by introducing Kubeflow for orchestrating training pipelines and GPU management for accelerated training workloads.
