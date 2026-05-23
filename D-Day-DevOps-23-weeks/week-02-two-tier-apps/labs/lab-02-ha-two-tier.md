# Lab 2: Highly Available 2-Tier Application

## Objective

Build a production-grade highly available application with:
- Application Load Balancer with HTTPS
- Auto Scaling Group across multiple AZs
- RDS PostgreSQL with Multi-AZ
- SSM Parameter Store for secrets
- Zero-downtime deployments

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                 INTERNET                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                            ┌─────────▼─────────┐
                            │     Route 53      │
                            │  app.example.com  │
                            └─────────┬─────────┘
                                      │
                            ┌─────────▼─────────┐
                            │   ACM Certificate │
                            │      (HTTPS)      │
                            └─────────┬─────────┘
                                      │
┌─────────────────────────────────────┼───────────────────────────────────────┐
│                                     │                                        │
│  ┌──────────────────────────────────▼──────────────────────────────────┐   │
│  │                    Application Load Balancer                         │   │
│  │                                                                      │   │
│  │  Listener 443 (HTTPS) ──► Target Group ──► Health Check /health     │   │
│  │  Listener 80 (HTTP)  ──► Redirect to HTTPS                          │   │
│  └──────────────────────────────────┬──────────────────────────────────┘   │
│                                     │                                        │
│         ┌───────────────────────────┼───────────────────────────┐           │
│         │                           │                           │           │
│         ▼                           ▼                           ▼           │
│  ┌─────────────┐            ┌─────────────┐            ┌─────────────┐     │
│  │   AZ-a      │            │   AZ-b      │            │   AZ-c      │     │
│  │             │            │             │            │             │     │
│  │ ┌─────────┐ │            │ ┌─────────┐ │            │ ┌─────────┐ │     │
│  │ │  EC2    │ │            │ │  EC2    │ │            │ │  EC2    │ │     │
│  │ │ (ASG)   │ │            │ │ (ASG)   │ │            │ │ (ASG)   │ │     │
│  │ └────┬────┘ │            │ └────┬────┘ │            │ └────┬────┘ │     │
│  └──────┼──────┘            └──────┼──────┘            └──────┼──────┘     │
│         │                          │                          │             │
│         └──────────────────────────┼──────────────────────────┘             │
│                                    │                                        │
│                                    ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         RDS PostgreSQL                               │   │
│  │                          (Multi-AZ)                                  │   │
│  │                                                                      │   │
│  │   Primary (AZ-a) ◄──── Sync Replication ────► Standby (AZ-b)       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      SSM Parameter Store                             │   │
│  │                                                                      │   │
│  │   /app/prod/db_host    /app/prod/db_user    /app/prod/db_password  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 1: Set Up VPC and Networking

### Step 1.1: Create VPC (or use existing)

```bash
# Use the VPC from Week 1, or create a new one
export VPC_ID="vpc-xxx"  # Your VPC ID
export REGION="us-east-1"

# Get subnet IDs
export PUBLIC_SUBNET_A=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*public*a*" \
    --query 'Subnets[0].SubnetId' --output text)
export PUBLIC_SUBNET_B=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*public*b*" \
    --query 'Subnets[0].SubnetId' --output text)
export PRIVATE_SUBNET_A=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private*app*a*" \
    --query 'Subnets[0].SubnetId' --output text)
export PRIVATE_SUBNET_B=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private*app*b*" \
    --query 'Subnets[0].SubnetId' --output text)
export DB_SUBNET_A=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private*db*a*" \
    --query 'Subnets[0].SubnetId' --output text)
export DB_SUBNET_B=$(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private*db*b*" \
    --query 'Subnets[0].SubnetId' --output text)
```

---

## Part 2: Create Security Groups

### Step 2.1: ALB Security Group

```bash
aws ec2 create-security-group \
    --group-name ha-app-alb-sg \
    --description "Security group for ALB" \
    --vpc-id $VPC_ID

export ALB_SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=ha-app-alb-sg" \
    --query 'SecurityGroups[0].GroupId' --output text)

# Allow HTTP and HTTPS from internet
aws ec2 authorize-security-group-ingress \
    --group-id $ALB_SG_ID \
    --protocol tcp --port 80 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
    --group-id $ALB_SG_ID \
    --protocol tcp --port 443 --cidr 0.0.0.0/0
```

