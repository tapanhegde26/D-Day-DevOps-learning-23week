# Week 13: Microservices Architecture + Terraform EKS

## Overview

This week focuses on designing microservices architectures and deploying production-grade EKS clusters using Terraform. You'll learn bounded contexts, inter-service communication patterns, and infrastructure as code for Kubernetes.

## Learning Objectives

By the end of this week, you will be able to:

- Design microservices using Domain-Driven Design principles
- Implement inter-service communication patterns (sync/async)
- Configure Kubernetes Network Policies for service isolation
- Deploy production EKS clusters with Terraform
- Configure IRSA (IAM Roles for Service Accounts)
- Manage EKS add-ons with Terraform
- Deploy microservices using ArgoCD App-of-Apps pattern

## Prerequisites

- Completed Weeks 1-12 (Kubernetes fundamentals, Helm, ArgoCD)
- AWS account with appropriate permissions
- Terraform >= 1.5 installed
- kubectl and AWS CLI configured
- Basic understanding of GitOps principles

## Content Structure

### Theory

| File | Topics | Duration |
|------|--------|----------|
| [01-microservices-design.md](theory/01-microservices-design.md) | Bounded context, DDD, communication patterns, Network Policies | 3 hours |
| [02-terraform-eks.md](theory/02-terraform-eks.md) | EKS architecture, Terraform modules, IRSA, add-ons | 3 hours |

### Labs

| Lab | Description | Duration |
|-----|-------------|----------|
| [lab-01-eks-terraform.md](labs/lab-01-eks-terraform.md) | Build production EKS from scratch with Terraform | 4 hours |
| [lab-02-microservices-argocd.md](labs/lab-02-microservices-argocd.md) | Deploy 4 microservices with App-of-Apps, Gateway API | 4 hours |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         AWS Cloud                                    │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                         VPC                                    │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────┐  │  │
│  │  │  Public Subnet  │  │  Public Subnet  │  │ Public Subnet │  │  │
│  │  │    (AZ-1a)      │  │    (AZ-1b)      │  │   (AZ-1c)     │  │  │
│  │  │   NAT Gateway   │  │   NAT Gateway   │  │  NAT Gateway  │  │  │
│  │  └─────────────────┘  └─────────────────┘  └───────────────┘  │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────┐  │  │
│  │  │ Private Subnet  │  │ Private Subnet  │  │Private Subnet │  │  │
│  │  │    (AZ-1a)      │  │    (AZ-1b)      │  │   (AZ-1c)     │  │  │
│  │  │  ┌───────────┐  │  │  ┌───────────┐  │  │ ┌───────────┐ │  │  │
│  │  │  │EKS Worker │  │  │  │EKS Worker │  │  │ │EKS Worker │ │  │  │
│  │  │  │  Nodes    │  │  │  │  Nodes    │  │  │ │  Nodes    │ │  │  │
│  │  │  └───────────┘  │  │  └───────────┘  │  │ └───────────┘ │  │  │
│  │  └─────────────────┘  └─────────────────┘  └───────────────┘  │  │
│  │                                                                │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │                    EKS Control Plane                      │ │  │
│  │  │  (Managed by AWS - API Server, etcd, Controllers)        │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## Microservices Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    E-Commerce Platform                               │
│                                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │   Frontend   │───▶│  API Gateway │───▶│    Auth      │          │
│  │   Service    │    │   (Envoy)    │    │   Service    │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│                             │                    │                   │
│         ┌───────────────────┼────────────────────┤                  │
│         ▼                   ▼                    ▼                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │   Product    │    │    Order     │    │   Payment    │          │
│  │   Service    │◀──▶│   Service    │───▶│   Service    │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│         │                   │                    │                   │
│         ▼                   ▼                    ▼                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │  PostgreSQL  │    │  PostgreSQL  │    │  PostgreSQL  │          │
│  │  (Products)  │    │   (Orders)   │    │  (Payments)  │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Message Queue (RabbitMQ/Kafka)             │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

## Key Technologies

| Technology | Purpose | Version |
|------------|---------|---------|
| Terraform | Infrastructure as Code | >= 1.5 |
| EKS | Managed Kubernetes | 1.29+ |
| ArgoCD | GitOps deployment | 2.10+ |
| Gateway API | Ingress management | 1.0+ |
| Cilium | CNI + Network Policies | 1.15+ |
| External Secrets | Secrets management | 0.9+ |

## Daily Schedule

### Day 1-2: Microservices Design
- Domain-Driven Design fundamentals
- Bounded contexts and aggregates
- Communication patterns (REST, gRPC, async)
- Network Policies deep dive

### Day 3-4: Terraform EKS
- EKS architecture and components
- Terraform module structure
- IRSA configuration
- EKS add-ons management

### Day 5-6: Hands-on Labs
- Lab 1: Build EKS cluster with Terraform
- Lab 2: Deploy microservices with ArgoCD

### Day 7: Review & Practice
- Architecture review
- Troubleshooting exercises
- Week 14 preparation

## Assessment Criteria

- [ ] Successfully deploy EKS cluster with Terraform
- [ ] Configure IRSA for at least 2 services
- [ ] Implement Network Policies between services
- [ ] Deploy 4 microservices using App-of-Apps
- [ ] Configure Gateway API for external access
- [ ] Document architecture decisions

## Resources

### Official Documentation
- [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)

### Recommended Reading
- "Building Microservices" by Sam Newman
- "Domain-Driven Design" by Eric Evans
- "Terraform: Up & Running" by Yevgeniy Brikman

## Next Week Preview

Week 14 covers the full observability stack including Prometheus, Grafana, Loki, and distributed tracing with OpenTelemetry.
