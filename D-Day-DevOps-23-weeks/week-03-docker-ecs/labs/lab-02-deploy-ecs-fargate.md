# Lab 2: Deploy Flask App to ECS Fargate

## Lab Overview

In this hands-on lab, you will:
1. Push Docker image to Amazon ECR
2. Create ECS cluster with Fargate
3. Configure Application Load Balancer
4. Store secrets in AWS Secrets Manager
5. Deploy the Flask app with CloudWatch logging
6. Configure auto-scaling

**Duration**: 90-120 minutes

**Prerequisites**:
- Completed Lab 1 (Dockerized Flask app)
- AWS CLI configured with appropriate permissions
- Basic understanding of VPC, subnets, security groups

---

## Architecture

```
+-------------------------------------------------------------------------+
|                    ECS FARGATE DEPLOYMENT ARCHITECTURE                   |
+-------------------------------------------------------------------------+
|                                                                          |
|   Internet                                                               |
|       |                                                                  |
|       v                                                                  |
|   +------------------------------------------------------------------+  |
|   |   Application Load Balancer (Public Subnets)                      |  |
|   |   - HTTPS:443 (with ACM certificate)                              |  |
|   |   - HTTP:80 (redirect to HTTPS)                                   |  |
|   +------------------------------------------------------------------+  |
|                              |                                          |
|                              v                                          |
|   +------------------------------------------------------------------+  |
|   |   ECS Service (Private Subnets)                                   |  |
|   |   +------------------+  +------------------+  +------------------+ |  |
|   |   |   Fargate Task   |  |   Fargate Task   |  |   Fargate Task   | |  |
|   |   |   (flask-app)    |  |   (flask-app)    |  |   (flask-app)    | |  |
|   |   |   Port: 5000     |  |   Port: 5000     |  |   Port: 5000     | |  |
|   |   +------------------+  +------------------+  +------------------+ |  |
|   +------------------------------------------------------------------+  |
|                              |                                          |
|           +------------------+------------------+                        |
|           |                                     |                        |
|           v                                     v                        |
|   +------------------+                 +------------------+              |
|   | Secrets Manager  |                 |   CloudWatch     |              |
|   | (DB credentials) |                 |   (Logs)         |              |
|   +------------------+                 +------------------+              |
|                                                                          |
+-------------------------------------------------------------------------+
```

---

## Step 1: Set Up Environment Variables

```bash
# Set your AWS account and region
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export AWS_REGION=us-east-1
export APP_NAME=flask-todo
export ENVIRONMENT=production

# Verify
echo "Account: $AWS_ACCOUNT_ID"
echo "Region: $AWS_REGION"
```

---

## Step 2: Create ECR Repository and Push Image

### Create ECR Repository

```bash
# Create ECR repository
aws ecr create-repository \
    --repository-name ${APP_NAME} \
    --image-scanning-configuration scanOnPush=true \
    --encryption-configuration encryptionType=AES256 \
    --region ${AWS_REGION}

# Get repository URI
export ECR_REPO_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${APP_NAME}"
echo "ECR Repository: $ECR_REPO_URI"
```

### Build and Push Image

```bash
# Navigate to your Flask app directory
cd flask-todo-app

# Login to ECR
aws ecr get-login-password --region ${AWS_REGION} | \
    docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

# Build production image
docker build --target production -t ${APP_NAME}:latest .

# Tag for ECR
docker tag ${APP_NAME}:latest ${ECR_REPO_URI}:latest
docker tag ${APP_NAME}:latest ${ECR_REPO_URI}:v1.0.0

# Push to ECR
docker push ${ECR_REPO_URI}:latest
docker push ${ECR_REPO_URI}:v1.0.0

# Verify image in ECR
aws ecr describe-images \
    --repository-name ${APP_NAME} \
    --region ${AWS_REGION}
```

---

## Step 3: Create Secrets in Secrets Manager

