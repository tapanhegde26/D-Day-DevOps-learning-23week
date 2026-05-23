# Week 11: GitOps + Production EKS

## Overview

This week covers GitOps principles with ArgoCD and production-ready EKS cluster setup. You'll learn how to implement continuous delivery using Git as the single source of truth and deploy applications to AWS EKS.

## Learning Objectives

By the end of this week, you will be able to:
- Explain GitOps principles and benefits over traditional CI/CD
- Install and configure ArgoCD for continuous delivery
- Create production EKS clusters using eksctl
- Implement IRSA for secure AWS access from pods
- Configure AWS Load Balancer Controller and ExternalDNS

## Prerequisites

- Week 10: Kubernetes Fundamentals completed
- AWS Account with appropriate permissions
- GitHub account
- Docker Hub account

## Content Structure

### Theory (3-4 hours)

| File | Topic | Duration |
|------|-------|----------|
| [01-gitops-principles.md](theory/01-gitops-principles.md) | GitOps vs push-based, ArgoCD architecture | 60-90 min |
| [02-eks-production.md](theory/02-eks-production.md) | eksctl, add-ons, IRSA, Load Balancer Controller | 60-90 min |

### Labs (5-6 hours)

| File | Topic | Duration |
|------|-------|----------|
| [lab-01-argocd-minikube.md](labs/lab-01-argocd-minikube.md) | ArgoCD setup, GitHub Actions + ArgoCD pipeline | 2-3 hours |
| [lab-02-eks-setup.md](labs/lab-02-eks-setup.md) | Production EKS with eksctl, ExternalDNS, SSL | 3-4 hours |

## Quick Start

### ArgoCD on Minikube

```bash
# Start Minikube
minikube start --driver=docker --memory=4096 --cpus=2

# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### EKS with eksctl

```bash
# Create cluster
eksctl create cluster \
  --name production-eks \
  --region us-west-2 \
  --version 1.29 \
  --with-oidc \
  --managed

# Verify
kubectl get nodes
```

## Key Concepts

### GitOps Principles

```
┌─────────────────────────────────────────────────────────────┐
│                    GITOPS WORKFLOW                           │
│                                                              │
│  Developer → Git Push → CI Build → Update Config Repo       │
│                                           │                  │
│                                           ▼                  │
│  Cluster ← Pull ← ArgoCD ← Watches ← Config Repo            │
│                                                              │
│  Benefits:                                                   │
│  - Git is single source of truth                            │
│  - Audit trail for all changes                              │
│  - Self-healing infrastructure                              │
│  - No cluster credentials in CI                             │
└─────────────────────────────────────────────────────────────┘
```

### ArgoCD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/config-repo.git
    targetRevision: main
    path: apps/my-app/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### IRSA (IAM Roles for Service Accounts)

```yaml
# ServiceAccount with IAM role
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT:role/my-app-role
```

## Study Path

### Day 1-2: GitOps Principles
1. Read `01-gitops-principles.md`
2. Understand pull vs push-based CD
3. Learn ArgoCD architecture

### Day 3-4: ArgoCD Lab
1. Complete Lab 01 (ArgoCD on Minikube)
2. Set up GitHub Actions pipeline
3. Practice GitOps workflow

### Day 5-6: Production EKS
1. Read `02-eks-production.md`
2. Complete Lab 02 (EKS setup)
3. Configure AWS integrations

### Day 7: Review
1. Review all concepts
2. Practice ArgoCD operations
3. Prepare for Week 12 (3-Tier App)

## Essential Commands

### ArgoCD CLI

```bash
# Login
argocd login localhost:8080 --username admin --password <password> --insecure

# Applications
argocd app list
argocd app get my-app
argocd app sync my-app
argocd app history my-app
argocd app rollback my-app 1

# Repositories
argocd repo add https://github.com/org/repo.git --username user --password token
```

### eksctl

```bash
# Cluster management
eksctl create cluster -f cluster-config.yaml
eksctl get cluster
eksctl delete cluster --name my-cluster

# Node groups
eksctl get nodegroup --cluster my-cluster
eksctl scale nodegroup --cluster my-cluster --name workers --nodes 5

# IAM service accounts
eksctl create iamserviceaccount \
  --cluster my-cluster \
  --name my-sa \
  --namespace my-ns \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

## Architecture Diagrams

### GitOps Pipeline

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   App Repo   │────▶│  CI Pipeline │────▶│ Config Repo  │
│  (Source)    │     │  (Build/Test)│     │  (Manifests) │
└──────────────┘     └──────────────┘     └──────────────┘
                                                 │
                                                 │ Watches
                                                 ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Cluster    │◀────│    ArgoCD    │◀────│   Git Repo   │
│  (Runtime)   │     │  (Operator)  │     │   (State)    │
└──────────────┘     └──────────────┘     └──────────────┘
```

### EKS Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AWS Account                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              EKS Control Plane (AWS Managed)           │  │
│  │  API Server │ etcd │ Scheduler │ Controllers          │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                      Your VPC                          │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │  │
│  │  │ Private AZ-a│  │ Private AZ-b│  │ Private AZ-c│   │  │
│  │  │  Workers    │  │  Workers    │  │  Workers    │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘   │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │  │
│  │  │ Public AZ-a │  │ Public AZ-b │  │ Public AZ-c │   │  │
│  │  │ NAT Gateway │  │ NAT Gateway │  │     ALB     │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘   │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| ArgoCD OutOfSync | Manual cluster changes | Enable selfHeal |
| App not syncing | Repo access denied | Add repo credentials |
| IRSA not working | Missing OIDC provider | Enable OIDC with eksctl |
| ALB not created | Missing controller | Install AWS LB Controller |

## Resources

### Official Documentation
- [ArgoCD Docs](https://argo-cd.readthedocs.io/)
- [eksctl Docs](https://eksctl.io/)
- [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)

### Tools
- [ArgoCD](https://argoproj.github.io/cd/)
- [eksctl](https://eksctl.io/)
- [Kustomize](https://kustomize.io/)
- [Helm](https://helm.sh/)

## Assessment Checklist

- [ ] Can explain GitOps principles
- [ ] Can compare push vs pull-based CD
- [ ] Can install and configure ArgoCD
- [ ] Can create ArgoCD Applications
- [ ] Can implement automated sync with selfHeal
- [ ] Can create EKS cluster with eksctl
- [ ] Can configure IRSA for pods
- [ ] Can set up AWS Load Balancer Controller
- [ ] Can configure ExternalDNS
- [ ] Can implement SSL with ACM

## Next Week Preview

**Week 12: 3-Tier App on EKS**
- External Secrets Operator
- StatefulSets and persistent storage
- Frontend + Backend + RDS deployment
- Docker image optimization
