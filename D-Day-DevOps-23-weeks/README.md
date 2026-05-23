# Advanced DevOps Bootcamp with AWS, Kubernetes, MLOps & AIOps

## Welcome to Your DevOps Journey

This is a comprehensive 25-week self-paced bootcamp covering everything from AWS fundamentals to advanced AIOps. Each week includes theory, hands-on labs, and production-grade projects.

## Curriculum Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         25-Week Learning Path                                │
│                                                                              │
│  Module 1: AWS Fundamentals (Weeks 1-2)                                     │
│  ├── Week 1: VPC, IAM, S3, CloudFront                                       │
│  └── Week 2: EC2, ALB, ASG, RDS, Route 53                                   │
│                                                                              │
│  Module 2: Containers + Terraform + CI/CD (Weeks 3-6)                       │
│  ├── Week 3: Docker + ECS Fargate                                           │
│  ├── Week 4: Terraform + Multi-Environment                                  │
│  ├── Week 5: GitHub Actions CI/CD                                           │
│  └── Week 6: Advanced Terraform + OIDC                                      │
│                                                                              │
│  Module 3: Python for DevOps (Weeks 7-9)                                    │
│  ├── Week 7: Python + Boto3                                                 │
│  ├── Week 8: AWS Lambda + Serverless                                        │
│  └── Week 9: Advanced Lambda + FinOps                                       │
│                                                                              │
│  Module 4: Kubernetes on AWS (Weeks 10-15)                                  │
│  ├── Week 10: Kubernetes Fundamentals                                       │
│  ├── Week 11: GitOps + Production EKS                                       │
│  ├── Week 12: 3-Tier App on EKS                                             │
│  ├── Week 13: Microservices + Terraform EKS                                 │
│  ├── Week 14: Full Observability Stack                                      │
│  └── Week 15: Service Mesh + Karpenter                                      │
│                                                                              │
│  Module 5: DevSecOps + SRE (Weeks 16-18)                                    │
│  ├── Week 16: Shift Left Security                                           │
│  ├── Week 17: Runtime Security + Zero Trust                                 │
│  └── Week 18: SRE Fundamentals                                              │
│                                                                              │
│  Module 6: MLOps (Weeks 19-22)                                              │
│  ├── Week 19: ML Foundations                                                │
│  ├── Week 20: Training Platform                                             │
│  ├── Week 21: Model Serving                                                 │
│  └── Week 22: ML CI/CD + Drift Detection                                    │
│                                                                              │
│  Module 7: AIOps (Weeks 23-25)                                              │
│  ├── Week 23: LLM Infrastructure                                            │
│  ├── Week 24: RAG for Operations                                            │
│  └── Week 25: Agentic AIOps                                                 │
│                                                                              │
│  Bonus: Interview Preparation                                                │
│  └── Resume, Portfolio, Mock Interviews                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Quick Start

### Prerequisites

Before starting, ensure you have:

- [ ] AWS Account (Free Tier eligible)
- [ ] AWS CLI installed and configured
- [ ] Docker Desktop installed
- [ ] Git installed
- [ ] VS Code or preferred editor
- [ ] Basic Linux command line knowledge

### Getting Started

1. **Start with Week 1**: [AWS Fundamentals](./week-01-aws-fundamentals/README.md)
2. **Follow the sequence**: Each week builds on previous knowledge
3. **Complete all labs**: Hands-on practice is essential
4. **Build the projects**: These become your portfolio

## Weekly Structure

Each week follows this structure:

```
week-XX-topic/
├── README.md           # Week overview and objectives
├── theory/             # Conceptual explanations
│   ├── 01-topic.md
│   └── 02-topic.md
├── labs/               # Hands-on exercises
│   ├── lab-01-xxx.md
│   └── lab-02-xxx.md
└── projects/           # Production-grade projects
    └── project-01-xxx.md
```

## Time Commitment

| Module | Weeks | Hours/Week | Total Hours |
|--------|-------|------------|-------------|
| AWS Fundamentals | 2 | 10-12 | 20-24 |
| Containers + CI/CD | 4 | 10-12 | 40-48 |
| Python for DevOps | 3 | 8-10 | 24-30 |
| Kubernetes | 6 | 12-15 | 72-90 |
| DevSecOps + SRE | 3 | 10-12 | 30-36 |
| MLOps | 4 | 10-12 | 40-48 |
| AIOps | 3 | 10-12 | 30-36 |
| **Total** | **25** | - | **256-312** |

