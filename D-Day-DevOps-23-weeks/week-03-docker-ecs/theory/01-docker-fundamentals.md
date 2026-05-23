# Week 3: Docker Fundamentals

## Introduction to Docker

**Docker** is a platform for developing, shipping, and running applications in containers. Containers package an application with all its dependencies, ensuring consistent behavior across different environments.

### Why Docker Matters in Production

In real-world production environments:
- **Consistency**: "Works on my machine" becomes "works everywhere"
- **Isolation**: Applications run in isolated environments without conflicts
- **Efficiency**: Containers share the host OS kernel, using fewer resources than VMs
- **Scalability**: Containers can be quickly started, stopped, and replicated
- **DevOps**: Enables CI/CD pipelines with predictable deployments

---

## Docker Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           DOCKER ARCHITECTURE                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────┐         ┌──────────────────────────────────────┐  │
│  │   Docker Client  │         │           Docker Host                 │  │
│  │                  │         │                                       │  │
│  │  docker build    │  REST   │  ┌─────────────────────────────────┐ │  │
│  │  docker pull     │   API   │  │        Docker Daemon            │ │  │
│  │  docker run      │ ──────► │  │        (dockerd)                │ │  │
│  │  docker push     │         │  └─────────────────────────────────┘ │  │
│  │                  │         │              │                        │  │
│  └──────────────────┘         │              ▼                        │  │
│                               │  ┌─────────┬─────────┬─────────────┐ │  │
│                               │  │ Images  │Containers│  Networks   │ │  │
│                               │  └─────────┴─────────┴─────────────┘ │  │
│                               └──────────────────────────────────────┘  │
│                                              │                           │
│                                              ▼                           │
│                               ┌──────────────────────────────────────┐  │
│                               │         Docker Registry               │  │
│                               │   (Docker Hub, ECR, Harbor, etc.)     │  │
│                               └──────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

### Component Breakdown

| Component | Description | Role |
|-----------|-------------|------|
| **Docker Client** | CLI tool (`docker`) | Sends commands to Docker daemon |
| **Docker Daemon** | Background service (`dockerd`) | Builds, runs, and manages containers |
| **Docker Registry** | Image storage (Docker Hub, ECR) | Stores and distributes Docker images |
| **Docker Objects** | Images, containers, networks, volumes | The actual resources Docker manages |

---

## Images vs Containers

### Understanding the Difference

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        IMAGE vs CONTAINER                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌─────────────────────┐          ┌─────────────────────────────────┐  │
│   │      IMAGE          │          │         CONTAINER                │  │
│   │   (Blueprint)       │          │    (Running Instance)            │  │
│   ├─────────────────────┤          ├─────────────────────────────────┤  │
│   │ • Read-only         │  ──────► │ • Read-write layer on top       │  │
│   │ • Layered filesystem│  docker  │ • Has process, memory, CPU      │  │
│   │ • Shareable         │   run    │ • Isolated from host            │  │
│   │ • Versioned (tags)  │          │ • Ephemeral by default          │  │
│   │ • Stored in registry│          │ • Can be started/stopped        │  │
│   └─────────────────────┘          └─────────────────────────────────┘  │
│                                                                          │
│   One Image ──────────────────────► Many Containers                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Image Layers

Docker images are built in layers. Each instruction in a Dockerfile creates a new layer:

```
┌─────────────────────────────────────┐
│     Application Code (Layer 5)      │  ← Your code (changes frequently)
├─────────────────────────────────────┤
│     pip install (Layer 4)           │  ← Dependencies
├─────────────────────────────────────┤
│     Python 3.11 (Layer 3)           │  ← Runtime
├─────────────────────────────────────┤
│     apt-get install (Layer 2)       │  ← System packages
├─────────────────────────────────────┤
│     Ubuntu 22.04 (Layer 1)          │  ← Base OS
└─────────────────────────────────────┘
```

**Production Tip**: Order Dockerfile instructions from least to most frequently changing. This maximizes layer caching and speeds up builds.

---

## Essential Docker Commands

### Image Management

```bash
# Pull an image from registry
docker pull python:3.11-slim

# List local images
docker images

# Build an image from Dockerfile
docker build -t myapp:1.0 .

# Tag an image for a registry
docker tag myapp:1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0

# Push to registry
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0

# Remove an image
docker rmi myapp:1.0

# Remove all unused images
docker image prune -a
```

### Container Management

```bash
# Run a container (foreground)
docker run python:3.11-slim python --version

# Run a container (background/detached)
docker run -d --name myapp -p 8080:5000 myapp:1.0

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# View container logs
docker logs myapp
docker logs -f myapp  # Follow logs

# Execute command in running container
docker exec -it myapp /bin/bash

# Stop a container
docker stop myapp

# Remove a container
docker rm myapp

# Stop and remove all containers
docker stop $(docker ps -aq) && docker rm $(docker ps -aq)
```

