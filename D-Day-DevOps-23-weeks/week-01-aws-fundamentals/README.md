# Week 1: AWS Fundamentals - VPC, IAM, and Storage

## Overview

This week covers the foundational AWS services that every DevOps engineer must master. You'll learn how to design and implement production-grade networking, security, and storage solutions.

## Learning Objectives

By the end of this week, you will be able to:

- Design and implement a multi-tier VPC architecture
- Configure security groups and NACLs following least-privilege principles
- Create and manage IAM roles, policies, and instance profiles
- Set up S3 buckets with versioning, lifecycle policies, and replication
- Deploy a static website using S3 and CloudFront
- Use SSM Session Manager as an alternative to SSH

## Contents

### Theory

1. [VPC Fundamentals](./theory/01-vpc-fundamentals.md)
   - VPC architecture and CIDR planning
   - Subnets, route tables, and gateways
   - Security groups vs NACLs
   - VPC endpoints and peering

2. [IAM Deep Dive](./theory/02-iam-deep-dive.md)
   - Users, groups, and roles
   - Policy structure and evaluation
   - Instance profiles and task roles
   - SSM Session Manager

3. [S3 and Storage](./theory/03-s3-storage.md)
   - Storage classes and lifecycle policies
   - Versioning and replication
   - Bucket policies and security
   - CloudFront CDN integration

### Labs

1. [Lab 1: Production VPC from Scratch](./labs/lab-01-production-vpc.md)
   - Create a 6-subnet VPC across 2 AZs
   - Configure NAT Gateway and S3 endpoint
   - Set up bastion host and security groups
   - Test connectivity and SSM access

2. [Lab 2: S3 Static Website with CloudFront](./labs/lab-02-s3-cloudfront.md)
   - Create and configure S3 bucket
   - Deploy CloudFront distribution with OAC
   - Configure custom error pages
   - Test caching and invalidation

### Projects

1. [Project: Cross-Region S3 Replication](./projects/project-01-cross-region-replication.md)
   - Set up source and destination buckets
   - Configure IAM role for replication
   - Implement lifecycle policies
   - Test disaster recovery scenarios

## Prerequisites

Before starting this week, ensure you have:

- [ ] AWS Account (Free Tier eligible)
- [ ] AWS CLI installed and configured
- [ ] Basic Linux command line knowledge
- [ ] Code editor (VS Code recommended)
- [ ] Git installed

## Time Estimate

- Theory: 3-4 hours
- Labs: 4-5 hours
- Project: 2-3 hours
- **Total: 9-12 hours**

## AWS Services Covered

| Service | Purpose |
|---------|---------|
| VPC | Virtual networking |
| EC2 | Compute instances |
| IAM | Identity and access management |
| S3 | Object storage |
| CloudFront | Content delivery network |
| Route 53 | DNS management |
| ACM | SSL/TLS certificates |
| SSM | Systems Manager |

## Cost Awareness

Most resources in this week are Free Tier eligible. Watch out for:

- **NAT Gateway**: ~$0.045/hour + data processing
- **Elastic IP** (unattached): ~$0.005/hour
- **CloudFront**: Free tier covers 1TB/month
- **S3**: Free tier covers 5GB storage

**Tip**: Delete NAT Gateway when not in use to save costs.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Week 1 Architecture                             │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         Production VPC                               │    │
│  │                                                                      │    │
│  │   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐         │    │
│  │   │   Public     │    │   Private    │    │   Private    │         │    │
│  │   │   Subnet     │    │   App Subnet │    │   DB Subnet  │         │    │
│  │   │              │    │              │    │              │         │    │
│  │   │  - Bastion   │    │  - App       │    │  - RDS       │         │    │
│  │   │  - NAT GW    │    │    Servers   │    │    (future)  │         │    │
│  │   │  - ALB       │    │              │    │              │         │    │
│  │   └──────────────┘    └──────────────┘    └──────────────┘         │    │
│  │                                                                      │    │
│  │   ┌──────────────────────────────────────────────────────────────┐  │    │
│  │   │                    S3 Gateway Endpoint                        │  │    │
│  │   └──────────────────────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Static Website Architecture                       │    │
│  │                                                                      │    │
│  │   Users → CloudFront (CDN) → S3 Bucket (Origin)                     │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Cross-Region Replication                          │    │
│  │                                                                      │    │
│  │   S3 (us-east-1) ──────────────────────────→ S3 (us-west-2)        │    │
│  │   Primary                                     DR                     │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Concepts to Remember

### VPC
- Plan CIDR blocks carefully - can't change later
- Use multiple AZs for high availability
- NAT Gateway per AZ for production
- VPC Endpoints save money and improve security

### IAM
- Roles > Users for applications
- Least privilege always
- Use conditions for extra security
- SSM Session Manager eliminates SSH needs

### S3
- Choose storage class based on access patterns
- Lifecycle policies automate cost optimization
- Versioning required for replication
- CloudFront for global distribution

## Troubleshooting Tips

### Common Issues

1. **Can't SSH to private instance**
   - Check security group allows SSH from bastion
   - Verify route table has NAT Gateway route
   - Ensure NAT Gateway is in public subnet

2. **S3 access denied**
   - Check bucket policy
   - Verify IAM role permissions
   - Ensure VPC endpoint is configured

3. **CloudFront returning 403**
   - Update bucket policy for OAC
   - Check Origin Access Control settings
   - Verify S3 bucket region

## Next Week Preview

In Week 2, you'll build on these foundations to:
- Deploy a 2-tier application on EC2
- Configure Application Load Balancer
- Set up Auto Scaling Groups
- Implement RDS PostgreSQL
- Configure Route 53 and SSL certificates

---

## Quick Reference

### AWS CLI Commands

```bash
# VPC
aws ec2 describe-vpcs
aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-xxx"

# Security Groups
aws ec2 describe-security-groups --group-ids sg-xxx

# S3
aws s3 ls
aws s3 sync . s3://bucket-name/
aws s3api get-bucket-versioning --bucket bucket-name

# IAM
aws iam list-roles
aws iam get-role --role-name RoleName

# CloudFront
aws cloudfront list-distributions
aws cloudfront create-invalidation --distribution-id xxx --paths "/*"
```

### Useful Links

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [S3 User Guide](https://docs.aws.amazon.com/s3/)
- [CloudFront Developer Guide](https://docs.aws.amazon.com/cloudfront/)

---

Ready to start? Begin with [VPC Fundamentals](./theory/01-vpc-fundamentals.md)
