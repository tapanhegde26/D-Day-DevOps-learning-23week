# GitOps Principles and ArgoCD

## Learning Objectives
- Understand GitOps principles and benefits
- Compare GitOps (pull-based) vs traditional CI/CD (push-based)
- Master ArgoCD architecture and components
- Implement GitOps workflows for Kubernetes

---

## 1. What is GitOps?

GitOps is an **operational framework** that uses Git as the single source of truth for declarative infrastructure and applications.

### Core Principles

```yaml
GitOps_Principles:
  1. Declarative:
     - Entire system described declaratively
     - YAML/JSON manifests in Git
     
  2. Versioned_and_Immutable:
     - Git provides version history
     - Every change is tracked
     - Easy rollback to any state
     
  3. Pulled_Automatically:
     - Agents pull desired state from Git
     - No direct kubectl access needed
     - Continuous reconciliation
     
  4. Continuously_Reconciled:
     - Agents ensure actual state matches desired state
     - Self-healing infrastructure
     - Drift detection and correction
```

### GitOps vs Traditional CI/CD

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRADITIONAL CI/CD (Push-Based)                            │
│                                                                              │
│   Developer → Git Push → CI Pipeline → Build → Test → PUSH to Cluster       │
│                                                          │                   │
│                                                          ▼                   │
│                                              kubectl apply / helm install    │
│                                                                              │
│   Problems:                                                                  │
│   - CI system needs cluster credentials                                      │
│   - No continuous reconciliation                                             │
│   - Manual intervention for drift                                            │
│   - Credentials exposed in CI                                                │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                         GITOPS (Pull-Based)                                  │
│                                                                              │
│   Developer → Git Push → CI Pipeline → Build → Push Image → Update Git      │
│                                                                    │         │
│                                                                    ▼         │
│   Cluster ← PULL ← GitOps Agent (ArgoCD) ← Watches ← Git Repository         │
│                                                                              │
│   Benefits:                                                                  │
│   - Cluster pulls changes (no external access needed)                        │
│   - Continuous reconciliation                                                │
│   - Self-healing                                                             │
│   - Audit trail in Git                                                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### GitOps Benefits

```yaml
Benefits:
  Security:
    - No cluster credentials in CI
    - Pull-based model (cluster initiates)
    - RBAC through Git permissions
    - Audit trail for all changes
    
  Reliability:
    - Self-healing infrastructure
    - Automatic drift detection
    - Easy rollback (git revert)
    - Consistent deployments
    
  Developer_Experience:
    - Git-centric workflow
    - PR-based reviews for infra changes
    - Familiar tooling
    - Single source of truth
    
  Compliance:
    - Complete audit history
    - Change approval via PRs
    - Reproducible deployments
    - Policy enforcement
```

---

## 2. GitOps Repository Strategies

### Single Repository (Monorepo)

```
my-app/
├── src/                    # Application code
├── Dockerfile
├── k8s/                    # Kubernetes manifests
│   ├── base/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   └── overlays/
│       ├── dev/
│       ├── staging/
│       └── production/
└── .github/workflows/
    └── ci.yaml
```

**Pros:** Simple, everything in one place
**Cons:** CI triggers on all changes, mixed concerns

### Separate Repositories

```
# App Repository (source code)
my-app/
├── src/
├── Dockerfile
├── tests/
└── .github/workflows/ci.yaml

# Config Repository (GitOps)
my-app-config/
├── apps/
│   └── my-app/
│       ├── base/
│       └── overlays/
├── infrastructure/
│   ├── argocd/
│   └── monitoring/
└── .github/workflows/
    └── validate.yaml
```

**Pros:** Clear separation, independent lifecycles
**Cons:** More repositories to manage

### Environment Branches vs Directories

```yaml
# Option 1: Environment Branches
Branches:
  main:        # Production
  staging:     # Staging
  development: # Development

# Option 2: Environment Directories (Recommended)
Directories:
  environments/
    production/
    staging/
    development/
```

---

## 3. ArgoCD Architecture

ArgoCD is a **declarative, GitOps continuous delivery tool** for Kubernetes.

### Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ARGOCD ARCHITECTURE                                │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         ArgoCD Server                                │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │    │
│  │  │   API Server │  │   UI Server  │  │   Dex (SSO/OIDC)         │  │    │
│  │  │              │  │              │  │                          │  │    │
│  │  │  - REST API  │  │  - Web UI    │  │  - Authentication        │  │    │
│  │  │  - gRPC API  │  │  - Dashboard │  │  - LDAP/SAML/OIDC        │  │    │
│  │  └──────────────┘  └──────────────┘  └──────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      ArgoCD Controllers                              │    │
│  │  ┌──────────────────────┐  ┌──────────────────────────────────┐    │    │
│  │  │  Application         │  │  Repository Server                │    │    │
│  │  │  Controller          │  │                                   │    │    │
│  │  │                      │  │  - Clones Git repos               │    │    │
│  │  │  - Watches Apps      │  │  - Generates manifests            │    │    │
│  │  │  - Compares state    │  │  - Caches repo data               │    │    │
│  │  │  - Syncs changes     │  │  - Helm/Kustomize rendering       │    │    │
│  │  └──────────────────────┘  └──────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         Redis (Cache)                                │    │
│  │                    - Application state cache                         │    │
│  │                    - Repository cache                                │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Core Concepts