### Inspection and Debugging

```bash
# Inspect container details
docker inspect myapp

# View container resource usage
docker stats myapp

# View container processes
docker top myapp

# Copy files to/from container
docker cp myapp:/app/logs ./logs
docker cp ./config.json myapp:/app/config.json
```

---

## Dockerfile Best Practices

### Basic Dockerfile Structure

```dockerfile
# Use specific version tags, never 'latest' in production
FROM python:3.11-slim

# Set metadata
LABEL maintainer="devops@company.com"
LABEL version="1.0"

# Set working directory
WORKDIR /app

# Copy dependency files first (for layer caching)
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user for security
RUN useradd --create-home --shell /bin/bash appuser
USER appuser

# Expose port (documentation only)
EXPOSE 5000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

# Set entrypoint and default command
ENTRYPOINT ["python"]
CMD ["app.py"]
```

### Best Practices Checklist

| Practice | Why | Example |
|----------|-----|---------|
| **Use specific base image tags** | Reproducible builds | `python:3.11.4-slim` not `python:latest` |
| **Use slim/alpine images** | Smaller attack surface, faster pulls | `python:3.11-slim` (150MB vs 900MB) |
| **Run as non-root user** | Security - limits container privileges | `USER appuser` |
| **Use .dockerignore** | Smaller build context, faster builds | Exclude `.git`, `__pycache__`, `*.pyc` |
| **Minimize layers** | Smaller images, faster builds | Combine RUN commands with `&&` |
| **Order by change frequency** | Better layer caching | Dependencies before code |
| **Use COPY, not ADD** | More explicit, predictable behavior | `COPY` unless extracting archives |
| **Don't store secrets in images** | Security - secrets in layers are extractable | Use env vars or secrets managers |
| **Add health checks** | Better orchestration integration | `HEALTHCHECK CMD curl...` |
| **Use multi-stage builds** | Smaller production images | Build in one stage, run in another |

### .dockerignore Example

```
# Git
.git
.gitignore

# Python
__pycache__
*.pyc
*.pyo
*.pyd
.Python
venv/
.venv/
*.egg-info/

# IDE
.idea/
.vscode/
*.swp

# Testing
.pytest_cache/
.coverage
htmlcov/

# Docker
Dockerfile*
docker-compose*.yml
.docker/

# Documentation
*.md
docs/

# Local config
.env
.env.*
*.local
```

---

## Multi-Stage Builds

Multi-stage builds allow you to use multiple FROM statements in a Dockerfile. This is essential for creating small, secure production images.

### Why Multi-Stage Builds?

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      MULTI-STAGE BUILD BENEFITS                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   WITHOUT Multi-Stage:                WITH Multi-Stage:                  │
│   ┌─────────────────────┐            ┌─────────────────────┐            │
│   │ Build Tools (500MB) │            │                     │            │
│   ├─────────────────────┤            │  Runtime Only       │            │
│   │ Source Code (50MB)  │            │  (100MB)            │            │
│   ├─────────────────────┤            │                     │            │
│   │ Dependencies (200MB)│            └─────────────────────┘            │
│   ├─────────────────────┤                                               │
│   │ Runtime (150MB)     │            Build artifacts copied,            │
│   └─────────────────────┘            build tools discarded              │
│   Total: ~900MB                      Total: ~100MB                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Multi-Stage Dockerfile Example (Python)

```dockerfile
# ============================================
# Stage 1: Builder
# ============================================
FROM python:3.11-slim AS builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ============================================
# Stage 2: Production
# ============================================
FROM python:3.11-slim AS production

WORKDIR /app

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Create non-root user
RUN useradd --create-home --shell /bin/bash appuser && \
    chown -R appuser:appuser /app

# Copy application code
COPY --chown=appuser:appuser . .

USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "4", "app:app"]
```

### Multi-Stage for Compiled Languages (Go Example)

```dockerfile
# Stage 1: Build
FROM golang:1.21-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Stage 2: Production (scratch = empty image)
FROM scratch

COPY --from=builder /app/main /main
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

EXPOSE 8080

ENTRYPOINT ["/main"]
```

**Result**: Go binary in a ~10MB image instead of ~300MB with the full Go toolchain.

---

## Docker Networking

