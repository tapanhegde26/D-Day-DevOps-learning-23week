# Week 2: Load Balancers and Auto Scaling

## Elastic Load Balancing (ELB)

Load balancers distribute incoming traffic across multiple targets (EC2 instances, containers, IPs).

## Types of Load Balancers

### Application Load Balancer (ALB)

**Layer 7 (HTTP/HTTPS)** - Most common for web applications.

**Features:**
- Path-based routing (`/api/*` → API servers, `/static/*` → static servers)
- Host-based routing (`api.example.com` → API, `www.example.com` → web)
- HTTP/2 and WebSocket support
- Native integration with containers (ECS, EKS)
- SSL/TLS termination
- Sticky sessions
- Authentication (Cognito, OIDC)

**Use Cases:**
- Web applications
- Microservices
- Container-based applications
- API Gateway alternative

### Network Load Balancer (NLB)

**Layer 4 (TCP/UDP)** - Ultra-high performance.

**Features:**
- Millions of requests per second
- Ultra-low latency (~100ms)
- Static IP per AZ
- Preserves source IP
- TCP, UDP, TLS protocols

**Use Cases:**
- Gaming servers
- IoT applications
- Financial applications
- Non-HTTP protocols

### Gateway Load Balancer (GWLB)

**Layer 3** - For network appliances.

**Use Cases:**
- Firewalls
- Intrusion detection systems
- Deep packet inspection

### Comparison

| Feature | ALB | NLB |
|---------|-----|-----|
| Layer | 7 (HTTP/HTTPS) | 4 (TCP/UDP) |
| Latency | ~400ms | ~100ms |
| Static IP | No (use Global Accelerator) | Yes |
| Path routing | Yes | No |
| WebSocket | Yes | Yes |
| SSL termination | Yes | Yes (TLS) |
| Source IP | X-Forwarded-For header | Preserved |

