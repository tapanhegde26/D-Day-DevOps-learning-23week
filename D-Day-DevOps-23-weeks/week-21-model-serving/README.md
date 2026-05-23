# Week 21: Model Serving

## Overview

This week covers model serving patterns and infrastructure for deploying ML models to production. You'll learn different serving approaches, implement BentoML for containerized serving, and compare with AWS SageMaker managed endpoints.

## Learning Objectives

By the end of this week, you will be able to:

- Understand different model serving patterns and their trade-offs
- Deploy models using BentoML on Kubernetes
- Configure SageMaker endpoints for managed inference
- Implement autoscaling with KEDA for ML workloads
- Choose the right serving pattern for different use cases

## Prerequisites

- Week 19-20: ML Foundations and Training Platform
- Kubernetes services and ingress
- AWS SageMaker basics
- Python API development

## Content Structure

### Theory

| File | Topic | Duration |
|------|-------|----------|
| [01-serving-patterns.md](theory/01-serving-patterns.md) | Batch, REST, Async, Streaming Patterns | 2 hours |
| [02-bentoml-sagemaker.md](theory/02-bentoml-sagemaker.md) | BentoML on EKS, SageMaker, KEDA | 2 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-model-deployment.md](labs/lab-01-model-deployment.md) | Deploy with BentoML and SageMaker, Compare | 4 hours |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Model Serving Architecture                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Traffic Ingress                                 │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │   API GW     │  │   Ingress    │  │   Service    │                 │ │
│  │  │  (External)  │  │  Controller  │  │    Mesh      │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│              ┌─────────────────────┼─────────────────────┐                  │
│              ▼                     ▼                     ▼                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │   REST Serving   │  │  Async Serving   │  │  Batch Serving   │         │
│  │    (BentoML)     │  │     (Queue)      │  │    (Spark/K8s)   │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
│           │                     │                     │                     │
│           ▼                     ▼                     ▼                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │   Model Store    │  │   SQS/Kafka      │  │   S3 Input/      │         │
│  │   (MLflow/S3)    │  │                  │  │   Output         │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Autoscaling Layer                               │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │ │
│  │  │     KEDA     │  │     HPA      │  │   SageMaker  │                 │ │
│  │  │   Scalers    │  │              │  │  Autoscaling │                 │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                 │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Serving Pattern Comparison

| Pattern | Latency | Throughput | Use Case |
|---------|---------|------------|----------|
| REST/gRPC | Low (ms) | Medium | Real-time predictions |
| Batch | High (min-hrs) | Very High | Bulk scoring |
| Async Queue | Medium | High | Non-blocking requests |
| Streaming | Low | High | Continuous data |

## Tools Covered

| Tool | Purpose |
|------|---------|
| BentoML | Model packaging and serving |
| SageMaker | Managed ML inference |
| KEDA | Event-driven autoscaling |
| Istio | Traffic management |

## Hands-On Components

1. **BentoML Deployment**
   - Package model as Bento
   - Build container image
   - Deploy to Kubernetes

2. **SageMaker Endpoint**
   - Create model artifact
   - Configure endpoint
   - Set up autoscaling

3. **KEDA Autoscaling**
   - Configure scalers
   - Set scaling policies
   - Monitor scaling events

## Assessment Criteria

- [ ] BentoML service deployed and serving predictions
- [ ] SageMaker endpoint configured and accessible
- [ ] KEDA autoscaling working based on queue depth
- [ ] Latency and throughput benchmarks documented
- [ ] Cost comparison between approaches

## Resources

### Documentation
- [BentoML Documentation](https://docs.bentoml.com/)
- [SageMaker Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html)
- [KEDA Documentation](https://keda.sh/docs/)

### Best Practices
- [ML Inference Patterns](https://cloud.google.com/architecture/ml-inference-patterns)
- [Model Serving Best Practices](https://www.tensorflow.org/tfx/serving/serving_basic)

## Next Week Preview

Week 22 covers ML CI/CD pipelines, including champion/challenger deployments, canary rollouts, and drift detection with Evidently AI.
