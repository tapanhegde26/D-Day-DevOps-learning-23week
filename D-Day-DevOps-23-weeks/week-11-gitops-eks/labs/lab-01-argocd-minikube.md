# Lab 01: ArgoCD Setup on Minikube with GitHub Actions Pipeline

## Lab Objectives
- Install and configure ArgoCD on Minikube
- Create a GitOps repository structure
- Build a GitHub Actions CI pipeline
- Implement automated deployments with ArgoCD

---

## Prerequisites

- Minikube running (from Week 10)
- GitHub account
- Docker Hub account (or other container registry)
- Basic Git knowledge

---

## Part 1: Start Minikube and Install ArgoCD

### Start Minikube

```bash
# Start Minikube with sufficient resources
minikube start --driver=docker --memory=4096 --cpus=2

# Verify cluster is running
kubectl get nodes
```

### Install ArgoCD

```bash
# Create argocd namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods to be ready
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s

# Verify installation
kubectl get pods -n argocd
# Expected pods:
# argocd-application-controller-*
# argocd-dex-server-*
# argocd-redis-*
# argocd-repo-server-*
# argocd-server-*
```

### Access ArgoCD UI

```bash
# Method 1: Port forward (recommended for local development)
kubectl port-forward svc/argocd-server -n argocd 8080:443 &

# Access at https://localhost:8080

# Method 2: Change service to NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
minikube service argocd-server -n argocd --url

# Method 3: Use Minikube tunnel (for LoadBalancer)
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
minikube tunnel  # Run in separate terminal
```

### Get Admin Password

```bash
# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echo

# Login credentials:
# Username: admin
# Password: (output from above command)
```

### Install ArgoCD CLI

```bash
# macOS
brew install argocd

# Linux
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

# Login via CLI
argocd login localhost:8080 --username admin --password $(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d) --insecure
```

---

## Part 2: Create GitOps Repository Structure

### Create GitHub Repositories

You'll need two repositories:
1. **Application Repository**: Contains source code
2. **Config Repository**: Contains Kubernetes manifests (GitOps)

```bash
# Create local directories
mkdir -p ~/gitops-lab/{my-app,my-app-config}
cd ~/gitops-lab
```

### Application Repository Structure

```bash
cd ~/gitops-lab/my-app

# Create application structure
mkdir -p src

# Create a simple Python Flask app
cat > src/app.py << 'EOF'
from flask import Flask, jsonify
import os

app = Flask(__name__)

VERSION = os.environ.get('APP_VERSION', '1.0.0')

@app.route('/')
def home():
    return jsonify({
        'message': 'Hello from GitOps!',
        'version': VERSION,
        'hostname': os.environ.get('HOSTNAME', 'unknown')
    })

@app.route('/health')
def health():
    return jsonify({'status': 'healthy'})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

# Create requirements.txt
cat > src/requirements.txt << 'EOF'
flask==3.0.0
gunicorn==21.2.0
EOF

# Create Dockerfile
cat > Dockerfile << 'EOF'
FROM python:3.11-slim

WORKDIR /app

COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/app.py .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
EOF

# Create .gitignore
cat > .gitignore << 'EOF'
__pycache__/
*.pyc
.env
venv/
EOF
```

### Create GitHub Actions Workflow

```bash
mkdir -p .github/workflows

cat > .github/workflows/ci.yaml << 'EOF'
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: docker.io
  IMAGE_NAME: ${{ secrets.DOCKERHUB_USERNAME }}/my-gitops-app

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          
      - name: Install dependencies
        run: |
          pip install -r src/requirements.txt
          pip install pytest
          
      - name: Run tests
        run: |
          # Add tests here
          echo "Tests passed!"

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    outputs:
      image_tag: ${{ steps.meta.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
          
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest
            
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          
      - name: Output image tag
        run: echo "Image tag is ${{ steps.meta.outputs.version }}"

  update-config:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Checkout config repo
        uses: actions/checkout@v4
        with:
          repository: ${{ github.repository_owner }}/my-app-config
          token: ${{ secrets.CONFIG_REPO_TOKEN }}
          
      - name: Update image tag
        run: |
          cd apps/my-app/overlays/staging
          
          # Update kustomization.yaml with new image tag
          cat > kustomization.yaml << KUSTOMIZE
          apiVersion: kustomize.config.k8s.io/v1beta1
          kind: Kustomization
          
          resources:
            - ../../base
          
          namespace: staging
          
          images:
            - name: my-gitops-app
              newName: ${{ secrets.DOCKERHUB_USERNAME }}/my-gitops-app
              newTag: "${{ needs.build-and-push.outputs.image_tag }}"
          
          patches:
            - patch: |-
                - op: replace
                  path: /spec/replicas
                  value: 2
              target:
                kind: Deployment
                name: my-app
          KUSTOMIZE
          
      - name: Commit and push
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git diff --staged --quiet || git commit -m "Update my-app image to ${{ needs.build-and-push.outputs.image_tag }}"
          git push
EOF
```

