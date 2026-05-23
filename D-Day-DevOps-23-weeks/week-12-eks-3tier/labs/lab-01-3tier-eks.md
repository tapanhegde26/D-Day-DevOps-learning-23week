# Lab 01: Deploy 3-Tier Application on EKS

## Lab Objectives
- Deploy a complete 3-tier application (Frontend + Backend + Database)
- Configure External Secrets for RDS credentials
- Implement database migrations with ArgoCD hooks
- Set up proper networking and security

---

## Prerequisites

- EKS cluster running (from Week 11)
- ArgoCD installed
- AWS Load Balancer Controller configured
- ExternalDNS configured
- External Secrets Operator installed
- RDS PostgreSQL instance (or create one in this lab)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         3-TIER APPLICATION                                   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                           INTERNET                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    ALB (Application Load Balancer)                   │    │
│  │                    app.example.com (HTTPS)                           │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         FRONTEND (React)                             │    │
│  │                    Deployment: 3 replicas                            │    │
│  │                    Service: ClusterIP                                │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         BACKEND (Python/FastAPI)                     │    │
│  │                    Deployment: 3 replicas                            │    │
│  │                    Service: ClusterIP                                │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         DATABASE (RDS PostgreSQL)                    │    │
│  │                    Multi-AZ, Encrypted                               │    │
│  │                    Private Subnets Only                              │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 1: Set Up RDS PostgreSQL

### Create RDS Instance (if not exists)

```bash
# Get VPC and subnet information
VPC_ID=$(aws eks describe-cluster --name production-eks --query "cluster.resourcesVpcConfig.vpcId" --output text)
echo "VPC ID: $VPC_ID"

# Get private subnets
PRIVATE_SUBNETS=$(aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:kubernetes.io/role/internal-elb,Values=1" \
  --query "Subnets[*].SubnetId" --output text)
echo "Private Subnets: $PRIVATE_SUBNETS"

# Create DB subnet group
aws rds create-db-subnet-group \
  --db-subnet-group-name eks-db-subnet-group \
  --db-subnet-group-description "Subnet group for EKS RDS" \
  --subnet-ids $PRIVATE_SUBNETS

# Get EKS node security group
NODE_SG=$(aws eks describe-cluster --name production-eks \
  --query "cluster.resourcesVpcConfig.clusterSecurityGroupId" --output text)
echo "Node Security Group: $NODE_SG"

# Create RDS security group
RDS_SG=$(aws ec2 create-security-group \
  --group-name rds-postgres-sg \
  --description "Security group for RDS PostgreSQL" \
  --vpc-id $VPC_ID \
  --query "GroupId" --output text)
echo "RDS Security Group: $RDS_SG"

# Allow PostgreSQL from EKS nodes
aws ec2 authorize-security-group-ingress \
  --group-id $RDS_SG \
  --protocol tcp \
  --port 5432 \
  --source-group $NODE_SG

# Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier production-postgres \
  --db-instance-class db.t3.medium \
  --engine postgres \
  --engine-version 15.4 \
  --master-username admin \
  --master-user-password "YourSecurePassword123!" \
  --allocated-storage 100 \
  --storage-type gp3 \
  --db-subnet-group-name eks-db-subnet-group \
  --vpc-security-group-ids $RDS_SG \
  --db-name appdb \
  --multi-az \
  --storage-encrypted \
  --backup-retention-period 7 \
  --no-publicly-accessible \
  --tags Key=Environment,Value=production

# Wait for RDS to be available (takes 10-15 minutes)
aws rds wait db-instance-available --db-instance-identifier production-postgres

# Get RDS endpoint
RDS_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier production-postgres \
  --query "DBInstances[0].Endpoint.Address" --output text)
echo "RDS Endpoint: $RDS_ENDPOINT"
```

### Store Credentials in AWS Secrets Manager

```bash
# Create secret in Secrets Manager
aws secretsmanager create-secret \
  --name production/database \
  --description "Production database credentials" \
  --secret-string "{
    \"username\": \"admin\",
    \"password\": \"YourSecurePassword123!\",
    \"host\": \"$RDS_ENDPOINT\",
    \"port\": \"5432\",
    \"database\": \"appdb\"
  }"
```

---

## Part 2: Create GitOps Repository Structure

### Directory Structure

