# Week 3: Amazon ECS Architecture

## Introduction to Amazon ECS

**Amazon Elastic Container Service (ECS)** is a fully managed container orchestration service that makes it easy to deploy, manage, and scale containerized applications on AWS.

### Why ECS in Production?

- **AWS Native**: Deep integration with IAM, CloudWatch, ALB, Secrets Manager
- **No Control Plane Management**: AWS manages the orchestration layer
- **Cost Effective**: Pay only for the compute resources you use
- **Flexible**: Choose between Fargate (serverless) or EC2 (self-managed)
- **Security**: Fine-grained IAM roles, VPC integration, secrets management

---

## ECS Architecture Overview

```
+-------------------------------------------------------------------------+
|                         ECS ARCHITECTURE                                 |
+-------------------------------------------------------------------------+
|                                                                          |
|  +------------------------------------------------------------------+   |
|  |                        ECS CLUSTER                                |   |
|  |                                                                   |   |
|  |  +-------------------+        +-------------------+               |   |
|  |  |    ECS SERVICE    |        |    ECS SERVICE    |               |   |
|  |  |   (web-service)   |        |  (worker-service) |               |   |
|  |  +-------------------+        +-------------------+               |   |
|  |          |                            |                           |   |
|  |          v                            v                           |   |
|  |  +-------------+  +-------------+  +-------------+                |   |
|  |  |    TASK     |  |    TASK     |  |    TASK     |                |   |
|  |  | (container) |  | (container) |  | (container) |                |   |
|  |  +-------------+  +-------------+  +-------------+                |   |
|  |                                                                   |   |
|  +------------------------------------------------------------------+   |
|                              |                                          |
|                              v                                          |
|  +------------------------------------------------------------------+   |
|  |                    CAPACITY PROVIDERS                             |   |
|  |                                                                   |   |
|  |    +------------------+          +------------------+             |   |
|  |    |     FARGATE      |          |       EC2        |             |   |
|  |    |   (Serverless)   |          |  (Self-managed)  |             |   |
|  |    +------------------+          +------------------+             |   |
|  |                                                                   |   |
|  +------------------------------------------------------------------+   |
|                                                                          |
+-------------------------------------------------------------------------+
```

---

## Core ECS Components

### 1. Cluster

A **cluster** is a logical grouping of tasks and services. It's the top-level resource in ECS.

```bash
# Create a cluster
aws ecs create-cluster \
    --cluster-name production-cluster \
    --capacity-providers FARGATE FARGATE_SPOT \
    --default-capacity-provider-strategy \
        capacityProvider=FARGATE,weight=1,base=1 \
        capacityProvider=FARGATE_SPOT,weight=4

# List clusters
aws ecs list-clusters

# Describe cluster
aws ecs describe-clusters --clusters production-cluster
```

### 2. Task Definition

A **task definition** is a blueprint for your application. It describes:
- Container images to use
- CPU and memory requirements
- Networking mode
- IAM roles
- Logging configuration
- Environment variables

```json
{
    "family": "flask-app",
    "networkMode": "awsvpc",
    "requiresCompatibilities": ["FARGATE"],
    "cpu": "256",
    "memory": "512",
    "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
    "taskRoleArn": "arn:aws:iam::123456789012:role/ecsTaskRole",
    "containerDefinitions": [
        {
            "name": "flask-app",
            "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/flask-app:1.0",
            "essential": true,
            "portMappings": [
                {
                    "containerPort": 5000,
                    "protocol": "tcp"
                }
            ],
            "environment": [
                {
                    "name": "ENVIRONMENT",
                    "value": "production"
                }
            ],
            "secrets": [
                {
                    "name": "DATABASE_URL",
                    "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/db-url"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/flask-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "ecs"
                }
            },
            "healthCheck": {
                "command": ["CMD-SHELL", "curl -f http://localhost:5000/health || exit 1"],
                "interval": 30,
                "timeout": 5,
                "retries": 3,
                "startPeriod": 60
            }
        }
    ]
}
```

### 3. Task

