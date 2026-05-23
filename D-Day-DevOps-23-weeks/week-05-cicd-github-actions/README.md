# Week 5: CI/CD with GitHub Actions

## Overview

This week covers Continuous Integration and Continuous Deployment (CI/CD) using GitHub Actions. You'll learn to automate testing, building, and deploying containerized applications to AWS ECS.

## Learning Objectives

By the end of this week, you will be able to:

- Understand Git branching strategies for team collaboration
- Create GitHub Actions workflows for CI/CD pipelines
- Build and push Docker images to Amazon ECR
- Implement automated deployments to ECS with rollback capabilities
- Manage secrets and environment variables securely

## Prerequisites

- GitHub account
- AWS account with ECR and ECS configured
- Docker fundamentals
- Terraform basics from Week 4
- Basic understanding of YAML syntax

## Directory Structure

```
week-05-cicd-github-actions/
├── README.md
├── theory/
│   ├── 01-git-branching.md
│   └── 02-github-actions.md
└── labs/
    ├── lab-01-ci-pipeline.md
    └── lab-02-cd-ecs-deploy.md
```

## Schedule

| Day | Topic | Content |
|-----|-------|---------|
| 1-2 | Git & Branching | Git fundamentals, branching strategies |
| 3-4 | GitHub Actions | Workflows, jobs, triggers, secrets |
| 5 | Lab 1 | CI pipeline: lint, test, build, push |
| 6-7 | Lab 2 | CD pipeline: ECS deployment with rollback |

## Key Concepts

### CI/CD Pipeline Stages

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Code   │───▶│  Lint   │───▶│  Test   │───▶│  Build  │───▶│ Deploy  │
│ Commit  │    │         │    │         │    │ & Push  │    │         │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

### GitHub Actions Components

1. **Workflows**: Automated processes defined in YAML
2. **Events**: Triggers that start workflows (push, PR, schedule)
3. **Jobs**: Groups of steps that run on the same runner
4. **Steps**: Individual tasks within a job
5. **Actions**: Reusable units of code

### Branching Strategy (GitFlow)

```
main ─────────────────────────────────────────▶
       │                              ▲
       ▼                              │
develop ──────────────────────────────┼───────▶
       │         ▲         │          │
       ▼         │         ▼          │
feature/xxx ─────┘    release/1.0 ────┘
```

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [AWS ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Git Branching Strategies](https://www.atlassian.com/git/tutorials/comparing-workflows)

## Assessment

- Create a complete CI pipeline with linting and testing
- Implement automated Docker builds and ECR pushes
- Deploy to ECS with health checks and rollback
- Document your workflow with proper comments