### Network Types

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DOCKER NETWORK TYPES                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   bridge    │  │    host     │  │    none     │  │   overlay   │    │
│  │  (default)  │  │             │  │             │  │             │    │
│  ├─────────────┤  ├─────────────┤  ├─────────────┤  ├─────────────┤    │
│  │ Isolated    │  │ Shares host │  │ No network  │  │ Multi-host  │    │
│  │ network for │  │ network     │  │ access      │  │ networking  │    │
│  │ containers  │  │ stack       │  │             │  │ (Swarm)     │    │
│  │             │  │             │  │             │  │             │    │
│  │ Use: Dev,   │  │ Use: High   │  │ Use: Batch  │  │ Use: Swarm  │    │
│  │ single-host │  │ performance │  │ jobs, no    │  │ clusters    │    │
│  │ apps        │  │ needs       │  │ network     │  │             │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Network Commands

```bash
# List networks
docker network ls

# Create a custom bridge network
docker network create --driver bridge myapp-network

# Run container on specific network
docker run -d --name api --network myapp-network myapp:1.0

# Connect running container to network
docker network connect myapp-network existing-container

# Inspect network
docker network inspect myapp-network

# Remove network
docker network rm myapp-network
```

### Container Communication

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CONTAINER COMMUNICATION                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   Custom Bridge Network: myapp-network                                   │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                                                                   │   │
│   │  ┌─────────────┐    DNS Resolution    ┌─────────────┐           │   │
│   │  │    api      │ ◄──────────────────► │    db       │           │   │
│   │  │             │    "db:5432"          │             │           │   │
│   │  │  Port 5000  │                       │  Port 5432  │           │   │
│   │  └─────────────┘                       └─────────────┘           │   │
│   │                                                                   │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│   Containers on the same custom network can reach each other            │
│   by container name (automatic DNS resolution)                          │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Port Mapping

```bash
# Map container port to host port
docker run -d -p 8080:5000 myapp:1.0
# Access at http://localhost:8080

# Map to specific interface
docker run -d -p 127.0.0.1:8080:5000 myapp:1.0
# Only accessible from localhost

# Map multiple ports
docker run -d -p 8080:5000 -p 8443:5001 myapp:1.0

# Map random host port
docker run -d -P myapp:1.0
# Docker assigns random available port
```

---

## Docker Volumes

### Volume Types

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DOCKER VOLUME TYPES                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. Named Volumes (Recommended for production)                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  docker volume create mydata                                      │   │
│  │  docker run -v mydata:/app/data myapp:1.0                        │   │
│  │                                                                   │   │
│  │  • Managed by Docker                                              │   │
│  │  • Persists after container removal                               │   │
│  │  • Easy to backup and migrate                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  2. Bind Mounts (Good for development)                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  docker run -v /host/path:/container/path myapp:1.0              │   │
│  │  docker run -v $(pwd):/app myapp:1.0                             │   │
│  │                                                                   │   │
│  │  • Maps host directory to container                               │   │
│  │  • Changes reflect immediately (hot reload)                       │   │
│  │  • Depends on host filesystem structure                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  3. tmpfs Mounts (For sensitive data)                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  docker run --tmpfs /app/temp myapp:1.0                          │   │
│  │                                                                   │   │
│  │  • Stored in host memory only                                     │   │
│  │  • Never written to disk                                          │   │
│  │  • Lost when container stops                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Volume Commands

```bash
# Create a named volume
docker volume create myapp-data

# List volumes
docker volume ls

# Inspect volume
docker volume inspect myapp-data

# Run container with named volume
docker run -d \
    --name postgres \
    -v postgres-data:/var/lib/postgresql/data \
    -e POSTGRES_PASSWORD=secret \
    postgres:15

# Run with bind mount (development)
docker run -d \
    --name myapp \
    -v $(pwd)/src:/app/src \
    -v $(pwd)/config:/app/config:ro \
    myapp:1.0

# Remove unused volumes
docker volume prune

# Remove specific volume
docker volume rm myapp-data
```

### Volume Best Practices

| Scenario | Volume Type | Example |
|----------|-------------|---------|
| Database data | Named Volume | `-v postgres-data:/var/lib/postgresql/data` |
| Application logs | Named Volume | `-v app-logs:/app/logs` |
| Development code | Bind Mount | `-v $(pwd)/src:/app/src` |
| Config files (read-only) | Bind Mount | `-v ./config:/app/config:ro` |
| Temporary/sensitive data | tmpfs | `--tmpfs /app/temp` |
| Secrets | tmpfs or Docker Secrets | `--tmpfs /run/secrets` |

---

## Docker Compose

Docker Compose is a tool for defining and running multi-container applications.

### docker-compose.yml Structure

```yaml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    image: myapp:1.0
    container_name: myapp-api
    ports:
      - "8080:5000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
      - REDIS_URL=redis://cache:6379
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    networks:
      - backend
    volumes:
      - app-logs:/app/logs
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:15-alpine
    container_name: myapp-db
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5

  cache:
    image: redis:7-alpine
    container_name: myapp-cache
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    networks:
      - backend

networks:
  backend:
    driver: bridge

volumes:
  postgres-data:
  redis-data:
  app-logs:
```

