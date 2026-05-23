# Week 4: Terraform + Multi-Environment ECS

## Overview

This week focuses on Infrastructure as Code (IaC) using Terraform to deploy containerized applications on AWS ECS. You'll learn to manage infrastructure declaratively, create reusable modules, and implement multi-environment deployments.

## Learning Objectives

By the end of this week, you will be able to:

- Understand Terraform core concepts: providers, resources, state, and modules
- Write modular, reusable Terraform code
- Deploy a complete ECS infrastructure using Terraform
- Manage multiple environments (dev/staging/prod) with workspaces
- Implement remote state management with S3 and DynamoDB

## Prerequisites

- AWS account with appropriate permissions
- Terraform CLI installed (v1.5+)
- AWS CLI configured
- Basic understanding of AWS services (VPC, EC2, ECS)
- Docker fundamentals from previous weeks

## Directory Structure

```
week-04-terraform-ecs/
├── README.md
├── theory/
│   ├── 01-terraform-fundamentals.md
│   └── 02-terraform-ecs-modules.md
└── labs/
    ├── lab-01-terraform-basics.md
    └── lab-02-ecs-terraform.md
```

## Schedule

| Day | Topic | Content |
|-----|-------|---------|
| 1-2 | Terraform Fundamentals | Providers, resources, state management |
| 3-4 | Terraform Modules | Module structure, inputs/outputs, composition |
| 5 | Lab 1 | VPC, EC2, S3 with remote state |
| 6-7 | Lab 2 | Full ECS stack with multi-environment |

## Key Concepts

### Why Terraform?

1. **Declarative Syntax**: Define desired state, Terraform handles the how
2. **Provider Ecosystem**: Support for AWS, Azure, GCP, and 1000+ providers
3. **State Management**: Track infrastructure changes over time
4. **Plan Before Apply**: Preview changes before execution
5. **Modularity**: Create reusable infrastructure components

### Core Workflow

```bash
terraform init      # Initialize working directory
terraform plan      # Preview changes
terraform apply     # Apply changes
terraform destroy   # Tear down infrastructure
```

## Resources

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)

## Assessment

- Complete both labs with working infrastructure
- Create a reusable ECS module
- Deploy to at least two environments (dev/prod)
- Document your module with proper README and examples
