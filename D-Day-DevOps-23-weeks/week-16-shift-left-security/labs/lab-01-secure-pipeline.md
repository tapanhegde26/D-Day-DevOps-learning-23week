# Lab 01: Building a Secure CI/CD Pipeline

## Overview

In this hands-on lab, you'll build a comprehensive secure CI/CD pipeline using GitHub Actions. The pipeline integrates multiple security tools including Semgrep (SAST), Trivy (container scanning), Cosign (image signing), and Checkov (IaC security).

## Prerequisites

- GitHub account with Actions enabled
- Docker installed locally
- Basic understanding of GitHub Actions
- Familiarity with YAML syntax

## Learning Objectives

By completing this lab, you will:

- Configure Semgrep for static code analysis
- Set up Trivy for container vulnerability scanning
- Implement image signing with Cosign
- Use Checkov for Infrastructure as Code security
- Create security gates that block vulnerable deployments

## Lab Duration

Estimated time: 3 hours

---

## Part 1: Project Setup

### Step 1.1: Create Repository Structure

```bash
mkdir secure-pipeline-lab && cd secure-pipeline-lab

# Create directory structure
mkdir -p .github/workflows
mkdir -p src
mkdir -p terraform
mkdir -p k8s
mkdir -p .semgrep

# Initialize git
git init
```

### Step 1.2: Create Sample Application

Create a simple Python Flask application with intentional vulnerabilities for testing.

```python
# src/app.py
from flask import Flask, request, render_template_string
import sqlite3
import os
import pickle

app = Flask(__name__)

# VULNERABILITY: Hardcoded secret (for demo purposes)
API_KEY = "sk-1234567890abcdef"

# Database setup
def get_db():
    conn = sqlite3.connect('app.db')
    return conn

@app.route('/')
def home():
    return "Welcome to Secure Pipeline Lab!"

@app.route('/health')
def health():
    return {"status": "healthy"}, 200

# VULNERABILITY: SQL Injection (for demo purposes)
@app.route('/user')
def get_user():
    user_id = request.args.get('id')
    conn = get_db()
    cursor = conn.cursor()
    # Vulnerable query - DO NOT USE IN PRODUCTION
    query = f"SELECT * FROM users WHERE id = {user_id}"
    cursor.execute(query)
    return str(cursor.fetchall())

# VULNERABILITY: XSS (for demo purposes)
@app.route('/greet')
def greet():
    name = request.args.get('name', 'Guest')
    # Vulnerable template - DO NOT USE IN PRODUCTION
    return render_template_string(f"<h1>Hello {name}!</h1>")

# VULNERABILITY: Insecure deserialization (for demo purposes)
@app.route('/load', methods=['POST'])
def load_data():
    data = request.get_data()
    # Vulnerable - DO NOT USE IN PRODUCTION
    obj = pickle.loads(data)
    return str(obj)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

```txt
# src/requirements.txt
flask==3.0.0
gunicorn==21.2.0
```

### Step 1.3: Create Dockerfile

```dockerfile
# Dockerfile
FROM python:3.11-slim

# Labels
LABEL maintainer="lab@example.com"
LABEL org.opencontainers.image.source="https://github.com/example/secure-pipeline-lab"

WORKDIR /app

# Install dependencies
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY src/ .

# Create non-root user
RUN useradd -r -s /bin/false appuser && \
    chown -R appuser:appuser /app

USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/health || exit 1

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

### Step 1.4: Create Terraform Configuration

```hcl
# terraform/main.tf
terraform {
  required_version = ">= 1.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}

variable "region" {
  default = "us-west-2"
}

variable "environment" {
  default = "dev"
}

# S3 Bucket for application data
resource "aws_s3_bucket" "app_data" {
  bucket = "secure-pipeline-lab-${var.environment}"

  tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

# Enable versioning
resource "aws_s3_bucket_versioning" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Enable encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "app_data" {
  bucket = aws_s3_bucket.app_data.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "app_data" {
  bucket = aws_s3_bucket.app_data.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# ECR Repository
resource "aws_ecr_repository" "app" {
  name                 = "secure-pipeline-lab"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "KMS"
  }

  tags = {
    Environment = var.environment
  }
}

# ECR Lifecycle Policy
resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name

  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description  = "Keep last 10 images"
        selection = {
          tagStatus   = "any"
          countType   = "imageCountMoreThan"
          countNumber = 10
        }
        action = {
          type = "expire"
        }
      }
    ]
  })
}
```

