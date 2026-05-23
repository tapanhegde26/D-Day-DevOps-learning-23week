# Week 2: Running 2-Tier Apps on AWS

## Overview

This week covers deploying production-ready applications on AWS using EC2, Load Balancers, Auto Scaling, and RDS. You'll learn patterns used by real production systems.

## Learning Objectives

By the end of this week, you will be able to:

- Deploy applications on EC2 with proper configuration
- Configure nginx as a reverse proxy with SSL
- Set up Application Load Balancers with health checks
- Create Auto Scaling Groups with scaling policies
- Deploy RDS PostgreSQL with Multi-AZ for high availability
- Use SSM Parameter Store for secrets management
- Implement zero-downtime deployments

## Contents

### Theory

1. [EC2 Fundamentals](./theory/01-ec2-fundamentals.md)
   - Instance types and pricing models
   - User data and instance metadata
   - AMIs and Elastic IPs

2. [Load Balancers and Auto Scaling](./theory/02-alb-asg.md)
   - ALB vs NLB comparison
   - Target groups and health checks
   - Scaling policies and cooldowns

3. [RDS Fundamentals](./theory/03-rds-fundamentals.md)
   - Multi-AZ vs Read Replicas
   - Backups and recovery
   - Security and monitoring

### Labs

1. [Lab 1: Flask App on EC2](./labs/lab-01-flask-ec2.md)
   - Deploy Flask with Gunicorn
   - Configure nginx reverse proxy
   - Set up Let's Encrypt SSL
   - Route 53 DNS configuration

2. [Lab 2: Highly Available 2-Tier App](./labs/lab-02-ha-two-tier.md)
   - ALB with HTTPS termination
   - Auto Scaling Group across AZs
   - RDS PostgreSQL Multi-AZ
   - SSM Parameter Store for secrets

## Architecture Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Week 2 Architecture                                │
│                                                                              │
│  Lab 1: Single Instance                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  Internet → Route 53 → Elastic IP → EC2 (nginx → Flask → PostgreSQL)│    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  Lab 2: Highly Available                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                                                                      │    │
│  │  Internet → Route 53 → ALB (HTTPS)                                  │    │
│  │                           │                                          │    │
│  │              ┌────────────┼────────────┐                            │    │
│  │              ▼            ▼            ▼                            │    │
│  │           EC2 (AZ-a)   EC2 (AZ-b)   EC2 (AZ-c)                      │    │
│  │              │            │            │                            │    │
│  │              └────────────┼────────────┘                            │    │
│  │                           ▼                                          │    │
│  │                    RDS Multi-AZ                                      │    │
│  │              (Primary ↔ Standby)                                     │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Prerequisites

- Completed Week 1 (VPC, IAM, S3)
- AWS Account with appropriate permissions
- AWS CLI configured
- Domain name (optional, for SSL)

## Time Estimate

- Theory: 3-4 hours
- Lab 1: 2-3 hours
- Lab 2: 3-4 hours
- **Total: 8-11 hours**

## AWS Services Covered

| Service | Purpose |
|---------|---------|
| EC2 | Compute instances |
| ALB | Application Load Balancer |
| ASG | Auto Scaling Groups |
| RDS | Managed PostgreSQL |
| ACM | SSL/TLS certificates |
| Route 53 | DNS management |
| SSM | Parameter Store for secrets |

## Cost Awareness

**Estimated costs for labs:**

| Resource | Cost |
|----------|------|
| EC2 t3.small (2 instances) | ~$0.04/hour |
| RDS db.t3.small Multi-AZ | ~$0.07/hour |
| ALB | ~$0.02/hour + data |
| NAT Gateway | ~$0.045/hour |

**Daily cost if running 24/7: ~$4-5**

**Tips to minimize costs:**
- Stop/terminate resources when not learning
- Use single-AZ RDS for testing
- Delete NAT Gateway when not needed

## Key Concepts

### High Availability Patterns

1. **Multi-AZ Deployment**
   - Distribute across availability zones
   - No single point of failure

2. **Health Checks**
   - ALB health checks for routing
   - ASG health checks for replacement

3. **Auto Scaling**
   - Scale based on demand
   - Maintain minimum capacity

### Security Best Practices

1. **Network Isolation**
   - ALB in public subnets
   - EC2 in private subnets
   - RDS in isolated subnets

2. **Security Groups**
   - ALB: Allow 80/443 from internet
   - EC2: Allow from ALB only
   - RDS: Allow from EC2 only

3. **Secrets Management**
   - Never hardcode credentials
   - Use SSM Parameter Store
   - Rotate credentials regularly

## Troubleshooting Guide

### Common Issues

1. **Instances not passing health checks**
   - Check security group allows ALB traffic
   - Verify application is listening on correct port
   - Check health check path returns 200

2. **Cannot connect to RDS**
   - Verify security group rules
   - Check RDS is in correct subnets
   - Ensure application has correct credentials

3. **Auto Scaling not working**
   - Check CloudWatch metrics
   - Verify scaling policy thresholds
   - Review ASG activity history

### Useful Commands

```bash
# Check ASG status
aws autoscaling describe-auto-scaling-groups \
    --auto-scaling-group-names my-asg

# Check target health
aws elbv2 describe-target-health \
    --target-group-arn arn:aws:elasticloadbalancing:...

# Check RDS status
aws rds describe-db-instances \
    --db-instance-identifier my-db

# View ASG scaling activities
aws autoscaling describe-scaling-activities \
    --auto-scaling-group-name my-asg
```

## Next Week Preview

In Week 3, you'll learn:
- Docker fundamentals and best practices
- ECS architecture and deployment
- Migrating from EC2 to containers
- Container networking and storage

---

## Quick Reference

### EC2 Instance Types

| Type | vCPU | Memory | Use Case |
|------|------|--------|----------|
| t3.micro | 2 | 1 GB | Dev/test |
| t3.small | 2 | 2 GB | Small apps |
| t3.medium | 2 | 4 GB | Medium apps |
| m5.large | 2 | 8 GB | Production |

### RDS Instance Types

| Type | vCPU | Memory | Use Case |
|------|------|--------|----------|
| db.t3.micro | 2 | 1 GB | Dev/test |
| db.t3.small | 2 | 2 GB | Small apps |
| db.m5.large | 2 | 8 GB | Production |

### Scaling Policy Types

| Type | Description |
|------|-------------|
| Target Tracking | Maintain metric at target value |
| Step Scaling | Add/remove based on thresholds |
| Scheduled | Scale at specific times |

---

Ready to start? Begin with [EC2 Fundamentals](./theory/01-ec2-fundamentals.md)
