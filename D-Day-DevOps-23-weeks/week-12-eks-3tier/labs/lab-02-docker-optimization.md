# Lab 02: Docker Image Optimization

## Lab Objectives
- Implement multi-stage Docker builds
- Use distroless and minimal base images
- Scan images for vulnerabilities with Trivy
- Optimize image size and security

---

## Prerequisites

- Docker installed
- Trivy installed
- Basic Dockerfile knowledge

---

## Part 1: Understanding Image Optimization

### Why Optimize Docker Images?

```yaml
Benefits:
  Security:
    - Smaller attack surface
    - Fewer vulnerabilities
    - No unnecessary tools for attackers
    
  Performance:
    - Faster image pulls
    - Faster container startup
    - Less storage usage
    
  Cost:
    - Lower registry storage costs
    - Reduced network transfer
    - Faster CI/CD pipelines
```

### Image Size Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IMAGE SIZE COMPARISON                                     │
│                                                                              │
│  Base Image                    Size        Use Case                         │
│  ─────────────────────────────────────────────────────────────────────────  │
│  ubuntu:22.04                  77MB        Development, debugging           │
│  python:3.11                   1.0GB       Development                      │
│  python:3.11-slim              130MB       Production (with shell)          │
│  python:3.11-alpine            50MB        Production (musl libc)           │
│  gcr.io/distroless/python3     52MB        Production (no shell)            │
│                                                                              │
│  node:20                       1.1GB       Development                      │
│  node:20-slim                  240MB       Production (with shell)          │
│  node:20-alpine                140MB       Production (musl libc)           │
│  gcr.io/distroless/nodejs20    130MB       Production (no shell)            │
│                                                                              │
│  golang:1.21                   800MB       Build stage only                 │
│  gcr.io/distroless/static      2MB         Go static binaries               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Multi-Stage Builds

### Basic Multi-Stage Build (Python)

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim as builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Production
FROM python:3.11-slim

WORKDIR /app

# Install runtime dependencies only
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy application code
COPY . .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Multi-Stage Build (Node.js/React)

```dockerfile
# Stage 1: Dependencies
FROM node:20-alpine as deps

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Stage 2: Builder
FROM node:20-alpine as builder

WORKDIR /app

# Copy dependencies
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build application
RUN npm run build

# Stage 3: Production
FROM nginx:alpine

# Copy built assets
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Create non-root user
RUN adduser -D -u 1000 appuser && \
    chown -R appuser:appuser /var/cache/nginx && \
    chown -R appuser:appuser /var/log/nginx && \
    touch /var/run/nginx.pid && \
    chown -R appuser:appuser /var/run/nginx.pid

USER appuser

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Multi-Stage Build (Go)

```dockerfile
# Stage 1: Builder
FROM golang:1.21-alpine as builder

WORKDIR /app

# Install certificates for HTTPS
RUN apk add --no-cache ca-certificates

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build static binary
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build \
    -ldflags='-w -s -extldflags "-static"' \
    -o /app/server ./cmd/server

# Stage 2: Production (distroless)
FROM gcr.io/distroless/static:nonroot

WORKDIR /app

# Copy binary and certificates
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/server /app/server

USER nonroot:nonroot

EXPOSE 8080

ENTRYPOINT ["/app/server"]
```

---

## Part 3: Distroless Images

### What is Distroless?

```yaml
Distroless_Images:
  Description:
    - Minimal images containing only application and runtime dependencies
    - No package manager, shell, or other programs
    - Maintained by Google
    
  Benefits:
    - Smallest possible attack surface
    - No shell for attackers to exploit
    - Fewer CVEs to patch
    
  Drawbacks:
    - Cannot exec into container for debugging
    - No package manager for runtime installs
    - Requires multi-stage builds
```

### Available Distroless Images

```yaml
Distroless_Images:
  gcr.io/distroless/static:
    - For statically compiled binaries (Go, Rust)
    - ~2MB
    
  gcr.io/distroless/base:
    - Includes glibc
    - For dynamically linked binaries
    - ~20MB
    
  gcr.io/distroless/python3:
    - Python 3 runtime
    - ~52MB
    
  gcr.io/distroless/nodejs20:
    - Node.js 20 runtime
    - ~130MB
    
  gcr.io/distroless/java17:
    - Java 17 runtime
    - ~200MB
