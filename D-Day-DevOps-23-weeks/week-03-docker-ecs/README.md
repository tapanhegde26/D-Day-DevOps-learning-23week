# Week 3: Docker and Amazon ECS

## Overview

This week covers containerization with Docker and container orchestration with Amazon ECS (Elastic Container Service). You'll learn how to build production-ready Docker images and deploy them to AWS using Fargate.

---

## Learning Objectives

By the end of this week, you will be able to:

- [ ] Explain Docker architecture and core concepts
- [ ] Write optimized Dockerfiles with multi-stage builds
- [ ] Use Docker Compose for local development
- [ ] Understand ECS architecture (clusters, services, tasks)
- [ ] Differentiate between Fargate and EC2 launch types
- [ ] Configure Task Roles vs Execution Roles correctly
- [ ] Deploy containerized applications to ECS Fargate
- [ ] Integrate with ALB, Secrets Manager, and CloudWatch

---

## Architecture Overview

```
+-------------------------------------------------------------------------+
|                    WEEK 3 LEARNING PATH                                  |
+-------------------------------------------------------------------------+
|                                                                          |
|   LOCAL DEVELOPMENT                    AWS DEPLOYMENT                    |
|   +---------------------------+        +---------------------------+     |
|   |                           |        |                           |     |
|   |   Docker                  |        |   Amazon ECS              |     |
|   |   +-------------------+   |        |   +-------------------+   |     |
|   |   | Dockerfile        |   |        |   | Task Definition   |   |     |
|   |   | (multi-stage)     |   |        |   | (container spec)  |   |     |
|   |   +-------------------+   |        |   +-------------------+   |     |
|   |           |               |        |           |               |     |
|   |           v               |        |           v               |     |
|   |   +-------------------+   |        |   +-------------------+   |     |
|   |   | Docker Compose    |   |  -->   |   | ECS Service       |   |     |
|   |   | (local stack)     |   |        |   | (Fargate)         |   |     |
|   |   +-------------------+   |        |   +-------------------+   |     |
|   |           |               |        |           |               |     |
|   |           v               |        |           v               |     |
|   |   +-------------------+   |        |   +-------------------+   |     |
|   |   | localhost:5000    |   |        |   | ALB + CloudWatch  |   |     |
|   |   +-------------------+   |        |   +-------------------+   |     |
|   |                           |        |                           |     |
|   +---------------------------+        +---------------------------+     |
|                                                                          |
+-------------------------------------------------------------------------+
```

---

## Week Schedule

| Day | Topic | Content |
|-----|-------|---------|
| **Day 1** | Docker Fundamentals | Architecture, images, containers, basic commands |
| **Day 2** | Dockerfile Best Practices | Multi-stage builds, security, optimization |
| **Day 3** | Docker Compose | Multi-container applications, networking, volumes |
| **Day 4** | ECS Architecture | Clusters, services, tasks, Fargate vs EC2 |
| **Day 5** | ECS Deep Dive | IAM roles, secrets, logging, networking |
| **Day 6** | Lab 1 | Dockerize Flask application |
| **Day 7** | Lab 2 | Deploy to ECS Fargate |

---

## Prerequisites

### Knowledge
- Basic Linux command line
- Understanding of VPC, subnets, security groups (Week 1)
- IAM roles and policies (Week 1)

### Tools Required
```bash
# Docker Desktop
# Download from: https://www.docker.com/products/docker-desktop

# Verify installation
docker --version
docker compose version

# AWS CLI (configured)
aws --version
aws sts get-caller-identity
```

### AWS Permissions Needed
- ECR: Full access
- ECS: Full access
- IAM: Create roles and policies
- Secrets Manager: Create and read secrets
- CloudWatch Logs: Create and write logs
- EC2: Create security groups, describe VPCs/subnets
- ELB: Create and manage load balancers

---

## Content Structure

```
week-03-docker-ecs/
├── README.md                          # This file
├── theory/
│   ├── 01-docker-fundamentals.md      # Docker architecture and concepts
│   └── 02-ecs-architecture.md         # ECS components and best practices
└── labs/
    ├── lab-01-dockerize-flask.md      # Hands-on: Dockerize Flask app
    └── lab-02-deploy-ecs-fargate.md   # Hands-on: Deploy to ECS
```

---

## Key Concepts

### Docker

| Concept | Description |
|---------|-------------|
| **Image** | Read-only template with application and dependencies |
| **Container** | Running instance of an image |
| **Dockerfile** | Instructions to build an image |
| **Layer** | Each instruction creates a cached layer |
| **Registry** | Storage for Docker images (Docker Hub, ECR) |
| **Volume** | Persistent storage for containers |
| **Network** | Communication between containers |

### Amazon ECS

| Concept | Description |
|---------|-------------|
| **Cluster** | Logical grouping of services and tasks |
| **Task Definition** | Blueprint for containers (like docker-compose) |
| **Task** | Running instance of a task definition |
| **Service** | Maintains desired count of tasks |
| **Fargate** | Serverless compute for containers |
| **EC2** | Self-managed compute instances |

---

## Architecture Diagrams

### Docker Container Lifecycle

