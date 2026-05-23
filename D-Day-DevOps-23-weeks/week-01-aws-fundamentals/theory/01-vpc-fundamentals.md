# Week 1: AWS VPC Fundamentals

## Introduction to Amazon VPC

A **Virtual Private Cloud (VPC)** is your own isolated section of the AWS cloud where you can launch AWS resources in a virtual network that you define. Think of it as your own private data center in the cloud.

### Why VPC Matters in Production

In real-world production environments:
- **Security**: VPCs provide network isolation - your resources are not exposed to the public internet by default
- **Compliance**: Many regulations (HIPAA, PCI-DSS, SOC2) require network segmentation
- **Cost Control**: Proper VPC design can reduce data transfer costs significantly
- **Scalability**: Well-architected VPCs can grow with your application

---

## VPC Core Components

### 1. CIDR Blocks (IP Address Ranges)

CIDR (Classless Inter-Domain Routing) defines the IP address range for your VPC.

```
Example: 10.0.0.0/16
- 10.0.0.0 = Network address
- /16 = Subnet mask (65,536 IP addresses)
```

**Common CIDR blocks for VPCs:**
| CIDR Block | Total IPs | Use Case |
|------------|-----------|----------|
| /16 | 65,536 | Large production VPCs |
| /20 | 4,096 | Medium workloads |
| /24 | 256 | Small dev/test environments |

**Production Tip**: Always plan for growth. Start with /16 for production VPCs - you can't change the CIDR block later without recreating the VPC.

### 2. Subnets

Subnets are subdivisions of your VPC's IP range. Each subnet exists in a single Availability Zone.

**Types of Subnets:**

| Type | Internet Access | Use Case |
|------|-----------------|----------|
| Public | Direct via IGW | Load balancers, bastion hosts, NAT Gateways |
| Private | Via NAT Gateway | Application servers, containers |
| Isolated/DB | None | Databases, sensitive data stores |

**Subnet Sizing Best Practice:**
```
VPC: 10.0.0.0/16

Public Subnets (small - only for load balancers/NAT):
  - 10.0.1.0/24 (AZ-a) - 256 IPs
  - 10.0.2.0/24 (AZ-b) - 256 IPs

Private App Subnets (larger - for application workloads):
  - 10.0.10.0/20 (AZ-a) - 4,096 IPs
  - 10.0.26.0/20 (AZ-b) - 4,096 IPs

Private DB Subnets (medium - for databases):
  - 10.0.100.0/24 (AZ-a) - 256 IPs
  - 10.0.101.0/24 (AZ-b) - 256 IPs
```

**AWS Reserved IPs**: In every subnet, AWS reserves 5 IP addresses:
- .0 - Network address
- .1 - VPC router
- .2 - DNS server
- .3 - Reserved for future use
- .255 - Broadcast address (not supported in VPC)

### 3. Internet Gateway (IGW)

An Internet Gateway allows communication between your VPC and the internet.

**Key Points:**
- One IGW per VPC
- Horizontally scaled, redundant, and highly available
- No bandwidth constraints
- Free (you pay for data transfer, not the IGW itself)

```
┌─────────────────────────────────────────────────────────────┐
│                         INTERNET                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Internet Gateway │
                    └─────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                           VPC                                │
│  ┌─────────────────┐              ┌─────────────────┐       │
│  │  Public Subnet  │              │  Public Subnet  │       │
│  │     (AZ-a)      │              │     (AZ-b)      │       │
│  └─────────────────┘              └─────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

### 4. NAT Gateway

NAT (Network Address Translation) Gateway allows instances in private subnets to access the internet while preventing inbound connections.

**Why NAT Gateway?**
- Private instances need to download updates, packages
- Pull container images from public registries
- Access external APIs
- But should NOT be directly accessible from internet

**NAT Gateway vs NAT Instance:**
| Feature | NAT Gateway | NAT Instance |
|---------|-------------|--------------|
| Availability | Highly available in AZ | Single point of failure |
| Bandwidth | Up to 100 Gbps | Depends on instance type |
| Maintenance | Managed by AWS | You manage patching |
| Cost | ~$0.045/hour + data | Instance cost + data |
| Security Groups | Not supported | Supported |

**Production Pattern**: Deploy NAT Gateway in each AZ for high availability:

```
┌─────────────────────────────────────────────────────────────┐
│                           VPC                                │
│                                                              │
│  AZ-a                              AZ-b                      │
│  ┌─────────────────┐              ┌─────────────────┐       │
│  │  Public Subnet  │              │  Public Subnet  │       │
│  │  ┌───────────┐  │              │  ┌───────────┐  │       │
│  │  │NAT Gateway│  │              │  │NAT Gateway│  │       │
│  │  └───────────┘  │              │  └───────────┘  │       │
│  └────────┬────────┘              └────────┬────────┘       │
│           │                                │                 │
│  ┌────────▼────────┐              ┌────────▼────────┐       │
│  │ Private Subnet  │              │ Private Subnet  │       │
│  │  (App Servers)  │              │  (App Servers)  │       │
│  └─────────────────┘              └─────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

