# Bonus: Interview Preparation Guide

## Overview

This guide helps you prepare for DevOps, Platform Engineering, and SRE interviews. It covers resume building, portfolio presentation, and common interview scenarios.

## Resume Framework

### Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              YOUR NAME                                       │
│                    Email | LinkedIn | GitHub | Location                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SUMMARY (2-3 lines)                                                         │
│  DevOps Engineer with X years experience in cloud infrastructure,           │
│  Kubernetes, and CI/CD pipelines. Specialized in AWS, Terraform, and        │
│  building scalable, secure production systems.                              │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SKILLS                                                                      │
│  Cloud: AWS (VPC, EKS, ECS, Lambda, RDS, S3)                               │
│  Containers: Docker, Kubernetes, Helm, ArgoCD                               │
│  IaC: Terraform, CloudFormation                                             │
│  CI/CD: GitHub Actions, Jenkins, GitOps                                     │
│  Observability: Prometheus, Grafana, Loki, OpenTelemetry                   │
│  Languages: Python, Bash, Go                                                │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  EXPERIENCE                                                                  │
│                                                                              │
│  Company Name | Role | Dates                                                │
│  • Action verb + what you did + measurable impact                          │
│  • Reduced deployment time by 80% by implementing GitOps with ArgoCD       │
│  • Decreased infrastructure costs by 40% through Spot instances and        │
│    right-sizing based on CloudWatch metrics analysis                        │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PROJECTS (from this bootcamp)                                              │
│                                                                              │
│  Production EKS Platform | github.com/you/eks-platform                      │
│  • Deployed multi-tenant Kubernetes cluster on AWS EKS with Terraform      │
│  • Implemented GitOps with ArgoCD, reducing deployment errors by 90%       │
│  • Built observability stack with Prometheus, Grafana, and Loki            │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CERTIFICATIONS                                                              │
│  • AWS Solutions Architect Associate                                        │
│  • Certified Kubernetes Administrator (CKA)                                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Action Verbs for DevOps

| Category | Verbs |
|----------|-------|
| Building | Architected, Built, Deployed, Implemented, Developed |
| Improving | Optimized, Reduced, Improved, Enhanced, Streamlined |
| Automating | Automated, Scripted, Orchestrated, Standardized |
| Leading | Led, Mentored, Coordinated, Managed, Directed |
| Problem Solving | Debugged, Resolved, Troubleshot, Diagnosed, Fixed |

### Quantify Your Impact

**Bad**: "Worked on CI/CD pipelines"

**Good**: "Reduced deployment time from 45 minutes to 5 minutes by implementing parallel builds and caching in GitHub Actions, enabling 10x more deployments per day"

**Metrics to Include:**
- Deployment frequency (X deployments/day)
- Lead time (reduced from X to Y)
- MTTR (reduced from X hours to Y minutes)
- Cost savings (reduced by X%)
- Availability (achieved 99.9% uptime)

---

## GitHub Portfolio

### Repository Structure

```
your-github/
├── eks-production-platform/
│   ├── README.md              # Architecture, setup, decisions
│   ├── terraform/             # Infrastructure code
│   ├── kubernetes/            # Manifests, Helm charts
│   ├── .github/workflows/     # CI/CD pipelines
│   └── docs/
│       ├── architecture.md    # Design decisions
│       └── runbooks/          # Operational procedures
│
├── devops-automation-scripts/
│   ├── README.md
│   ├── aws-audit/             # Boto3 scripts
│   ├── cost-optimization/     # FinOps automation
│   └── incident-response/     # Automation tools
│
└── observability-stack/
    ├── README.md
    ├── prometheus/
    ├── grafana/
    └── alerting/
```

### README Template

```markdown
# Project Name

## Overview
Brief description of what this project does and why it exists.

## Architecture
[Include architecture diagram]

## Technologies
- AWS EKS, VPC, ALB
- Terraform
- ArgoCD
- Prometheus + Grafana

## Key Features
- Multi-environment deployment (dev/staging/prod)
- GitOps-based deployments
- Automated scaling with Karpenter
- Full observability stack

## Getting Started
[Setup instructions]

## Design Decisions
- Why EKS over ECS: [reasoning]
- Why ArgoCD over Flux: [reasoning]
- Why Karpenter over Cluster Autoscaler: [reasoning]

## Lessons Learned
- Challenge faced and how it was solved
- What would be done differently

## Future Improvements
- [ ] Add service mesh
- [ ] Implement chaos engineering
```