A **task** is a running instance of a task definition. It's the actual container(s) running your application.

```bash
# Run a standalone task
aws ecs run-task \
    --cluster production-cluster \
    --task-definition flask-app:1 \
    --launch-type FARGATE \
    --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx],securityGroups=[sg-xxx],assignPublicIp=DISABLED}"

# List tasks
aws ecs list-tasks --cluster production-cluster

# Describe task
aws ecs describe-tasks \
    --cluster production-cluster \
    --tasks arn:aws:ecs:us-east-1:123456789012:task/production-cluster/abc123

# Stop a task
aws ecs stop-task \
    --cluster production-cluster \
    --task arn:aws:ecs:us-east-1:123456789012:task/production-cluster/abc123
```

### 4. Service

A **service** maintains a desired count of tasks and integrates with load balancers for traffic distribution.

```bash
# Create a service
aws ecs create-service \
    --cluster production-cluster \
    --service-name flask-service \
    --task-definition flask-app:1 \
    --desired-count 3 \
    --launch-type FARGATE \
    --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx,subnet-yyy],securityGroups=[sg-xxx],assignPublicIp=DISABLED}" \
    --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/flask-tg/xxx,containerName=flask-app,containerPort=5000" \
    --health-check-grace-period-seconds 60

# Update service (deploy new version)
aws ecs update-service \
    --cluster production-cluster \
    --service flask-service \
    --task-definition flask-app:2 \
    --force-new-deployment

# Scale service
aws ecs update-service \
    --cluster production-cluster \
    --service flask-service \
    --desired-count 5

# Delete service
aws ecs update-service --cluster production-cluster --service flask-service --desired-count 0
aws ecs delete-service --cluster production-cluster --service flask-service
```

---

## Fargate vs EC2 Launch Types

```
+-------------------------------------------------------------------------+
|                    FARGATE vs EC2 COMPARISON                             |
+-------------------------------------------------------------------------+
|                                                                          |
|   FARGATE (Serverless)              EC2 (Self-Managed)                  |
|   +---------------------------+     +---------------------------+        |
|   |                           |     |                           |        |
|   |  - No servers to manage   |     |  - Full control over      |        |
|   |  - Pay per task           |     |    instances              |        |
|   |  - Auto-scaling built-in  |     |  - Can use Spot/Reserved  |        |
|   |  - Faster to start        |     |  - GPU support            |        |
|   |  - Limited customization  |     |  - Custom AMIs            |        |
|   |  - Higher per-unit cost   |     |  - Lower per-unit cost    |        |
|   |                           |     |  - More operational work  |        |
|   +---------------------------+     +---------------------------+        |
|                                                                          |
|   Best for:                         Best for:                            |
|   - Variable workloads              - Predictable workloads              |
|   - Quick deployments               - Cost optimization                  |
|   - Small teams                     - Special requirements (GPU)         |
|   - Microservices                   - Large scale deployments            |
|                                                                          |
+-------------------------------------------------------------------------+
```

### Fargate Pricing Considerations

| Resource | Fargate | EC2 (m5.large) |
|----------|---------|----------------|
| vCPU/hour | ~$0.04 | ~$0.01 (on-demand) |
| Memory GB/hour | ~$0.004 | Included |
| Best for | Variable, unpredictable | Steady, predictable |

### Fargate Spot

Save up to 70% on Fargate costs for fault-tolerant workloads:

```bash
aws ecs create-service \
    --cluster production-cluster \
    --service-name batch-processor \
    --task-definition batch-job:1 \
    --desired-count 10 \
    --capacity-provider-strategy \
        capacityProvider=FARGATE_SPOT,weight=4 \
        capacityProvider=FARGATE,weight=1,base=2
```

---

## IAM Roles: Task Role vs Execution Role

This is a critical distinction that's often confused:

