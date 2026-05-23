# Production EKS Setup

## Learning Objectives
- Create production-ready EKS clusters with eksctl
- Configure essential EKS add-ons
- Implement IRSA (IAM Roles for Service Accounts)
- Set up AWS Load Balancer Controller

---

## 1. EKS Overview

Amazon Elastic Kubernetes Service (EKS) is a **managed Kubernetes service** that runs the control plane for you.

### EKS Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AWS ACCOUNT                                     │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                    EKS CONTROL PLANE (AWS Managed)                     │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐  │  │
│  │  │  API Server  │ │    etcd      │ │  Scheduler   │ │ Controllers │  │  │
│  │  │  (HA across  │ │  (HA across  │ │              │ │             │  │  │
│  │  │   3 AZs)     │ │   3 AZs)     │ │              │ │             │  │  │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    │ ENI (Elastic Network Interface)         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                           YOUR VPC                                     │  │
│  │  ┌─────────────────────┐  ┌─────────────────────┐  ┌───────────────┐  │  │
│  │  │   Private Subnet    │  │   Private Subnet    │  │ Private Subnet│  │  │
│  │  │      (AZ-a)         │  │      (AZ-b)         │  │    (AZ-c)     │  │  │
│  │  │  ┌──────────────┐   │  │  ┌──────────────┐   │  │ ┌───────────┐ │  │  │
│  │  │  │ Worker Node  │   │  │  │ Worker Node  │   │  │ │Worker Node│ │  │  │
│  │  │  │  (EC2/Fargate)│  │  │  │  (EC2/Fargate)│  │  │ │           │ │  │  │
│  │  │  └──────────────┘   │  │  └──────────────┘   │  │ └───────────┘ │  │  │
│  │  └─────────────────────┘  └─────────────────────┘  └───────────────┘  │  │
│  │                                                                        │  │
│  │  ┌─────────────────────┐  ┌─────────────────────┐  ┌───────────────┐  │  │
│  │  │   Public Subnet     │  │   Public Subnet     │  │ Public Subnet │  │  │
│  │  │   (NAT Gateway)     │  │   (NAT Gateway)     │  │               │  │  │
│  │  └─────────────────────┘  └─────────────────────┘  └───────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### EKS vs Self-Managed Kubernetes

```yaml
EKS_Benefits:
  Managed_Control_Plane:
    - AWS manages API server, etcd, scheduler
    - Automatic upgrades available
    - HA across 3 AZs by default
    - No control plane costs (just $0.10/hour per cluster)
    
  AWS_Integration:
    - IAM for authentication
    - VPC networking (native IPs)
    - ELB/ALB integration
    - EBS/EFS for storage
    - CloudWatch for logging
    
  Security:
    - Managed security patches
    - Encryption at rest (etcd)
    - Private API endpoint option
    - Security groups for pods
```

---

## 2. eksctl - The EKS CLI

eksctl is the **official CLI tool** for creating and managing EKS clusters.

### Installation

```bash
# macOS
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl

# Linux
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Verify
eksctl version
```

### Basic Cluster Creation

```bash
# Simple cluster (not recommended for production)
eksctl create cluster --name my-cluster --region us-west-2

# This creates:
# - VPC with public/private subnets
# - EKS control plane
# - Managed node group (2 x m5.large)
# - IAM roles and policies
```

### Production Cluster Configuration

Create `cluster-config.yaml`:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-cluster
  region: us-west-2
  version: "1.29"
  tags:
    Environment: production
    Team: platform

# Use existing VPC (recommended for production)
vpc:
  id: vpc-0123456789abcdef0
  subnets:
    private:
      us-west-2a:
        id: subnet-private-a
      us-west-2b:
        id: subnet-private-b
      us-west-2c:
        id: subnet-private-c
    public:
      us-west-2a:
        id: subnet-public-a
      us-west-2b:
        id: subnet-public-b
      us-west-2c:
        id: subnet-public-c

# Or let eksctl create VPC
# vpc:
#   cidr: 10.0.0.0/16
#   nat:
#     gateway: HighlyAvailable  # One NAT per AZ

# IAM OIDC provider (required for IRSA)
iam:
  withOIDC: true
  serviceAccounts:
    # AWS Load Balancer Controller
    - metadata:
        name: aws-load-balancer-controller
        namespace: kube-system
      wellKnownPolicies:
        awsLoadBalancerController: true
    # External DNS
    - metadata:
        name: external-dns
        namespace: kube-system
      wellKnownPolicies:
        externalDNS: true
    # Cluster Autoscaler
    - metadata:
        name: cluster-autoscaler
        namespace: kube-system
      wellKnownPolicies:
        autoScaler: true
    # EBS CSI Driver
    - metadata:
        name: ebs-csi-controller-sa
        namespace: kube-system
      wellKnownPolicies:
        ebsCSIController: true