---

## Common Interview Questions

### AWS & Cloud

**Q: How would you design a highly available web application on AWS?**

```
Answer Framework:
1. Multi-AZ deployment
2. Load balancing (ALB)
3. Auto Scaling
4. Database (RDS Multi-AZ or Aurora)
5. Caching (ElastiCache)
6. CDN (CloudFront)
7. Monitoring and alerting

Example Answer:
"I would deploy the application across multiple availability zones using 
an Auto Scaling Group behind an Application Load Balancer. The database 
would be RDS PostgreSQL with Multi-AZ for automatic failover. Static 
assets would be served through CloudFront. For monitoring, I'd use 
CloudWatch with alarms for key metrics like CPU, memory, and error rates.
The infrastructure would be defined in Terraform for reproducibility."
```

**Q: Explain the difference between Security Groups and NACLs.**

```
Security Groups:
- Instance level
- Stateful (return traffic automatically allowed)
- Allow rules only
- All rules evaluated

NACLs:
- Subnet level
- Stateless (must allow both directions)
- Allow and deny rules
- Rules evaluated in order

When to use NACLs:
- Block specific IP addresses
- Additional layer of defense for sensitive subnets
- Compliance requirements
```

### Kubernetes

**Q: A pod is stuck in CrashLoopBackOff. How do you debug it?**

```bash
# 1. Check pod status and events
kubectl describe pod <pod-name>

# 2. Check logs (including previous container)
kubectl logs <pod-name> --previous

# 3. Check if it's resource-related
kubectl top pod <pod-name>

# 4. Check if it's a configuration issue
kubectl get pod <pod-name> -o yaml

# 5. Common causes:
# - Application error (check logs)
# - Missing ConfigMap/Secret
# - Resource limits too low (OOMKilled)
# - Liveness probe failing
# - Image pull issues
```

**Q: Explain the difference between a Deployment and a StatefulSet.**

```
Deployment:
- Stateless applications
- Pods are interchangeable
- Random pod names (deployment-abc123)
- Parallel scaling
- Use case: Web servers, APIs

StatefulSet:
- Stateful applications
- Stable network identity (pod-0, pod-1)
- Ordered deployment and scaling
- Persistent storage per pod
- Use case: Databases, message queues

Key differences:
- StatefulSet pods have predictable names
- StatefulSet maintains sticky identity
- StatefulSet provides ordered operations
```

### CI/CD & GitOps

**Q: What is GitOps and why would you use it?**

```
GitOps Principles:
1. Declarative configuration
2. Git as single source of truth
3. Automated synchronization
4. Continuous reconciliation

Benefits:
- Audit trail (Git history)
- Easy rollback (git revert)
- Consistent environments
- Self-healing (drift correction)
- Developer-friendly workflow

Example:
"We use ArgoCD for GitOps. Developers push code, CI builds and pushes 
images, then updates the manifest in the config repo. ArgoCD detects 
the change and syncs to the cluster. If someone manually changes 
something in the cluster, ArgoCD reverts it to match Git."
```

### SRE & Incident Response

**Q: Explain SLI, SLO, and SLA with examples.**

```
SLI (Service Level Indicator):
- Quantitative measure of service
- Example: "99.5% of requests complete in < 200ms"

SLO (Service Level Objective):
- Target value for an SLI
- Example: "99.9% availability over 30 days"

SLA (Service Level Agreement):
- Contract with consequences
- Example: "99.9% uptime or customer gets credits"

Error Budget:
- Allowed failures = 100% - SLO
- 99.9% SLO = 0.1% error budget = 43 minutes/month downtime

How teams use this:
"If we're burning error budget too fast, we freeze deployments and 
focus on reliability. If we have budget remaining, we can take more 
risks with new features."
```

**Q: Walk me through how you would handle a production incident.**