### Step 1.5: Create Kubernetes Manifests

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
  labels:
    app: secure-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
        - name: app
          image: ghcr.io/example/secure-pipeline-lab:latest
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          resources:
            limits:
              cpu: "500m"
              memory: "256Mi"
            requests:
              cpu: "100m"
              memory: "128Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: secure-app
spec:
  selector:
    app: secure-app
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

---

## Part 2: Configure Security Tools

### Step 2.1: Semgrep Configuration

```yaml
# .semgrep/config.yaml
rules:
  - id: custom-hardcoded-secret
    patterns:
      - pattern-either:
          - pattern: $VAR = "sk-..."
          - pattern: API_KEY = "..."
          - pattern: SECRET = "..."
    message: "Hardcoded secret detected: $VAR"
    languages: [python]
    severity: ERROR
    metadata:
      cwe: "CWE-798"
      category: security
```

### Step 2.2: Trivy Configuration

```yaml
# trivy.yaml
severity:
  - CRITICAL
  - HIGH

exit-code: 1

ignore-unfixed: true

security-checks:
  - vuln
  - secret
  - config
```

### Step 2.3: Checkov Configuration

```yaml
# .checkov.yaml
compact: true
framework:
  - terraform
  - kubernetes
  - dockerfile
output:
  - cli
  - sarif
soft-fail: false
```

### Step 2.4: Gitleaks Configuration

```toml
# .gitleaks.toml
title = "Secure Pipeline Lab Gitleaks Config"

[extend]
useDefault = true

[allowlist]
description = "Allowlist for testing"
paths = [
    '''\.md$''',
    '''test/'''
]
```

---

## Part 3: Create GitHub Actions Workflow

### Step 3.1: Complete Secure Pipeline