## ALB Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                 INTERNET                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Application Load Balancer                             │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                           Listeners                                     │ │
│  │                                                                         │ │
│  │   Port 443 (HTTPS)              Port 80 (HTTP)                         │ │
│  │   ├── SSL Certificate           └── Redirect to HTTPS                  │ │
│  │   └── Forward to Target Group                                          │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Listener Rules                                  │ │
│  │                                                                         │ │
│  │   IF path = /api/*     → Forward to api-target-group                   │ │
│  │   IF path = /admin/*   → Forward to admin-target-group                 │ │
│  │   Default              → Forward to web-target-group                   │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
           ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
           │ Target Group │  │ Target Group │  │ Target Group │
           │    (web)     │  │    (api)     │  │   (admin)    │
           │              │  │              │  │              │
           │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │
           │  │ EC2-1  │  │  │  │ EC2-3  │  │  │  │ EC2-5  │  │
           │  └────────┘  │  │  └────────┘  │  │  └────────┘  │
           │  ┌────────┐  │  │  ┌────────┐  │  │              │
           │  │ EC2-2  │  │  │  │ EC2-4  │  │  │              │
           │  └────────┘  │  │  └────────┘  │  │              │
           └──────────────┘  └──────────────┘  └──────────────┘
```

## Target Groups

Target groups route requests to registered targets.

### Target Types

| Type | Description | Use Case |
|------|-------------|----------|
| Instance | EC2 instance IDs | Traditional EC2 deployments |
| IP | IP addresses | ECS tasks, on-premises servers |
| Lambda | Lambda functions | Serverless backends |

### Health Checks

```yaml
Health Check Settings:
  Protocol: HTTP
  Path: /health
  Port: traffic-port
  Healthy threshold: 2
  Unhealthy threshold: 3
  Timeout: 5 seconds
  Interval: 30 seconds
  Success codes: 200-299
```

**Best Practice:** Create a dedicated `/health` endpoint that checks:
- Application is running
- Database connectivity
- Critical dependencies

## Auto Scaling Groups (ASG)

ASG automatically adjusts the number of EC2 instances based on demand.

### ASG Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Auto Scaling Group                                 │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                        Launch Template                                  │ │
│  │                                                                         │ │
│  │  - AMI ID                    - Security Groups                         │ │
│  │  - Instance Type             - Key Pair                                │ │
│  │  - User Data                 - IAM Instance Profile                    │ │
│  │  - Block Device Mapping      - Network Interfaces                      │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                        Scaling Configuration                            │ │
│  │                                                                         │ │
│  │  Minimum: 2        Desired: 4        Maximum: 10                       │ │
│  │                                                                         │ │
│  │  Availability Zones: us-east-1a, us-east-1b                            │ │
│  │  Subnets: subnet-aaa, subnet-bbb                                       │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                        Scaling Policies                                 │ │
│  │                                                                         │ │
│  │  Target Tracking: CPU Utilization = 70%                                │ │
│  │  Step Scaling: Add 2 instances when CPU > 80%                          │ │
│  │  Scheduled: Scale to 10 at 9 AM, scale to 2 at 6 PM                    │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Scaling Policies

#### 1. Target Tracking (Recommended)

Automatically adjusts capacity to maintain a target metric.

```yaml
Target Tracking Policy:
  Metric: ALBRequestCountPerTarget
  Target Value: 1000
  
# ASG automatically scales to keep ~1000 requests per instance
```

**Common Metrics:**
- `ASGAverageCPUUtilization` - Target 70%
- `ASGAverageNetworkIn` - Target bytes/second
- `ALBRequestCountPerTarget` - Target requests per instance

#### 2. Step Scaling

Add/remove specific number of instances based on thresholds.

```yaml
Step Scaling Policy:
  Metric: CPUUtilization
  
  Scale Out:
    - CPU > 70%: Add 1 instance
    - CPU > 80%: Add 2 instances
    - CPU > 90%: Add 3 instances
  
  Scale In:
    - CPU < 30%: Remove 1 instance
    - CPU < 20%: Remove 2 instances
```

#### 3. Scheduled Scaling

Scale based on predictable patterns.

```yaml
Scheduled Actions:
  - Name: ScaleUpMorning
    Schedule: "0 9 * * MON-FRI"  # 9 AM weekdays
    DesiredCapacity: 10
    
  - Name: ScaleDownEvening
    Schedule: "0 18 * * MON-FRI"  # 6 PM weekdays
    DesiredCapacity: 2
```

### Cooldown Periods

Prevent rapid scaling oscillations.

```yaml
Default Cooldown: 300 seconds

# After scaling activity, wait 5 minutes before next action
# Allows metrics to stabilize
```

### Instance Refresh

Update instances without downtime.

```yaml
Instance Refresh:
  Strategy: Rolling
  MinHealthyPercentage: 90
  InstanceWarmup: 300 seconds
  
# Replaces instances gradually, maintaining 90% capacity
```

## Connection Draining

When instances are removed, allow existing connections to complete.

```yaml
Deregistration Delay: 300 seconds

# Instance continues serving existing requests for 5 minutes
# New requests go to healthy instances
```

## SSL/TLS Termination

### ACM Certificate

```bash
# Request certificate
aws acm request-certificate \
    --domain-name example.com \
    --subject-alternative-names "*.example.com" \
    --validation-method DNS

# Certificate must be in same region as ALB
# For CloudFront, must be in us-east-1
```

### HTTPS Configuration

```yaml
ALB Listener (443):
  Protocol: HTTPS
  Port: 443
  Certificate: arn:aws:acm:region:account:certificate/xxx
  SSL Policy: ELBSecurityPolicy-TLS13-1-2-2021-06
  Default Action: Forward to target group

ALB Listener (80):
  Protocol: HTTP
  Port: 80
  Default Action: Redirect to HTTPS (301)
```

## Key Takeaways

1. **ALB for HTTP/HTTPS** - Path routing, host routing, container integration
2. **NLB for TCP/UDP** - Ultra-low latency, static IPs
3. **Target Tracking** - Simplest and most effective scaling policy
4. **Health checks are critical** - Unhealthy instances get no traffic
5. **Connection draining** - Graceful instance removal
6. **Multi-AZ** - Always deploy across multiple AZs

---

Continue to: [RDS and Database Fundamentals](./03-rds-fundamentals.md)