```
1. DETECT
   - Alert fires (PagerDuty, Slack)
   - Acknowledge and assess severity

2. RESPOND
   - Open incident channel
   - Assign roles (IC, communications, subject experts)
   - Start timeline documentation

3. MITIGATE
   - Restore service first, investigate later
   - Rollback if recent deployment
   - Scale up if capacity issue
   - Failover if regional issue

4. RESOLVE
   - Confirm service restored
   - Monitor for recurrence
   - Communicate resolution

5. LEARN
   - Blameless postmortem within 48 hours
   - Identify contributing factors
   - Create action items with owners
   - Share learnings with team
```

### Terraform

**Q: How do you manage Terraform state in a team?**

```hcl
# Remote state with S3 and DynamoDB locking
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "prod/eks/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

Best Practices:
1. Remote state (never local in teams)
2. State locking (DynamoDB)
3. Encryption at rest
4. Separate state per environment
5. State file access controls
6. Never edit state manually
```

**Q: How do you handle secrets in Terraform?**

```
Options (from best to acceptable):

1. External secret management (Best)
   - Store in AWS Secrets Manager
   - Reference with data source
   - Never in state file

2. Environment variables
   - TF_VAR_db_password
   - Not in code or state

3. terraform.tfvars (gitignored)
   - Local only
   - Never committed

4. SOPS/age encryption
   - Encrypted in repo
   - Decrypted at runtime

Never do:
- Hardcode secrets in .tf files
- Commit secrets to Git
- Store in plain text state
```

---

## System Design Questions

### Design a CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CI/CD Pipeline Design                              │
│                                                                              │
│  Developer                                                                   │
│      │                                                                       │
│      ▼                                                                       │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐                  │
│  │  Push   │───▶│  Lint   │───▶│  Test   │───▶│  Build  │                  │
│  │  Code   │    │  Check  │    │  Unit   │    │  Image  │                  │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘                  │
│                                                      │                       │
│                                                      ▼                       │
│                                               ┌─────────┐                   │
│                                               │  Scan   │                   │
│                                               │  Image  │                   │
│                                               └─────────┘                   │
│                                                      │                       │
│                      ┌───────────────────────────────┤                       │
│                      │                               │                       │
│                      ▼                               ▼                       │
│               ┌─────────────┐               ┌─────────────┐                 │
│               │   Deploy    │               │   Deploy    │                 │
│               │   to Dev    │               │  to Staging │                 │
│               └─────────────┘               └─────────────┘                 │
│                      │                               │                       │
│                      ▼                               ▼                       │
│               ┌─────────────┐               ┌─────────────┐                 │
│               │  Run E2E    │               │  Run E2E    │                 │
│               │   Tests     │               │   Tests     │                 │
│               └─────────────┘               └─────────────┘                 │
│                                                      │                       │
│                                                      ▼                       │
│                                               ┌─────────────┐               │
│                                               │  Manual     │               │
│                                               │  Approval   │               │
│                                               └─────────────┘               │
│                                                      │                       │
│                                                      ▼                       │
│                                               ┌─────────────┐               │
│                                               │  Deploy to  │               │
│                                               │  Production │               │
│                                               └─────────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