```yaml
ArgoCD_Concepts:
  Application:
    - Kubernetes resource representing a deployed app
    - Links Git source to cluster destination
    - Defines sync policy and health checks
    
  Project:
    - Logical grouping of applications
    - Access control and restrictions
    - Source/destination whitelists
    
  Repository:
    - Git repository containing manifests
    - Can be public or private
    - Supports SSH/HTTPS authentication
    
  Sync:
    - Process of applying Git state to cluster
    - Can be manual or automatic
    - Supports hooks and waves
```

### Application CRD

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  # Project this app belongs to
  project: default
  
  # Source: Where to get manifests
  source:
    repoURL: https://github.com/myorg/my-app-config.git
    targetRevision: main
    path: apps/my-app/overlays/production
    
    # For Helm charts
    # helm:
    #   valueFiles:
    #     - values-production.yaml
    
    # For Kustomize
    # kustomize:
    #   namePrefix: prod-
    
  # Destination: Where to deploy
  destination:
    server: https://kubernetes.default.svc
    namespace: my-app
    
  # Sync Policy
  syncPolicy:
    automated:
      prune: true      # Delete resources not in Git
      selfHeal: true   # Revert manual changes
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

---

## 4. Sync Strategies

### Manual Sync

```yaml
# No automated sync - requires manual trigger
syncPolicy: {}

# Trigger sync via CLI
# argocd app sync my-app

# Or via UI
# Click "Sync" button
```

### Automated Sync

```yaml
syncPolicy:
  automated:
    prune: true      # Remove resources deleted from Git
    selfHeal: true   # Revert manual cluster changes
    allowEmpty: false # Don't sync if no resources
```

### Sync Options

```yaml
syncPolicy:
  syncOptions:
    - CreateNamespace=true     # Create namespace if missing
    - PrunePropagationPolicy=foreground  # Wait for dependents
    - PruneLast=true           # Prune after other syncs
    - ApplyOutOfSyncOnly=true  # Only apply changed resources
    - Validate=true            # Validate manifests
    - RespectIgnoreDifferences=true
```

### Sync Waves and Hooks

```yaml
# Control deployment order with waves
apiVersion: v1
kind: Namespace
metadata:
  name: my-app
  annotations:
    argocd.argoproj.io/sync-wave: "-1"  # Deploy first
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  annotations:
    argocd.argoproj.io/sync-wave: "0"   # Deploy second
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  annotations:
    argocd.argoproj.io/sync-wave: "1"   # Deploy third
```

### Sync Hooks

```yaml
# Pre-sync hook (runs before sync)
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: migrate
        image: my-app:latest
        command: ["python", "manage.py", "migrate"]
      restartPolicy: Never
---
# Post-sync hook (runs after sync)
apiVersion: batch/v1
kind: Job
metadata:
  name: notify-slack
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: notify
        image: curlimages/curl
        command: ["curl", "-X", "POST", "$(SLACK_WEBHOOK)"]
      restartPolicy: Never
```

---

## 5. Application Health

### Built-in Health Checks

```yaml
Health_Status:
  Healthy:
    - All resources synced and healthy
    - Deployments have desired replicas
    - Pods are running
    
  Progressing:
    - Resources being created/updated
    - Deployment rolling out
    
  Degraded:
    - Some resources unhealthy
    - Pods in CrashLoopBackOff
    
  Suspended:
    - Sync suspended
    - Manual intervention needed
    
  Missing:
    - Resources not found in cluster
    
  Unknown:
    - Health status cannot be determined
```

### Custom Health Checks

```yaml
# In argocd-cm ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  resource.customizations.health.certmanager.io_Certificate: |
    hs = {}
    if obj.status ~= nil then
      if obj.status.conditions ~= nil then
        for i, condition in ipairs(obj.status.conditions) do
          if condition.type == "Ready" and condition.status == "False" then
            hs.status = "Degraded"
            hs.message = condition.message
            return hs
          end
          if condition.type == "Ready" and condition.status == "True" then
            hs.status = "Healthy"
            hs.message = condition.message
            return hs
          end
        end
      end
    end
    hs.status = "Progressing"
    hs.message = "Waiting for certificate"
    return hs
```

---

## 6. ArgoCD Projects

### Default Project