```bash
# Create database credentials secret
aws secretsmanager create-secret \
    --name "${ENVIRONMENT}/${APP_NAME}/database" \
    --description "Database credentials for Flask Todo App" \
    --secret-string '{
        "username": "todoapp",
        "password": "YourSecurePassword123!",
        "host": "your-rds-endpoint.region.rds.amazonaws.com",
        "port": "5432",
        "dbname": "todoapp"
    }' \
    --region ${AWS_REGION}

# Create application secrets
aws secretsmanager create-secret \
    --name "${ENVIRONMENT}/${APP_NAME}/app-secrets" \
    --description "Application secrets for Flask Todo App" \
    --secret-string '{
        "SECRET_KEY": "your-production-secret-key-min-32-chars"
    }' \
    --region ${AWS_REGION}

# Get secret ARNs
export DB_SECRET_ARN=$(aws secretsmanager describe-secret \
    --secret-id "${ENVIRONMENT}/${APP_NAME}/database" \
    --query 'ARN' --output text)
export APP_SECRET_ARN=$(aws secretsmanager describe-secret \
    --secret-id "${ENVIRONMENT}/${APP_NAME}/app-secrets" \
    --query 'ARN' --output text)

echo "DB Secret ARN: $DB_SECRET_ARN"
echo "App Secret ARN: $APP_SECRET_ARN"
```

---

## Step 4: Create IAM Roles

### Task Execution Role

```bash
# Create trust policy
cat > trust-policy.json << 'EOF'
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ecs-tasks.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
EOF

# Create execution role
aws iam create-role \
    --role-name ${APP_NAME}-execution-role \
    --assume-role-policy-document file://trust-policy.json

# Attach managed policy for basic ECS execution
aws iam attach-role-policy \
    --role-name ${APP_NAME}-execution-role \
    --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

# Create policy for Secrets Manager access
cat > execution-secrets-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": [
                "${DB_SECRET_ARN}",
                "${APP_SECRET_ARN}"
            ]
        }
    ]
}
EOF

aws iam put-role-policy \
    --role-name ${APP_NAME}-execution-role \
    --policy-name SecretsManagerAccess \
    --policy-document file://execution-secrets-policy.json

export EXECUTION_ROLE_ARN="arn:aws:iam::${AWS_ACCOUNT_ID}:role/${APP_NAME}-execution-role"
```

### Task Role (for application AWS access)

```bash
# Create task role
aws iam create-role \
    --role-name ${APP_NAME}-task-role \
    --assume-role-policy-document file://trust-policy.json

# Add permissions your app needs (example: S3 access)
cat > task-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::${APP_NAME}-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "*"
        }
    ]
}
EOF

aws iam put-role-policy \
    --role-name ${APP_NAME}-task-role \
    --policy-name TaskPermissions \
    --policy-document file://task-policy.json

export TASK_ROLE_ARN="arn:aws:iam::${AWS_ACCOUNT_ID}:role/${APP_NAME}-task-role"
```

---

## Step 5: Create CloudWatch Log Group

```bash
# Create log group
aws logs create-log-group \
    --log-group-name /ecs/${APP_NAME} \
    --region ${AWS_REGION}

# Set retention policy (30 days)
aws logs put-retention-policy \
    --log-group-name /ecs/${APP_NAME} \
    --retention-in-days 30 \
    --region ${AWS_REGION}
```

---

## Step 6: Create VPC Resources (if not existing)

```bash
# Get default VPC (or use your existing VPC)
export VPC_ID=$(aws ec2 describe-vpcs \
    --filters "Name=isDefault,Values=true" \
    --query 'Vpcs[0].VpcId' --output text)

# Get subnets (at least 2 for ALB)
export SUBNET_IDS=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=${VPC_ID}" \
    --query 'Subnets[*].SubnetId' --output text | tr '\t' ',')

echo "VPC: $VPC_ID"
echo "Subnets: $SUBNET_IDS"
```

### Create Security Groups

```bash
# ALB Security Group
aws ec2 create-security-group \
    --group-name ${APP_NAME}-alb-sg \
    --description "ALB security group for ${APP_NAME}" \
    --vpc-id ${VPC_ID}

export ALB_SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=${APP_NAME}-alb-sg" \
    --query 'SecurityGroups[0].GroupId' --output text)

# Allow HTTP and HTTPS from internet
aws ec2 authorize-security-group-ingress \
    --group-id ${ALB_SG_ID} \
    --protocol tcp --port 80 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
    --group-id ${ALB_SG_ID} \
    --protocol tcp --port 443 --cidr 0.0.0.0/0

# ECS Tasks Security Group
aws ec2 create-security-group \
    --group-name ${APP_NAME}-ecs-sg \
    --description "ECS tasks security group for ${APP_NAME}" \
    --vpc-id ${VPC_ID}

export ECS_SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=${APP_NAME}-ecs-sg" \
    --query 'SecurityGroups[0].GroupId' --output text)

# Allow traffic from ALB only
aws ec2 authorize-security-group-ingress \
    --group-id ${ECS_SG_ID} \
    --protocol tcp --port 5000 \
    --source-group ${ALB_SG_ID}

echo "ALB SG: $ALB_SG_ID"
echo "ECS SG: $ECS_SG_ID"
```