```bash
mkdir -p ~/gitops-lab/3tier-app-config/{apps/3tier-app/{base,overlays/{staging,production}},infrastructure}
cd ~/gitops-lab/3tier-app-config
```

### Create Base Manifests

#### Namespace and External Secret

```yaml
# apps/3tier-app/base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: 3tier-app
  labels:
    app.kubernetes.io/name: 3tier-app
---
# apps/3tier-app/base/external-secret.yaml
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
    name: database-credentials
    template:
      data:
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password }}@{{ .host }}:{{ .port }}/{{ .database }}"
        DB_HOST: "{{ .host }}"
        DB_PORT: "{{ .port }}"
        DB_NAME: "{{ .database }}"
        DB_USER: "{{ .username }}"
        DB_PASSWORD: "{{ .password }}"
  data:
    - secretKey: username
      remoteRef:
        key: production/database
        property: username
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
    - secretKey: host
      remoteRef:
        key: production/database
        property: host
    - secretKey: port
      remoteRef:
        key: production/database
        property: port
    - secretKey: database
      remoteRef:
        key: production/database
        property: database
```

#### Backend Deployment

```yaml
# apps/3tier-app/base/backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  labels:
    app: backend
    tier: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
        tier: backend
    spec:
      serviceAccountName: backend-sa
      containers:
      - name: backend
        image: backend:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: DATABASE_URL
        - name: ENVIRONMENT
          value: "production"
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
---
# apps/3tier-app/base/backend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  labels:
    app: backend
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8000
  type: ClusterIP
---
# apps/3tier-app/base/backend-sa.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: backend-sa
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/backend-role
```

#### Frontend Deployment

```yaml
# apps/3tier-app/base/frontend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: frontend
    tier: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: frontend
    spec:
      containers:
      - name: frontend
        image: frontend:latest
        ports:
        - containerPort: 80
        env:
        - name: BACKEND_URL
          value: "http://backend"
        resources:
          requests:
            memory: "128Mi"
            cpu: "50m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
---
# apps/3tier-app/base/frontend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
  labels:
    app: frontend
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
```

#### Database Migration Job

```yaml
# apps/3tier-app/base/migration-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
    argocd.argoproj.io/sync-wave: "-1"
spec:
  ttlSecondsAfterFinished: 3600
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      serviceAccountName: backend-sa
      containers:
      - name: migrate
        image: backend:latest
        command: ["python", "-m", "alembic", "upgrade", "head"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: DATABASE_URL
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

#### Ingress

```yaml
# apps/3tier-app/base/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: 3tier-app
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /health
spec:
  rules:
  - http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
```

#### HPA and PDB

```yaml
# apps/3tier-app/base/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
---
# apps/3tier-app/base/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: backend-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: backend
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: frontend-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: frontend
```

#### Base Kustomization

```yaml
# apps/3tier-app/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - namespace.yaml
  - external-secret.yaml
  - backend-sa.yaml
  - backend-deployment.yaml
  - backend-service.yaml
  - frontend-deployment.yaml
  - frontend-service.yaml
  - migration-job.yaml
  - ingress.yaml
  - hpa.yaml
  - pdb.yaml

commonLabels:
  app.kubernetes.io/managed-by: argocd
```

### Create Production Overlay

```yaml
# apps/3tier-app/overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: 3tier-app-production

images:
  - name: backend
    newName: YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com/backend
    newTag: "v1.0.0"
  - name: frontend
    newName: YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com/frontend
    newTag: "v1.0.0"

patches:
  # Production replicas
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
    target:
      kind: Deployment
      name: backend
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
    target:
      kind: Deployment
      name: frontend
      
  # Production ingress with SSL
  - patch: |-
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1listen-ports
        value: '[{"HTTP": 80}, {"HTTPS": 443}]'
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1certificate-arn
        value: "arn:aws:acm:us-west-2:ACCOUNT:certificate/CERT_ID"
      - op: add
        path: /metadata/annotations/alb.ingress.kubernetes.io~1ssl-redirect
        value: "443"
      - op: add
        path: /metadata/annotations/external-dns.alpha.kubernetes.io~1hostname
        value: "app.example.com"
      - op: add
        path: /spec/rules/0/host
        value: "app.example.com"
    target:
      kind: Ingress
      name: 3tier-app

  # Production HPA
  - patch: |-
      - op: replace
        path: /spec/minReplicas
        value: 3
      - op: replace
        path: /spec/maxReplicas
        value: 20
    target:
      kind: HorizontalPodAutoscaler
      name: backend-hpa