### 5. Route Tables

Route tables contain rules (routes) that determine where network traffic is directed.

**Default Route Table:**
Every VPC has a main route table. By default, it only has a local route:
```
Destination     Target
10.0.0.0/16     local      # Traffic within VPC stays in VPC
```

**Public Subnet Route Table:**
```
Destination     Target
10.0.0.0/16     local
0.0.0.0/0       igw-xxx    # All other traffic goes to Internet Gateway
```

**Private Subnet Route Table:**
```
Destination     Target
10.0.0.0/16     local
0.0.0.0/0       nat-xxx    # All other traffic goes to NAT Gateway
```

**Isolated/DB Subnet Route Table:**
```
Destination     Target
10.0.0.0/16     local      # Only local traffic - no internet access
```

---

## Security in VPC

### Security Groups (Stateful Firewall)

Security Groups act as a virtual firewall at the **instance level**.

**Key Characteristics:**
- **Stateful**: If you allow inbound traffic, the response is automatically allowed
- **Allow rules only**: You cannot create deny rules
- **Default behavior**: All inbound denied, all outbound allowed

**Production Example - Web Application:**

```
# ALB Security Group
Inbound:
  - Port 443 (HTTPS) from 0.0.0.0/0
  - Port 80 (HTTP) from 0.0.0.0/0 (redirect to HTTPS)
Outbound:
  - All traffic to App Security Group

# App Security Group  
Inbound:
  - Port 8080 from ALB Security Group only
Outbound:
  - Port 5432 to DB Security Group
  - Port 443 to 0.0.0.0/0 (for external API calls)

# DB Security Group
Inbound:
  - Port 5432 from App Security Group only
Outbound:
  - None (databases don't need outbound)
```

### Network ACLs (Stateless Firewall)

NACLs operate at the **subnet level**.

**Key Characteristics:**
- **Stateless**: You must explicitly allow both inbound AND outbound traffic
- **Allow AND Deny rules**: Can block specific IPs
- **Rule numbers**: Evaluated in order (lowest first)
- **Default NACL**: Allows all traffic

**When to Use NACLs:**
- Block specific IP addresses (e.g., known attackers)
- Add an extra layer of defense for sensitive subnets
- Compliance requirements for defense-in-depth

**Example - DB Subnet NACL:**
```
Inbound Rules:
Rule#   Type        Port    Source          Action
100     PostgreSQL  5432    10.0.10.0/20    ALLOW   # From app subnet AZ-a
110     PostgreSQL  5432    10.0.26.0/20    ALLOW   # From app subnet AZ-b
*       All         All     0.0.0.0/0       DENY    # Deny everything else

Outbound Rules:
Rule#   Type        Port        Destination     Action
100     Custom TCP  1024-65535  10.0.10.0/20    ALLOW   # Ephemeral ports to app
110     Custom TCP  1024-65535  10.0.26.0/20    ALLOW
*       All         All         0.0.0.0/0       DENY
```

### Security Groups vs NACLs

| Feature | Security Groups | NACLs |
|---------|-----------------|-------|
| Level | Instance | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Rule Processing | All rules evaluated | First match wins |
| Default | Deny all inbound | Allow all |

---

## VPC Endpoints

VPC Endpoints allow private connections to AWS services without using the internet.

### Gateway Endpoints (Free)

For S3 and DynamoDB only.

**Benefits:**
- No data transfer charges for S3 access
- Traffic stays on AWS network
- Better security (no internet exposure)

```
┌─────────────────────────────────────────────────────────────┐
│                           VPC                                │
│                                                              │
│  ┌─────────────────┐         ┌─────────────────┐            │
│  │ Private Subnet  │         │  S3 Gateway     │            │
│  │                 │────────▶│    Endpoint     │───────▶ S3 │
│  │  (App Server)   │         │                 │            │
│  └─────────────────┘         └─────────────────┘            │
│                                                              │
│  Route Table:                                                │
│  Destination          Target                                 │
│  10.0.0.0/16          local                                  │
│  pl-xxx (S3 prefix)   vpce-xxx                              │
└─────────────────────────────────────────────────────────────┘
```

### Interface Endpoints (Paid)

For most other AWS services (ECR, Secrets Manager, CloudWatch, etc.)

**Benefits:**
- Private DNS resolution
- Access AWS services without NAT Gateway
- Required for some compliance scenarios

**Cost Consideration:**
- ~$0.01/hour per AZ
- Plus data processing charges
- Can be expensive at scale - evaluate carefully

---

## VPC Peering vs Transit Gateway

### VPC Peering

Direct connection between two VPCs.