---

## Step 7: Create Application Load Balancer

```bash
# Create ALB
aws elbv2 create-load-balancer \
    --name ${APP_NAME}-alb \
    --subnets $(echo $SUBNET_IDS | tr ',' ' ') \
    --security-groups ${ALB_SG_ID} \
    --scheme internet-facing \
    --type application \
    --ip-address-type ipv4

export ALB_ARN=$(aws elbv2 describe-load-balancers \
    --names ${APP_NAME}-alb \
    --query 'LoadBalancers[0].LoadBalancerArn' --output text)

export ALB_DNS=$(aws elbv2 describe-load-balancers \
    --names ${APP_NAME}-alb \
    --query 'LoadBalancers[0].DNSName' --output text)

echo "ALB ARN: $ALB_ARN"
echo "ALB DNS: $ALB_DNS"

# Create Target Group
aws elbv2 create-target-group \
    --name ${APP_NAME}-tg \
    --protocol HTTP \
    --port 5000 \
    --vpc-id ${VPC_ID} \
    --target-type ip \
    --health-check-enabled \
    --health-check-path /api/health \
    --health-check-interval-seconds 30 \
    --health-check-timeout-seconds 5 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3

export TG_ARN=$(aws elbv2 describe-target-groups \
    --names ${APP_NAME}-tg \
    --query 'TargetGroups[0].TargetGroupArn' --output text)

echo "Target Group ARN: $TG_ARN"

# Create HTTP Listener (redirect to HTTPS in production)
aws elbv2 create-listener \
    --load-balancer-arn ${ALB_ARN} \
    --protocol HTTP \
    --port 80 \
    --default-actions Type=forward,TargetGroupArn=${TG_ARN}
```

---

## Step 8: Create ECS Cluster

```bash
# Create cluster with Fargate capacity providers
aws ecs create-cluster \
    --cluster-name ${APP_NAME}-cluster \
    --capacity-providers FARGATE FARGATE_SPOT \
    --default-capacity-provider-strategy \
        capacityProvider=FARGATE,weight=1,base=1 \
        capacityProvider=FARGATE_SPOT,weight=2 \
    --settings name=containerInsights,value=enabled \
    --region ${AWS_REGION}
```

---

## Step 9: Create Task Definition

```bash
# Get subnet IDs as array
SUBNET_ARRAY=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=${VPC_ID}" \
    --query 'Subnets[*].SubnetId' --output json)

# Create task definition
cat > task-definition.json << EOF
{
    "family": "${APP_NAME}",
    "networkMode": "awsvpc",
    "requiresCompatibilities": ["FARGATE"],
    "cpu": "256",
    "memory": "512",
    "executionRoleArn": "${EXECUTION_ROLE_ARN}",
    "taskRoleArn": "${TASK_ROLE_ARN}",
    "containerDefinitions": [
        {
            "name": "${APP_NAME}",
            "image": "${ECR_REPO_URI}:latest",
            "essential": true,
            "portMappings": [
                {
                    "containerPort": 5000,
                    "protocol": "tcp"
                }
            ],
            "environment": [
                {
                    "name": "FLASK_ENV",
                    "value": "production"
                },
                {
                    "name": "LOG_LEVEL",
                    "value": "INFO"
                },
                {
                    "name": "GUNICORN_WORKERS",
                    "value": "2"
                }
            ],
            "secrets": [
                {
                    "name": "DATABASE_URL",
                    "valueFrom": "${DB_SECRET_ARN}:host::"
                },
                {
                    "name": "DB_USERNAME",
                    "valueFrom": "${DB_SECRET_ARN}:username::"
                },
                {
                    "name": "DB_PASSWORD",
                    "valueFrom": "${DB_SECRET_ARN}:password::"
                },
                {
                    "name": "SECRET_KEY",
                    "valueFrom": "${APP_SECRET_ARN}:SECRET_KEY::"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/${APP_NAME}",
                    "awslogs-region": "${AWS_REGION}",
                    "awslogs-stream-prefix": "ecs"
                }
            },
            "healthCheck": {
                "command": ["CMD-SHELL", "curl -f http://localhost:5000/api/health || exit 1"],
                "interval": 30,
                "timeout": 5,
                "retries": 3,
                "startPeriod": 60
            }
        }
    ]
}
EOF

# Register task definition
aws ecs register-task-definition \
    --cli-input-json file://task-definition.json \
    --region ${AWS_REGION}
```

