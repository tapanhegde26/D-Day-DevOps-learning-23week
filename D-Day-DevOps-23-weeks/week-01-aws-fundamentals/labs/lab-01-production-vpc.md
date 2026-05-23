# Lab 1: Production VPC from Scratch

## Objective

Build a production-ready VPC with:
- 6 subnets across 2 Availability Zones
- Public, Private App, and Private DB tiers
- NAT Gateway for outbound internet access
- S3 Gateway Endpoint
- Proper security groups and route tables
- Bastion host for secure access

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         VPC: 10.0.0.0/16                                     │
│                         Name: prod-vpc                                       │
│                                                                              │
│  ┌─────────────────────────────────┐  ┌─────────────────────────────────┐   │
│  │      Availability Zone A        │  │      Availability Zone B        │   │
│  │                                  │  │                                  │   │
│  │  ┌────────────────────────────┐ │  │ ┌────────────────────────────┐  │   │
│  │  │   Public Subnet            │ │  │ │   Public Subnet            │  │   │
│  │  │   10.0.1.0/24              │ │  │ │   10.0.2.0/24              │  │   │
│  │  │                            │ │  │ │                            │  │   │
│  │  │  ┌──────────┐ ┌─────────┐ │ │  │ │  ┌──────────┐              │  │   │
│  │  │  │ Bastion  │ │NAT GW   │ │ │  │ │  │ (Future  │              │  │   │
│  │  │  │ Host     │ │         │ │ │  │ │  │  NAT GW) │              │  │   │
│  │  │  └──────────┘ └─────────┘ │ │  │ │  └──────────┘              │  │   │
│  │  └────────────────────────────┘ │  │ └────────────────────────────┘  │   │
│  │                                  │  │                                  │   │
│  │  ┌────────────────────────────┐ │  │ ┌────────────────────────────┐  │   │
│  │  │   Private App Subnet       │ │  │ │   Private App Subnet       │  │   │
│  │  │   10.0.10.0/24             │ │  │ │   10.0.20.0/24             │  │   │
│  │  │                            │ │  │ │                            │  │   │
│  │  │  ┌──────────┐ ┌──────────┐│ │  │ │  ┌──────────┐ ┌──────────┐ │  │   │
│  │  │  │ App      │ │ App      ││ │  │ │  │ App      │ │ App      │ │  │   │
│  │  │  │ Server   │ │ Server   ││ │  │ │  │ Server   │ │ Server   │ │  │   │
│  │  │  └──────────┘ └──────────┘│ │  │ │  └──────────┘ └──────────┘ │  │   │
│  │  └────────────────────────────┘ │  │ └────────────────────────────┘  │   │
│  │                                  │  │                                  │   │
│  │  ┌────────────────────────────┐ │  │ ┌────────────────────────────┐  │   │
│  │  │   Private DB Subnet        │ │  │ │   Private DB Subnet        │  │   │
│  │  │   10.0.100.0/24            │ │  │ │   10.0.101.0/24            │  │   │
│  │  │                            │ │  │ │                            │  │   │
│  │  │  ┌─────────────────────┐   │ │  │ │  ┌─────────────────────┐   │  │   │
│  │  │  │   RDS (future)      │   │ │  │ │  │   RDS Standby       │   │  │   │
│  │  │  └─────────────────────┘   │ │  │ │  └─────────────────────┘   │  │   │
│  │  └────────────────────────────┘ │  │ └────────────────────────────┘  │   │
│  └─────────────────────────────────┘  └─────────────────────────────────┘   │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        S3 Gateway Endpoint                            │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

- AWS Account with admin access
- AWS CLI installed and configured
- Basic understanding of networking concepts

---

## Part 1: Create the VPC

### Step 1.1: Create VPC

**AWS Console:**
1. Go to VPC Dashboard → Your VPCs → Create VPC
2. Select "VPC only"
3. Configure:
   - Name tag: `prod-vpc`
   - IPv4 CIDR: `10.0.0.0/16`
   - IPv6 CIDR: No IPv6 CIDR block
   - Tenancy: Default
4. Click "Create VPC"

**AWS CLI:**
```bash
# Create VPC
aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=prod-vpc}]'

# Note the VpcId from output (e.g., vpc-0123456789abcdef0)
export VPC_ID=vpc-0123456789abcdef0

# Enable DNS hostnames
aws ec2 modify-vpc-attribute \
    --vpc-id $VPC_ID \
    --enable-dns-hostnames '{"Value": true}'
```

