# Week 12: 3-Tier Application on EKS

## Overview

This week focuses on deploying a production-ready 3-tier application on EKS. You'll learn about External Secrets Operator, StatefulSets, persistent storage, and Docker image optimization.

## Learning Objectives

By the end of this week, you will be able to:
- Implement External Secrets Operator for secure secret management
- Configure StatefulSets for stateful applications
- Choose between EBS and EFS for different storage needs
- Deploy a complete 3-tier application (Frontend + Backend + RDS)
- Optimize Docker images using multi-stage builds and distroless images
- Scan images for vulnerabilities with Trivy

## Prerequisites

- Week 11: GitOps + Production EKS completed
- EKS cluster running with ArgoCD
- AWS Load Balancer Controller configured
- Basic understanding of Docker

## Content Structure

### Theory (3-4 hours)

| File | Topic | Duration |
|------|-------|----------|
| [01-eks-integrations.md](theory/01-eks-integrations.md) | External Secrets Operator, IRSA, DB migrations | 60-90 min |
| [02-statefulsets-storage.md](theory/02-statefulsets-storage.md) | PV, PVC, StorageClass, EBS vs EFS | 60-90 min |

### Labs (5-6 hours)

| File | Topic | Duration |
|------|-------|----------|
| [lab-01-3tier-eks.md](labs/lab-01-3tier-eks.md) | Frontend + Backend + RDS on EKS | 3-4 hours |
| [lab-02-docker-optimization.md](labs/lab-02-docker-optimization.md) | Multi-stage builds, distroless, Trivy scanning | 2 hours |

## Quick Start

### External Secrets Operator

```bash
# Install ESO
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace

# Create ClusterSecretStore
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-west-2
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
EOF
```

### Docker Multi-Stage Build

```dockerfile
# Builder stage
FROM python:3.11-slim as builder
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Production stage
FROM python:3.11-slim
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY . .
USER 1000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0"]
```

## Key Concepts

### 3-Tier Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         INTERNET                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    ALB (HTTPS)                               │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌─────────────────────────┐     ┌─────────────────────────┐
│   FRONTEND (React)      │     │   BACKEND (FastAPI)     │
│   Deployment: 3 pods    │────▶│   Deployment: 3 pods    │
│   Service: ClusterIP    │     │   Service: ClusterIP    │
└─────────────────────────┘     └─────────────────────────┘
                                              │
                                              ▼
                              ┌─────────────────────────┐
                              │   DATABASE (RDS)        │
                              │   PostgreSQL Multi-AZ   │
                              │   Private Subnets       │
                              └─────────────────────────┘
```

### External Secrets Flow

```yaml
# ExternalSecret syncs from AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
```

### Storage Comparison

| Feature | EBS | EFS |
|---------|-----|-----|
| Access Mode | RWO (single node) | RWX (multi-node) |
| Performance | High IOPS | Lower IOPS |
| Use Case | Databases | Shared storage |
| Availability | Single AZ | Multi-AZ |
| Pricing | Per GB provisioned | Per GB used |

## Study Path

### Day 1-2: EKS Integrations
1. Read `01-eks-integrations.md`
2. Install External Secrets Operator
3. Practice IRSA configuration

### Day 3-4: Storage
1. Read `02-statefulsets-storage.md`
2. Create StorageClasses
3. Deploy StatefulSet example

### Day 5-6: 3-Tier App
1. Complete Lab 01 (3-tier deployment)
2. Configure RDS integration
3. Test end-to-end

### Day 7: Docker Optimization
1. Complete Lab 02 (Docker optimization)
2. Scan images with Trivy
3. Review and practice

## Essential Commands

### External Secrets

```bash
# Check ExternalSecret status
kubectl get externalsecret -A
kubectl describe externalsecret <name>

# View synced secret
kubectl get secret <name> -o yaml
```

### Storage

```bash
# StorageClasses
kubectl get storageclass
kubectl describe storageclass gp3

# PVCs
kubectl get pvc -A
kubectl describe pvc <name>

# StatefulSets
kubectl get statefulset
kubectl describe statefulset <name>
```

### Trivy

```bash
# Scan image
trivy image myapp:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL myapp:latest

# Fail on critical
trivy image --exit-code 1 --severity CRITICAL myapp:latest
```

## Docker Optimization Summary

```
┌─────────────────────────────────────────────────────────────┐
│                 IMAGE SIZE COMPARISON                        │
│                                                              │
│  Base Image              Size      Reduction                 │
│  ─────────────────────────────────────────────────────────  │
│  python:3.11             1.0GB     -                        │
│  python:3.11-slim        130MB     87%                      │
│  python:3.11-alpine      50MB      95%                      │
│  distroless/python3      52MB      95%                      │
└─────────────────────────────────────────────────────────────┘
```

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| ExternalSecret not syncing | IRSA not configured | Check ServiceAccount annotations |
| PVC Pending | No matching StorageClass | Create appropriate StorageClass |
| StatefulSet stuck | PVC not bound | Check storage provisioner |
| Image vulnerabilities | Outdated base image | Update and use slim images |

## Resources

### Official Documentation
- [External Secrets Operator](https://external-secrets.io/)
- [EBS CSI Driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver)
- [EFS CSI Driver](https://github.com/kubernetes-sigs/aws-efs-csi-driver)
- [Trivy](https://aquasecurity.github.io/trivy/)
- [Distroless Images](https://github.com/GoogleContainerTools/distroless)

### Best Practices
- [Docker Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Kubernetes Storage](https://kubernetes.io/docs/concepts/storage/)

## Assessment Checklist

- [ ] Can explain External Secrets Operator architecture
- [ ] Can configure ClusterSecretStore for AWS
- [ ] Can create ExternalSecrets that sync from Secrets Manager
- [ ] Can explain PV, PVC, and StorageClass relationships
- [ ] Can choose between EBS and EFS for different use cases
- [ ] Can deploy StatefulSets with persistent storage
- [ ] Can deploy 3-tier application on EKS
- [ ] Can implement database migrations with ArgoCD hooks
- [ ] Can create multi-stage Docker builds
- [ ] Can use distroless images
- [ ] Can scan images with Trivy
- [ ] Can optimize Docker images for size and security

## Week 12 Capstone Project

Deploy a complete production-ready 3-tier application:

1. **Frontend**: React app with nginx
2. **Backend**: FastAPI with database migrations
3. **Database**: RDS PostgreSQL with External Secrets

Requirements:
- Multi-stage Docker builds
- Distroless or slim base images
- Trivy scanning in CI/CD
- External Secrets for credentials
- HPA and PDB configured
- SSL/TLS with ACM
- DNS with ExternalDNS

## Next Steps

After completing Weeks 10-12, you have a solid foundation in:
- Kubernetes architecture and operations
- GitOps with ArgoCD
- Production EKS deployment
- Secure secret management
- Container optimization

Continue to:
- Week 13+: Monitoring and Observability
- Advanced topics: Service Mesh, Policy as Code
- Certifications: CKA, CKAD, AWS Solutions Architect