---

## Step 10: Create ECS Service

```bash
# Get first two subnets
SUBNET_1=$(echo $SUBNET_IDS | cut -d',' -f1)
SUBNET_2=$(echo $SUBNET_IDS | cut -d',' -f2)

# Create service
aws ecs create-service \
    --cluster ${APP_NAME}-cluster \
    --service-name ${APP_NAME}-service \
    --task-definition ${APP_NAME} \
    --desired-count 2 \
    --launch-type FARGATE \
    --platform-version LATEST \
    --network-configuration "awsvpcConfiguration={subnets=[${SUBNET_1},${SUBNET_2}],securityGroups=[${ECS_SG_ID}],assignPublicIp=ENABLED}" \
    --load-balancers "targetGroupArn=${TG_ARN},containerName=${APP_NAME},containerPort=5000" \
    --health-check-grace-period-seconds 60 \
    --scheduling-strategy REPLICA \
    --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100" \
    --region ${AWS_REGION}
```

---

## Step 11: Configure Auto Scaling

```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
    --service-namespace ecs \
    --resource-id service/${APP_NAME}-cluster/${APP_NAME}-service \
    --scalable-dimension ecs:service:DesiredCount \
    --min-capacity 2 \
    --max-capacity 10 \
    --region ${AWS_REGION}

# Create CPU-based scaling policy
aws application-autoscaling put-scaling-policy \
    --service-namespace ecs \
    --resource-id service/${APP_NAME}-cluster/${APP_NAME}-service \
    --scalable-dimension ecs:service:DesiredCount \
    --policy-name ${APP_NAME}-cpu-scaling \
    --policy-type TargetTrackingScaling \
    --target-tracking-scaling-policy-configuration '{
        "TargetValue": 70.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
        },
        "ScaleOutCooldown": 60,
        "ScaleInCooldown": 120
    }' \
    --region ${AWS_REGION}

# Create memory-based scaling policy
aws application-autoscaling put-scaling-policy \
    --service-namespace ecs \
    --resource-id service/${APP_NAME}-cluster/${APP_NAME}-service \
    --scalable-dimension ecs:service:DesiredCount \
    --policy-name ${APP_NAME}-memory-scaling \
    --policy-type TargetTrackingScaling \
    --target-tracking-scaling-policy-configuration '{
        "TargetValue": 70.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ECSServiceAverageMemoryUtilization"
        },
        "ScaleOutCooldown": 60,
        "ScaleInCooldown": 120
    }' \
    --region ${AWS_REGION}
```

---

## Step 12: Verify Deployment

### Check Service Status

```bash
# Describe service
aws ecs describe-services \
    --cluster ${APP_NAME}-cluster \
    --services ${APP_NAME}-service \
    --query 'services[0].{Status:status,Running:runningCount,Desired:desiredCount,Pending:pendingCount}' \
    --region ${AWS_REGION}

# List tasks
aws ecs list-tasks \
    --cluster ${APP_NAME}-cluster \
    --service-name ${APP_NAME}-service \
    --region ${AWS_REGION}

# Describe tasks
TASK_ARN=$(aws ecs list-tasks \
    --cluster ${APP_NAME}-cluster \
    --service-name ${APP_NAME}-service \
    --query 'taskArns[0]' --output text)

aws ecs describe-tasks \
    --cluster ${APP_NAME}-cluster \
    --tasks ${TASK_ARN} \
    --region ${AWS_REGION}
```

### Test the Application

```bash
# Get ALB DNS name
echo "Application URL: http://${ALB_DNS}"

# Test health endpoint
curl http://${ALB_DNS}/api/health

# Test API
curl -X POST http://${ALB_DNS}/api/todos \
    -H "Content-Type: application/json" \
    -d '{"title": "Deployed to ECS!", "description": "Successfully running on Fargate"}'

curl http://${ALB_DNS}/api/todos
```

### View Logs

```bash
# View recent logs
aws logs tail /ecs/${APP_NAME} --follow --region ${AWS_REGION}

# Filter for errors
aws logs filter-log-events \
    --log-group-name /ecs/${APP_NAME} \
    --filter-pattern "ERROR" \
    --region ${AWS_REGION}
```

---

## Step 13: Deploy Updates

### Update Application