### Docker Compose Commands

```bash
# Start all services (detached)
docker compose up -d

# Start with build
docker compose up -d --build

# View logs
docker compose logs
docker compose logs -f api  # Follow specific service

# Stop services
docker compose stop

# Stop and remove containers, networks
docker compose down

# Stop and remove everything including volumes
docker compose down -v

# Scale a service
docker compose up -d --scale api=3

# Execute command in service
docker compose exec api /bin/bash

# View running services
docker compose ps
```

---

## Security Best Practices

### Container Security Checklist

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    DOCKER SECURITY CHECKLIST                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ☐ Use official base images from trusted sources                        │
│  ☐ Scan images for vulnerabilities (Trivy, Snyk, ECR scanning)         │
│  ☐ Run containers as non-root user                                      │
│  ☐ Use read-only filesystem where possible                              │
│  ☐ Don't store secrets in images or environment variables               │
│  ☐ Use Docker secrets or external secret managers                       │
│  ☐ Limit container resources (CPU, memory)                              │
│  ☐ Use security options (no-new-privileges, seccomp)                    │
│  ☐ Keep Docker and base images updated                                  │
│  ☐ Use multi-stage builds to minimize attack surface                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Secure Container Example

```bash
docker run -d \
    --name secure-app \
    --user 1000:1000 \
    --read-only \
    --tmpfs /tmp \
    --tmpfs /app/temp \
    --security-opt no-new-privileges:true \
    --cap-drop ALL \
    --cap-add NET_BIND_SERVICE \
    --memory 512m \
    --cpus 0.5 \
    --pids-limit 100 \
    myapp:1.0
```

### Image Scanning with Trivy

```bash
# Install Trivy
brew install trivy  # macOS
# or
apt-get install trivy  # Debian/Ubuntu

# Scan an image
trivy image myapp:1.0

# Scan with severity filter
trivy image --severity HIGH,CRITICAL myapp:1.0

# Scan and fail on vulnerabilities (for CI/CD)
trivy image --exit-code 1 --severity CRITICAL myapp:1.0
```

---

## Production Deployment Considerations

### Resource Limits

```yaml
# docker-compose.yml
services:
  api:
    image: myapp:1.0
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 128M
```

### Logging Configuration

```yaml
services:
  api:
    image: myapp:1.0
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### Health Checks

```dockerfile
# In Dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1
```

```yaml
# In docker-compose.yml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

---

## Common Interview Questions

### Q1: What's the difference between CMD and ENTRYPOINT?

| Aspect | CMD | ENTRYPOINT |
|--------|-----|------------|
| Purpose | Default command/arguments | Main executable |
| Override | Easily overridden at runtime | Requires `--entrypoint` flag |
| Best Use | Default arguments | Fixed executable |

```dockerfile
# CMD can be overridden
FROM python:3.11-slim
CMD ["python", "app.py"]
# docker run myapp python other.py  ← runs other.py

# ENTRYPOINT is fixed
FROM python:3.11-slim
ENTRYPOINT ["python"]
CMD ["app.py"]
# docker run myapp other.py  ← runs python other.py
```

### Q2: How do you reduce Docker image size?

1. Use slim/alpine base images
2. Multi-stage builds
3. Combine RUN commands to reduce layers
4. Use .dockerignore
5. Remove package manager caches (`--no-cache-dir`, `rm -rf /var/lib/apt/lists/*`)
6. Don't install unnecessary packages

### Q3: How do containers differ from VMs?

| Aspect | Containers | Virtual Machines |
|--------|------------|------------------|
| Isolation | Process-level | Hardware-level |
| OS | Shares host kernel | Full guest OS |
| Size | MBs | GBs |
| Startup | Seconds | Minutes |
| Resource Usage | Lightweight | Heavy |
| Portability | Very portable | Less portable |

### Q4: What happens when a container is stopped?

- Running processes are terminated
- Writable layer is preserved (unless `--rm` flag)
- Container can be restarted with `docker start`
- Data in volumes persists
- Data not in volumes is lost when container is removed

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| **Architecture** | Client-daemon model with registry for image storage |
| **Images** | Read-only templates built in layers |
| **Containers** | Running instances of images with writable layer |
| **Dockerfile** | Order by change frequency, use multi-stage builds |
| **Networking** | Use custom bridge networks for container communication |
| **Volumes** | Named volumes for persistence, bind mounts for development |
| **Security** | Non-root user, scan images, limit resources |
| **Compose** | Define multi-container apps declaratively |

---

## Next Steps

In the next section, we'll explore **Amazon ECS (Elastic Container Service)** and learn how to deploy Docker containers at scale in AWS.