**Characteristics:**
- One-to-one connection
- No transitive routing (A↔B and B↔C doesn't mean A↔C)
- Can peer across regions and accounts
- No bandwidth limits
- Free (pay only for data transfer)

**Use Case**: Simple architectures with 2-3 VPCs

### Transit Gateway

Hub-and-spoke model for connecting multiple VPCs.

**Characteristics:**
- Central hub for all VPC connections
- Transitive routing supported
- Can connect VPNs and Direct Connect
- Costs ~$0.05/hour + data processing

**Use Case**: Enterprise with many VPCs, hybrid cloud

```
VPC Peering (Mesh):              Transit Gateway (Hub):
                                 
  VPC-A ←──→ VPC-B                    VPC-A
    ↑  ╲   ╱  ↑                         │
    │   ╲ ╱   │                         ▼
    │    ╳    │                   ┌─────────────┐
    │   ╱ ╲   │                   │   Transit   │
    ↓  ╱   ╲  ↓                   │   Gateway   │
  VPC-C ←──→ VPC-D                └─────────────┘
                                    ▲    │    ▲
  6 peering connections             │    ▼    │
  for 4 VPCs                     VPC-B VPC-C VPC-D
                                 
                                  1 TGW for any number
                                  of VPCs
```

---

## Production VPC Architecture

Here's a complete production-ready VPC architecture:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              VPC (10.0.0.0/16)                               │
│                                                                              │
│  ┌─────────────────────────────────┐  ┌─────────────────────────────────┐   │
│  │         Availability Zone A      │  │         Availability Zone B      │   │
│  │                                  │  │                                  │   │
│  │  ┌────────────────────────────┐ │  │ ┌────────────────────────────┐  │   │
│  │  │   Public Subnet            │ │  │ │   Public Subnet            │  │   │
│  │  │   10.0.1.0/24              │ │  │ │   10.0.2.0/24              │  │   │
│  │  │  ┌─────┐    ┌─────────┐   │ │  │ │  ┌─────┐    ┌─────────┐   │  │   │
│  │  │  │ ALB │    │NAT GW   │   │ │  │ │  │ ALB │    │NAT GW   │   │  │   │
│  │  │  └─────┘    └─────────┘   │ │  │ │  └─────┘    └─────────┘   │  │   │
│  │  └────────────────────────────┘ │  │ └────────────────────────────┘  │   │
│  │                                  │  │                                  │   │
│  │  ┌────────────────────────────┐ │  │ ┌────────────────────────────┐  │   │
│  │  │   Private App Subnet       │ │  │ │   Private App Subnet       │  │   │
│  │  │   10.0.10.0/20             │ │  │ │   10.0.26.0/20             │  │   │
│  │  │  ┌─────┐ ┌─────┐ ┌─────┐  │ │  │ │  ┌─────┐ ┌─────┐ ┌─────┐  │  │   │
│  │  │  │ ECS │ │ ECS │ │ ECS │  │ │  │ │  │ ECS │ │ ECS │ │ ECS │  │  │   │
│  │  │  └─────┘ └─────┘ └─────┘  │ │  │ │  └─────┘ └─────┘ └─────┘  │  │   │
│  │  └────────────────────────────┘ │  │ └────────────────────────────┘  │   │
│  │                                  │  │                                  │   │
│  │  ┌────────────────────────────┐ │  │ ┌────────────────────────────┐  │   │
│  │  │   Private DB Subnet        │ │  │ │   Private DB Subnet        │  │   │
│  │  │   10.0.100.0/24            │ │  │ │   10.0.101.0/24            │  │   │
│  │  │  ┌─────────────────────┐   │ │  │ │  ┌─────────────────────┐   │  │   │
│  │  │  │   RDS Primary       │   │ │  │ │  │   RDS Standby       │   │  │   │
│  │  │  └─────────────────────┘   │ │  │ │  └─────────────────────┘   │  │   │
│  │  └────────────────────────────┘ │  │ └────────────────────────────┘  │   │
│  └─────────────────────────────────┘  └─────────────────────────────────┘   │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        S3 Gateway Endpoint                            │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                            ┌─────────────────┐
                            │ Internet Gateway │
                            └─────────────────┘
                                      │
                                      ▼
                                  INTERNET
```

---

## Key Takeaways

1. **Plan your CIDR blocks carefully** - You can't change them later
2. **Use multiple AZs** - Single AZ = single point of failure
3. **Minimize public subnets** - Only what needs direct internet access
4. **Use Security Groups as primary defense** - NACLs for additional layer
5. **VPC Endpoints save money** - Especially S3 Gateway Endpoint (free!)
6. **NAT Gateway per AZ** - For high availability
7. **Least privilege everywhere** - Security groups should be as restrictive as possible

---

## Next Steps

In the lab, you will:
1. Create a production VPC from scratch using AWS Console
2. Set up all networking components
3. Deploy a bastion host and test connectivity
4. Configure S3 Gateway Endpoint

Continue to: [Lab 1 - Production VPC](../labs/lab-01-production-vpc.md)