```
+-------------------------------------------------------------------------+
|                    ECS IAM ROLES                                         |
+-------------------------------------------------------------------------+
|                                                                          |
|   +---------------------------+     +---------------------------+        |
|   |   TASK EXECUTION ROLE     |     |      TASK ROLE            |        |
|   +---------------------------+     +---------------------------+        |
|   |                           |     |                           |        |
|   |  WHO: ECS Agent           |     |  WHO: Your Application    |        |
|   |                           |     |                           |        |
|   |  WHEN: Before container   |     |  WHEN: While container    |        |
|   |        starts             |     |        is running         |        |
|   |                           |     |                           |        |
|   |  PERMISSIONS:             |     |  PERMISSIONS:             |        |
|   |  - Pull images from ECR   |     |  - Access S3 buckets      |        |
|   |  - Get secrets from       |     |  - Call DynamoDB          |        |
|   |    Secrets Manager        |     |  - Publish to SNS/SQS     |        |
|   |  - Write to CloudWatch    |     |  - Any AWS API your       |        |
|   |    Logs                   |     |    app needs              |        |
|   |                           |     |                           |        |
|   +---------------------------+     +---------------------------+        |
|                                                                          |
+-------------------------------------------------------------------------+
```

### Task Execution Role

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecr:GetAuthorizationToken",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:us-east-1:123456789012:log-group:/ecs/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/*"
        }
    ]
}
```

### Task Role

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::my-app-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem",
                "dynamodb:PutItem",
                "dynamodb:Query"
            ],
            "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/my-table"
        },
        {
            "Effect": "Allow",
            "Action": [
                "sqs:SendMessage",
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage"
            ],
            "Resource": "arn:aws:sqs:us-east-1:123456789012:my-queue"
        }
    ]
}
```

---

## Secrets Manager Integration

Never hardcode secrets! Use AWS Secrets Manager with ECS:

### Creating Secrets

```bash
# Create a secret
aws secretsmanager create-secret \
    --name prod/flask-app/database \
    --description "Production database credentials" \
    --secret-string '{"username":"admin","password":"supersecret","host":"db.example.com","port":"5432","dbname":"myapp"}'

# Or create from file
aws secretsmanager create-secret \
    --name prod/flask-app/database \
    --secret-string file://secrets.json
```

### Referencing Secrets in Task Definition

```json
{
    "containerDefinitions": [
        {
            "name": "flask-app",
            "secrets": [
                {
                    "name": "DATABASE_URL",
                    "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/flask-app/database:DATABASE_URL::"
                },
                {
                    "name": "DB_PASSWORD",
                    "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/flask-app/database:password::"
                }
            ]
        }
    ]
}
```

### Secret Reference Format

```
arn:aws:secretsmanager:region:account-id:secret:secret-name:json-key:version-stage:version-id
```

| Component | Description | Example |
|-----------|-------------|---------|
| secret-name | Name of the secret | prod/flask-app/database |
| json-key | Key within JSON secret | password |
| version-stage | AWSCURRENT or AWSPREVIOUS | (empty = AWSCURRENT) |
| version-id | Specific version | (empty = latest) |

---

## ECS Networking

### awsvpc Network Mode (Required for Fargate)

```
+-------------------------------------------------------------------------+
|                    ECS NETWORKING (awsvpc mode)                          |
+-------------------------------------------------------------------------+
|                                                                          |
|   VPC: 10.0.0.0/16                                                      |
|   +------------------------------------------------------------------+  |
|   |                                                                   |  |
|   |   Public Subnet (10.0.1.0/24)                                    |  |
|   |   +---------------------------+                                   |  |
|   |   |   Application Load        |                                   |  |
|   |   |   Balancer                |                                   |  |
|   |   |   (Internet-facing)       |                                   |  |
|   |   +---------------------------+                                   |  |
|   |               |                                                   |  |
|   |               v                                                   |  |
|   |   Private Subnet (10.0.10.0/24)                                  |  |
|   |   +-------------+  +-------------+  +-------------+              |  |
|   |   |   Task      |  |   Task      |  |   Task      |              |  |
|   |   | 10.0.10.15  |  | 10.0.10.16  |  | 10.0.10.17  |              |  |
|   |   |   ENI       |  |   ENI       |  |   ENI       |              |  |
|   |   +-------------+  +-------------+  +-------------+              |  |
|   |                                                                   |  |
|   |   Each task gets its own ENI (Elastic Network Interface)         |  |
|   |   with a private IP from the subnet                              |  |
|   |                                                                   |  |
|   +------------------------------------------------------------------+  |
|                                                                          |
+-------------------------------------------------------------------------+
```