# Managed Node Groups
managedNodeGroups:
  - name: general-workers
    instanceType: m5.large
    desiredCapacity: 3
    minSize: 2
    maxSize: 10
    volumeSize: 100
    volumeType: gp3
    privateNetworking: true
    labels:
      role: general
    tags:
      k8s.io/cluster-autoscaler/enabled: "true"
      k8s.io/cluster-autoscaler/production-cluster: "owned"
    iam:
      withAddonPolicies:
        imageBuilder: true
        autoScaler: true
        ebs: true
        efs: true
        cloudWatch: true
        
  - name: spot-workers
    instanceTypes: ["m5.large", "m5a.large", "m4.large"]
    spot: true
    desiredCapacity: 2
    minSize: 0
    maxSize: 20
    privateNetworking: true
    labels:
      role: spot
      lifecycle: spot
    taints:
      - key: spot
        value: "true"
        effect: NoSchedule

# Add-ons
addons:
  - name: vpc-cni
    version: latest
    attachPolicyARNs:
      - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
  - name: coredns
    version: latest
  - name: kube-proxy
    version: latest
  - name: aws-ebs-csi-driver
    version: latest
    serviceAccountRoleARN: arn:aws:iam::ACCOUNT_ID:role/AmazonEKS_EBS_CSI_DriverRole

# CloudWatch logging
cloudWatch:
  clusterLogging:
    enableTypes:
      - api
      - audit
      - authenticator
      - controllerManager
      - scheduler
```

Create the cluster:

```bash
# Create cluster from config
eksctl create cluster -f cluster-config.yaml

# This takes 15-20 minutes

# Verify
kubectl get nodes
kubectl get pods -A
```

---

## 3. IRSA (IAM Roles for Service Accounts)

IRSA allows Kubernetes pods to assume **IAM roles** without using node instance profiles.

### How IRSA Works

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           IRSA FLOW                                          │
│                                                                              │
│  1. Pod with ServiceAccount requests AWS credentials                         │
│                     │                                                        │
│                     ▼                                                        │
│  2. kubelet injects OIDC token into pod                                     │
│     (via projected volume)                                                   │
│                     │                                                        │
│                     ▼                                                        │
│  3. AWS SDK in pod calls STS AssumeRoleWithWebIdentity                      │
│     with OIDC token                                                          │
│                     │                                                        │
│                     ▼                                                        │
│  4. STS validates token with EKS OIDC provider                              │
│                     │                                                        │
│                     ▼                                                        │
│  5. STS returns temporary credentials                                        │
│                     │                                                        │
│                     ▼                                                        │
│  6. Pod uses credentials to access AWS services                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Enable OIDC Provider

```bash
# Check if OIDC provider exists
aws eks describe-cluster --name production-cluster --query "cluster.identity.oidc.issuer" --output text

# Create OIDC provider (if not using eksctl)
eksctl utils associate-iam-oidc-provider --cluster production-cluster --approve
```

### Create IAM Role for Service Account

```bash
# Using eksctl
eksctl create iamserviceaccount \
  --cluster=production-cluster \
  --namespace=my-app \
  --name=my-app-sa \
  --attach-policy-arn=arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve

# This creates:
# 1. IAM role with trust policy for the service account
# 2. Kubernetes ServiceAccount with annotation
```

### Manual IRSA Setup

```yaml
# 1. Create IAM Trust Policy
# trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/oidc.eks.REGION.amazonaws.com/id/OIDC_ID"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.REGION.amazonaws.com/id/OIDC_ID:sub": "system:serviceaccount:NAMESPACE:SERVICE_ACCOUNT_NAME",
          "oidc.eks.REGION.amazonaws.com/id/OIDC_ID:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

```bash
# 2. Create IAM Role
aws iam create-role \
  --role-name my-app-role \
  --assume-role-policy-document file://trust-policy.json

# 3. Attach policies
aws iam attach-role-policy \
  --role-name my-app-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

```yaml
# 4. Create ServiceAccount with annotation
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: my-app
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/my-app-role
```

```yaml
# 5. Use ServiceAccount in Pod
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: my-app
spec:
  serviceAccountName: my-app-sa
  containers:
  - name: app
    image: amazon/aws-cli
    command: ["aws", "s3", "ls"]
```

---

## 4. AWS Load Balancer Controller

The AWS Load Balancer Controller manages **ALB** (Application Load Balancer) and **NLB** (Network Load Balancer) for Kubernetes.

### Installation

```bash
# 1. Create IAM policy
curl -o iam_policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.7.0/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

# 2. Create service account with IRSA
eksctl create iamserviceaccount \
  --cluster=production-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

# 3. Install using Helm
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=production-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

# 4. Verify
kubectl get deployment -n kube-system aws-load-balancer-controller
```

### ALB Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: my-app
  annotations:
    # Use ALB
    kubernetes.io/ingress.class: alb
    # Or use IngressClass
    # ingressClassName: alb
    
    # ALB configuration
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:REGION:ACCOUNT:certificate/CERT_ID
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    
    # Health check
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: '15'
    
    # WAF integration
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:REGION:ACCOUNT:regional/webacl/NAME/ID
    
    # Access logs
    alb.ingress.kubernetes.io/load-balancer-attributes: access_logs.s3.enabled=true,access_logs.s3.bucket=my-alb-logs
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
```