### Step 2.2: Application Security Group

```bash
aws ec2 create-security-group \
    --group-name ha-app-ec2-sg \
    --description "Security group for application servers" \
    --vpc-id $VPC_ID

export APP_SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=ha-app-ec2-sg" \
    --query 'SecurityGroups[0].GroupId' --output text)

# Allow traffic from ALB only
aws ec2 authorize-security-group-ingress \
    --group-id $APP_SG_ID \
    --protocol tcp --port 8000 \
    --source-group $ALB_SG_ID
```

### Step 2.3: Database Security Group

```bash
aws ec2 create-security-group \
    --group-name ha-app-rds-sg \
    --description "Security group for RDS" \
    --vpc-id $VPC_ID

export RDS_SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=ha-app-rds-sg" \
    --query 'SecurityGroups[0].GroupId' --output text)

# Allow PostgreSQL from application servers only
aws ec2 authorize-security-group-ingress \
    --group-id $RDS_SG_ID \
    --protocol tcp --port 5432 \
    --source-group $APP_SG_ID
```

---

## Part 3: Create RDS PostgreSQL

### Step 3.1: Create DB Subnet Group

```bash
aws rds create-db-subnet-group \
    --db-subnet-group-name ha-app-db-subnet-group \
    --db-subnet-group-description "Subnet group for HA app database" \
    --subnet-ids $DB_SUBNET_A $DB_SUBNET_B
```

### Step 3.2: Create RDS Instance

```bash
# Generate a secure password
export DB_PASSWORD=$(openssl rand -base64 24 | tr -dc 'a-zA-Z0-9' | head -c 20)
echo "DB Password: $DB_PASSWORD"  # Save this!

aws rds create-db-instance \
    --db-instance-identifier ha-app-db \
    --db-instance-class db.t3.small \
    --engine postgres \
    --engine-version 15 \
    --master-username appuser \
    --master-user-password $DB_PASSWORD \
    --allocated-storage 20 \
    --storage-type gp3 \
    --db-name appdb \
    --vpc-security-group-ids $RDS_SG_ID \
    --db-subnet-group-name ha-app-db-subnet-group \
    --multi-az \
    --backup-retention-period 7 \
    --storage-encrypted \
    --no-publicly-accessible \
    --tags Key=Name,Value=ha-app-db

# Wait for RDS to be available (takes 10-15 minutes)
echo "Waiting for RDS to be available..."
aws rds wait db-instance-available --db-instance-identifier ha-app-db

# Get RDS endpoint
export RDS_ENDPOINT=$(aws rds describe-db-instances \
    --db-instance-identifier ha-app-db \
    --query 'DBInstances[0].Endpoint.Address' --output text)
echo "RDS Endpoint: $RDS_ENDPOINT"
```

---

## Part 4: Store Secrets in SSM Parameter Store

```bash
# Store database credentials
aws ssm put-parameter \
    --name "/app/prod/db_host" \
    --value "$RDS_ENDPOINT" \
    --type "String" \
    --overwrite

aws ssm put-parameter \
    --name "/app/prod/db_name" \
    --value "appdb" \
    --type "String" \
    --overwrite

aws ssm put-parameter \
    --name "/app/prod/db_user" \
    --value "appuser" \
    --type "String" \
    --overwrite

aws ssm put-parameter \
    --name "/app/prod/db_password" \
    --value "$DB_PASSWORD" \
    --type "SecureString" \
    --overwrite
```

---

## Part 5: Create IAM Role for EC2

### Step 5.1: Create IAM Role

```bash
# Trust policy
cat > ec2-trust-policy.json << 'EOF'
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
EOF

aws iam create-role \
    --role-name ha-app-ec2-role \
    --assume-role-policy-document file://ec2-trust-policy.json

# Permission policy
cat > ec2-permissions-policy.json << 'EOF'
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ssm:GetParameter",
                "ssm:GetParameters",
                "ssm:GetParametersByPath"
            ],
            "Resource": "arn:aws:ssm:*:*:parameter/app/prod/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "kms:Decrypt"
            ],
            "Resource": "*"
        }
    ]
}
EOF

aws iam put-role-policy \
    --role-name ha-app-ec2-role \
    --policy-name SSMParameterAccess \
    --policy-document file://ec2-permissions-policy.json

# Attach SSM managed policy for Session Manager
aws iam attach-role-policy \
    --role-name ha-app-ec2-role \
    --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# Create instance profile
aws iam create-instance-profile --instance-profile-name ha-app-ec2-profile
aws iam add-role-to-instance-profile \
    --instance-profile-name ha-app-ec2-profile \
    --role-name ha-app-ec2-role
```