```yaml
# All apps belong to 'default' project by default
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: default
  namespace: argocd
spec:
  description: Default project
  sourceRepos:
    - '*'  # Allow all repos
  destinations:
    - namespace: '*'
      server: '*'
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

### Custom Project with Restrictions

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  description: Production applications
  
  # Allowed source repositories
  sourceRepos:
    - https://github.com/myorg/production-config.git
    - https://github.com/myorg/helm-charts.git
    
  # Allowed destinations
  destinations:
    - namespace: 'prod-*'
      server: https://kubernetes.default.svc
    - namespace: production
      server: https://kubernetes.default.svc
      
  # Allowed cluster-scoped resources
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
    - group: networking.k8s.io
      kind: Ingress
      
  # Denied namespace-scoped resources
  namespaceResourceBlacklist:
    - group: ''
      kind: Secret  # Prevent direct secret creation
      
  # Roles for project access
  roles:
    - name: developer
      description: Developer access
      policies:
        - p, proj:production:developer, applications, get, production/*, allow
        - p, proj:production:developer, applications, sync, production/*, allow
      groups:
        - developers
        
    - name: admin
      description: Admin access
      policies:
        - p, proj:production:admin, applications, *, production/*, allow
      groups:
        - platform-team
```

---

## 7. GitOps Workflow Example

### Complete CI/CD Pipeline

```yaml
# .github/workflows/ci-cd.yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  IMAGE_NAME: myorg/my-app
  CONFIG_REPO: myorg/my-app-config

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Run tests
        run: |
          npm install
          npm test
          
      - name: Build and push image
        if: github.event_name == 'push'
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ env.IMAGE_NAME }}:${{ github.sha }}
          
      - name: Output image tag
        id: meta
        run: echo "tags=${{ github.sha }}" >> $GITHUB_OUTPUT

  update-config:
    needs: build-and-test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout config repo
        uses: actions/checkout@v4
        with:
          repository: ${{ env.CONFIG_REPO }}
          token: ${{ secrets.CONFIG_REPO_TOKEN }}
          
      - name: Update image tag
        run: |
          cd apps/my-app/overlays/staging
          kustomize edit set image ${{ env.IMAGE_NAME }}=${{ env.IMAGE_NAME }}:${{ needs.build-and-test.outputs.image_tag }}
          
      - name: Commit and push
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Update my-app image to ${{ needs.build-and-test.outputs.image_tag }}"
          git push
```

### ArgoCD Detects and Syncs

```
1. GitHub Actions builds image → pushes to registry
2. GitHub Actions updates config repo with new image tag
3. ArgoCD detects change in config repo
4. ArgoCD compares desired state (Git) with actual state (cluster)
5. ArgoCD syncs changes to cluster
6. ArgoCD reports health status
```

---

## 8. Best Practices

### Repository Structure

```yaml
Best_Practices:
  Repository:
    - Separate app code from config
    - Use Kustomize or Helm for environments
    - Keep secrets out of Git (use External Secrets)
    - Use meaningful commit messages
    
  Applications:
    - One Application per microservice
    - Use Projects for access control
    - Enable automated sync with selfHeal
    - Configure appropriate health checks
    
  Security:
    - Use SSO/OIDC for authentication
    - Implement RBAC via Projects
    - Encrypt secrets (Sealed Secrets, External Secrets)
    - Audit all changes via Git history
    
  Operations:
    - Monitor sync status
    - Set up alerts for failed syncs
    - Use sync windows for production
    - Implement progressive delivery
```

### Sync Windows

```yaml
# Restrict when syncs can occur
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
spec:
  syncWindows:
    # Allow syncs only during business hours
    - kind: allow
      schedule: '0 9-17 * * 1-5'  # Mon-Fri 9am-5pm
      duration: 8h
      applications:
        - '*'
    # Deny syncs during weekends
    - kind: deny
      schedule: '0 0 * * 0,6'  # Sat-Sun
      duration: 24h
      applications:
        - '*'
```

---

## 9. Knowledge Check

### Questions

1. What is the main difference between push-based and pull-based CD?
2. Why is Git the "single source of truth" in GitOps?
3. What does ArgoCD's selfHeal option do?
4. When would you use sync waves?
5. How do ArgoCD Projects provide security?

### Answers

1. **Push-based** has CI push to cluster (needs credentials); **pull-based** has cluster pull from Git (more secure)
2. **Git stores all desired state** - versioned, auditable, reviewable, and can be rolled back
3. **selfHeal reverts manual changes** in the cluster back to the Git-defined state
4. **Sync waves** control deployment order - e.g., namespace before deployment, migrations before app
5. **Projects restrict** which repos, namespaces, and resources an application can use

---

## Summary

| Concept | Description |
|---------|-------------|
| GitOps | Git as single source of truth for infrastructure |
| Pull-based | Cluster pulls changes from Git (vs push from CI) |
| ArgoCD | GitOps controller for Kubernetes |
| Application | CRD linking Git source to cluster destination |
| Project | Access control and restrictions for apps |
| Sync | Process of applying Git state to cluster |
| selfHeal | Automatically revert manual cluster changes |

**Key Takeaways:**
- GitOps provides security, reliability, and auditability
- ArgoCD continuously reconciles cluster state with Git
- Use Projects for multi-tenancy and access control
- Separate application code from configuration
- Enable automated sync with prune and selfHeal for production
