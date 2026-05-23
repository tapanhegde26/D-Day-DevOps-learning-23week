# EKS Integrations: External Secrets, IRSA, and Database Migrations

## Learning Objectives
- Implement External Secrets Operator for secure secret management
- Master IRSA patterns for AWS service access
- Design and execute database migration strategies
- Integrate RDS with EKS applications

---

## 1. External Secrets Operator (ESO)

External Secrets Operator synchronizes secrets from external secret management systems into Kubernetes.

### Why External Secrets?

```yaml
Problems_with_Native_Secrets:
  - Secrets stored in etcd (even if encrypted)
  - Secrets in Git repos (even if sealed)
  - No centralized secret management
  - No automatic rotation
  - No audit trail

External_Secrets_Benefits:
  - Single source of truth (AWS Secrets Manager, Vault, etc.)
  - Automatic synchronization
  - Secret rotation support
  - Audit logging
  - Access control via IAM
```

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SECRETS OPERATOR                                 │
│                                                                              │
│  ┌─────────────────┐                      ┌─────────────────────────────┐   │
│  │  ExternalSecret │                      │   AWS Secrets Manager       │   │
│  │  (K8s Resource) │─────── Sync ────────▶│   (or Vault, GCP SM, etc.) │   │
│  └────────┬────────┘                      └─────────────────────────────┘   │
│           │                                              │                   │
│           │ Creates/Updates                              │                   │
│           ▼                                              │                   │
│  ┌─────────────────┐                                     │                   │
│  │ Kubernetes      │◀──────── Fetches ───────────────────┘                   │
│  │ Secret          │                                                         │
│  └─────────────────┘                                                         │
│           │                                                                  │
│           │ Mounted/Injected                                                 │
│           ▼                                                                  │
│  ┌─────────────────┐                                                         │
│  │     Pod         │                                                         │
│  └─────────────────┘                                                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Installation

```bash
# Add Helm repo
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# Install ESO
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets \
  --create-namespace \
  --set installCRDs=true
```

### Configure AWS Secrets Manager Provider

```yaml
# Create IAM policy for ESO
# eso-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetResourcePolicy",
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret",
        "secretsmanager:ListSecretVersionIds"
      ],
      "Resource": [
        "arn:aws:secretsmanager:us-west-2:ACCOUNT_ID:secret:*"
      ]
    }
  ]
}
```

```bash
# Create IAM service account for ESO
eksctl create iamserviceaccount \
  --cluster production-eks \
  --namespace external-secrets \
  --name external-secrets \
  --attach-policy-arn arn:aws:iam::ACCOUNT_ID:policy/ExternalSecretsPolicy \
  --approve
```

### Create SecretStore

```yaml
# ClusterSecretStore for AWS Secrets Manager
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
```

### Create ExternalSecret

```yaml
# ExternalSecret that syncs from AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: production
spec:
  refreshInterval: 1h  # How often to sync
  
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
    
  target:
    name: db-credentials  # Name of K8s Secret to create
    creationPolicy: Owner
    template:
      type: Opaque
      data:
        # Template the secret data
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password }}@{{ .host }}:5432/{{ .database }}"
        
  data:
    # Map external secret keys to local keys
    - secretKey: username
      remoteRef:
        key: production/database  # AWS Secret name
        property: username        # JSON key in secret
        
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
        
    - secretKey: host
      remoteRef:
        key: production/database
        property: host
        
    - secretKey: database
      remoteRef:
        key: production/database
        property: database
```

### Create Secret in AWS Secrets Manager

```bash
# Create secret in AWS
aws secretsmanager create-secret \
  --name production/database \
  --secret-string '{
    "username": "app_user",
    "password": "super-secret-password",
    "host": "mydb.cluster-xxx.us-west-2.rds.amazonaws.com",
    "database": "myapp"
  }'
```

### Verify Secret Sync

```bash
# Check ExternalSecret status
kubectl get externalsecret -n production

# View synced secret
kubectl get secret db-credentials -n production -o yaml

# Decode secret
kubectl get secret db-credentials -n production -o jsonpath='{.data.DATABASE_URL}' | base64 -d
```

---

## 2. Advanced IRSA Patterns

### Per-Application IAM Roles

```yaml
# Application-specific IAM role
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-service
  namespace: production
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/order-service-role
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: production
spec:
  template:
    spec:
      serviceAccountName: order-service
      containers:
      - name: order-service
        image: order-service:v1
        # AWS SDK automatically uses IRSA credentials
```

### Cross-Account Access

```yaml
# Trust policy for cross-account access
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_A:oidc-provider/oidc.eks.us-west-2.amazonaws.com/id/OIDC_ID"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-west-2.amazonaws.com/id/OIDC_ID:sub": "system:serviceaccount:production:cross-account-sa"
        }
      }
    }
  ]
}
```

### IRSA with External Secrets

```yaml
# ServiceAccount for application with both IRSA and ESO
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  namespace: production
  annotations:
    # IRSA for S3 access
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/my-app-role
---
# ExternalSecret for database credentials
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: my-app-secrets
  namespace: production
spec:
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: my-app-secrets
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: production/my-app
        property: db_password
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
spec:
  template:
    spec:
      serviceAccountName: my-app  # IRSA for S3
      containers:
      - name: my-app
        image: my-app:v1
        envFrom:
        - secretRef:
            name: my-app-secrets  # ESO for DB credentials
```

---

## 3. Database Migration Strategies

### Migration Approaches