## Cost Management

### AWS Free Tier Coverage

Many services are covered by AWS Free Tier:
- EC2 t2.micro/t3.micro (750 hours/month)
- S3 (5 GB storage)
- RDS (750 hours/month)
- Lambda (1M requests/month)
- CloudWatch (basic monitoring)

### Services That Cost Money

| Service | Approximate Cost | When Used |
|---------|------------------|-----------|
| NAT Gateway | $0.045/hour | Weeks 1-25 |
| EKS Cluster | $0.10/hour | Weeks 10-25 |
| RDS Multi-AZ | $0.07/hour | Weeks 2, 12+ |
| Load Balancers | $0.02/hour | Most weeks |

### Cost Optimization Tips

1. **Stop resources when not learning** - Especially EKS, RDS
2. **Use Minikube for Kubernetes learning** - Free local cluster
3. **Delete NAT Gateways** - Recreate when needed
4. **Use Spot instances** - For non-critical workloads
5. **Set billing alerts** - Get notified before surprises

## Skills You'll Gain

### Technical Skills

- **Cloud Architecture**: Design production-grade AWS infrastructure
- **Containers**: Docker, ECS, Kubernetes, Helm
- **Infrastructure as Code**: Terraform modules and best practices
- **CI/CD**: GitHub Actions, ArgoCD, GitOps
- **Observability**: Prometheus, Grafana, Loki, OpenTelemetry
- **Security**: DevSecOps, Falco, Kyverno, zero-trust
- **MLOps**: MLflow, Kubeflow, model serving
- **AIOps**: LLM integration, RAG, agentic automation

### Soft Skills

- **Troubleshooting**: Debug production issues systematically
- **Documentation**: Write clear runbooks and ADRs
- **Communication**: Explain technical concepts clearly
- **Incident Response**: Handle outages professionally

## Projects Portfolio

By the end, you'll have built:

1. **Production VPC** - Multi-tier networking with security
2. **HA Web Application** - ALB + ASG + RDS
3. **ECS Deployment** - Containerized app with CI/CD
4. **Terraform Modules** - Reusable infrastructure code
5. **EKS Cluster** - Production Kubernetes on AWS
6. **Microservices Platform** - 4-service e-commerce app
7. **Observability Stack** - Full monitoring and alerting
8. **Secure Pipeline** - DevSecOps with scanning and signing
9. **ML Platform** - Training and serving infrastructure
10. **AIOps System** - LLM-powered incident response

## How to Use This Material

### For Self-Study

1. Read theory sections first
2. Follow labs step-by-step
3. Complete projects independently
4. Document your work in GitHub

### For Interview Preparation

1. Focus on understanding "why" not just "how"
2. Practice explaining architectures
3. Review troubleshooting scenarios
4. Build a strong GitHub portfolio

## Support and Community

### Getting Help

- Review theory sections for concepts
- Check troubleshooting guides in each week
- Search AWS documentation
- Use AI assistants for debugging

### Contributing

Found an error or want to improve content?
- Open an issue
- Submit a pull request
- Share your project implementations

## Directory Structure

```
D-Day-DevOps-23-weeks/
├── README.md                    # This file
├── 23-week-plan                 # Original curriculum
├── week-01-aws-fundamentals/
├── week-02-two-tier-apps/
├── week-03-docker-ecs/
├── week-04-terraform-ecs/
├── week-05-cicd-github-actions/
├── week-06-advanced-terraform/
├── week-07-python-boto3/
├── week-08-lambda-serverless/
├── week-09-lambda-finops/
├── week-10-k8s-fundamentals/
├── week-11-gitops-eks/
├── week-12-eks-3tier/
├── week-13-microservices-terraform/
├── week-14-observability/
├── week-15-service-mesh/
├── week-16-shift-left-security/
├── week-17-runtime-security/
├── week-18-sre/
├── week-19-ml-foundations/
├── week-20-training-platform/
├── week-21-model-serving/
├── week-22-ml-cicd/
├── week-23-llm-aiops/
├── week-24-rag-operations/
├── week-25-agentic-aiops/
└── bonus-interview-prep/
```

## Let's Begin!

Ready to start your DevOps journey?

**[Start Week 1: AWS Fundamentals →](./week-01-aws-fundamentals/README.md)**

---

*This curriculum is designed to take you from beginner to production-ready DevOps engineer. Every concept is taught with real-world context and hands-on practice.*