```bash
# Build new version
docker build --target production -t ${APP_NAME}:v1.1.0 .

# Tag and push
docker tag ${APP_NAME}:v1.1.0 ${ECR_REPO_URI}:v1.1.0
docker tag ${APP_NAME}:v1.1.0 ${ECR_REPO_URI}:latest
docker push ${ECR_REPO_URI}:v1.1.0
docker push ${ECR_REPO_URI}:latest

# Force new deployment
aws ecs update-service \
    --cluster ${APP_NAME}-cluster \
    --service ${APP_NAME}-service \
    --force-new-deployment \
    --region ${AWS_REGION}

# Watch deployment progress
aws ecs describe-services \
    --cluster ${APP_NAME}-cluster \
    --services ${APP_NAME}-service \
    --query 'services[0].deployments' \
    --region ${AWS_REGION}
```

---

## Step 14: Clean Up (Optional)

```bash
# Delete service (scale to 0 first)
aws ecs update-service \
    --cluster ${APP_NAME}-cluster \
    --service ${APP_NAME}-service \
    --desired-count 0

aws ecs delete-service \
    --cluster ${APP_NAME}-cluster \
    --service ${APP_NAME}-service \
    --force

# Delete cluster
aws ecs delete-cluster --cluster ${APP_NAME}-cluster

# Delete ALB resources
aws elbv2 delete-listener --listener-arn <listener-arn>
aws elbv2 delete-target-group --target-group-arn ${TG_ARN}
aws elbv2 delete-load-balancer --load-balancer-arn ${ALB_ARN}

# Delete security groups
aws ec2 delete-security-group --group-id ${ECS_SG_ID}
aws ec2 delete-security-group --group-id ${ALB_SG_ID}

# Delete secrets
aws secretsmanager delete-secret --secret-id ${DB_SECRET_ARN} --force-delete-without-recovery
aws secretsmanager delete-secret --secret-id ${APP_SECRET_ARN} --force-delete-without-recovery

# Delete ECR repository
aws ecr delete-repository --repository-name ${APP_NAME} --force

# Delete IAM roles
aws iam delete-role-policy --role-name ${APP_NAME}-execution-role --policy-name SecretsManagerAccess
aws iam detach-role-policy --role-name ${APP_NAME}-execution-role --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name ${APP_NAME}-execution-role

aws iam delete-role-policy --role-name ${APP_NAME}-task-role --policy-name TaskPermissions
aws iam delete-role --role-name ${APP_NAME}-task-role

# Delete log group
aws logs delete-log-group --log-group-name /ecs/${APP_NAME}
```

---

## Verification Checklist

- [ ] ECR repository created and image pushed
- [ ] Secrets stored in Secrets Manager
- [ ] IAM roles created with correct permissions
- [ ] ECS cluster running with Fargate
- [ ] Service has desired number of running tasks
- [ ] ALB health checks passing
- [ ] Application accessible via ALB DNS
- [ ] Logs appearing in CloudWatch
- [ ] Auto-scaling policies configured

---

## Troubleshooting

### Tasks failing to start

```bash
# Check stopped tasks for error
aws ecs describe-tasks \
    --cluster ${APP_NAME}-cluster \
    --tasks $(aws ecs list-tasks --cluster ${APP_NAME}-cluster --desired-status STOPPED --query 'taskArns[0]' --output text) \
    --query 'tasks[0].stoppedReason'
```

### Container health check failing

```bash
# Check container logs
aws logs tail /ecs/${APP_NAME} --since 10m

# Verify health endpoint works
curl -v http://${ALB_DNS}/api/health
```

### Secrets not loading

```bash
# Verify execution role has secrets access
aws iam get-role-policy \
    --role-name ${APP_NAME}-execution-role \
    --policy-name SecretsManagerAccess
```

---

## Summary

| Component | What You Created |
|-----------|------------------|
| **ECR** | Container registry with image scanning |
| **Secrets Manager** | Secure storage for credentials |
| **IAM Roles** | Execution role + Task role with least privilege |
| **ALB** | Internet-facing load balancer with health checks |
| **ECS Cluster** | Fargate cluster with Container Insights |
| **ECS Service** | Auto-healing service with rolling deployments |
| **Auto Scaling** | CPU and memory-based scaling policies |
| **CloudWatch** | Centralized logging with retention |

---

## Next Steps

- Add HTTPS with ACM certificate
- Set up CI/CD pipeline with CodePipeline
- Implement blue/green deployments with CodeDeploy
- Add CloudWatch alarms and dashboards
- Configure WAF for additional security