```

### Python with Distroless

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim as builder

WORKDIR /app

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Stage 2: Production (Distroless)
FROM gcr.io/distroless/python3

WORKDIR /app

# Copy virtual environment
COPY --from=builder /opt/venv /opt/venv

# Copy application
COPY --from=builder /app /app

ENV PATH="/opt/venv/bin:$PATH"
ENV PYTHONPATH="/app"

USER nonroot

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Debug Variant

```dockerfile
# For debugging, use debug variant (includes shell)
FROM gcr.io/distroless/python3:debug

# Now you can exec into the container
# kubectl exec -it pod-name -- /busybox/sh
```

---

## Part 4: Security Scanning with Trivy

### Install Trivy

```bash
# macOS
brew install trivy

# Linux
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Verify
trivy version
```

### Scan Docker Images

```bash
# Scan local image
trivy image myapp:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL myapp:latest

# Scan and fail on vulnerabilities
trivy image --exit-code 1 --severity CRITICAL myapp:latest

# Output as JSON
trivy image --format json --output results.json myapp:latest

# Scan specific image from registry
trivy image nginx:alpine
```

### Trivy Output Example

```
myapp:latest (alpine 3.18.4)
============================
Total: 5 (HIGH: 3, CRITICAL: 2)

┌──────────────┬────────────────┬──────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│   Library    │ Vulnerability  │ Severity │ Installed Version │ Fixed Version │                            Title                             │
├──────────────┼────────────────┼──────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ libcrypto3   │ CVE-2023-5678  │ CRITICAL │ 3.1.3-r0          │ 3.1.4-r0      │ openssl: Excessive time spent checking DH keys and params   │
│ libssl3      │ CVE-2023-5678  │ CRITICAL │ 3.1.3-r0          │ 3.1.4-r0      │ openssl: Excessive time spent checking DH keys and params   │
│ curl         │ CVE-2023-1234  │ HIGH     │ 8.4.0-r0          │ 8.5.0-r0      │ curl: heap buffer overflow in HTTP/2                        │
└──────────────┴────────────────┴──────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

### Scan Dockerfile

```bash
# Scan Dockerfile for misconfigurations
trivy config Dockerfile

# Scan with custom policy
trivy config --policy ./policies Dockerfile
```

### Integrate Trivy in CI/CD

```yaml
# GitHub Actions
name: Security Scan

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
      
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
        
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
          
      - name: Fail on critical vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          exit-code: '1'
          severity: 'CRITICAL'
```

---

## Part 5: Best Practices

### Dockerfile Best Practices

```dockerfile
# 1. Use specific version tags (not latest)
FROM python:3.11.6-slim  # Good
# FROM python:latest     # Bad

# 2. Use multi-stage builds
FROM python:3.11 as builder
# ... build steps ...
FROM python:3.11-slim
# ... production steps ...

# 3. Minimize layers by combining RUN commands
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        package1 \
        package2 && \
    rm -rf /var/lib/apt/lists/*

# 4. Use .dockerignore
# .dockerignore file:
# .git
# node_modules
# __pycache__
# *.pyc
# .env
# tests/

# 5. Don't run as root
RUN useradd -m -u 1000 appuser
USER appuser

# 6. Use COPY instead of ADD (unless extracting archives)
COPY requirements.txt .  # Good
# ADD requirements.txt . # Unnecessary

# 7. Set proper permissions
COPY --chown=appuser:appuser . .

# 8. Use health checks
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# 9. Set resource limits in orchestrator, not Dockerfile

# 10. Use labels for metadata
LABEL maintainer="team@example.com"
LABEL version="1.0.0"
LABEL description="Production API server"
```

### .dockerignore Example

```
# .dockerignore
.git
.gitignore
.dockerignore
Dockerfile*
docker-compose*
README.md
LICENSE

# Python
__pycache__
*.pyc
*.pyo
*.pyd
.Python
venv/
.venv/
*.egg-info/
.pytest_cache/
.coverage
htmlcov/

# Node
node_modules/
npm-debug.log
yarn-error.log

# IDE
.idea/
.vscode/
*.swp
*.swo

# Testing
tests/
test/
*.test.js
*.spec.js

# Environment
.env
.env.*
*.local

# Build artifacts
dist/
build/
*.log
```