```yaml
# .github/workflows/secure-pipeline.yml
name: Secure CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

permissions:
  contents: read
  packages: write
  security-events: write
  id-token: write

jobs:
  # ============================================
  # Stage 1: Secret Scanning
  # ============================================
  secret-scan:
    name: Secret Scanning
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Gitleaks Scan
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}

  # ============================================
  # Stage 2: SAST with Semgrep
  # ============================================
  sast:
    name: SAST Analysis
    runs-on: ubuntu-latest
    needs: secret-scan
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Semgrep Scan
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/secrets
            p/python
            .semgrep/

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: semgrep.sarif
        continue-on-error: true

  # ============================================
  # Stage 3: IaC Security with Checkov
  # ============================================
  iac-security:
    name: IaC Security Scan
    runs-on: ubuntu-latest
    needs: secret-scan
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Checkov Terraform Scan
        uses: bridgecrewio/checkov-action@master
        with:
          directory: terraform/
          framework: terraform
          output_format: sarif
          output_file_path: checkov-terraform.sarif
          soft_fail: false

      - name: Checkov Kubernetes Scan
        uses: bridgecrewio/checkov-action@master
        with:
          directory: k8s/
          framework: kubernetes
          output_format: sarif
          output_file_path: checkov-k8s.sarif
          soft_fail: false

      - name: Checkov Dockerfile Scan
        uses: bridgecrewio/checkov-action@master
        with:
          file: Dockerfile
          framework: dockerfile
          output_format: sarif
          output_file_path: checkov-docker.sarif
          soft_fail: false

      - name: Upload Checkov Results
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: checkov-terraform.sarif
        continue-on-error: true

  # ============================================
  # Stage 4: Build Container Image
  # ============================================
  build:
    name: Build Image
    runs-on: ubuntu-latest
    needs: [sast, iac-security]
    outputs:
      digest: ${{ steps.build.outputs.digest }}
      image: ${{ steps.meta.outputs.tags }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=ref,event=pr

      - name: Build and Push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ============================================
  # Stage 5: Container Vulnerability Scan
  # ============================================
  container-scan:
    name: Container Security Scan
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Trivy Vulnerability Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ needs.build.outputs.image }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      - name: Upload Trivy Results
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: 'trivy-results.sarif'

      - name: Trivy SBOM Generation
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ needs.build.outputs.image }}
          format: 'cyclonedx'
          output: 'sbom.json'

      - name: Upload SBOM
        uses: actions/upload-artifact@v3
        with:
          name: sbom
          path: sbom.json

  # ============================================
  # Stage 6: Sign Container Image
  # ============================================
  sign:
    name: Sign Image
    runs-on: ubuntu-latest
    needs: [build, container-scan]
    if: github.event_name != 'pull_request'
    steps:
      - name: Install Cosign
        uses: sigstore/cosign-installer@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Sign Image
        run: |
          cosign sign --yes \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ needs.build.outputs.digest }}
        env:
          COSIGN_EXPERIMENTAL: 1

      - name: Verify Signature
        run: |
          cosign verify \
            --certificate-identity-regexp="https://github.com/${{ github.repository }}/*" \
            --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ needs.build.outputs.digest }}

  # ============================================
  # Stage 7: Generate Security Report
  # ============================================
  security-report:
    name: Security Report
    runs-on: ubuntu-latest
    needs: [secret-scan, sast, iac-security, container-scan, sign]
    if: always()
    steps:
      - name: Download Artifacts
        uses: actions/download-artifact@v3

      - name: Generate Summary
        run: |
          echo "# Security Scan Summary" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "## Pipeline Status" >> $GITHUB_STEP_SUMMARY
          echo "| Stage | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|--------|" >> $GITHUB_STEP_SUMMARY
          echo "| Secret Scan | ${{ needs.secret-scan.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| SAST | ${{ needs.sast.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| IaC Security | ${{ needs.iac-security.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Container Scan | ${{ needs.container-scan.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Image Signing | ${{ needs.sign.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "## Artifacts" >> $GITHUB_STEP_SUMMARY
          echo "- SBOM: Available in artifacts" >> $GITHUB_STEP_SUMMARY
          echo "- SARIF reports: Uploaded to Security tab" >> $GITHUB_STEP_SUMMARY
```

---

## Part 4: Testing the Pipeline

### Step 4.1: Initialize and Push

```bash
# Add all files
git add .

# Commit
git commit -m "Initial commit: Secure pipeline lab setup"

# Create GitHub repository and push
gh repo create secure-pipeline-lab --public --source=. --push
```

### Step 4.2: Observe Pipeline Execution

1. Navigate to your repository on GitHub
2. Click on "Actions" tab
3. Watch the pipeline execute each stage
4. Review security findings in the "Security" tab

### Step 4.3: Expected Findings

The pipeline should detect:

**Semgrep (SAST):**
- SQL Injection in `/user` endpoint
- XSS vulnerability in `/greet` endpoint
- Insecure deserialization with pickle
- Hardcoded API key

**Gitleaks:**
- Hardcoded `API_KEY` secret

**Trivy:**
- Vulnerabilities in base image
- Vulnerabilities in Python dependencies

---

## Part 5: Fixing Vulnerabilities

### Step 5.1: Fix Code Vulnerabilities

```python
# src/app_secure.py
from flask import Flask, request, jsonify, escape
import sqlite3
import os
import json

app = Flask(__name__)

# Use environment variable for secrets
API_KEY = os.environ.get('API_KEY')

def get_db():
    conn = sqlite3.connect('app.db')
    return conn

@app.route('/')
def home():
    return "Welcome to Secure Pipeline Lab!"

@app.route('/health')
def health():
    return {"status": "healthy"}, 200

# FIXED: Parameterized query
@app.route('/user')
def get_user():
    user_id = request.args.get('id')
    if not user_id or not user_id.isdigit():
        return jsonify({"error": "Invalid user ID"}), 400
    
    conn = get_db()
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
    result = cursor.fetchall()
    conn.close()
    return jsonify(result)

# FIXED: Escaped output
@app.route('/greet')
def greet():
    name = request.args.get('name', 'Guest')
    safe_name = escape(name)
    return f"<h1>Hello {safe_name}!</h1>"

# FIXED: Use JSON instead of pickle
@app.route('/load', methods=['POST'])
def load_data():
    try:
        data = request.get_json()
        return jsonify(data)
    except Exception as e:
        return jsonify({"error": "Invalid JSON"}), 400

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

### Step 5.2: Update Dockerfile

```dockerfile
# Dockerfile.secure
FROM python:3.11-slim-bookworm

