# Container Security: Trivy, Cosign, SBOM, and Checkov

## Table of Contents

1. [Container Security Overview](#container-security-overview)
2. [Trivy: Vulnerability Scanning](#trivy-vulnerability-scanning)
3. [Cosign: Image Signing](#cosign-image-signing)
4. [SBOM with Syft](#sbom-with-syft)
5. [Checkov: IaC Security](#checkov-iac-security)
6. [Secure Container Best Practices](#secure-container-best-practices)

---

## Container Security Overview

### Attack Surface

```
┌─────────────────────────────────────────────────────────────┐
│                Container Attack Surface                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Application                        │   │
│  │  • Code vulnerabilities    • Misconfigurations      │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Dependencies                       │   │
│  │  • Vulnerable packages     • Outdated libraries     │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Base Image                        │   │
│  │  • OS vulnerabilities      • Unnecessary packages   │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Container Runtime                   │   │
│  │  • Privilege escalation    • Container escape       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Security Layers

| Layer | Tools | Focus |
|-------|-------|-------|
| Build | Trivy, Checkov | Vulnerability scanning, IaC security |
| Sign | Cosign | Image integrity and provenance |
| Store | Harbor, ECR | Secure registry with scanning |
| Deploy | Kyverno, OPA | Policy enforcement |
| Runtime | Falco | Threat detection |

---

## Trivy: Vulnerability Scanning

### What is Trivy?

Trivy is a comprehensive security scanner that detects vulnerabilities, misconfigurations, secrets, and license issues in containers, filesystems, and IaC.

### Installation

```bash
# Homebrew (macOS/Linux)
brew install trivy

# APT (Debian/Ubuntu)
sudo apt-get install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy

# Docker
docker pull aquasec/trivy:latest
```

### Scanning Container Images

```bash
# Basic image scan
trivy image nginx:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL nginx:latest

# Scan and fail on vulnerabilities
trivy image --exit-code 1 --severity CRITICAL nginx:latest

# Output formats
trivy image --format json -o results.json nginx:latest
trivy image --format sarif -o results.sarif nginx:latest
trivy image --format table nginx:latest

# Scan image from tar archive
docker save nginx:latest -o nginx.tar
trivy image --input nginx.tar
```

### Scanning Filesystems

```bash
# Scan current directory
trivy fs .

# Scan with all security checks
trivy fs --security-checks vuln,secret,config .

# Scan specific path
trivy fs /path/to/project

# Skip directories
trivy fs --skip-dirs node_modules,vendor .
```

### Scanning IaC (Terraform, Kubernetes)

```bash
# Scan Terraform files
trivy config ./terraform/

# Scan Kubernetes manifests
trivy config ./k8s/

# Scan Helm charts
trivy config ./charts/myapp/

# Scan with specific checks
trivy config --severity HIGH,CRITICAL ./terraform/
```

### Trivy Configuration

```yaml
# trivy.yaml
severity:
  - CRITICAL
  - HIGH

exit-code: 1

ignore-unfixed: true

vulnerability:
  type:
    - os
    - library

secret:
  config: trivy-secret.yaml

misconfiguration:
  terraform:
    vars:
      - terraform.tfvars

cache:
  dir: /tmp/trivy-cache

db:
  repository: ghcr.io/aquasecurity/trivy-db
```

### Ignoring Vulnerabilities

```yaml
# .trivyignore.yaml
vulnerabilities:
  - id: CVE-2023-12345
    statement: "Not exploitable in our context"
    expires: 2024-12-31
    
  - id: CVE-2023-67890
    paths:
      - "usr/lib/python3.9/*"
    statement: "Mitigated by network policy"

misconfigurations:
  - id: AVD-DS-0002
    statement: "Root user required for this workload"
    paths:
      - "Dockerfile"
```

### CI/CD Integration

```yaml
# .github/workflows/trivy.yml
name: Trivy Security Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  trivy-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Trivy Vulnerability Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      
      - name: Upload Trivy Results
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: 'trivy-results.sarif'
      
      - name: Trivy IaC Scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'config'
          scan-ref: '.'
          exit-code: '1'
          severity: 'CRITICAL,HIGH'
```

---

## Cosign: Image Signing

### What is Cosign?

Cosign is part of the Sigstore project, providing keyless signing and verification of container images to ensure supply chain integrity.

### Installation

```bash
# Homebrew
brew install cosign

# Go
go install github.com/sigstore/cosign/v2/cmd/cosign@latest

# Download binary
curl -LO https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
chmod +x cosign-linux-amd64
sudo mv cosign-linux-amd64 /usr/local/bin/cosign
```

### Key-Based Signing

```bash
# Generate key pair
cosign generate-key-pair

# Sign image with private key
cosign sign --key cosign.key myregistry/myimage:tag

# Verify image with public key
cosign verify --key cosign.pub myregistry/myimage:tag
```

### Keyless Signing (Recommended)

```bash
# Sign using OIDC identity (GitHub, Google, Microsoft)
COSIGN_EXPERIMENTAL=1 cosign sign myregistry/myimage:tag

# Verify keyless signature
COSIGN_EXPERIMENTAL=1 cosign verify myregistry/myimage:tag

# Verify with identity constraints
cosign verify \
  --certificate-identity=user@example.com \
  --certificate-oidc-issuer=https://accounts.google.com \
  myregistry/myimage:tag
```

### Signing with Attestations

```bash
# Create and sign SBOM attestation
syft myregistry/myimage:tag -o spdx-json > sbom.json
cosign attest --predicate sbom.json --type spdx myregistry/myimage:tag

# Create and sign vulnerability scan attestation
trivy image --format cosign-vuln myregistry/myimage:tag > vuln.json
cosign attest --predicate vuln.json --type vuln myregistry/myimage:tag

# Verify attestations
cosign verify-attestation --type spdx myregistry/myimage:tag
cosign verify-attestation --type vuln myregistry/myimage:tag
```

### CI/CD Integration

```yaml
# .github/workflows/sign.yml
name: Build, Sign, and Push

on:
  push:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-sign-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write  # Required for keyless signing
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Cosign
        uses: sigstore/cosign-installer@v3
      
      - name: Login to Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build and Push
        id: build
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
      
      - name: Sign Image
        run: |
          cosign sign --yes \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}
        env:
          COSIGN_EXPERIMENTAL: 1
      
      - name: Generate and Attach SBOM
        run: |
          syft ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }} \
            -o spdx-json > sbom.spdx.json
          cosign attest --yes --predicate sbom.spdx.json --type spdx \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}
```

### Verification Policies

```yaml
# kyverno-policy.yaml - Enforce signed images
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  validationFailureAction: Enforce
  background: false
  rules:
    - name: verify-signature
      match:
        any:
          - resources:
              kinds:
                - Pod
      verifyImages:
        - imageReferences:
            - "ghcr.io/myorg/*"
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/myorg/*"
                    issuer: "https://token.actions.githubusercontent.com"
```

---

## SBOM with Syft

### What is SBOM?

Software Bill of Materials (SBOM) is a comprehensive inventory of all components in software, enabling vulnerability tracking and license compliance.

### Installation

```bash
# Homebrew
brew install syft

# curl
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

# Docker
docker pull anchore/syft:latest
```

### Generating SBOMs

```bash
# Scan container image
syft nginx:latest

# Output formats
syft nginx:latest -o json > sbom.json
syft nginx:latest -o spdx-json > sbom.spdx.json
syft nginx:latest -o cyclonedx-json > sbom.cdx.json
syft nginx:latest -o table

# Scan directory
syft dir:/path/to/project

# Scan archive
syft archive.tar.gz
```

### SBOM Formats

| Format | Use Case | Standard |
|--------|----------|----------|
| SPDX | License compliance, legal | ISO/IEC 5962:2021 |
| CycloneDX | Security, vulnerability tracking | OWASP |
| Syft JSON | Anchore ecosystem | Proprietary |

### Example SBOM Output

```json
{
  "artifacts": [
    {
      "name": "openssl",
      "version": "3.0.2",
      "type": "deb",
      "foundBy": "dpkg-db-cataloger",
      "locations": [
        {
          "path": "/var/lib/dpkg/status"
        }
      ],
      "licenses": ["Apache-2.0"],
      "cpes": [
        "cpe:2.3:a:openssl:openssl:3.0.2:*:*:*:*:*:*:*"
      ],
      "purl": "pkg:deb/debian/openssl@3.0.2?arch=amd64"
    }
  ],
  "source": {
    "type": "image",
    "target": {
      "userInput": "nginx:latest",
      "imageID": "sha256:abc123..."
    }
  }
}
```

### Analyzing SBOMs with Grype

```bash
# Install Grype
brew install grype

# Scan SBOM for vulnerabilities
grype sbom:./sbom.spdx.json

# Scan with severity filter
grype sbom:./sbom.json --fail-on high

# Output formats
grype sbom:./sbom.json -o json > vulnerabilities.json
grype sbom:./sbom.json -o sarif > vulnerabilities.sarif
```

### CI/CD Integration

```yaml
# .github/workflows/sbom.yml
name: Generate SBOM

on:
  push:
    branches: [main]

jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Generate SBOM
        uses: anchore/sbom-action@v0
        with:
          image: myapp:${{ github.sha }}
          format: spdx-json
          output-file: sbom.spdx.json
      
      - name: Scan SBOM for Vulnerabilities
        uses: anchore/scan-action@v3
        with:
          sbom: sbom.spdx.json
          fail-build: true
          severity-cutoff: high
      
      - name: Upload SBOM
        uses: actions/upload-artifact@v3
        with:
          name: sbom
          path: sbom.spdx.json
```

---

## Checkov: IaC Security

### What is Checkov?

Checkov is a static analysis tool for Infrastructure as Code (IaC) that detects security and compliance misconfigurations.

### Supported Platforms

- Terraform
- CloudFormation
- Kubernetes
- Helm
- Dockerfile
- ARM templates
- Serverless Framework

### Installation

```bash
# pip
pip install checkov

# Homebrew
brew install checkov

# Docker
docker pull bridgecrew/checkov
```

### Basic Usage

```bash
# Scan Terraform directory
checkov -d ./terraform

# Scan specific file
checkov -f main.tf

# Scan Kubernetes manifests
checkov -d ./k8s --framework kubernetes

# Scan Dockerfile
checkov -f Dockerfile --framework dockerfile

# Scan Helm chart
checkov -d ./charts/myapp --framework helm
```

### Output Formats

```bash
# JSON output
checkov -d . -o json > checkov-results.json

# SARIF output (for GitHub)
checkov -d . -o sarif > checkov-results.sarif

# JUnit XML (for CI)
checkov -d . -o junitxml > checkov-results.xml

# Multiple outputs
checkov -d . -o cli -o json --output-file-path console,checkov.json
```

### Common Checks

#### Terraform Checks

```hcl
# CKV_AWS_19: Ensure S3 bucket has encryption enabled
resource "aws_s3_bucket" "secure" {
  bucket = "my-secure-bucket"
}

resource "aws_s3_bucket_server_side_encryption_configuration" "secure" {
  bucket = aws_s3_bucket.secure.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

# CKV_AWS_21: Ensure S3 bucket has versioning enabled
resource "aws_s3_bucket_versioning" "secure" {
  bucket = aws_s3_bucket.secure.id
  versioning_configuration {
    status = "Enabled"
  }
}

# CKV_AWS_145: Ensure RDS instance has encryption enabled
resource "aws_db_instance" "secure" {
  identifier        = "mydb"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  storage_encrypted = true  # Required
  kms_key_id        = aws_kms_key.rds.arn
}
```

#### Kubernetes Checks

```yaml
# CKV_K8S_20: Ensure containers run as non-root
# CKV_K8S_22: Ensure read-only filesystem
# CKV_K8S_28: Ensure resource limits are set
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
  containers:
    - name: app
      image: myapp:latest
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      resources:
        limits:
          cpu: "500m"
          memory: "128Mi"
        requests:
          cpu: "250m"
          memory: "64Mi"
```

#### Dockerfile Checks

```dockerfile
# CKV_DOCKER_2: Ensure HEALTHCHECK is defined
# CKV_DOCKER_3: Ensure USER is not root
FROM python:3.11-slim

# Create non-root user
RUN useradd -r -s /bin/false appuser

WORKDIR /app
COPY --chown=appuser:appuser . .

# Switch to non-root user
USER appuser

# Add healthcheck
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8080/health || exit 1

EXPOSE 8080
CMD ["python", "app.py"]
```

### Custom Policies

```python
# custom_checks/s3_naming.py
from checkov.terraform.checks.resource.base_resource_check import BaseResourceCheck
from checkov.common.models.enums import CheckResult, CheckCategories

class S3BucketNamingConvention(BaseResourceCheck):
    def __init__(self):
        name = "Ensure S3 bucket follows naming convention"
        id = "CKV_CUSTOM_1"
        supported_resources = ["aws_s3_bucket"]
        categories = [CheckCategories.CONVENTION]
        super().__init__(name=name, id=id, categories=categories,
                        supported_resources=supported_resources)

    def scan_resource_conf(self, conf):
        bucket_name = conf.get("bucket", [""])[0]
        if bucket_name.startswith("mycompany-"):
            return CheckResult.PASSED
        return CheckResult.FAILED

check = S3BucketNamingConvention()
```

### Skip and Suppress Checks

```hcl
# Inline suppression in Terraform
resource "aws_s3_bucket" "public" {
  #checkov:skip=CKV_AWS_19:This bucket intentionally has no encryption
  #checkov:skip=CKV_AWS_21:Versioning not needed for temp files
  bucket = "my-public-bucket"
}
```

```yaml
# Inline suppression in Kubernetes
apiVersion: v1
kind: Pod
metadata:
  name: special-pod
  annotations:
    checkov.io/skip1: "CKV_K8S_20=Root required for this workload"
spec:
  containers:
    - name: app
      image: myapp:latest
```

### Configuration File

```yaml
# .checkov.yaml
branch: main
compact: true
directory:
  - ./terraform
  - ./k8s
download-external-modules: true
evaluate-variables: true
external-checks-dir:
  - ./custom_checks
framework:
  - terraform
  - kubernetes
  - dockerfile
output:
  - cli
  - sarif
skip-check:
  - CKV_AWS_999  # Known false positive
soft-fail-on:
  - CKV_AWS_123  # Warning only
```

### CI/CD Integration

```yaml
# .github/workflows/checkov.yml
name: Checkov IaC Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  checkov:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Checkov Scan
        uses: bridgecrewio/checkov-action@master
        with:
          directory: .
          framework: terraform,kubernetes,dockerfile
          output_format: sarif
          output_file_path: checkov.sarif
          soft_fail: false
          skip_check: CKV_AWS_999
      
      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: checkov.sarif
```

---

## Secure Container Best Practices

### Dockerfile Security

```dockerfile
# Use specific version, not latest
FROM python:3.11.4-slim-bookworm

# Add labels for traceability
LABEL maintainer="security@example.com"
LABEL org.opencontainers.image.source="https://github.com/org/repo"

# Update and install in single layer, clean up
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        ca-certificates && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN groupadd -r appgroup && \
    useradd -r -g appgroup -d /app -s /sbin/nologin appuser

WORKDIR /app

# Copy dependency files first (better caching)
COPY --chown=appuser:appgroup requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY --chown=appuser:appgroup . .

# Switch to non-root user
USER appuser

# Use HEALTHCHECK
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Document the port
EXPOSE 8080

# Use exec form for proper signal handling
CMD ["python", "-u", "app.py"]
```

### Multi-Stage Builds

```dockerfile
# Build stage
FROM golang:1.21 AS builder

WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o app .

# Final stage - minimal image
FROM gcr.io/distroless/static-debian12:nonroot

COPY --from=builder /build/app /app

USER nonroot:nonroot

ENTRYPOINT ["/app"]
```

### Security Checklist

```yaml
container_security_checklist:
  image_building:
    - Use minimal base images (distroless, alpine, slim)
    - Pin image versions with SHA256 digests
    - Run as non-root user
    - Use multi-stage builds
    - Remove unnecessary packages and files
    - Don't store secrets in images
    
  scanning:
    - Scan images for vulnerabilities (Trivy)
    - Scan for secrets (Gitleaks)
    - Scan IaC configurations (Checkov)
    - Generate and store SBOMs
    
  signing:
    - Sign all production images (Cosign)
    - Attach attestations (SBOM, vulnerability scan)
    - Verify signatures before deployment
    
  runtime:
    - Use read-only root filesystem
    - Drop all capabilities
    - Set resource limits
    - Use network policies
    - Enable runtime monitoring (Falco)
```

---

## Summary

### Key Takeaways

1. **Trivy** provides comprehensive vulnerability scanning for containers and IaC
2. **Cosign** enables cryptographic signing for supply chain security
3. **SBOMs** provide transparency into software components
4. **Checkov** catches IaC misconfigurations before deployment
5. **Defense in depth** requires multiple security layers

### Tool Comparison

| Tool | Purpose | When to Use |
|------|---------|-------------|
| Trivy | Vulnerability scanning | Every build |
| Cosign | Image signing | Production images |
| Syft | SBOM generation | Every release |
| Checkov | IaC security | Every PR |
| Grype | SBOM analysis | Continuous monitoring |

### Next Steps

1. Complete the hands-on lab to build a secure pipeline
2. Explore runtime security in Week 17
3. Practice integrating these tools into existing projects