---

## Part 6: Create Launch Template

### Step 6.1: Create User Data Script

```bash
cat > user-data.sh << 'USERDATA'
#!/bin/bash
set -e

# Log everything
exec > >(tee /var/log/user-data.log) 2>&1

echo "Starting user data script..."

# Update system
dnf update -y

# Install required packages
dnf install -y python3.11 python3.11-pip gcc python3.11-devel postgresql15

# Create app directory
mkdir -p /var/www/flaskapp
cd /var/www/flaskapp

# Create virtual environment
python3.11 -m venv venv
source venv/bin/activate

# Install Python packages
pip install flask flask-sqlalchemy psycopg2-binary gunicorn boto3

# Get configuration from SSM Parameter Store
REGION=$(curl -s http://169.254.169.254/latest/meta-data/placement/region)

DB_HOST=$(aws ssm get-parameter --name "/app/prod/db_host" --region $REGION --query 'Parameter.Value' --output text)
DB_NAME=$(aws ssm get-parameter --name "/app/prod/db_name" --region $REGION --query 'Parameter.Value' --output text)
DB_USER=$(aws ssm get-parameter --name "/app/prod/db_user" --region $REGION --query 'Parameter.Value' --output text)
DB_PASSWORD=$(aws ssm get-parameter --name "/app/prod/db_password" --region $REGION --with-decryption --query 'Parameter.Value' --output text)

# Create Flask application
cat > app.py << 'APPEOF'
from flask import Flask, jsonify, request
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime
import os
import socket

app = Flask(__name__)

DB_USER = os.environ.get('DB_USER')
DB_PASS = os.environ.get('DB_PASS')
DB_HOST = os.environ.get('DB_HOST')
DB_NAME = os.environ.get('DB_NAME')

app.config['SQLALCHEMY_DATABASE_URI'] = f'postgresql://{DB_USER}:{DB_PASS}@{DB_HOST}/{DB_NAME}'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

class Task(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    completed = db.Column(db.Boolean, default=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

    def to_dict(self):
        return {
            'id': self.id,
            'title': self.title,
            'completed': self.completed,
            'created_at': self.created_at.isoformat()
        }

@app.route('/')
def home():
    return jsonify({
        'message': 'HA Flask App',
        'hostname': socket.gethostname(),
        'version': '1.0.0'
    })

@app.route('/health')
def health():
    try:
        db.session.execute(db.text('SELECT 1'))
        return jsonify({
            'status': 'healthy',
            'hostname': socket.gethostname(),
            'database': 'connected'
        })
    except Exception as e:
        return jsonify({
            'status': 'unhealthy',
            'error': str(e)
        }), 500

@app.route('/api/tasks', methods=['GET'])
def get_tasks():
    tasks = Task.query.all()
    return jsonify({
        'tasks': [task.to_dict() for task in tasks],
        'served_by': socket.gethostname()
    })

@app.route('/api/tasks', methods=['POST'])
def create_task():
    data = request.get_json()
    if not data or 'title' not in data:
        return jsonify({'error': 'Title required'}), 400
    task = Task(title=data['title'])
    db.session.add(task)
    db.session.commit()
    return jsonify(task.to_dict()), 201

with app.app_context():
    db.create_all()

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000)
APPEOF

# Create Gunicorn config
cat > gunicorn.conf.py << 'GUNIEOF'
bind = '0.0.0.0:8000'
workers = 2
timeout = 120
GUNIEOF

# Create systemd service
cat > /etc/systemd/system/flaskapp.service << SERVICEEOF
[Unit]
Description=Flask Application
After=network.target

[Service]
User=root
WorkingDirectory=/var/www/flaskapp
Environment="PATH=/var/www/flaskapp/venv/bin"
Environment="DB_HOST=$DB_HOST"
Environment="DB_NAME=$DB_NAME"
Environment="DB_USER=$DB_USER"
Environment="DB_PASS=$DB_PASSWORD"
ExecStart=/var/www/flaskapp/venv/bin/gunicorn -c gunicorn.conf.py app:app
Restart=always

[Install]
WantedBy=multi-user.target
SERVICEEOF

# Start service
systemctl daemon-reload
systemctl enable flaskapp
systemctl start flaskapp

echo "User data script completed!"
USERDATA

# Base64 encode the user data
USER_DATA_BASE64=$(base64 -i user-data.sh)
```