### Step 1.2: Create Internet Gateway

**AWS Console:**
1. VPC Dashboard → Internet Gateways → Create internet gateway
2. Name tag: `prod-igw`
3. Click "Create internet gateway"
4. Select the IGW → Actions → Attach to VPC → Select `prod-vpc`

**AWS CLI:**
```bash
# Create Internet Gateway
aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=prod-igw}]'

export IGW_ID=igw-0123456789abcdef0

# Attach to VPC
aws ec2 attach-internet-gateway \
    --internet-gateway-id $IGW_ID \
    --vpc-id $VPC_ID
```

---

## Part 2: Create Subnets

### Step 2.1: Get Availability Zones

```bash
# List available AZs in your region
aws ec2 describe-availability-zones \
    --query 'AvailabilityZones[*].ZoneName' \
    --output text

# Example output: us-east-1a us-east-1b us-east-1c ...
# We'll use the first two
export AZ_A=us-east-1a
export AZ_B=us-east-1b
```

### Step 2.2: Create Public Subnets

**AWS Console:**
1. VPC Dashboard → Subnets → Create subnet
2. VPC: Select `prod-vpc`
3. Subnet settings:

| Subnet Name | AZ | CIDR |
|-------------|-----|------|
| prod-public-a | us-east-1a | 10.0.1.0/24 |
| prod-public-b | us-east-1b | 10.0.2.0/24 |

4. Click "Create subnet"

**AWS CLI:**
```bash
# Public Subnet A
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.1.0/24 \
    --availability-zone $AZ_A \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-public-a}]'

export PUBLIC_SUBNET_A=subnet-xxxxxxxxxxxxxxxxx

# Public Subnet B
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.2.0/24 \
    --availability-zone $AZ_B \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-public-b}]'

export PUBLIC_SUBNET_B=subnet-xxxxxxxxxxxxxxxxx

# Enable auto-assign public IP for public subnets
aws ec2 modify-subnet-attribute \
    --subnet-id $PUBLIC_SUBNET_A \
    --map-public-ip-on-launch

aws ec2 modify-subnet-attribute \
    --subnet-id $PUBLIC_SUBNET_B \
    --map-public-ip-on-launch
```

### Step 2.3: Create Private App Subnets

**AWS Console:**
Create subnets with these settings:

| Subnet Name | AZ | CIDR |
|-------------|-----|------|
| prod-private-app-a | us-east-1a | 10.0.10.0/24 |
| prod-private-app-b | us-east-1b | 10.0.20.0/24 |

**AWS CLI:**
```bash
# Private App Subnet A
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.10.0/24 \
    --availability-zone $AZ_A \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-app-a}]'

export PRIVATE_APP_SUBNET_A=subnet-xxxxxxxxxxxxxxxxx

# Private App Subnet B
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.20.0/24 \
    --availability-zone $AZ_B \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-app-b}]'

export PRIVATE_APP_SUBNET_B=subnet-xxxxxxxxxxxxxxxxx
```

### Step 2.4: Create Private DB Subnets

**AWS Console:**
Create subnets with these settings:

| Subnet Name | AZ | CIDR |
|-------------|-----|------|
| prod-private-db-a | us-east-1a | 10.0.100.0/24 |
| prod-private-db-b | us-east-1b | 10.0.101.0/24 |

**AWS CLI:**
```bash
# Private DB Subnet A
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.100.0/24 \
    --availability-zone $AZ_A \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-db-a}]'

export PRIVATE_DB_SUBNET_A=subnet-xxxxxxxxxxxxxxxxx

# Private DB Subnet B
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.101.0/24 \
    --availability-zone $AZ_B \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-db-b}]'

export PRIVATE_DB_SUBNET_B=subnet-xxxxxxxxxxxxxxxxx
```

---

## Part 3: Create NAT Gateway

### Step 3.1: Allocate Elastic IP

**AWS Console:**
1. VPC Dashboard → Elastic IPs → Allocate Elastic IP address
2. Click "Allocate"
3. Name it: `prod-nat-eip`

**AWS CLI:**
```bash
aws ec2 allocate-address \
    --domain vpc \
    --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=prod-nat-eip}]'

export EIP_ALLOC_ID=eipalloc-xxxxxxxxxxxxxxxxx
```

### Step 3.2: Create NAT Gateway