### Security Groups for ECS

```bash
# Create security group for ALB
aws ec2 create-security-group \
    --group-name alb-sg \
    --description "ALB security group" \
    --vpc-id vpc-xxx

aws ec2 authorize-security-group-ingress \
    --group-id sg-alb \
    --protocol tcp \
    --port 443 \
    --cidr 0.0.0.0/0

# Create security group for ECS tasks
aws ec2 create-security-group \
    --group-name ecs-tasks-sg \
    --description "ECS tasks security group" \
    --vpc-id vpc-xxx

# Allow traffic only from ALB
aws ec2 authorize-security-group-ingress \
    --group-id sg-ecs-tasks \
    --protocol tcp \
    --port 5000 \
    --source-group sg-alb
```

---

## Service Discovery

ECS integrates with AWS Cloud Map for service discovery:

```bash
# Create a private DNS namespace
aws servicediscovery create-private-dns-namespace \
    --name myapp.local \
    --vpc vpc-xxx

# Create service with service discovery
aws ecs create-service \
    --cluster production-cluster \
    --service-name api-service \
    --task-definition api:1 \
    --desired-count 3 \
    --launch-type FARGATE \
    --service-registries "registryArn=arn:aws:servicediscovery:us-east-1:123456789012:service/srv-xxx" \
    --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx],securityGroups=[sg-xxx]}"
```

Now services can discover each other using DNS:
- `api-service.myapp.local` resolves to task IPs

---

## Auto Scaling

### Target Tracking Scaling

```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
    --service-namespace ecs \
    --resource-id service/production-cluster/flask-service \
    --scalable-dimension ecs:service:DesiredCount \
    --min-capacity 2 \
    --max-capacity 10

# Create scaling policy (CPU-based)
aws application-autoscaling put-scaling-policy \
    --service-namespace ecs \
    --resource-id service/production-cluster/flask-service \
    --scalable-dimension ecs:service:DesiredCount \
    --policy-name cpu-scaling \
    --policy-type TargetTrackingScaling \
    --target-tracking-scaling-policy-configuration '{
        "TargetValue": 70.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
        },
        "ScaleOutCooldown": 60,
        "ScaleInCooldown": 120
    }'

# Create scaling policy (Request count per target)
aws application-autoscaling put-scaling-policy \
    --service-namespace ecs \
    --resource-id service/production-cluster/flask-service \
    --scalable-dimension ecs:service:DesiredCount \
    --policy-name request-scaling \
    --policy-type TargetTrackingScaling \
    --target-tracking-scaling-policy-configuration '{
        "TargetValue": 1000.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ALBRequestCountPerTarget",
            "ResourceLabel": "app/my-alb/xxx/targetgroup/my-tg/yyy"
        }
    }'
```

---

## CloudWatch Logging

### Log Configuration in Task Definition

```json
{
    "containerDefinitions": [
        {
            "name": "flask-app",
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/flask-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "ecs",
                    "awslogs-create-group": "true"
                }
            }
        }
    ]
}
```

### Create Log Group with Retention

```bash
# Create log group
aws logs create-log-group --log-group-name /ecs/flask-app

# Set retention policy
aws logs put-retention-policy \
    --log-group-name /ecs/flask-app \
    --retention-in-days 30

# View logs
aws logs tail /ecs/flask-app --follow

# Filter logs
aws logs filter-log-events \
    --log-group-name /ecs/flask-app \
    --filter-pattern "ERROR"
```

---

## Deployment Strategies

### Rolling Update (Default)

```json
{
    "deploymentConfiguration": {
        "maximumPercent": 200,
        "minimumHealthyPercent": 100
    }
}
```