### Step 6.2: Create Launch Template

```bash
# Get latest Amazon Linux 2023 AMI
AMI_ID=$(aws ec2 describe-images \
    --owners amazon \
    --filters "Name=name,Values=al2023-ami-*-x86_64" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
    --output text)

aws ec2 create-launch-template \
    --launch-template-name ha-app-launch-template \
    --version-description "v1" \
    --launch-template-data "{
        \"ImageId\": \"$AMI_ID\",
        \"InstanceType\": \"t3.small\",
        \"IamInstanceProfile\": {
            \"Name\": \"ha-app-ec2-profile\"
        },
        \"SecurityGroupIds\": [\"$APP_SG_ID\"],
        \"UserData\": \"$USER_DATA_BASE64\",
        \"TagSpecifications\": [
            {
                \"ResourceType\": \"instance\",
                \"Tags\": [
                    {\"Key\": \"Name\", \"Value\": \"ha-app-server\"}
                ]
            }
        ],
        \"MetadataOptions\": {
            \"HttpTokens\": \"required\",
            \"HttpEndpoint\": \"enabled\"
        }
    }"
```

---

## Part 7: Create Application Load Balancer

### Step 7.1: Create ALB

```bash
aws elbv2 create-load-balancer \
    --name ha-app-alb \
    --subnets $PUBLIC_SUBNET_A $PUBLIC_SUBNET_B \
    --security-groups $ALB_SG_ID \
    --scheme internet-facing \
    --type application \
    --ip-address-type ipv4

export ALB_ARN=$(aws elbv2 describe-load-balancers \
    --names ha-app-alb \
    --query 'LoadBalancers[0].LoadBalancerArn' --output text)

export ALB_DNS=$(aws elbv2 describe-load-balancers \
    --names ha-app-alb \
    --query 'LoadBalancers[0].DNSName' --output text)

echo "ALB DNS: $ALB_DNS"
```

### Step 7.2: Create Target Group

```bash
aws elbv2 create-target-group \
    --name ha-app-tg \
    --protocol HTTP \
    --port 8000 \
    --vpc-id $VPC_ID \
    --target-type instance \
    --health-check-protocol HTTP \
    --health-check-path /health \
    --health-check-interval-seconds 30 \
    --health-check-timeout-seconds 5 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3

export TG_ARN=$(aws elbv2 describe-target-groups \
    --names ha-app-tg \
    --query 'TargetGroups[0].TargetGroupArn' --output text)
```

### Step 7.3: Create Listeners

```bash
# HTTP listener (redirect to HTTPS)
aws elbv2 create-listener \
    --load-balancer-arn $ALB_ARN \
    --protocol HTTP \
    --port 80 \
    --default-actions Type=redirect,RedirectConfig="{Protocol=HTTPS,Port=443,StatusCode=HTTP_301}"

# For HTTPS, you need an ACM certificate
# If you have a certificate:
# export CERT_ARN="arn:aws:acm:us-east-1:xxx:certificate/xxx"
# aws elbv2 create-listener \
#     --load-balancer-arn $ALB_ARN \
#     --protocol HTTPS \
#     --port 443 \
#     --certificates CertificateArn=$CERT_ARN \
#     --default-actions Type=forward,TargetGroupArn=$TG_ARN

# For testing without SSL, create HTTP listener on port 80
aws elbv2 modify-listener \
    --listener-arn $(aws elbv2 describe-listeners --load-balancer-arn $ALB_ARN --query 'Listeners[0].ListenerArn' --output text) \
    --default-actions Type=forward,TargetGroupArn=$TG_ARN
```

---

## Part 8: Create Auto Scaling Group