**AWS Console:**
1. VPC Dashboard → NAT Gateways → Create NAT gateway
2. Name: `prod-nat-a`
3. Subnet: `prod-public-a` (must be in public subnet!)
4. Elastic IP: Select the one you created
5. Click "Create NAT gateway"

**AWS CLI:**
```bash
aws ec2 create-nat-gateway \
    --subnet-id $PUBLIC_SUBNET_A \
    --allocation-id $EIP_ALLOC_ID \
    --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=prod-nat-a}]'

export NAT_GW_ID=nat-xxxxxxxxxxxxxxxxx

# Wait for NAT Gateway to become available (takes 1-2 minutes)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_GW_ID
```

---

## Part 4: Create Route Tables

### Step 4.1: Public Route Table

**AWS Console:**
1. VPC Dashboard → Route Tables → Create route table
2. Name: `prod-public-rt`
3. VPC: `prod-vpc`
4. Click "Create route table"
5. Select the route table → Routes tab → Edit routes
6. Add route:
   - Destination: `0.0.0.0/0`
   - Target: Internet Gateway (`prod-igw`)
7. Save changes
8. Subnet associations tab → Edit subnet associations
9. Select both public subnets

**AWS CLI:**
```bash
# Create public route table
aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-public-rt}]'

export PUBLIC_RT_ID=rtb-xxxxxxxxxxxxxxxxx

# Add route to Internet Gateway
aws ec2 create-route \
    --route-table-id $PUBLIC_RT_ID \
    --destination-cidr-block 0.0.0.0/0 \
    --gateway-id $IGW_ID

# Associate with public subnets
aws ec2 associate-route-table \
    --route-table-id $PUBLIC_RT_ID \
    --subnet-id $PUBLIC_SUBNET_A

aws ec2 associate-route-table \
    --route-table-id $PUBLIC_RT_ID \
    --subnet-id $PUBLIC_SUBNET_B
```

### Step 4.2: Private Route Table (for App Subnets)

**AWS Console:**
1. Create route table: `prod-private-rt`
2. Add route:
   - Destination: `0.0.0.0/0`
   - Target: NAT Gateway (`prod-nat-a`)
3. Associate with private app subnets

**AWS CLI:**
```bash
# Create private route table
aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-private-rt}]'

export PRIVATE_RT_ID=rtb-xxxxxxxxxxxxxxxxx

# Add route to NAT Gateway
aws ec2 create-route \
    --route-table-id $PRIVATE_RT_ID \
    --destination-cidr-block 0.0.0.0/0 \
    --nat-gateway-id $NAT_GW_ID

# Associate with private app subnets
aws ec2 associate-route-table \
    --route-table-id $PRIVATE_RT_ID \
    --subnet-id $PRIVATE_APP_SUBNET_A

aws ec2 associate-route-table \
    --route-table-id $PRIVATE_RT_ID \
    --subnet-id $PRIVATE_APP_SUBNET_B
```

### Step 4.3: Isolated Route Table (for DB Subnets)

**AWS Console:**
1. Create route table: `prod-db-rt`
2. NO additional routes (only local route)
3. Associate with private DB subnets

**AWS CLI:**
```bash
# Create DB route table (no internet access)
aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-db-rt}]'

export DB_RT_ID=rtb-xxxxxxxxxxxxxxxxx

# Associate with DB subnets (no additional routes needed)
aws ec2 associate-route-table \
    --route-table-id $DB_RT_ID \
    --subnet-id $PRIVATE_DB_SUBNET_A

aws ec2 associate-route-table \
    --route-table-id $DB_RT_ID \
    --subnet-id $PRIVATE_DB_SUBNET_B
```

---

## Part 5: Create S3 Gateway Endpoint

### Step 5.1: Create Endpoint

**AWS Console:**
1. VPC Dashboard → Endpoints → Create endpoint
2. Name: `prod-s3-endpoint`
3. Service category: AWS services
4. Services: Search for "s3" → Select `com.amazonaws.us-east-1.s3` (Gateway type)
5. VPC: `prod-vpc`
6. Route tables: Select all three route tables
7. Policy: Full access
8. Click "Create endpoint"

**AWS CLI:**
```bash
aws ec2 create-vpc-endpoint \
    --vpc-id $VPC_ID \
    --service-name com.amazonaws.us-east-1.s3 \
    --route-table-ids $PUBLIC_RT_ID $PRIVATE_RT_ID $DB_RT_ID \
    --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=prod-s3-endpoint}]'
```

