# Week 2: RDS and Database Fundamentals

## Introduction to Amazon RDS

**Relational Database Service (RDS)** is a managed database service that handles routine database tasks.

### What RDS Manages For You

| You Manage | AWS Manages |
|------------|-------------|
| Schema design | Hardware provisioning |
| Query optimization | OS patching |
| Application code | Database patching |
| Security groups | Backups |
| Parameter groups | High availability |
| | Scaling |
| | Monitoring |

## Supported Database Engines

| Engine | Use Case |
|--------|----------|
| **PostgreSQL** | Complex queries, JSON support, extensions |
| **MySQL** | Web applications, WordPress, general purpose |
| **MariaDB** | MySQL-compatible, open source |
| **Oracle** | Enterprise applications, legacy systems |
| **SQL Server** | Microsoft ecosystem, .NET applications |
| **Aurora** | AWS-native, MySQL/PostgreSQL compatible, high performance |

## RDS Instance Classes

```
db.m5.large
│  │  │
│  │  └── Size
│  └───── Generation
└─────── Family (m=general, r=memory, t=burstable)
```

### Common Instance Classes

| Class | vCPU | Memory | Use Case |
|-------|------|--------|----------|
| db.t3.micro | 2 | 1 GB | Dev/test, free tier |
| db.t3.small | 2 | 2 GB | Small workloads |
| db.m5.large | 2 | 8 GB | Production, general |
| db.r5.large | 2 | 16 GB | Memory-intensive |
| db.r5.xlarge | 4 | 32 GB | Large databases |

## Storage Options

### Storage Types

| Type | IOPS | Use Case |
|------|------|----------|
| gp2 (General Purpose SSD) | 3 IOPS/GB, burst to 3,000 | Most workloads |
| gp3 (General Purpose SSD) | Baseline 3,000 IOPS, configurable | Cost-effective |
| io1/io2 (Provisioned IOPS) | Up to 256,000 IOPS | High-performance |
| Magnetic | 100 IOPS | Legacy, avoid |

### Storage Auto Scaling

```yaml
Storage Auto Scaling:
  Enabled: true
  Maximum Storage: 1000 GB
  
# Automatically increases storage when:
# - Free storage < 10% of allocated
# - Low storage lasts 5+ minutes
# - 6+ hours since last modification
```

## Multi-AZ Deployments

Multi-AZ provides high availability through synchronous replication.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Multi-AZ RDS                                    │
│                                                                              │
│  ┌─────────────────────────────┐    ┌─────────────────────────────┐        │
│  │     Availability Zone A      │    │     Availability Zone B      │        │
│  │                              │    │                              │        │
│  │  ┌────────────────────────┐ │    │ ┌────────────────────────┐  │        │
│  │  │    Primary Instance    │ │    │ │    Standby Instance    │  │        │
│  │  │                        │ │    │ │                        │  │        │
│  │  │  - Handles all traffic │ │    │ │  - No direct access    │  │        │
│  │  │  - Synchronous writes  │─┼────┼─│  - Receives replicated │  │        │
│  │  │                        │ │    │ │    data                │  │        │
│  │  └────────────────────────┘ │    │ └────────────────────────┘  │        │
│  │                              │    │                              │        │
│  │  ┌────────────────────────┐ │    │ ┌────────────────────────┐  │        │
│  │  │    EBS Volume          │ │    │ │    EBS Volume          │  │        │
│  │  └────────────────────────┘ │    │ └────────────────────────┘  │        │
│  └─────────────────────────────┘    └─────────────────────────────┘        │
│                                                                              │
│  Automatic Failover:                                                         │
│  - Primary fails → Standby promoted (60-120 seconds)                        │
│  - DNS endpoint updated automatically                                        │
│  - Application reconnects to same endpoint                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Failover Triggers

- Primary instance failure
- AZ failure
- Instance type change
- Manual failover (for testing)
- OS patching

## Read Replicas

Read replicas provide read scaling through asynchronous replication.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Read Replicas                                     │
│                                                                              │
│                    ┌────────────────────────┐                               │
│                    │    Primary Instance    │                               │
│                    │                        │                               │
│                    │  Writes + Reads        │                               │
│                    └───────────┬────────────┘                               │
│                                │                                             │
│              Asynchronous Replication (lag possible)                         │
│                                │                                             │
│         ┌──────────────────────┼──────────────────────┐                     │
│         ▼                      ▼                      ▼                     │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐              │
│  │ Read Replica │      │ Read Replica │      │ Read Replica │              │
│  │   (AZ-a)     │      │   (AZ-b)     │      │ (us-west-2)  │              │
│  │              │      │              │      │              │              │
│  │  Reads only  │      │  Reads only  │      │  Cross-region│              │
│  └──────────────┘      └──────────────┘      └──────────────┘              │
│                                                                              │
│  Use Cases:                                                                  │
│  - Read-heavy workloads (reporting, analytics)                              │
│  - Geographic distribution                                                   │
│  - Disaster recovery (cross-region)                                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Multi-AZ vs Read Replicas