```bash
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name ha-app-asg \
    --launch-template LaunchTemplateName=ha-app-launch-template,Version='$Latest' \
    --min-size 2 \
    --max-size 6 \
    --desired-capacity 2 \
    --vpc-zone-identifier "$PRIVATE_SUBNET_A,$PRIVATE_SUBNET_B" \
    --target-group-arns $TG_ARN \
    --health-check-type ELB \
    --health-check-grace-period 300 \
    --tags Key=Name,Value=ha-app-asg,PropagateAtLaunch=true

# Create scaling policy
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name ha-app-asg \
    --policy-name cpu-target-tracking \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration "{
        \"PredefinedMetricSpecification\": {
            \"PredefinedMetricType\": \"ASGAverageCPUUtilization\"
        },
        \"TargetValue\": 70.0
    }"
```

---

## Part 9: Test the Application

### Step 9.1: Wait for Instances

```bash
# Check ASG instances
aws autoscaling describe-auto-scaling-groups \
    --auto-scaling-group-names ha-app-asg \
    --query 'AutoScalingGroups[0].Instances[*].[InstanceId,HealthStatus,LifecycleState]' \
    --output table

# Check target health
aws elbv2 describe-target-health \
    --target-group-arn $TG_ARN \
    --query 'TargetHealthDescriptions[*].[Target.Id,TargetHealth.State]' \
    --output table
```

### Step 9.2: Test Endpoints

```bash
# Health check
curl http://$ALB_DNS/health

# Create tasks
curl -X POST http://$ALB_DNS/api/tasks \
    -H "Content-Type: application/json" \
    -d '{"title": "Test HA setup"}'

# Get tasks (run multiple times to see different hostnames)
for i in {1..5}; do
    curl -s http://$ALB_DNS/api/tasks | jq '.served_by'
done
```

### Step 9.3: Test High Availability

```bash
# Terminate one instance
INSTANCE_TO_TERMINATE=$(aws autoscaling describe-auto-scaling-groups \
    --auto-scaling-group-names ha-app-asg \
    --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)

aws ec2 terminate-instances --instance-ids $INSTANCE_TO_TERMINATE

# Watch ASG replace the instance
watch -n 5 "aws autoscaling describe-auto-scaling-groups \
    --auto-scaling-group-names ha-app-asg \
    --query 'AutoScalingGroups[0].Instances[*].[InstanceId,HealthStatus,LifecycleState]' \
    --output table"

# Application should remain available
curl http://$ALB_DNS/health
```

---

## Verification Checklist

- [ ] RDS Multi-AZ deployed and accessible
- [ ] SSM parameters created
- [ ] Launch template with user data
- [ ] ALB with health checks
- [ ] ASG with min 2 instances
- [ ] Target tracking scaling policy
- [ ] Application accessible via ALB
- [ ] Requests distributed across instances
- [ ] Auto-healing works (terminate instance, new one launches)

---

## Cleanup

```bash
# Delete ASG
aws autoscaling delete-auto-scaling-group \
    --auto-scaling-group-name ha-app-asg \
    --force-delete

# Delete launch template
aws ec2 delete-launch-template --launch-template-name ha-app-launch-template

# Delete ALB
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
aws elbv2 delete-target-group --target-group-arn $TG_ARN

# Delete RDS (takes time)
aws rds delete-db-instance \
    --db-instance-identifier ha-app-db \
    --skip-final-snapshot

# Delete SSM parameters
aws ssm delete-parameters --names "/app/prod/db_host" "/app/prod/db_name" "/app/prod/db_user" "/app/prod/db_password"

# Delete security groups
aws ec2 delete-security-group --group-id $ALB_SG_ID
aws ec2 delete-security-group --group-id $APP_SG_ID
aws ec2 delete-security-group --group-id $RDS_SG_ID

# Delete IAM resources
aws iam remove-role-from-instance-profile --instance-profile-name ha-app-ec2-profile --role-name ha-app-ec2-role
aws iam delete-instance-profile --instance-profile-name ha-app-ec2-profile
aws iam delete-role-policy --role-name ha-app-ec2-role --policy-name SSMParameterAccess
aws iam detach-role-policy --role-name ha-app-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ha-app-ec2-role

# Delete DB subnet group
aws rds delete-db-subnet-group --db-subnet-group-name ha-app-db-subnet-group
```

---

## Next Steps

Continue to: [Week 2 README](../README.md) for summary and Week 3 preview.
