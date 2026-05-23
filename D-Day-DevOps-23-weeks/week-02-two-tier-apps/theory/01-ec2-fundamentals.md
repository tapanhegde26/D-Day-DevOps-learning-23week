# Week 2: EC2 Fundamentals

## Introduction to EC2

**Elastic Compute Cloud (EC2)** provides resizable compute capacity in the cloud. It's the backbone of most AWS workloads.

## EC2 Instance Types

### Instance Type Naming Convention

```
m5.xlarge
│ │  │
│ │  └── Size (nano, micro, small, medium, large, xlarge, 2xlarge...)
│ └───── Generation (higher = newer)
└─────── Family (general purpose, compute, memory, storage, accelerated)
```

### Instance Families

| Family | Use Case | Examples |
|--------|----------|----------|
| **T** (Burstable) | Variable workloads, dev/test | t3.micro, t3.small |
| **M** (General Purpose) | Balanced compute/memory | m5.large, m6i.xlarge |
| **C** (Compute Optimized) | CPU-intensive tasks | c5.large, c6i.2xlarge |
| **R** (Memory Optimized) | In-memory databases | r5.large, r6i.xlarge |
| **I** (Storage Optimized) | High I/O workloads | i3.large, i3en.xlarge |
| **G/P** (Accelerated) | GPU workloads, ML | g4dn.xlarge, p3.2xlarge |

### Choosing the Right Instance

```
┌─────────────────────────────────────────────────────────────┐
│                  Instance Selection Guide                    │
└─────────────────────────────────────────────────────────────┘

Is this for development/testing?
├── YES → t3.micro or t3.small (burstable, cost-effective)
└── NO → What's the workload type?
         ├── Web servers, APIs → M series (balanced)
         ├── Batch processing, encoding → C series (compute)
         ├── Databases, caching → R series (memory)
         ├── Data warehousing → I series (storage)
         └── ML training/inference → G/P series (GPU)
```

## EC2 Pricing Models

| Model | Discount | Commitment | Use Case |
|-------|----------|------------|----------|
| On-Demand | 0% | None | Variable workloads, testing |
| Reserved (1yr) | ~40% | 1 year | Steady-state workloads |
| Reserved (3yr) | ~60% | 3 years | Long-term production |
| Spot | Up to 90% | None (can be interrupted) | Fault-tolerant, flexible |
| Savings Plans | Up to 72% | $/hour commitment | Flexible across instance types |

### Spot Instances Deep Dive

Spot instances use spare EC2 capacity at steep discounts but can be interrupted with 2-minute warning.

**Good for:**
- Batch processing
- CI/CD workers
- Data analysis
- Containerized workloads (ECS, EKS)

**Not good for:**
- Databases
- Stateful applications
- Single points of failure

## User Data and Metadata

### User Data (Bootstrap Scripts)

User data runs once at instance launch to configure the instance.

```bash
#!/bin/bash
# Update system
yum update -y

# Install packages
yum install -y httpd

# Start service
systemctl start httpd
systemctl enable httpd

# Create web page
echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

### Instance Metadata

Access instance information from within the instance:

```bash
# Instance ID
curl http://169.254.169.254/latest/meta-data/instance-id

# Public IP
curl http://169.254.169.254/latest/meta-data/public-ipv4

# IAM role credentials
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/role-name

# Availability Zone
curl http://169.254.169.254/latest/meta-data/placement/availability-zone
```

### IMDSv2 (Recommended)

Instance Metadata Service v2 requires session tokens for security:

```bash
# Get token
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# Use token
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

## Elastic IP Addresses

Elastic IPs are static public IPv4 addresses.

**Key Points:**
- Free when attached to running instance
- Charged when not attached (~$0.005/hour)
- Limited to 5 per region (can request increase)
- Can be moved between instances

**When to Use:**
- Need consistent public IP
- DNS records pointing to instance
- Failover scenarios

**When NOT to Use:**
- Behind load balancer (use ALB DNS)
- Auto-scaling scenarios
- Containerized workloads

## AMI (Amazon Machine Images)

AMIs are templates for EC2 instances containing:
- Operating system
- Application software
- Configuration

### AMI Types

| Type | Description |
|------|-------------|
| Amazon Linux | AWS-optimized, free, good for most workloads |
| Ubuntu | Popular Linux distribution |
| Windows Server | Microsoft Windows |
| Custom AMI | Your own pre-configured image |

### Creating Custom AMIs

```bash
# 1. Launch and configure an instance
# 2. Create AMI from instance
aws ec2 create-image \
    --instance-id i-1234567890abcdef0 \
    --name "my-app-ami-$(date +%Y%m%d)" \
    --description "My application AMI"

# 3. Use AMI for new instances or Auto Scaling
```

**Best Practice:** Create AMIs with all software pre-installed to reduce boot time.

## Key Takeaways

1. **Choose instance type based on workload** - Don't over-provision
2. **Use Spot for fault-tolerant workloads** - Save up to 90%
3. **User data for bootstrap** - Keep it simple, use configuration management for complex setups
4. **IMDSv2 for security** - Require token-based metadata access
5. **Custom AMIs** - Reduce boot time and ensure consistency

---

Continue to: [Load Balancers and Auto Scaling](./02-alb-asg.md)
