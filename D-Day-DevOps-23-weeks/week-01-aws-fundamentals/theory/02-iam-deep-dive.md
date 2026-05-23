# Week 1: IAM Deep Dive

## Introduction to IAM

**Identity and Access Management (IAM)** is the foundation of AWS security. It controls WHO can do WHAT on WHICH resources.

### The IAM Equation

```
WHO (Principal) + WHAT (Action) + WHICH (Resource) + WHEN (Condition) = Access Decision
```

---

## IAM Principals

### 1. IAM Users

Individual identities for people or applications.

**Best Practices:**
- One user per person (never share credentials)
- Use groups for permission management
- Enable MFA for all human users
- Avoid using root account for daily tasks

**When to Use:**
- Human access to AWS Console
- Long-term programmatic access (though roles are preferred)

### 2. IAM Groups

Collections of users with shared permissions.

**Example Structure:**
```
Groups:
├── Developers
│   ├── dev-alice
│   └── dev-bob
├── DevOps
│   ├── ops-charlie
│   └── ops-diana
├── ReadOnly
│   └── auditor-eve
└── Admins
    └── admin-frank
```

**Best Practice:** Never attach policies directly to users - always use groups.

### 3. IAM Roles

Temporary credentials for AWS services, applications, or federated users.

**Key Characteristics:**
- No long-term credentials
- Assumed by trusted entities
- Temporary security credentials (STS)
- Can be assumed cross-account

**Common Role Types:**

| Role Type | Use Case |
|-----------|----------|
| EC2 Instance Role | Applications on EC2 accessing AWS services |
| Lambda Execution Role | Lambda functions accessing AWS resources |
| ECS Task Role | Containers accessing AWS services |
| Cross-Account Role | Access from another AWS account |
| Service-Linked Role | AWS services managing resources on your behalf |

---

## IAM Policies

Policies are JSON documents that define permissions.

### Policy Structure

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DescriptiveStatementId",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::my-bucket/*"
            ],
            "Condition": {
                "StringEquals": {
                    "s3:x-amz-acl": "bucket-owner-full-control"
                }
            }
        }
    ]
}
```

### Policy Elements

| Element | Description | Required |
|---------|-------------|----------|
| Version | Policy language version (always use "2012-10-17") | Yes |
| Statement | Array of permission statements | Yes |
| Sid | Statement identifier (optional but recommended) | No |
| Effect | Allow or Deny | Yes |
| Action | AWS service actions | Yes |
| Resource | ARNs of resources | Yes* |
| Condition | When the policy applies | No |

### Policy Types

#### 1. AWS Managed Policies
Pre-built by AWS, maintained automatically.

```
Examples:
- AmazonS3ReadOnlyAccess
- AmazonEC2FullAccess
- PowerUserAccess
- ViewOnlyAccess
```

**Pros:** Easy to use, automatically updated
**Cons:** Often too permissive for production

#### 2. Customer Managed Policies
Created and managed by you.

**Best Practice:** Create custom policies following least privilege.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowS3BucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::myapp-prod-uploads/*"
        },
        {
            "Sid": "AllowS3BucketList",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::myapp-prod-uploads"
        }
    ]
}
```

#### 3. Inline Policies
Embedded directly in a user, group, or role.

**When to Use:**
- One-off permissions that shouldn't be reused
- Strict 1:1 relationship between policy and principal
- Policy should be deleted when principal is deleted

**Generally Avoid:** Harder to manage and audit at scale.

---

## IAM Roles Deep Dive

### EC2 Instance Profiles

An instance profile is a container for an IAM role that you can use to pass role information to an EC2 instance.

```
┌─────────────────────────────────────────────────────────────┐
│                        EC2 Instance                          │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                   Instance Profile                      │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │                    IAM Role                       │  │ │
│  │  │                                                   │  │ │
│  │  │  Trust Policy:                                    │  │ │
│  │  │  - EC2 service can assume this role              │  │ │
│  │  │                                                   │  │ │
│  │  │  Permission Policy:                               │  │ │
│  │  │  - s3:GetObject on specific bucket               │  │ │
│  │  │  - secretsmanager:GetSecretValue                 │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Application uses instance metadata to get credentials:      │
│  curl http://169.254.169.254/latest/meta-data/iam/...       │
│                                                              │
│  AWS SDK automatically uses these credentials               │
└─────────────────────────────────────────────────────────────┘
```

### Trust Policies

Trust policies define WHO can assume a role.

**EC2 Trust Policy:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

**Lambda Trust Policy:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "lambda.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

**Cross-Account Trust Policy:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:root"
            },
            "Action": "sts:AssumeRole",
            "Condition": {
                "StringEquals": {
                    "sts:ExternalId": "unique-external-id"
                }
            }
        }
    ]
}
```

### ECS Task Roles vs Execution Roles

This is a common point of confusion:

```
┌─────────────────────────────────────────────────────────────┐
│                       ECS Task                               │
│                                                              │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Task Execution Role                                      ││
│  │ (Used by ECS agent)                                      ││
│  │                                                          ││
│  │ Permissions:                                             ││
│  │ - Pull images from ECR                                   ││
│  │ - Write logs to CloudWatch                               ││
│  │ - Retrieve secrets from Secrets Manager                  ││
│  │   (to inject as environment variables)                   ││
│  └─────────────────────────────────────────────────────────┘│
│                                                              │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Task Role                                                ││
│  │ (Used by your application code)                          ││
│  │                                                          ││
│  │ Permissions:                                             ││
│  │ - S3 access for file uploads                             ││
│  │ - DynamoDB access for data                               ││
│  │ - SQS access for message queues                          ││
│  │ - Any AWS service your app needs                         ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

