# Lab 1: Flask App on EC2 with nginx and SSL

## Objective

Deploy a production-ready Flask application on EC2 with:
- nginx as reverse proxy
- PostgreSQL database on the same instance
- Let's Encrypt SSL certificate
- Route 53 DNS configuration
- Proper security hardening

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                 INTERNET                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                            ┌─────────────────┐
                            │   Route 53      │
                            │   DNS Record    │
                            │                 │
                            │ app.example.com │
                            └────────┬────────┘
                                     │
                                     ▼
                            ┌─────────────────┐
                            │   Elastic IP    │
                            │  (Static IP)    │
                            └────────┬────────┘
                                     │
┌────────────────────────────────────┼────────────────────────────────────────┐
│                              EC2 Instance                                    │
│                                    │                                         │
│  ┌─────────────────────────────────▼─────────────────────────────────────┐  │
│  │                              nginx                                     │  │
│  │                                                                        │  │
│  │  - Port 80 → Redirect to 443                                          │  │
│  │  - Port 443 → SSL termination → Proxy to Flask                        │  │
│  │  - Let's Encrypt certificate                                          │  │
│  └─────────────────────────────────┬─────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         Flask Application                            │    │
│  │                                                                      │    │
│  │  - Gunicorn WSGI server                                             │    │
│  │  - Port 8000 (localhost only)                                       │    │
│  │  - Systemd service                                                  │    │
│  └─────────────────────────────────┬───────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          PostgreSQL                                  │    │
│  │                                                                      │    │
│  │  - Port 5432 (localhost only)                                       │    │
│  │  - Database: flaskapp                                               │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

- AWS Account
- Domain name (for SSL) - can use free domains from freenom or similar
- Completed Week 1 VPC setup (or use default VPC)

---

## Part 1: Launch EC2 Instance

### Step 1.1: Create Security Group

```bash
# Variables
export VPC_ID=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query 'Vpcs[0].VpcId' --output text)
export REGION="us-east-1"

# Create security group
aws ec2 create-security-group \
    --group-name flask-app-sg \
    --description "Security group for Flask application" \
    --vpc-id $VPC_ID

export SG_ID=$(aws ec2 describe-security-groups --filters "Name=group-name,Values=flask-app-sg" --query 'SecurityGroups[0].GroupId' --output text)

# Allow SSH (restrict to your IP in production)
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp \
    --port 22 \
    --cidr 0.0.0.0/0

# Allow HTTP
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp \
    --port 80 \
    --cidr 0.0.0.0/0

# Allow HTTPS
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp \
    --port 443 \
    --cidr 0.0.0.0/0
```

### Step 1.2: Create Key Pair

```bash
aws ec2 create-key-pair \
    --key-name flask-app-key \
    --query 'KeyMaterial' \
    --output text > flask-app-key.pem

chmod 400 flask-app-key.pem
```

### Step 1.3: Launch Instance

```bash
# Get latest Amazon Linux 2023 AMI
AMI_ID=$(aws ec2 describe-images \
    --owners amazon \
    --filters "Name=name,Values=al2023-ami-*-x86_64" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
    --output text)

# Launch instance
aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t3.small \
    --key-name flask-app-key \
    --security-group-ids $SG_ID \
    --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":20,"VolumeType":"gp3"}}]' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=flask-app-server}]'

# Get instance ID
export INSTANCE_ID=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=flask-app-server" "Name=instance-state-name,Values=running" \
    --query 'Reservations[0].Instances[0].InstanceId' \
    --output text)

# Wait for instance to be running
aws ec2 wait instance-running --instance-ids $INSTANCE_ID
```

### Step 1.4: Allocate and Associate Elastic IP

```bash
# Allocate Elastic IP
aws ec2 allocate-address --domain vpc

export EIP_ALLOC_ID=$(aws ec2 describe-addresses --query 'Addresses[-1].AllocationId' --output text)
export ELASTIC_IP=$(aws ec2 describe-addresses --allocation-ids $EIP_ALLOC_ID --query 'Addresses[0].PublicIp' --output text)

# Associate with instance
aws ec2 associate-address \
    --instance-id $INSTANCE_ID \
    --allocation-id $EIP_ALLOC_ID

echo "Elastic IP: $ELASTIC_IP"
```

---

## Part 2: Configure the Server

### Step 2.1: Connect to Instance

```bash
ssh -i flask-app-key.pem ec2-user@$ELASTIC_IP
```

### Step 2.2: Install Required Packages

```bash
# Update system
sudo dnf update -y

# Install Python and development tools
sudo dnf install -y python3.11 python3.11-pip python3.11-devel gcc

# Install PostgreSQL
sudo dnf install -y postgresql15-server postgresql15

# Install nginx
sudo dnf install -y nginx

# Install certbot for Let's Encrypt
sudo dnf install -y certbot python3-certbot-nginx
```

### Step 2.3: Initialize PostgreSQL