---

## Part 6: Hands-On Exercise

### Exercise: Optimize a Python Application

Create a sample application and optimize its Docker image.

#### Step 1: Create Sample Application

```bash
mkdir -p ~/docker-optimization-lab
cd ~/docker-optimization-lab

# Create requirements.txt
cat > requirements.txt << 'EOF'
fastapi==0.104.1
uvicorn==0.24.0
psycopg2-binary==2.9.9
sqlalchemy==2.0.23
pydantic==2.5.2
EOF

# Create main.py
cat > main.py << 'EOF'
from fastapi import FastAPI
from pydantic import BaseModel
import os

app = FastAPI()

class HealthResponse(BaseModel):
    status: str
    version: str

@app.get("/health", response_model=HealthResponse)
def health():
    return HealthResponse(
        status="healthy",
        version=os.environ.get("APP_VERSION", "1.0.0")
    )

@app.get("/")
def root():
    return {"message": "Hello from optimized Docker image!"}
EOF
```

#### Step 2: Create Unoptimized Dockerfile

```dockerfile
# Dockerfile.unoptimized
FROM python:3.11

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Step 3: Create Optimized Dockerfile

```dockerfile
# Dockerfile.optimized
# Stage 1: Builder
FROM python:3.11-slim as builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Production
FROM python:3.11-slim

WORKDIR /app

# Install runtime dependencies only
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy application
COPY main.py .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Step 4: Build and Compare

```bash
# Build unoptimized
docker build -f Dockerfile.unoptimized -t myapp:unoptimized .

# Build optimized
docker build -f Dockerfile.optimized -t myapp:optimized .

# Compare sizes
docker images | grep myapp

# Expected output:
# myapp    unoptimized    abc123    1.05GB
# myapp    optimized      def456    180MB
```

#### Step 5: Scan Both Images

```bash
# Scan unoptimized
echo "=== Scanning unoptimized image ==="
trivy image --severity HIGH,CRITICAL myapp:unoptimized

# Scan optimized
echo "=== Scanning optimized image ==="
trivy image --severity HIGH,CRITICAL myapp:optimized

# Compare vulnerability counts
```

#### Step 6: Test Both Images

```bash
# Run unoptimized
docker run -d --name unoptimized -p 8001:8000 myapp:unoptimized

# Run optimized
docker run -d --name optimized -p 8002:8000 myapp:optimized

# Test endpoints
curl http://localhost:8001/health
curl http://localhost:8002/health

# Check running user
docker exec unoptimized whoami  # root (bad)
docker exec optimized whoami    # appuser (good)

# Cleanup
docker stop unoptimized optimized
docker rm unoptimized optimized
```

---

## Part 7: Summary

### Image Optimization Checklist

- [ ] Use multi-stage builds
- [ ] Use slim/alpine/distroless base images
- [ ] Use specific version tags
- [ ] Minimize layers
- [ ] Use .dockerignore
- [ ] Run as non-root user
- [ ] Remove unnecessary packages
- [ ] Clear package manager caches
- [ ] Scan for vulnerabilities
- [ ] Add health checks

### Size Reduction Results

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    OPTIMIZATION RESULTS                                      │
│                                                                              │
│  Image Type              Size        Reduction    Vulnerabilities           │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Unoptimized (python)    1.05GB      -            150+ (HIGH/CRITICAL)      │
│  Optimized (slim)        180MB       83%          20-30 (HIGH/CRITICAL)     │
│  Distroless              120MB       89%          5-10 (HIGH/CRITICAL)      │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Lab Checklist

- [ ] Created sample Python application
- [ ] Built unoptimized Docker image
- [ ] Built optimized multi-stage Docker image
- [ ] Compared image sizes
- [ ] Scanned images with Trivy
- [ ] Verified non-root user
- [ ] Tested health checks
- [ ] Understood distroless images
- [ ] Created .dockerignore file

---

## Next Steps

- Implement image scanning in CI/CD pipeline
- Set up automated vulnerability alerts
- Create base images for your organization
- Implement image signing with cosign
- Set up private registry with vulnerability scanning