---

## Part 6: Create Security Groups

### Step 6.1: Bastion Security Group

**AWS Console:**
1. VPC Dashboard → Security Groups → Create security group
2. Name: `prod-bastion-sg`
3. Description: Security group for bastion host
4. VPC: `prod-vpc`
5. Inbound rules:
   - Type: SSH, Port: 22, Source: Your IP (or 0.0.0.0/0 for testing)
6. Outbound rules: Keep default (all traffic)

**AWS CLI:**
```bash
# Create bastion security group
aws ec2 create-security-group \
    --group-name prod-bastion-sg \
    --description "Security group for bastion host" \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=prod-bastion-sg}]'

export BASTION_SG_ID=sg-xxxxxxxxxxxxxxxxx

# Add SSH inbound rule (replace YOUR_IP with your actual IP)
aws ec2 authorize-security-group-ingress \
    --group-id $BASTION_SG_ID \
    --protocol tcp \
    --port 22 \
    --cidr YOUR_IP/32
```

### Step 6.2: App Security Group

**AWS Console:**
1. Create security group: `prod-app-sg`
2. Inbound rules:
   - Type: SSH, Port: 22, Source: `prod-bastion-sg`
   - Type: Custom TCP, Port: 8080, Source: 10.0.0.0/16 (VPC CIDR)
3. Outbound rules: Keep default

**AWS CLI:**
```bash
# Create app security group
aws ec2 create-security-group \
    --group-name prod-app-sg \
    --description "Security group for application servers" \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=prod-app-sg}]'

export APP_SG_ID=sg-xxxxxxxxxxxxxxxxx

# Allow SSH from bastion
aws ec2 authorize-security-group-ingress \
    --group-id $APP_SG_ID \
    --protocol tcp \
    --port 22 \
    --source-group $BASTION_SG_ID

# Allow app traffic from within VPC
aws ec2 authorize-security-group-ingress \
    --group-id $APP_SG_ID \
    --protocol tcp \
    --port 8080 \
    --cidr 10.0.0.0/16
```

### Step 6.3: Database Security Group

**AWS Console:**
1. Create security group: `prod-db-sg`
2. Inbound rules:
   - Type: PostgreSQL, Port: 5432, Source: `prod-app-sg`