- Gradually replaces old tasks with new ones
- Zero downtime
- Rollback by deploying previous version

### Blue/Green Deployment (with CodeDeploy)

```
+-------------------------------------------------------------------------+
|                    BLUE/GREEN DEPLOYMENT                                 |
+-------------------------------------------------------------------------+
|                                                                          |
|   Step 1: Blue (current) serving traffic                                |
|   +---------------------------+                                          |
|   |   ALB                     |                                          |
|   |   Production Listener     |                                          |
|   |   :443                    |                                          |
|   +---------------------------+                                          |
|               |                                                          |
|               v                                                          |
|   +---------------------------+     +---------------------------+        |
|   |   Blue Target Group       |     |   Green Target Group      |        |
|   |   (v1.0 tasks)            |     |   (empty)                 |        |
|   |   ACTIVE                  |     |   STANDBY                 |        |
|   +---------------------------+     +---------------------------+        |
|                                                                          |
|   Step 2: Deploy v2.0 to Green                                          |
|   +---------------------------+     +---------------------------+        |
|   |   Blue Target Group       |     |   Green Target Group      |        |
|   |   (v1.0 tasks)            |     |   (v2.0 tasks)            |        |
|   |   ACTIVE                  |     |   TESTING                 |        |
|   +---------------------------+     +---------------------------+        |
|                                                                          |
|   Step 3: Switch traffic to Green                                       |
|   +---------------------------+     +---------------------------+        |
|   |   Blue Target Group       |     |   Green Target Group      |        |
|   |   (v1.0 tasks)            |     |   (v2.0 tasks)            |        |
|   |   STANDBY                 |     |   ACTIVE                  |        |
|   +---------------------------+     +---------------------------+        |
|                                                                          |
+-------------------------------------------------------------------------+
```

---

## Common Interview Questions

### Q1: When would you choose Fargate over EC2?

**Choose Fargate when:**
- You want to minimize operational overhead
- Workloads are variable/unpredictable
- You need quick deployments
- Team is small and can't manage infrastructure

**Choose EC2 when:**
- You need GPU instances
- Cost optimization is critical (Reserved/Spot)
- You need custom AMIs or kernel configurations
- Workloads are predictable and steady

### Q2: Explain the difference between Task Role and Execution Role

| Aspect | Task Execution Role | Task Role |
|--------|---------------------|-----------|
| Used by | ECS Agent | Your application |
| When | Before container starts | While container runs |
| Purpose | Pull images, get secrets, write logs | Access AWS services |
| Example | ECR, Secrets Manager, CloudWatch | S3, DynamoDB, SQS |

### Q3: How do you handle secrets in ECS?

1. Store secrets in AWS Secrets Manager or Parameter Store
2. Grant `secretsmanager:GetSecretValue` to Task Execution Role
3. Reference secrets in task definition using `secrets` block
4. ECS injects secrets as environment variables at runtime
5. Never hardcode secrets in images or task definitions

### Q4: How does ECS service discovery work?

1. Create a Cloud Map namespace (private DNS)
2. Associate service with Cloud Map service
3. ECS automatically registers/deregisters task IPs
4. Other services resolve using DNS (e.g., `api.myapp.local`)
5. Supports A records (IP) and SRV records (IP + port)

---

## Summary

| Component | Purpose |
|-----------|---------|
| **Cluster** | Logical grouping of services and tasks |
| **Task Definition** | Blueprint for containers (image, CPU, memory, IAM) |
| **Task** | Running instance of a task definition |
| **Service** | Maintains desired count, integrates with ALB |
| **Fargate** | Serverless compute for containers |
| **EC2** | Self-managed compute with more control |
| **Task Execution Role** | Permissions for ECS agent (pull, logs, secrets) |
| **Task Role** | Permissions for your application |

---

## Next Steps

In the labs, we'll put this knowledge into practice by:
1. Dockerizing a Flask application with multi-stage builds
2. Deploying to ECS Fargate with ALB and Secrets Manager