```yaml
Migration_Strategies:
  Init_Container:
    - Run migrations before app starts
    - Simple, but blocks deployment
    - Good for small migrations
    
  Job:
    - Separate Job resource
    - Can run independently
    - Better for long migrations
    
  Sync_Hook:
    - ArgoCD PreSync hook
    - Runs before deployment sync
    - GitOps-friendly
    
  Sidecar:
    - Continuous migration checking
    - Complex, rarely needed
```

### Init Container Migration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      initContainers:
      # Run migrations before main container starts
      - name: migrate
        image: backend:v1
        command: ["python", "manage.py", "migrate", "--noinput"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DATABASE_URL
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
            
      containers:
      - name: backend
        image: backend:v1
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DATABASE_URL
```

### Job-Based Migration

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration-v1-2-0
  namespace: production
spec:
  ttlSecondsAfterFinished: 3600  # Clean up after 1 hour
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: migrate
        image: backend:v1.2.0
        command: ["python", "manage.py", "migrate", "--noinput"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DATABASE_URL
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
```

### ArgoCD PreSync Hook Migration

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  namespace: production
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
    argocd.argoproj.io/sync-wave: "-1"  # Run before other resources
spec:
  template:
    spec:
      restartPolicy: Never
      serviceAccountName: migration-sa
      containers:
      - name: migrate
        image: backend:v1.2.0
        command: 
        - /bin/sh
        - -c
        - |
          echo "Running migrations..."
          python manage.py migrate --noinput
          echo "Migrations complete!"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DATABASE_URL
```

### Migration Best Practices

```yaml
Best_Practices:
  Backward_Compatible:
    - New code should work with old schema
    - Old code should work with new schema
    - Deploy in phases: schema → code → cleanup
    
  Idempotent:
    - Migrations can run multiple times safely
    - Use IF NOT EXISTS, IF EXISTS
    - Track migration state
    
  Reversible:
    - Always have rollback plan
    - Test rollback in staging
    - Keep rollback scripts ready
    
  Tested:
    - Test migrations in staging first
    - Test with production-like data volume
    - Test rollback procedure
```

---

## 4. RDS Integration

### RDS Setup for EKS

```yaml
# Terraform example for RDS
resource "aws_db_instance" "main" {
  identifier           = "production-db"
  engine              = "postgres"
  engine_version      = "15.4"
  instance_class      = "db.t3.medium"
  allocated_storage   = 100
  storage_type        = "gp3"
  
  db_name             = "myapp"
  username            = "admin"
  password            = var.db_password
  
  # Networking
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  publicly_accessible    = false
  
  # High availability
  multi_az = true
  
  # Backup
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  
  # Maintenance
  maintenance_window = "Mon:04:00-Mon:05:00"
  auto_minor_version_upgrade = true
  
  # Encryption
  storage_encrypted = true
  kms_key_id       = aws_kms_key.rds.arn
  
  # Performance Insights
  performance_insights_enabled = true
  
  # Deletion protection
  deletion_protection = true
  skip_final_snapshot = false
  final_snapshot_identifier = "production-db-final"
  
  tags = {
    Environment = "production"
  }
}

# Security group for RDS
resource "aws_security_group" "rds" {
  name        = "rds-sg"
  description = "Security group for RDS"
  vpc_id      = var.vpc_id
  
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.eks_node_security_group_id]
  }
}
```

### Store RDS Credentials in Secrets Manager

```bash
# Create secret with RDS credentials
aws secretsmanager create-secret \
  --name production/rds \
  --secret-string '{
    "username": "admin",
    "password": "your-secure-password",
    "host": "production-db.xxx.us-west-2.rds.amazonaws.com",
    "port": "5432",
    "database": "myapp"
  }'
```

### Application Configuration

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: rds-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: rds-credentials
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
        key: production/rds
        property: username
    - secretKey: password
      remoteRef:
        key: production/rds
        property: password
    - secretKey: host
      remoteRef:
        key: production/rds
        property: host
    - secretKey: port
      remoteRef:
        key: production/rds
        property: port
    - secretKey: database
      remoteRef:
        key: production/rds
        property: database
```

---

## 5. Knowledge Check

### Questions

1. What problem does External Secrets Operator solve?
2. How does ESO authenticate to AWS Secrets Manager?
3. When would you use a Job vs Init Container for migrations?
4. What makes a database migration "backward compatible"?
5. Why should RDS be in private subnets?

### Answers

1. **ESO syncs secrets** from external systems (AWS SM, Vault) to Kubernetes, providing centralized management and rotation
2. **ESO uses IRSA** - the operator's ServiceAccount has an IAM role that allows Secrets Manager access
3. **Init Container** for quick migrations that must complete before app starts; **Job** for long-running or independent migrations
4. **Backward compatible** means new code works with old schema AND old code works with new schema
5. **Private subnets** prevent direct internet access; only EKS nodes in the same VPC can connect

---

## Summary

| Component | Purpose | Key Configuration |
|-----------|---------|-------------------|
| External Secrets Operator | Sync external secrets to K8s | ClusterSecretStore, ExternalSecret |
| IRSA | Pod-level AWS permissions | ServiceAccount annotations |
| Init Container Migration | Pre-deployment migrations | initContainers in Deployment |
| Job Migration | Independent migrations | Job with ArgoCD hooks |
| RDS Integration | Managed database | Security groups, Secrets Manager |

**Key Takeaways:**
- Use External Secrets Operator for production secret management
- IRSA provides fine-grained AWS access per application
- Database migrations should be backward compatible and idempotent
- Always test migrations in staging before production
- Keep RDS in private subnets with security group restrictions