LABEL maintainer="lab@example.com"
LABEL org.opencontainers.image.source="https://github.com/example/secure-pipeline-lab"

# Security: Don't run as root
RUN groupadd -r appgroup && \
    useradd -r -g appgroup -d /app -s /sbin/nologin appuser

WORKDIR /app

# Install dependencies first (better caching)
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && \
    rm -rf /root/.cache

# Copy application
COPY --chown=appuser:appgroup src/ .

# Switch to non-root user
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app_secure:app"]
```

### Step 5.3: Commit and Verify

```bash
# Replace vulnerable files
mv src/app_secure.py src/app.py
mv Dockerfile.secure Dockerfile

# Commit fixes
git add .
git commit -m "fix: Address security vulnerabilities

- Replace SQL injection with parameterized queries
- Escape user input to prevent XSS
- Replace pickle with JSON for safe deserialization
- Move secrets to environment variables
- Update Dockerfile with security best practices"

git push
```

---

## Part 6: Advanced Configurations

### Step 6.1: Add Policy Enforcement

```yaml
# .github/workflows/policy-check.yml
name: Security Policy Check

on:
  pull_request:
    branches: [main]

jobs:
  policy-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check Security Policy
        run: |
          # Ensure no HIGH/CRITICAL vulnerabilities
          echo "Checking security policy compliance..."
          
          # Check for required files
          required_files=(".gitleaks.toml" "trivy.yaml" ".checkov.yaml")
          for file in "${required_files[@]}"; do
            if [[ ! -f "$file" ]]; then
              echo "ERROR: Required security config $file not found"
              exit 1
            fi
          done
          
          echo "Security policy check passed!"
```

### Step 6.2: Add Dependency Review

```yaml
# Add to .github/workflows/secure-pipeline.yml
  dependency-review:
    name: Dependency Review
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
      
      - name: Dependency Review
        uses: actions/dependency-review-action@v3
        with:
          fail-on-severity: high
          deny-licenses: GPL-3.0, AGPL-3.0
```

---

## Verification Checklist

After completing this lab, verify:

- [ ] Pipeline runs successfully on push to main
- [ ] Secret scanning detects hardcoded credentials
- [ ] Semgrep identifies code vulnerabilities
- [ ] Checkov scans Terraform, Kubernetes, and Dockerfile
- [ ] Trivy scans container image for vulnerabilities
- [ ] Cosign signs the container image
- [ ] SBOM is generated and stored as artifact
- [ ] Security findings appear in GitHub Security tab
- [ ] Fixed code passes all security checks

---

## Troubleshooting

### Common Issues

**Issue: Gitleaks fails on test files**
```toml
# Add to .gitleaks.toml
[allowlist]
paths = ['''test/''', '''\.md$''']
```

**Issue: Trivy timeout on large images**
```yaml
- name: Trivy Scan
  uses: aquasecurity/trivy-action@master
  with:
    timeout: 10m
```

**Issue: Cosign signing fails**
- Ensure `id-token: write` permission is set
- Verify OIDC provider is configured

---

## Summary

In this lab, you built a comprehensive secure CI/CD pipeline that:

1. Scans for secrets before any code is processed
2. Performs static analysis to find code vulnerabilities
3. Validates Infrastructure as Code configurations
4. Builds and scans container images
5. Signs images for supply chain security
6. Generates SBOMs for transparency

This pipeline provides defense-in-depth security, catching vulnerabilities at multiple stages before they reach production.

## Next Steps

- Explore runtime security with Falco (Week 17)
- Add DAST scanning with OWASP ZAP
- Implement policy-as-code with Kyverno
- Set up continuous monitoring with security dashboards