### Config Repository Structure

```bash
cd ~/gitops-lab/my-app-config

# Create directory structure
mkdir -p apps/my-app/{base,overlays/{staging,production}}
mkdir -p infrastructure/argocd

# Create base deployment
cat > apps/my-app/base/deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-gitops-app:latest
        ports:
        - containerPort: 5000
        env:
        - name: APP_VERSION
          value: "1.0.0"
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
        readinessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 10
EOF

# Create base service
cat > apps/my-app/base/service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 5000
  type: ClusterIP
EOF

# Create base kustomization
cat > apps/my-app/base/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

commonLabels:
  managed-by: argocd
EOF

# Create staging overlay
cat > apps/my-app/overlays/staging/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: staging

images:
  - name: my-gitops-app
    newName: YOUR_DOCKERHUB_USERNAME/my-gitops-app
    newTag: "latest"

patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 2
    target:
      kind: Deployment
      name: my-app
EOF

# Create production overlay
cat > apps/my-app/overlays/production/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: production

images:
  - name: my-gitops-app
    newName: YOUR_DOCKERHUB_USERNAME/my-gitops-app
    newTag: "v1.0.0"

patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value:
          name: APP_ENV
          value: production
    target:
      kind: Deployment
      name: my-app

  - patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources/requests/memory
        value: "128Mi"
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: "256Mi"
    target:
      kind: Deployment
      name: my-app
EOF
```

### Push to GitHub

```bash
# Initialize and push app repository
cd ~/gitops-lab/my-app
git init
git add .
git commit -m "Initial commit"
# Create repo on GitHub first, then:
git remote add origin https://github.com/YOUR_USERNAME/my-app.git
git push -u origin main

# Initialize and push config repository
cd ~/gitops-lab/my-app-config
git init
git add .
git commit -m "Initial GitOps config"
# Create repo on GitHub first, then:
git remote add origin https://github.com/YOUR_USERNAME/my-app-config.git
git push -u origin main
```

---

## Part 3: Configure ArgoCD Application

### Create Namespaces

```bash
kubectl create namespace staging
kubectl create namespace production
```

### Create ArgoCD Application via CLI

```bash
# Create staging application
argocd app create my-app-staging \
  --repo https://github.com/YOUR_USERNAME/my-app-config.git \
  --path apps/my-app/overlays/staging \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace staging \
  --sync-policy automated \
  --auto-prune \
  --self-heal

# Create production application (manual sync)
argocd app create my-app-production \
  --repo https://github.com/YOUR_USERNAME/my-app-config.git \
  --path apps/my-app/overlays/production \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace production
```

### Create ArgoCD Application via YAML

```yaml
# Save as infrastructure/argocd/applications.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-staging
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/my-app-config.git
    targetRevision: main
    path: apps/my-app/overlays/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/my-app-config.git
    targetRevision: main
    path: apps/my-app/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f infrastructure/argocd/applications.yaml
```

### Verify Applications

```bash
# List applications
argocd app list

# Get application details
argocd app get my-app-staging

# Check sync status
argocd app sync my-app-staging

# View in UI
# Open https://localhost:8080 and login
```

---

## Part 4: Configure GitHub Secrets

In your GitHub app repository, add these secrets:

1. Go to **Settings** → **Secrets and variables** → **Actions**
2. Add the following secrets:

```
DOCKERHUB_USERNAME: your-dockerhub-username
DOCKERHUB_TOKEN: your-dockerhub-access-token
CONFIG_REPO_TOKEN: github-personal-access-token-with-repo-scope
```

### Create GitHub Personal Access Token

1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Copy and save as `CONFIG_REPO_TOKEN` secret

---

## Part 5: Test the Pipeline

### Make a Code Change

```bash
cd ~/gitops-lab/my-app

# Update the app
cat > src/app.py << 'EOF'
from flask import Flask, jsonify
import os

app = Flask(__name__)

VERSION = os.environ.get('APP_VERSION', '2.0.0')

@app.route('/')
def home():
    return jsonify({
        'message': 'Hello from GitOps! Updated!',
        'version': VERSION,
        'hostname': os.environ.get('HOSTNAME', 'unknown'),
        'feature': 'New feature added!'
    })

@app.route('/health')
def health():
    return jsonify({'status': 'healthy', 'version': VERSION})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

# Commit and push
git add .
git commit -m "Add new feature"
git push
```

### Monitor the Pipeline

1. Go to GitHub → Actions tab → Watch the workflow run
2. After build completes, check the config repo for updated image tag
3. Watch ArgoCD sync the changes

```bash
# Watch ArgoCD sync
argocd app get my-app-staging --refresh

# Or watch pods
kubectl get pods -n staging -w
```

### Access the Application

```bash
# Port forward to access the app
kubectl port-forward svc/my-app -n staging 8081:80 &

# Test the endpoint
curl http://localhost:8081
curl http://localhost:8081/health
```

---

## Part 6: ArgoCD Operations

### Manual Sync (Production)

```bash
# Sync production manually
argocd app sync my-app-production

# Or via UI: Click "Sync" button
```

### Rollback

```bash
# View history
argocd app history my-app-staging

# Rollback to previous version
argocd app rollback my-app-staging 1

# Or via Git revert in config repo
cd ~/gitops-lab/my-app-config
git revert HEAD
git push
```

### View Diff

```bash
# See what would change
argocd app diff my-app-staging

# View in UI: Click on application → "App Diff"
```

### Application Health

```bash
# Check health
argocd app get my-app-staging

# Watch for changes
argocd app get my-app-staging -w
```

---

## Part 7: Clean Up

```bash
# Delete applications
argocd app delete my-app-staging --cascade
argocd app delete my-app-production --cascade

# Delete namespaces
kubectl delete namespace staging production

# Uninstall ArgoCD
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl delete namespace argocd

# Stop port forwards
pkill -f "port-forward"

# Stop Minikube (optional)
minikube stop
```

---

## Troubleshooting

### ArgoCD Can't Access Repository

```bash
# Add repository credentials
argocd repo add https://github.com/YOUR_USERNAME/my-app-config.git \
  --username YOUR_USERNAME \
  --password YOUR_GITHUB_TOKEN

# Or via UI: Settings → Repositories → Connect Repo
```

### Application Out of Sync

```bash
# Force refresh
argocd app get my-app-staging --refresh

# Hard refresh (clear cache)
argocd app get my-app-staging --hard-refresh

# Check for errors
argocd app get my-app-staging -o yaml
```

### Sync Failed

```bash
# View sync details
argocd app sync my-app-staging --dry-run

# Check events
kubectl get events -n staging --sort-by='.lastTimestamp'

# Check ArgoCD logs
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-application-controller
```

---

## Lab Checklist

- [ ] ArgoCD installed on Minikube
- [ ] ArgoCD UI accessible
- [ ] Application repository created with Dockerfile
- [ ] Config repository created with Kustomize overlays
- [ ] GitHub Actions workflow configured
- [ ] Docker Hub credentials configured
- [ ] ArgoCD applications created (staging + production)
- [ ] CI pipeline triggered on code push
- [ ] Config repo automatically updated with new image tag
- [ ] ArgoCD automatically synced staging
- [ ] Manually synced production
- [ ] Tested rollback functionality

---

## Next Steps

- Add more environments (dev, qa)
- Implement progressive delivery with Argo Rollouts
- Add notifications (Slack, email)
- Set up ArgoCD SSO with GitHub
- Implement GitOps for infrastructure (Terraform)