Key Points to Discuss:
- Branch protection rules
- Automated testing at each stage
- Security scanning (SAST, container scanning)
- Environment promotion strategy
- Rollback mechanisms
- Deployment strategies (blue-green, canary)
- Observability integration
```

### Design a Monitoring System

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Observability Architecture                           │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         Applications                                 │   │
│  │                                                                      │   │
│  │   Metrics ──────────────────────────────────────────────────────┐   │   │
│  │   (Prometheus client)                                           │   │   │
│  │                                                                  │   │   │
│  │   Logs ─────────────────────────────────────────────────────┐   │   │   │
│  │   (stdout/stderr)                                           │   │   │   │
│  │                                                             │   │   │   │
│  │   Traces ───────────────────────────────────────────────┐   │   │   │   │
│  │   (OpenTelemetry SDK)                                   │   │   │   │   │
│  └─────────────────────────────────────────────────────────┼───┼───┼───┘   │
│                                                            │   │   │       │
│                                                            ▼   ▼   ▼       │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────────┐ │
│  │  Prometheus  │    │  Fluent Bit  │    │  OpenTelemetry Collector     │ │
│  │  (scrape)    │    │  (collect)   │    │  (receive, process, export)  │ │
│  └──────┬───────┘    └──────┬───────┘    └──────────────┬───────────────┘ │
│         │                   │                           │                  │
│         ▼                   ▼                           ▼                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────────┐ │
│  │  Prometheus  │    │    Loki      │    │         Tempo                │ │
│  │  (storage)   │    │  (storage)   │    │       (storage)              │ │
│  └──────┬───────┘    └──────┬───────┘    └──────────────┬───────────────┘ │
│         │                   │                           │                  │
│         └───────────────────┼───────────────────────────┘                  │
│                             │                                              │
│                             ▼                                              │
│                      ┌──────────────┐                                      │
│                      │   Grafana    │                                      │
│                      │ (visualize)  │                                      │
│                      └──────┬───────┘                                      │
│                             │                                              │
│                             ▼                                              │
│                      ┌──────────────┐                                      │
│                      │ AlertManager │                                      │
│                      │   (alert)    │                                      │
│                      └──────┬───────┘                                      │
│                             │                                              │
│              ┌──────────────┼──────────────┐                              │
│              ▼              ▼              ▼                              │
│         ┌────────┐    ┌────────┐    ┌────────┐                           │
│         │ Slack  │    │PagerDuty│   │ Email  │                           │
│         └────────┘    └────────┘    └────────┘                           │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## Behavioral Questions

### STAR Method

**Situation**: Set the context
**Task**: Describe your responsibility
**Action**: Explain what you did
**Result**: Share the outcome (with metrics)

### Example: Tell me about a time you handled a production incident

```
Situation:
"At 2 AM, we received alerts that our payment service was returning 
500 errors. This was affecting 30% of checkout attempts."

Task:
"As the on-call engineer, I needed to restore service quickly while 
minimizing customer impact."

Action:
"I immediately checked our deployment history and saw a release 30 
minutes prior. I initiated a rollback while simultaneously checking 
logs. The logs showed database connection timeouts. After rollback, 
I discovered the new code had a connection leak that exhausted the 
connection pool under load."

Result:
"Service was restored in 12 minutes. We lost approximately $15K in 
transactions. In the postmortem, we added connection pool monitoring, 
load testing for database connections, and a canary deployment stage. 
We haven't had a similar incident since."
```

---

## Technical Deep Dives

Be prepared to go deep on topics you claim expertise in:

### If you say "I know Kubernetes"

- Explain how the scheduler works
- Describe the pod lifecycle
- Explain how services route traffic
- Discuss resource management
- Explain RBAC
- Describe common failure modes

### If you say "I know Terraform"

- Explain state management
- Describe module design patterns
- Discuss handling secrets
- Explain provider configuration
- Describe import and state manipulation
- Discuss testing strategies

### If you say "I know CI/CD"

- Explain pipeline design
- Discuss testing strategies
- Describe deployment patterns
- Explain rollback mechanisms
- Discuss security in pipelines
- Describe GitOps vs push-based

---

## Questions to Ask Interviewers

### About the Role

- "What does a typical day look like for this role?"
- "What are the biggest challenges the team is facing?"
- "How do you measure success for this position?"

### About the Team

- "How is the on-call rotation structured?"
- "What's the team's approach to postmortems?"
- "How do you balance feature work with reliability work?"

### About Technology

- "What's your current tech stack?"
- "What are you planning to change in the next year?"
- "How do you handle technical debt?"

### Red Flags to Watch For

- No clear on-call rotation
- "We don't have time for testing"
- Blame culture in incident response
- No investment in tooling
- Unrealistic expectations

---

## Final Checklist

### Before the Interview

- [ ] Review your resume - be ready to discuss everything
- [ ] Research the company's tech stack
- [ ] Prepare 2-3 questions for each interviewer
- [ ] Test your video/audio setup
- [ ] Have water and notes ready

### During the Interview

- [ ] Think out loud during technical questions
- [ ] Ask clarifying questions
- [ ] Admit when you don't know something
- [ ] Relate answers to real experience
- [ ] Show enthusiasm for learning

### After the Interview

- [ ] Send thank you notes
- [ ] Reflect on what went well/poorly
- [ ] Note questions you struggled with
- [ ] Follow up if you don't hear back

---

Good luck with your interviews! Remember: the goal is to find a mutual fit, not just to "pass" the interview.