```bash
# Initialize database
sudo postgresql-setup --initdb

# Start and enable PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create database and user
sudo -u postgres psql << EOF
CREATE USER flaskapp WITH PASSWORD 'your-secure-password';
CREATE DATABASE flaskapp OWNER flaskapp;
GRANT ALL PRIVILEGES ON DATABASE flaskapp TO flaskapp;
EOF

# Configure PostgreSQL to allow password authentication
sudo sed -i 's/ident/md5/g' /var/lib/pgsql/data/pg_hba.conf
sudo systemctl restart postgresql
```

---

## Part 3: Deploy Flask Application

### Step 3.1: Create Application Directory

```bash
sudo mkdir -p /var/www/flaskapp
sudo chown ec2-user:ec2-user /var/www/flaskapp
cd /var/www/flaskapp
```

### Step 3.2: Create Virtual Environment

```bash
python3.11 -m venv venv
source venv/bin/activate
```

### Step 3.3: Create Flask Application

```bash
cat > app.py << 'EOF'
from flask import Flask, jsonify, request
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime
import os

app = Flask(__name__)

# Database configuration
DB_USER = os.environ.get('DB_USER', 'flaskapp')
DB_PASS = os.environ.get('DB_PASS', 'your-secure-password')
DB_HOST = os.environ.get('DB_HOST', 'localhost')
DB_NAME = os.environ.get('DB_NAME', 'flaskapp')

app.config['SQLALCHEMY_DATABASE_URI'] = f'postgresql://{DB_USER}:{DB_PASS}@{DB_HOST}/{DB_NAME}'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

# Models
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

# Routes
@app.route('/')
def home():
    return jsonify({
        'message': 'Welcome to Flask Task API',
        'version': '1.0.0',
        'endpoints': {
            'health': '/health',
            'tasks': '/api/tasks'
        }
    })

@app.route('/health')
def health():
    try:
        # Check database connection
        db.session.execute(db.text('SELECT 1'))
        db_status = 'healthy'
    except Exception as e:
        db_status = f'unhealthy: {str(e)}'
    
    return jsonify({
        'status': 'healthy' if db_status == 'healthy' else 'unhealthy',
        'database': db_status,
        'timestamp': datetime.utcnow().isoformat()
    })

@app.route('/api/tasks', methods=['GET'])
def get_tasks():
    tasks = Task.query.all()
    return jsonify([task.to_dict() for task in tasks])

@app.route('/api/tasks', methods=['POST'])
def create_task():
    data = request.get_json()
    if not data or 'title' not in data:
        return jsonify({'error': 'Title is required'}), 400
    
    task = Task(title=data['title'])
    db.session.add(task)
    db.session.commit()
    return jsonify(task.to_dict()), 201

@app.route('/api/tasks/<int:task_id>', methods=['PUT'])
def update_task(task_id):
    task = Task.query.get_or_404(task_id)
    data = request.get_json()
    
    if 'title' in data:
        task.title = data['title']
    if 'completed' in data:
        task.completed = data['completed']
    
    db.session.commit()
    return jsonify(task.to_dict())

@app.route('/api/tasks/<int:task_id>', methods=['DELETE'])
def delete_task(task_id):
    task = Task.query.get_or_404(task_id)
    db.session.delete(task)
    db.session.commit()
    return '', 204

# Create tables
with app.app_context():
    db.create_all()

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000, debug=True)
EOF
```

### Step 3.4: Create Requirements File

```bash
cat > requirements.txt << 'EOF'
flask==3.0.0
flask-sqlalchemy==3.1.1
psycopg2-binary==2.9.9
gunicorn==21.2.0
EOF

pip install -r requirements.txt
```

### Step 3.5: Test Application Locally

```bash
# Set environment variables
export DB_PASS='your-secure-password'

# Run Flask
python app.py

# In another terminal, test
curl http://localhost:8000/health
```

---

## Part 4: Configure Gunicorn

### Step 4.1: Create Gunicorn Configuration

```bash
cat > gunicorn.conf.py << 'EOF'
bind = '127.0.0.1:8000'
workers = 3
worker_class = 'sync'
timeout = 120
keepalive = 5
errorlog = '/var/log/gunicorn/error.log'
accesslog = '/var/log/gunicorn/access.log'
loglevel = 'info'
EOF

# Create log directory
sudo mkdir -p /var/log/gunicorn
sudo chown ec2-user:ec2-user /var/log/gunicorn
```

### Step 4.2: Create Systemd Service

```bash
sudo cat > /etc/systemd/system/flaskapp.service << 'EOF'
[Unit]
Description=Flask Application
After=network.target postgresql.service

[Service]
User=ec2-user
Group=ec2-user
WorkingDirectory=/var/www/flaskapp
Environment="PATH=/var/www/flaskapp/venv/bin"
Environment="DB_PASS=your-secure-password"
ExecStart=/var/www/flaskapp/venv/bin/gunicorn -c gunicorn.conf.py app:app
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd and start service
sudo systemctl daemon-reload
sudo systemctl start flaskapp
sudo systemctl enable flaskapp

# Check status
sudo systemctl status flaskapp
```