```
+-------------------------------------------------------------------------+
|                    DOCKER CONTAINER LIFECYCLE                            |
+-------------------------------------------------------------------------+
|                                                                          |
|   Dockerfile          Image              Container                       |
|   +----------+       +----------+       +----------+                     |
|   |          |       |          |       |          |                     |
|   |  FROM    | build |  Layers  |  run  | Running  |                     |
|   |  COPY    | ----> |  (r/o)   | ----> | Process  |                     |
|   |  RUN     |       |          |       |  (r/w)   |                     |
|   |  CMD     |       |          |       |          |                     |
|   +----------+       +----------+       +----------+                     |
|                           |                  |                           |
|                           | push             | commit                    |
|                           v                  v                           |
|                      +----------+       +----------+                     |
|                      | Registry |       | New      |                     |
|                      | (ECR)    |       | Image    |                     |
|                      +----------+       +----------+                     |
|                                                                          |
+-------------------------------------------------------------------------+
```

### ECS Service Architecture

```
+-------------------------------------------------------------------------+
|                    ECS SERVICE ARCHITECTURE                              |
+-------------------------------------------------------------------------+
|                                                                          |
|   Internet                                                               |
|       |                                                                  |
|       v                                                                  |
|   +---------------------------------------------------------------+     |
|   |   Application Load Balancer                                    |     |
|   |   - Health checks (/api/health)                               |     |
|   |   - SSL termination                                           |     |
|   +---------------------------------------------------------------+     |
|                              |                                          |
|                              v                                          |
|   +---------------------------------------------------------------+     |
|   |   ECS Service                                                  |     |
|   |   - Desired count: 3                                          |     |
|   |   - Auto-scaling: 2-10 tasks                                  |     |
|   |   +------------------+  +------------------+  +---------------+|     |
|   |   |   Task (AZ-a)    |  |   Task (AZ-b)    |  |  Task (AZ-c)  ||     |
|   |   |   10.0.10.15     |  |   10.0.20.16     |  |  10.0.30.17   ||     |
|   |   +------------------+  +------------------+  +---------------+|     |
|   +---------------------------------------------------------------+     |
|                              |                                          |
|           +------------------+------------------+                        |
|           |                  |                  |                        |
|           v                  v                  v                        |
|   +---------------+  +---------------+  +---------------+               |
|   | Secrets Mgr   |  | CloudWatch    |  | ECR           |               |
|   | (credentials) |  | (logs)        |  | (images)      |               |
|   +---------------+  +---------------+  +---------------+               |
|                                                                          |
+-------------------------------------------------------------------------+
```

### IAM Roles in ECS

```
+-------------------------------------------------------------------------+
|                    ECS IAM ROLES                                         |
+-------------------------------------------------------------------------+
|                                                                          |
|   TASK EXECUTION ROLE                  TASK ROLE                        |
|   (Used by ECS Agent)                  (Used by Your App)               |
|   +---------------------------+        +---------------------------+     |
|   |                           |        |                           |     |
|   |  Permissions:             |        |  Permissions:             |     |
|   |  - ecr:GetAuthToken       |        |  - s3:GetObject           |     |
|   |  - ecr:BatchGetImage      |        |  - dynamodb:Query         |     |
|   |  - logs:PutLogEvents      |        |  - sqs:SendMessage        |     |
|   |  - secretsmanager:Get*    |        |  - sns:Publish            |     |
|   |                           |        |                           |     |
|   |  When: Before start       |        |  When: Runtime            |     |
|   |  Who: ECS infrastructure  |        |  Who: Your application    |     |
|   |                           |        |                           |     |
|   +---------------------------+        +---------------------------+     |
|                                                                          |
+-------------------------------------------------------------------------+
```

---

## Hands-On Labs

### Lab 1: Dockerize Flask Application
**Duration**: 60-90 minutes

You will:
1. Create a Flask REST API with PostgreSQL
2. Write a multi-stage Dockerfile
3. Set up Docker Compose for local development
4. Implement health checks
5. Test the containerized application

### Lab 2: Deploy to ECS Fargate
**Duration**: 90-120 minutes

You will:
1. Push image to Amazon ECR
2. Create ECS cluster with Fargate
3. Configure ALB with health checks
4. Store secrets in Secrets Manager
5. Set up CloudWatch logging
6. Configure auto-scaling

---

## Common Interview Questions

1. **What's the difference between Docker images and containers?**
2. **Explain multi-stage builds and their benefits**
3. **When would you choose Fargate over EC2 launch type?**
4. **What's the difference between Task Role and Execution Role?**
5. **How do you handle secrets in ECS?**
6. **Explain ECS service discovery**
7. **How does ECS auto-scaling work?**

---

## Best Practices Checklist

### Docker
- [ ] Use specific image tags, never `latest` in production
- [ ] Use multi-stage builds for smaller images
- [ ] Run containers as non-root user
- [ ] Use .dockerignore to reduce build context
- [ ] Order Dockerfile instructions by change frequency
- [ ] Scan images for vulnerabilities

### ECS
- [ ] Use Fargate for variable workloads
- [ ] Separate Task Role from Execution Role
- [ ] Store secrets in Secrets Manager, not env vars
- [ ] Enable Container Insights for monitoring
- [ ] Configure health checks at container and ALB level
- [ ] Set up auto-scaling based on metrics
- [ ] Use private subnets for tasks, public for ALB

---

## Resources

### Documentation
- [Docker Documentation](https://docs.docker.com/)
- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/ecs/)
- [AWS Fargate User Guide](https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html)

### Tools
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [AWS CLI](https://aws.amazon.com/cli/)
- [Trivy (Image Scanner)](https://github.com/aquasecurity/trivy)

---

## Next Week Preview

**Week 4: Kubernetes Fundamentals**
- Kubernetes architecture
- Pods, Deployments, Services
- ConfigMaps and Secrets
- Amazon EKS introduction