```

---

## Part 3: Build and Push Docker Images

### Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM python:3.11-slim as builder

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Production image
FROM python:3.11-slim

WORKDIR /app

# Copy installed packages
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin

# Copy application
COPY . .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
# Build stage
FROM node:20-alpine as builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Build and Push

```bash
# Login to ECR
aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com

# Create ECR repositories
aws ecr create-repository --repository-name backend
aws ecr create-repository --repository-name frontend

# Build and push backend
cd backend
docker build -t YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com/backend:v1.0.0 .
docker push YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com/backend:v1.0.0

# Build and push frontend
cd ../frontend
docker build -t YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com/frontend:v1.0.0 .
docker push YOUR_ACCOUNT.dkr.ecr.us-west-2.amazonaws.com/frontend:v1.0.0
```

---

## Part 4: Deploy with ArgoCD

### Create ArgoCD Application

```yaml
# infrastructure/argocd/3tier-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: 3tier-app-production
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_ORG/3tier-app-config.git
    targetRevision: main
    path: apps/3tier-app/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: 3tier-app-production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

```bash
# Apply ArgoCD application
kubectl apply -f infrastructure/argocd/3tier-app.yaml

# Watch sync status
argocd app get 3tier-app-production --refresh
argocd app sync 3tier-app-production
```

---

## Part 5: Verify Deployment

### Check Resources

```bash
# Check all resources
kubectl get all -n 3tier-app-production

# Check external secret sync
kubectl get externalsecret -n 3tier-app-production
kubectl get secret database-credentials -n 3tier-app-production

# Check migration job
kubectl get jobs -n 3tier-app-production
kubectl logs job/db-migration -n 3tier-app-production

# Check pods
kubectl get pods -n 3tier-app-production -o wide

# Check ingress
kubectl get ingress -n 3tier-app-production
```

### Test Application

```bash
# Get ALB URL
ALB_URL=$(kubectl get ingress 3tier-app -n 3tier-app-production -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "ALB URL: $ALB_URL"

# Test frontend
curl -v http://$ALB_URL/

# Test backend health
curl -v http://$ALB_URL/api/health

# Test with domain (after DNS propagation)
curl -v https://app.example.com/
curl -v https://app.example.com/api/health
```

---

## Part 6: Monitoring and Troubleshooting

### View Logs

```bash
# Backend logs
kubectl logs -l app=backend -n 3tier-app-production -f

# Frontend logs
kubectl logs -l app=frontend -n 3tier-app-production -f

# Migration logs
kubectl logs job/db-migration -n 3tier-app-production
```

### Debug Database Connection

```bash
# Exec into backend pod
kubectl exec -it $(kubectl get pod -l app=backend -n 3tier-app-production -o jsonpath='{.items[0].metadata.name}') -n 3tier-app-production -- /bin/sh

# Inside pod, test database connection
python -c "
import os
import psycopg2
conn = psycopg2.connect(os.environ['DATABASE_URL'])
print('Connected successfully!')
conn.close()
"
```

### Check HPA Status

```bash
# View HPA
kubectl get hpa -n 3tier-app-production

# Describe HPA
kubectl describe hpa backend-hpa -n 3tier-app-production
```

---

## Part 7: Clean Up

```bash
# Delete ArgoCD application
argocd app delete 3tier-app-production --cascade

# Delete RDS (if created for lab)
aws rds delete-db-instance \
  --db-instance-identifier production-postgres \
  --skip-final-snapshot

# Delete secrets
aws secretsmanager delete-secret \
  --secret-id production/database \
  --force-delete-without-recovery
```

---

## Lab Checklist

- [ ] RDS PostgreSQL created and accessible
- [ ] Credentials stored in AWS Secrets Manager
- [ ] External Secret syncing correctly
- [ ] Backend deployment running
- [ ] Frontend deployment running
- [ ] Database migration completed
- [ ] Ingress created with ALB
- [ ] SSL/TLS configured
- [ ] DNS record created by ExternalDNS
- [ ] HPA configured and working
- [ ] PDB configured
- [ ] Application accessible via HTTPS

---

## Next Steps

- Add monitoring with Prometheus/Grafana
- Implement CI/CD pipeline for image builds
- Add staging environment
- Configure backup with Velero
- Implement blue-green deployments
