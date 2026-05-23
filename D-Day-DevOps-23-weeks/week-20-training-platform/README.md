# Week 20: Building the Training Platform

## Overview

This week focuses on building scalable ML training infrastructure using Kubeflow Pipelines on EKS. You'll learn to orchestrate complex training workflows, manage GPU resources efficiently, and leverage Spot instances for cost optimization.

## Learning Objectives

By the end of this week, you will be able to:

- Deploy and configure Kubeflow Pipelines on EKS
- Build DAG-based ML training workflows
- Manage GPU nodes with NVIDIA device plugin
- Optimize costs using Spot instances with Karpenter
- Implement parameterized, reproducible training runs

## Prerequisites

- Week 19: ML Foundations (MLflow, DVC)
- Kubernetes administration (Weeks 1-8)
- AWS EKS experience
- Python SDK knowledge

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-kubeflow-pipelines.md](theory/01-kubeflow-pipelines.md) | Kubeflow on EKS, DAG Workflows | 2 hours |
| [02-gpu-spot-training.md](theory/02-gpu-spot-training.md) | GPU Nodes, NVIDIA Plugin, Spot + Karpenter | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-kubeflow-pipeline.md](labs/lab-01-kubeflow-pipeline.md) | Build Training Pipeline: Validate → Train → Register | 4 hours |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ML Training Platform Architecture                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Kubeflow Pipelines                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   Pipeline   │  │   Metadata   │  │   Artifact   │                 │ │
│  │  │   Service    │  │    Store     │  │    Store     │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Training Workflow                               │ │
│  │                                                                         │ │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐        │ │
│  │  │   Data   │───▶│ Feature  │───▶│  Model   │───▶│  Model   │        │ │
│  │  │Validation│    │   Prep   │    │ Training │    │ Registry │        │ │
│  │  └──────────┘    └──────────┘    └──────────┘    └──────────┘        │ │
│  │                                       │                               │ │
│  │                                       ▼                               │ │
│  │                              ┌──────────────┐                         │ │
│  │                              │     GPU      │                         │ │
│  │                              │    Nodes     │                         │ │
│  │                              └──────────────┘                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Infrastructure Layer                            │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   Karpenter  │  │    NVIDIA    │  │     Spot     │                 │ │
│  │  │  Provisioner │  │Device Plugin │  │  Instances   │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Concepts

### Kubeflow Pipelines Components

| Component | Purpose |
|-----------|---------|
| Pipeline | DAG of components defining workflow |
| Component | Containerized step in pipeline |
| Run | Single execution of a pipeline |
| Experiment | Collection of related runs |
| Artifact | Input/output data between components |

### GPU Training Considerations

| Aspect | Consideration |
|--------|---------------|
| Instance Types | p3, p4d, g4dn, g5 families |
| Memory | GPU memory limits model size |
| Multi-GPU | Distributed training strategies |
| Cost | Spot can save 60-90% |
| Availability | Spot interruption handling |

## Tools Covered

| Tool | Purpose |
|------|---------|
| Kubeflow Pipelines | ML workflow orchestration |
| Karpenter | Kubernetes node provisioning |
| NVIDIA Device Plugin | GPU resource management |
| AWS Spot | Cost-optimized compute |

## Hands-On Components

1. **Kubeflow Installation**
   - Deploy on EKS
   - Configure storage and networking
   - Set up authentication

2. **Pipeline Development**
   - Define components
   - Build DAG workflows
   - Parameterize runs

3. **GPU Infrastructure**
   - Configure NVIDIA plugin
   - Set up Karpenter provisioners
   - Handle Spot interruptions

## Assessment Criteria

- [ ] Kubeflow Pipelines deployed on EKS
- [ ] Training pipeline with 3+ components
- [ ] GPU nodes provisioned via Karpenter
- [ ] Spot instances used for training
- [ ] Model registered in MLflow from pipeline

## Resources

### Documentation
- [Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/)
- [Karpenter](https://karpenter.sh/)
- [NVIDIA Device Plugin](https://github.com/NVIDIA/k8s-device-plugin)

### AWS Resources
- [EKS GPU Support](https://docs.aws.amazon.com/eks/latest/userguide/eks-optimized-ami.html)
- [Spot Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)

## Next Week Preview

Week 21 covers model serving patterns, including BentoML for containerized serving and SageMaker endpoints for managed inference.