### NLB Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-nlb
  namespace: my-app
  annotations:
    # Use NLB
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    
    # Cross-zone load balancing
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    
    # Health check
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-protocol: HTTP
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-path: /health
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 443
    targetPort: 8080
```

---

## 5. Essential EKS Add-ons

### CoreDNS

```bash
# Update CoreDNS
eksctl update addon --name coredns --cluster production-cluster --force

# Scale CoreDNS for production
kubectl scale deployment coredns -n kube-system --replicas=3
```

### VPC CNI

```bash
# Enable prefix delegation for more IPs per node
kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true

# Enable network policy support
kubectl set env daemonset aws-node -n kube-system ENABLE_NETWORK_POLICY_CONTROLLER=true
```

### EBS CSI Driver

```yaml
# StorageClass for gp3 volumes
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### Cluster Autoscaler

```bash
# Install Cluster Autoscaler
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=production-cluster \
  --set awsRegion=us-west-2 \
  --set rbac.serviceAccount.create=false \
  --set rbac.serviceAccount.name=cluster-autoscaler
```

---

## 6. ExternalDNS

ExternalDNS automatically manages **Route 53** DNS records for Kubernetes resources.

### Installation

```bash
# Create IAM policy
cat > external-dns-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "route53:ChangeResourceRecordSets"
      ],
      "Resource": [
        "arn:aws:route53:::hostedzone/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "route53:ListHostedZones",
        "route53:ListResourceRecordSets"
      ],
      "Resource": ["*"]
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name ExternalDNSPolicy \
  --policy-document file://external-dns-policy.json

# Create service account
eksctl create iamserviceaccount \
  --cluster=production-cluster \
  --namespace=kube-system \
  --name=external-dns \
  --attach-policy-arn=arn:aws:iam::ACCOUNT_ID:policy/ExternalDNSPolicy \
  --approve

# Install ExternalDNS
helm repo add external-dns https://kubernetes-sigs.github.io/external-dns/
helm install external-dns external-dns/external-dns \
  --namespace kube-system \
  --set provider=aws \
  --set aws.zoneType=public \
  --set domainFilters[0]=example.com \
  --set serviceAccount.create=false \
  --set serviceAccount.name=external-dns
```

### Usage

```yaml
# Ingress with ExternalDNS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  annotations:
    external-dns.alpha.kubernetes.io/hostname: app.example.com
    external-dns.alpha.kubernetes.io/ttl: "300"
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app
            port:
              number: 80
```

---

## 7. Production Checklist

```yaml
Production_Checklist:
  Networking:
    - [ ] Private subnets for worker nodes
    - [ ] NAT Gateway for outbound traffic
    - [ ] VPC endpoints for AWS services
    - [ ] Network policies enabled
    
  Security:
    - [ ] IRSA for all AWS access
    - [ ] Private API endpoint (optional)
    - [ ] Secrets encryption with KMS
    - [ ] Pod security standards
    - [ ] RBAC configured
    
  Reliability:
    - [ ] Multi-AZ node groups
    - [ ] Cluster Autoscaler configured
    - [ ] PodDisruptionBudgets for critical apps
    - [ ] Resource requests/limits set
    
  Observability:
    - [ ] Control plane logging enabled
    - [ ] Container Insights enabled
    - [ ] Prometheus/Grafana deployed
    - [ ] Alerting configured
    
  Cost_Optimization:
    - [ ] Spot instances for non-critical workloads
    - [ ] Right-sized node instances
    - [ ] Karpenter for efficient scaling
```

---

## 8. Common Commands

```bash
# Cluster management
eksctl get cluster
eksctl upgrade cluster --name production-cluster --version 1.29
eksctl delete cluster --name production-cluster

# Node groups
eksctl get nodegroup --cluster production-cluster
eksctl scale nodegroup --cluster production-cluster --name general-workers --nodes 5
eksctl create nodegroup -f nodegroup.yaml

# Add-ons
eksctl get addon --cluster production-cluster
eksctl update addon --name vpc-cni --cluster production-cluster

# IAM service accounts
eksctl get iamserviceaccount --cluster production-cluster
eksctl create iamserviceaccount --cluster production-cluster --name my-sa --namespace my-ns --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# kubeconfig
aws eks update-kubeconfig --name production-cluster --region us-west-2
```

---

## Summary

| Component | Purpose | Key Configuration |
|-----------|---------|-------------------|
| eksctl | EKS cluster management | cluster-config.yaml |
| IRSA | Pod-level AWS permissions | ServiceAccount annotations |
| AWS LB Controller | ALB/NLB management | Ingress annotations |
| ExternalDNS | Route 53 automation | hostname annotations |
| Cluster Autoscaler | Node scaling | ASG tags |
| EBS CSI Driver | Persistent volumes | StorageClass |

**Key Takeaways:**
- Use eksctl for declarative cluster management
- Always use IRSA instead of node instance profiles
- Enable all control plane logging for production
- Use managed node groups for easier upgrades
- Configure Cluster Autoscaler for cost optimization
