# Week 6: Advanced Terraform + OIDC

## Overview

This week covers advanced Terraform patterns and secure authentication using OpenID Connect (OIDC) for GitHub Actions. You'll learn to build production-grade infrastructure with disaster recovery and eliminate static credentials.

## Learning Objectives

By the end of this week, you will be able to:

- Use advanced Terraform features: data sources, lifecycle rules, imports
- Detect and manage infrastructure drift
- Implement OIDC authentication for GitHub Actions
- Build a three-tier architecture with disaster recovery
- Create reusable GitHub Actions workflows

## Prerequisites

- Completed Weeks 4-5
- Strong understanding of Terraform modules
- GitHub Actions experience
- AWS IAM knowledge

## Directory Structure

```
week-06-advanced-terraform/
├── README.md
├── theory/
│   ├── 01-advanced-terraform.md
│   └── 02-oidc-keyless-auth.md
└── labs/
    ├── lab-01-three-tier-terraform.md
    └── lab-02-oidc-setup.md
```

## Schedule

| Day | Topic | Content |
|-----|-------|---------|
| 1-2 | Advanced Terraform | Data sources, lifecycle, drift detection |
| 3-4 | OIDC Authentication | Keyless auth, identity federation |
| 5 | Lab 1 | Three-tier architecture with DR |
| 6-7 | Lab 2 | OIDC setup, reusable workflows |

## Key Concepts

### Why OIDC?

Traditional approach (problematic):
```
GitHub Secrets ──▶ AWS Access Keys ──▶ AWS Resources
     │
     └── Static credentials that can leak
```

OIDC approach (secure):
```
GitHub Actions ──▶ OIDC Token ──▶ AWS STS ──▶ Temporary Credentials
     │                                              │
     └── No static secrets, short-lived tokens ─────┘
```

### Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CloudFront                            │
│                     (CDN + WAF + SSL)                        │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    Application Load Balancer                 │
│                      (Public Subnets)                        │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                         ECS Fargate                          │
│                     (Private Subnets)                        │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                      RDS Multi-AZ                            │
│                   (Database Subnets)                         │
└─────────────────────────────────────────────────────────────┘
```

### Disaster Recovery Strategies

| Strategy | RTO | RPO | Cost |
|----------|-----|-----|------|
| Backup & Restore | Hours | Hours | $ |
| Pilot Light | Minutes | Minutes | $$ |
| Warm Standby | Minutes | Seconds | $$$ |
| Multi-Site Active | Seconds | Zero | $$$$ |

## Resources

- [Terraform Data Sources](https://developer.hashicorp.com/terraform/language/data-sources)
- [GitHub OIDC with AWS](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [AWS Disaster Recovery](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)

## Assessment

- Deploy three-tier architecture with Terraform
- Implement OIDC authentication for GitHub Actions
- Create reusable workflow templates
- Document DR procedures and test failover