| Feature | Multi-AZ | Read Replicas |
|---------|----------|---------------|
| Purpose | High availability | Read scaling |
| Replication | Synchronous | Asynchronous |
| Readable | No (standby only) | Yes |
| Failover | Automatic | Manual promotion |
| Cross-region | No | Yes |
| Cost | 2x instance cost | Per replica |

## Backups and Recovery

### Automated Backups

```yaml
Backup Configuration:
  Retention Period: 7 days (max 35)
  Backup Window: 03:00-04:00 UTC
  
# Creates daily snapshots + transaction logs
# Point-in-time recovery to any second within retention
```

### Manual Snapshots

```bash
# Create snapshot
aws rds create-db-snapshot \
    --db-instance-identifier mydb \
    --db-snapshot-identifier mydb-snapshot-$(date +%Y%m%d)

# Snapshots persist until manually deleted
# Can copy across regions for DR
```

### Point-in-Time Recovery

```bash
# Restore to specific time
aws rds restore-db-instance-to-point-in-time \
    --source-db-instance-identifier mydb \
    --target-db-instance-identifier mydb-restored \
    --restore-time 2024-01-15T10:30:00Z
```

## Security

### Network Security

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RDS Security Layers                                │
│                                                                              │
│  1. VPC Isolation                                                            │
│     └── RDS in private subnets (no public access)                           │
│                                                                              │
│  2. Security Groups                                                          │
│     └── Allow port 5432 from app security group only                        │
│                                                                              │
│  3. DB Subnet Group                                                          │
│     └── Defines which subnets RDS can use                                   │
│                                                                              │
│  4. Encryption                                                               │
│     ├── At rest: KMS encryption                                             │
│     └── In transit: SSL/TLS                                                 │
│                                                                              │
│  5. IAM Authentication (optional)                                            │
│     └── Use IAM roles instead of passwords                                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Encryption at Rest

```yaml
Encryption:
  Enabled: true
  KMS Key: aws/rds (default) or custom CMK
  
# Must be enabled at creation
# Cannot enable on existing unencrypted instance
# Snapshots inherit encryption
```

### SSL/TLS Connections

```python
# Python example with SSL
import psycopg2

conn = psycopg2.connect(
    host="mydb.xxx.us-east-1.rds.amazonaws.com",
    database="myapp",
    user="admin",
    password="xxx",
    sslmode="require",
    sslrootcert="/path/to/rds-ca-cert.pem"
)
```

## Parameter Groups

Parameter groups control database engine configuration.

```yaml
# PostgreSQL example parameters
Parameter Group:
  max_connections: 200
  shared_buffers: 256MB
  work_mem: 16MB
  maintenance_work_mem: 128MB
  effective_cache_size: 768MB
  log_statement: all
  log_min_duration_statement: 1000  # Log queries > 1 second
```

## Monitoring

### CloudWatch Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| CPUUtilization | CPU usage | > 80% |
| FreeableMemory | Available RAM | < 100 MB |
| FreeStorageSpace | Available disk | < 10% |
| DatabaseConnections | Active connections | > 80% of max |
| ReadLatency | Read operation time | > 20 ms |
| WriteLatency | Write operation time | > 20 ms |

### Enhanced Monitoring

```yaml
Enhanced Monitoring:
  Enabled: true
  Granularity: 60 seconds
  
# Provides OS-level metrics:
# - Process list
# - Memory breakdown
# - File system usage
# - Network statistics
```

### Performance Insights

```yaml
Performance Insights:
  Enabled: true
  Retention: 7 days (free) or 2 years (paid)
  
# Identifies:
# - Top SQL queries
# - Wait events
# - Database load
# - Query execution plans
```

## Cost Optimization

### Right-Sizing

```bash
# Check CPU utilization over time
aws cloudwatch get-metric-statistics \
    --namespace AWS/RDS \
    --metric-name CPUUtilization \
    --dimensions Name=DBInstanceIdentifier,Value=mydb \
    --start-time 2024-01-01T00:00:00Z \
    --end-time 2024-01-08T00:00:00Z \
    --period 3600 \
    --statistics Average

# If consistently < 20%, consider smaller instance
```

### Reserved Instances

| Term | Payment | Discount |
|------|---------|----------|
| 1 year, no upfront | Monthly | ~20% |
| 1 year, partial upfront | Upfront + monthly | ~30% |
| 1 year, all upfront | Upfront only | ~35% |
| 3 year, all upfront | Upfront only | ~55% |

## Key Takeaways

1. **Multi-AZ for HA** - Automatic failover, synchronous replication
2. **Read Replicas for scaling** - Offload read traffic, cross-region DR
3. **Private subnets only** - Never expose RDS to internet
4. **Enable encryption** - At rest and in transit
5. **Automated backups** - Enable with appropriate retention
6. **Monitor actively** - CPU, memory, connections, latency
7. **Right-size instances** - Don't over-provision

---

Continue to: [Lab 1 - Flask App on EC2](../labs/lab-01-flask-ec2.md)