3. Outbound rules: Remove all (databases don't need outbound)

**AWS CLI:**
```bash
# Create DB security group
aws ec2 create-security-group \
    --group-name prod-db-sg \
    --description "Security group for databases" \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=prod-db-sg}]'

export DB_SG_ID=sg-xxxxxxxxxxxxxxxxx

# Allow PostgreSQL from app security group only
aws ec2 authorize-security-group-ingress \
    --group-id $DB_SG_ID \
    --protocol tcp \
    --port 5432 \
    --source-group $APP_SG_ID

# Remove default outbound rule and add none (optional, for extra security)
aws ec2 revoke-security-group-egress \
    --group-id $DB_SG_ID \
    --protocol all \
    --cidr 0.0.0.0/0
```

---

## Part 7: Launch Bastion Host

### Step 7.1: Create Key Pair

**AWS Console:**
1. EC2 Dashboard → Key Pairs → Create key pair
2. Name: `prod-bastion-key`
3. Type: RSA
4. Format: .pem (for Linux/Mac) or .ppk (for Windows/PuTTY)
5. Download and save securely

**AWS CLI:**
```bash
aws ec2 create-key-pair \
    --key-name prod-bastion-key \
    --query 'KeyMaterial' \
    --output text > prod-bastion-key.pem

chmod 400 prod-bastion-key.pem
```

### Step 7.2: Launch Bastion Instance

**AWS Console:**
1. EC2 Dashboard → Launch Instance
2. Name: `prod-bastion`
3. AMI: Amazon Linux 2023
4. Instance type: t2.micro (free tier)
5. Key pair: `prod-bastion-key`
6. Network settings:
   - VPC: `prod-vpc`
   - Subnet: `prod-public-a`
   - Auto-assign public IP: Enable
   - Security group: `prod-bastion-sg`
7. Launch instance

**AWS CLI:**
```bash
# Get latest Amazon Linux 2023 AMI
AMI_ID=$(aws ec2 describe-images \
    --owners amazon \
    --filters "Name=name,Values=al2023-ami-*-x86_64" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
    --output text)

# Launch bastion
aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t2.micro \
    --key-name prod-bastion-key \
    --subnet-id $PUBLIC_SUBNET_A \
    --security-group-ids $BASTION_SG_ID \
    --associate-public-ip-address \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=prod-bastion}]'
```

---

## Part 8: Launch Private App Instance

### Step 8.1: Create IAM Role for SSM

**AWS Console:**
1. IAM Dashboard → Roles → Create role
2. Trusted entity: AWS service → EC2
3. Permissions: Search and select `AmazonSSMManagedInstanceCore`
4. Role name: `prod-ec2-ssm-role`
5. Create role

### Step 8.2: Launch Private Instance

**AWS Console:**
1. EC2 Dashboard → Launch Instance
2. Name: `prod-app-server`
3. AMI: Amazon Linux 2023
4. Instance type: t2.micro
5. Key pair: `prod-bastion-key`
6. Network settings:
   - VPC: `prod-vpc`
   - Subnet: `prod-private-app-a`
   - Auto-assign public IP: Disable
   - Security group: `prod-app-sg`
7. Advanced details:
   - IAM instance profile: `prod-ec2-ssm-role`
8. Launch instance

---

## Part 9: Test Connectivity

### Test 1: SSH to Bastion

```bash
# Get bastion public IP
BASTION_IP=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=prod-bastion" \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text)

# SSH to bastion
ssh -i prod-bastion-key.pem ec2-user@$BASTION_IP
```

### Test 2: SSH from Bastion to Private Instance

```bash
# On bastion, first copy the key (or use SSH agent forwarding)
# Get private instance IP
PRIVATE_IP=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=prod-app-server" \
    --query 'Reservations[0].Instances[0].PrivateIpAddress' \
    --output text)

# From bastion
ssh -i prod-bastion-key.pem ec2-user@$PRIVATE_IP
```

### Test 3: Internet Access from Private Instance

```bash
# On private instance
curl -I https://aws.amazon.com

# Should work via NAT Gateway
```

### Test 4: S3 Access via Endpoint

```bash
# On private instance
aws s3 ls

# Should work via S3 Gateway Endpoint (no internet needed)
```

### Test 5: SSM Session Manager (No SSH Required)

```bash
# From your local machine
aws ssm start-session --target i-xxxxxxxxxxxxxxxxx
```

---

## Verification Checklist

- [ ] VPC created with correct CIDR (10.0.0.0/16)
- [ ] 6 subnets created across 2 AZs
- [ ] Internet Gateway attached to VPC
- [ ] NAT Gateway in public subnet
- [ ] Route tables configured correctly:
  - [ ] Public RT → IGW
  - [ ] Private RT → NAT GW
  - [ ] DB RT → Local only
- [ ] S3 Gateway Endpoint created
- [ ] Security groups with least-privilege rules
- [ ] Bastion host accessible via SSH
- [ ] Private instance accessible via bastion
- [ ] Private instance can reach internet via NAT
- [ ] Private instance can access S3 via endpoint

---

## Cost Awareness

**Resources that cost money:**
- NAT Gateway: ~$0.045/hour + data processing
- Elastic IP (if not attached): ~$0.005/hour
- EC2 instances: t2.micro is free tier eligible

**To minimize costs during learning:**
1. Stop EC2 instances when not in use
2. Delete NAT Gateway when not needed (can recreate)
3. Release unattached Elastic IPs

---

## Cleanup

To avoid charges, delete resources in this order:

```bash
# 1. Terminate EC2 instances
aws ec2 terminate-instances --instance-ids i-xxx i-yyy

# 2. Delete NAT Gateway
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW_ID

# 3. Wait for NAT Gateway to delete, then release EIP
aws ec2 release-address --allocation-id $EIP_ALLOC_ID

# 4. Delete VPC Endpoint
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-xxx

# 5. Delete subnets
aws ec2 delete-subnet --subnet-id $PUBLIC_SUBNET_A
# ... repeat for all subnets

# 6. Delete route tables (except main)
aws ec2 delete-route-table --route-table-id $PUBLIC_RT_ID
# ... repeat for custom route tables

# 7. Detach and delete Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# 8. Delete security groups (except default)
aws ec2 delete-security-group --group-id $BASTION_SG_ID
# ... repeat for all custom security groups

# 9. Delete VPC
aws ec2 delete-vpc --vpc-id $VPC_ID
```

---

## Next Lab

Continue to: [Lab 2 - S3 Static Website with CloudFront](./lab-02-s3-cloudfront.md)