---

## Part 5: Configure nginx

### Step 5.1: Create nginx Configuration

```bash
sudo cat > /etc/nginx/conf.d/flaskapp.conf << 'EOF'
server {
    listen 80;
    server_name _;  # Replace with your domain

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 60s;
        proxy_read_timeout 60s;
    }

    location /health {
        proxy_pass http://127.0.0.1:8000/health;
        proxy_set_header Host $host;
    }
}
EOF

# Test nginx configuration
sudo nginx -t

# Start nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Step 5.2: Test HTTP Access

```bash
# From your local machine
curl http://$ELASTIC_IP/health
```

---

## Part 6: Configure SSL with Let's Encrypt

### Step 6.1: Configure DNS (Route 53)

```bash
# Create hosted zone if you don't have one
# aws route53 create-hosted-zone --name example.com --caller-reference $(date +%s)

# Get hosted zone ID
export HOSTED_ZONE_ID=$(aws route53 list-hosted-zones --query "HostedZones[?Name=='example.com.'].Id" --output text | cut -d'/' -f3)

# Create A record
cat > dns-record.json << EOF
{
    "Changes": [
        {
            "Action": "UPSERT",
            "ResourceRecordSet": {
                "Name": "app.example.com",
                "Type": "A",
                "TTL": 300,
                "ResourceRecords": [
                    {
                        "Value": "$ELASTIC_IP"
                    }
                ]
            }
        }
    ]
}
EOF

aws route53 change-resource-record-sets \
    --hosted-zone-id $HOSTED_ZONE_ID \
    --change-batch file://dns-record.json
```

### Step 6.2: Update nginx with Domain

```bash
# On the EC2 instance
sudo sed -i 's/server_name _;/server_name app.example.com;/' /etc/nginx/conf.d/flaskapp.conf
sudo nginx -t
sudo systemctl reload nginx
```

### Step 6.3: Obtain SSL Certificate

```bash
# Run certbot
sudo certbot --nginx -d app.example.com --non-interactive --agree-tos -m your-email@example.com

# Certbot automatically:
# - Obtains certificate
# - Configures nginx for HTTPS
# - Sets up auto-renewal
```

### Step 6.4: Verify SSL Configuration

```bash
# Check nginx config
sudo cat /etc/nginx/conf.d/flaskapp.conf

# Test HTTPS
curl https://app.example.com/health
```

### Step 6.5: Set Up Auto-Renewal

```bash
# Test renewal
sudo certbot renew --dry-run

# Certbot creates a systemd timer for auto-renewal
sudo systemctl status certbot-renew.timer
```

---

## Part 7: Test the Application

### Step 7.1: Test API Endpoints

```bash
# Health check
curl https://app.example.com/health

# Create a task
curl -X POST https://app.example.com/api/tasks \
    -H "Content-Type: application/json" \
    -d '{"title": "Learn AWS"}'

# Get all tasks
curl https://app.example.com/api/tasks

# Update a task
curl -X PUT https://app.example.com/api/tasks/1 \
    -H "Content-Type: application/json" \
    -d '{"completed": true}'

# Delete a task
curl -X DELETE https://app.example.com/api/tasks/1
```

---

## Verification Checklist

- [ ] EC2 instance running with Elastic IP
- [ ] PostgreSQL installed and configured
- [ ] Flask application deployed with Gunicorn
- [ ] nginx configured as reverse proxy
- [ ] HTTP redirects to HTTPS
- [ ] SSL certificate installed and valid
- [ ] Health endpoint returns healthy status
- [ ] API endpoints working correctly
- [ ] Services start automatically on reboot

---

## Troubleshooting

### Check Service Logs

```bash
# Flask/Gunicorn logs
sudo journalctl -u flaskapp -f
cat /var/log/gunicorn/error.log

# nginx logs
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log

# PostgreSQL logs
sudo tail -f /var/lib/pgsql/data/log/postgresql-*.log
```

### Common Issues

1. **502 Bad Gateway**
   - Check if Gunicorn is running: `sudo systemctl status flaskapp`
   - Check Gunicorn logs for errors

2. **Database connection failed**
   - Verify PostgreSQL is running: `sudo systemctl status postgresql`
   - Check credentials in environment variables

3. **SSL certificate issues**
   - Ensure DNS is properly configured
   - Check certbot logs: `sudo cat /var/log/letsencrypt/letsencrypt.log`

---

## Cleanup

```bash
# Terminate instance
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# Release Elastic IP
aws ec2 release-address --allocation-id $EIP_ALLOC_ID

# Delete security group (after instance is terminated)
aws ec2 delete-security-group --group-id $SG_ID

# Delete key pair
aws ec2 delete-key-pair --key-name flask-app-key
rm flask-app-key.pem
```

---

## Next Lab

Continue to: [Lab 2 - Highly Available 2-Tier App](./lab-02-ha-two-tier.md)