**Task Execution Role** - What ECS needs to run your task
**Task Role** - What your application needs to do its job

---

## Policy Evaluation Logic

When a request is made, AWS evaluates policies in this order:

```
1. Explicit Deny?
   └── YES → DENY (stop here)
   └── NO → Continue

2. Organization SCPs Allow?
   └── NO → DENY (stop here)
   └── YES → Continue

3. Resource-based Policy Allow?
   └── YES → ALLOW (for some services)
   └── NO → Continue

4. Identity-based Policy Allow?
   └── NO → DENY
   └── YES → Continue

5. Permissions Boundary Allow?
   └── NO → DENY
   └── YES → Continue

6. Session Policy Allow? (if applicable)
   └── NO → DENY
   └── YES → ALLOW
```

**Key Principle:** Explicit DENY always wins.

---

## Least Privilege in Practice

### Anti-Pattern: Overly Permissive

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
```

**Never do this in production!**

### Better: Service-Specific Full Access

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": "*"
        }
    ]
}
```

**Still too permissive for most use cases.**

### Best: Specific Actions on Specific Resources

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowUploadToSpecificBucket",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::myapp-uploads/*"
        }
    ]
}
```

### Production Example: Application Role

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "S3Access",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::myapp-prod-uploads/*",
                "arn:aws:s3:::myapp-prod-assets/*"
            ]
        },
        {
            "Sid": "SecretsAccess",
            "Effect": "Allow",
            "Action": "secretsmanager:GetSecretValue",
            "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/prod/*"
        },
        {
            "Sid": "SQSAccess",
            "Effect": "Allow",
            "Action": [
                "sqs:SendMessage",
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage"
            ],
            "Resource": "arn:aws:sqs:us-east-1:123456789012:myapp-prod-queue"
        },
        {
            "Sid": "CloudWatchLogs",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:us-east-1:123456789012:log-group:/myapp/prod:*"
        }
    ]
}
```

---

## IAM Conditions

Conditions add extra constraints to policies.

### Common Condition Keys

```json
{
    "Condition": {
        "IpAddress": {
            "aws:SourceIp": "203.0.113.0/24"
        }
    }
}
```

```json
{
    "Condition": {
        "Bool": {
            "aws:MultiFactorAuthPresent": "true"
        }
    }
}
```

```json
{
    "Condition": {
        "StringEquals": {
            "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
    }
}
```

### Production Example: Require MFA for Sensitive Actions

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowAllActionsWithMFA",
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "aws:MultiFactorAuthPresent": "true"
                }
            }
        },
        {
            "Sid": "AllowBasicActionsWithoutMFA",
            "Effect": "Allow",
            "Action": [
                "iam:GetAccountPasswordPolicy",
                "iam:ListMFADevices",
                "iam:ListVirtualMFADevices"
            ],
            "Resource": "*"
        }
    ]
}
```

---

## SSM Session Manager (Alternative to SSH)

AWS Systems Manager Session Manager provides secure shell access without:
- Opening SSH ports (port 22)
- Managing SSH keys
- Using bastion hosts
- Assigning public IPs

### How It Works

```
┌─────────────────┐         ┌─────────────────┐
│   Your Laptop   │         │   AWS Console   │
│                 │         │   or CLI        │
└────────┬────────┘         └────────┬────────┘
         │                           │
         │    HTTPS (port 443)       │
         └───────────┬───────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │   SSM Service         │
         │   (AWS Managed)       │
         └───────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │   EC2 Instance        │
         │   (Private Subnet)    │
         │                       │
         │   SSM Agent running   │
         │   (pre-installed on   │
         │    Amazon Linux 2)    │
         └───────────────────────┘
```

### Requirements

1. **SSM Agent** installed and running on EC2
2. **IAM Role** with SSM permissions attached to EC2
3. **Network connectivity** to SSM endpoints (via NAT or VPC Endpoint)

### IAM Policy for SSM Access

**EC2 Instance Role:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ssm:UpdateInstanceInformation",
                "ssmmessages:CreateControlChannel",
                "ssmmessages:CreateDataChannel",
                "ssmmessages:OpenControlChannel",
                "ssmmessages:OpenDataChannel"
            ],
            "Resource": "*"
        }
    ]
}
```

Or use the managed policy: `AmazonSSMManagedInstanceCore`

**User Policy to Start Sessions:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ssm:StartSession",
            "Resource": [
                "arn:aws:ec2:*:*:instance/*",
                "arn:aws:ssm:*:*:document/AWS-StartSSHSession"
            ]
        }
    ]
}
```

---

## IAM Best Practices Summary

1. **Never use root account** for daily tasks
2. **Enable MFA** for all human users
3. **Use roles** instead of long-term access keys
4. **Apply least privilege** - start with minimum permissions
5. **Use groups** for managing user permissions
6. **Rotate credentials** regularly
7. **Use IAM Access Analyzer** to identify unused permissions
8. **Tag resources** for cost allocation and access control
9. **Use conditions** to add extra security constraints
10. **Audit regularly** with CloudTrail and IAM Access Analyzer

---

## Key Takeaways

1. **Roles > Users** for applications and services
2. **Trust policies** define who can assume a role
3. **Permission policies** define what the role can do
4. **Explicit Deny** always wins in policy evaluation
5. **Instance Profiles** are containers for EC2 roles
6. **Task Role vs Execution Role** - know the difference for ECS
7. **SSM Session Manager** eliminates need for SSH/bastion hosts

---

## Next Steps

Continue to: [Theory 03 - S3 and Storage](./03-s3-storage.md)
