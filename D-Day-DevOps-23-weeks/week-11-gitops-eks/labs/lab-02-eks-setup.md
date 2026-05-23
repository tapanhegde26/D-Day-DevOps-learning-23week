# Lab 02: Production EKS Setup with eksctl, ExternalDNS, and SSL

## Lab Objectives
- Create a production-ready EKS cluster using eksctl
- Configure AWS Load Balancer Controller
- Set up ExternalDNS for automatic DNS management
- Implement SSL/TLS with AWS Certificate Manager

---

## Prerequisites

- AWS Account with appropriate permissions
- AWS CLI configured (`aws configure`)
- eksctl installed
- kubectl installed
- Helm installed
- A registered domain in Route 53 (or ability to create one)

---

## Part 1: Prepare AWS Environment

### Verify AWS CLI Configuration

```bash
# Check AWS identity
aws sts get-caller-identity

# Expected output:
# {
#     "UserId": "AIDAXXXXXXXXXXXXXXXXX",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/your-user"
# }

# Check region
aws configure get region
```

### Install Required Tools

```bash
# Install eksctl (macOS)
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl

# Install eksctl (Linux)
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Verify
eksctl version

# Install Helm
brew install helm  # macOS
# or
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash  # Linux

# Verify
helm version
```

### Create S3 Bucket for Terraform State (Optional)

```bash
# Create bucket for any Terraform state
aws s3 mb s3://my-eks-terraform-state-$(aws sts get-caller-identity --query Account --output text) --region us-west-2
```

---

## Part 2: Create EKS Cluster

### Create Cluster Configuration

Create `cluster-config.yaml`:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-eks
  region: us-west-2
  version: "1.29"
  tags:
    Environment: production
    Project: gitops-lab
    ManagedBy: eksctl

# VPC Configuration - let eksctl create it
vpc:
  cidr: 10.0.0.0/16
  nat:
    gateway: HighlyAvailable  # One NAT Gateway per AZ
  clusterEndpoints:
    publicAccess: true
    privateAccess: true

# Enable OIDC for IRSA
iam:
  withOIDC: true
  serviceAccounts:
    # AWS Load Balancer Controller
    - metadata:
        name: aws-load-balancer-controller
        namespace: kube-system
      wellKnownPolicies:
        awsLoadBalancerController: true
        
    # ExternalDNS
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
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 2
    maxSize: 5
    volumeSize: 50
    volumeType: gp3
    privateNetworking: true
    labels:
      role: general
      lifecycle: on-demand
    tags:
      k8s.io/cluster-autoscaler/enabled: "true"
      k8s.io/cluster-autoscaler/production-eks: "owned"
    iam:
      withAddonPolicies:
        imageBuilder: true
        autoScaler: true
        ebs: true
        cloudWatch: true

# EKS Add-ons
addons:
  - name: vpc-cni
    version: latest
    attachPolicyARNs:
      - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
  - name: coredns
    version: latest
  - name: kube-proxy
    version: latest

# CloudWatch Logging
cloudWatch:
  clusterLogging:
    enableTypes:
      - api
      - audit
      - authenticator
      - controllerManager
      - scheduler
```

### Create the Cluster

```bash
# Create cluster (takes 15-20 minutes)
eksctl create cluster -f cluster-config.yaml

# Monitor progress
# eksctl will show progress in terminal

# Verify cluster
kubectl get nodes
kubectl get pods -A
```

### Verify OIDC Provider

```bash
# Get OIDC issuer URL
aws eks describe-cluster --name production-eks --query "cluster.identity.oidc.issuer" --output text

# List OIDC providers
aws iam list-open-id-connect-providers
```

---

## Part 3: Install AWS Load Balancer Controller

### Create IAM Policy (if not using eksctl service accounts)

```bash
# Download IAM policy
curl -o iam_policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.7.0/docs/install/iam_policy.json

# Create IAM policy
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

# Note the ARN from output
```

### Install Controller with Helm

```bash
# Add EKS Helm repo
helm repo add eks https://aws.github.io/eks-charts
helm repo update

# Get VPC ID
VPC_ID=$(aws eks describe-cluster --name production-eks --query "cluster.resourcesVpcConfig.vpcId" --output text)
echo "VPC ID: $VPC_ID"

# Install AWS Load Balancer Controller
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=production-eks \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-west-2 \
  --set vpcId=$VPC_ID

# Verify installation
kubectl get deployment -n kube-system aws-load-balancer-controller
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
```

### Test ALB Ingress

```bash
# Create test namespace
kubectl create namespace test-alb

# Deploy test application
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-test
  namespace: test-alb
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-test
  template:
    metadata:
      labels:
        app: nginx-test
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-test
  namespace: test-alb
spec:
  selector:
    app: nginx-test
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-test
  namespace: test-alb
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-test
            port:
              number: 80
EOF

# Wait for ALB to be created
kubectl get ingress -n test-alb -w

# Get ALB URL
ALB_URL=$(kubectl get ingress nginx-test -n test-alb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "ALB URL: $ALB_URL"

# Test (wait a few minutes for ALB to be ready)
curl http://$ALB_URL
```

---

## Part 4: Set Up ExternalDNS

### Create Route 53 Hosted Zone (if needed)

```bash
# Create hosted zone for your domain
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference $(date +%s)

# Get hosted zone ID
HOSTED_ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com --query "HostedZones[0].Id" --output text | cut -d'/' -f3)
echo "Hosted Zone ID: $HOSTED_ZONE_ID"
```

### Install ExternalDNS

```bash
# Install ExternalDNS with Helm
helm repo add external-dns https://kubernetes-sigs.github.io/external-dns/
helm repo update

# Get your domain
DOMAIN="example.com"  # Replace with your domain

helm install external-dns external-dns/external-dns \
  -n kube-system \
  --set provider=aws \
  --set aws.zoneType=public \
  --set txtOwnerId=production-eks \
  --set domainFilters[0]=$DOMAIN \
  --set policy=sync \
  --set serviceAccount.create=false \
  --set serviceAccount.name=external-dns

# Verify
kubectl get pods -n kube-system -l app.kubernetes.io/name=external-dns
kubectl logs -n kube-system -l app.kubernetes.io/name=external-dns
```

### Test ExternalDNS

```bash
# Update the test ingress with hostname
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-test
  namespace: test-alb
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    external-dns.alpha.kubernetes.io/hostname: test.example.com
spec:
  rules:
  - host: test.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-test
            port:
              number: 80
EOF

# Check ExternalDNS logs
kubectl logs -n kube-system -l app.kubernetes.io/name=external-dns -f

# Verify DNS record in Route 53
aws route53 list-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID | grep test.example.com
```

---

## Part 5: Configure SSL/TLS with ACM

### Request SSL Certificate

```bash
# Request certificate for your domain
aws acm request-certificate \
  --domain-name "*.example.com" \
  --subject-alternative-names "example.com" \
  --validation-method DNS \
  --region us-west-2

# Get certificate ARN
CERT_ARN=$(aws acm list-certificates --query "CertificateSummaryList[?DomainName=='*.example.com'].CertificateArn" --output text)
echo "Certificate ARN: $CERT_ARN"

# Get DNS validation records
aws acm describe-certificate --certificate-arn $CERT_ARN --query "Certificate.DomainValidationOptions"
```

### Validate Certificate with DNS

```bash
# Get validation CNAME record details
VALIDATION_NAME=$(aws acm describe-certificate --certificate-arn $CERT_ARN --query "Certificate.DomainValidationOptions[0].ResourceRecord.Name" --output text)
VALIDATION_VALUE=$(aws acm describe-certificate --certificate-arn $CERT_ARN --query "Certificate.DomainValidationOptions[0].ResourceRecord.Value" --output text)

# Create validation record in Route 53
cat > validation-record.json << EOF
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "$VALIDATION_NAME",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "$VALIDATION_VALUE"
          }
        ]
      }
    }
  ]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id $HOSTED_ZONE_ID \
  --change-batch file://validation-record.json

# Wait for validation (can take up to 30 minutes)
aws acm wait certificate-validated --certificate-arn $CERT_ARN
echo "Certificate validated!"
```

### Update Ingress with SSL

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-test
  namespace: test-alb
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/certificate-arn: $CERT_ARN
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    external-dns.alpha.kubernetes.io/hostname: test.example.com
spec:
  rules:
  - host: test.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-test
            port:
              number: 80
EOF

# Wait for ALB to update
kubectl get ingress -n test-alb -w

# Test HTTPS
curl -v https://test.example.com
```

---

## Part 6: Install Additional Components

### Install EBS CSI Driver

```bash
# Install EBS CSI Driver add-on
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster production-eks \
  --service-account-role-arn arn:aws:iam::$(aws sts get-caller-identity --query Account --output text):role/eksctl-production-eks-addon-iamserviceaccount-Role1-XXXXX \
  --force

# Create gp3 StorageClass
cat <<EOF | kubectl apply -f -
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
EOF

# Remove default annotation from gp2
kubectl patch storageclass gp2 -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

### Install Cluster Autoscaler

```bash
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm repo update

helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  -n kube-system \
  --set autoDiscovery.clusterName=production-eks \
  --set awsRegion=us-west-2 \
  --set rbac.serviceAccount.create=false \
  --set rbac.serviceAccount.name=cluster-autoscaler \
  --set extraArgs.balance-similar-node-groups=true \
  --set extraArgs.skip-nodes-with-system-pods=false

# Verify
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-cluster-autoscaler
```

### Install Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify
kubectl get pods -n kube-system -l k8s-app=metrics-server
kubectl top nodes
```

---

## Part 7: Deploy Production Application

### Create Production Namespace

```bash
kubectl create namespace production
```

### Deploy Application with Full Configuration

```yaml
# Save as production-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: production-app
  template:
    metadata:
      labels:
        app: production-app
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: production-app
      containers:
      - name: app
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: production-app
  namespace: production
spec:
  selector:
    app: production-app
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: production-app-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: production-app
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: production-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: production-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: production-app
  namespace: production
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/certificate-arn: YOUR_CERT_ARN
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    alb.ingress.kubernetes.io/healthcheck-path: /
    external-dns.alpha.kubernetes.io/hostname: app.example.com
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: production-app
            port:
              number: 80
```

```bash
# Apply configuration
kubectl apply -f production-app.yaml

# Verify
kubectl get all -n production
kubectl get ingress -n production
```

---

## Part 8: Verify Production Setup

### Check All Components

```bash
# Nodes
kubectl get nodes -o wide

# System pods
kubectl get pods -n kube-system

# Load Balancer Controller
kubectl get deployment -n kube-system aws-load-balancer-controller

# ExternalDNS
kubectl logs -n kube-system -l app.kubernetes.io/name=external-dns --tail=20

# Cluster Autoscaler
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-cluster-autoscaler --tail=20

# Application
kubectl get pods -n production
kubectl get hpa -n production
kubectl get pdb -n production
```

### Test Application

```bash
# Get application URL
APP_URL=$(kubectl get ingress production-app -n production -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "Application URL: https://app.example.com"

# Test endpoints
curl -v https://app.example.com

# Load test (to trigger HPA)
# Install hey: brew install hey
hey -n 10000 -c 100 https://app.example.com

# Watch HPA
kubectl get hpa -n production -w
```

---

## Part 9: Clean Up

```bash
# Delete test resources
kubectl delete namespace test-alb
kubectl delete namespace production

# Delete cluster (this will take several minutes)
eksctl delete cluster -f cluster-config.yaml

# Or delete by name
eksctl delete cluster --name production-eks --region us-west-2

# Clean up ACM certificate (optional)
aws acm delete-certificate --certificate-arn $CERT_ARN

# Clean up Route 53 records (optional)
# Manual cleanup in AWS Console or via CLI
```

---

## Cost Considerations

```yaml
Estimated_Monthly_Costs:
  EKS_Control_Plane: $73  # $0.10/hour
  
  Worker_Nodes:
    t3.medium_x2: ~$60  # On-demand
    
  NAT_Gateway:
    HighlyAvailable_3AZ: ~$100  # $0.045/hour each + data
    
  ALB:
    Per_ALB: ~$20  # $0.0225/hour + LCU
    
  Route_53:
    Hosted_Zone: $0.50/month
    Queries: ~$0.40/million
    
  Total_Estimate: ~$250-300/month

Cost_Optimization:
  - Use Spot instances for non-critical workloads
  - Use single NAT Gateway for dev/test
  - Right-size node instances
  - Use Karpenter instead of Cluster Autoscaler
```

---

## Lab Checklist

- [ ] AWS CLI configured and verified
- [ ] eksctl installed
- [ ] EKS cluster created with eksctl
- [ ] OIDC provider enabled
- [ ] AWS Load Balancer Controller installed
- [ ] ALB Ingress working
- [ ] ExternalDNS installed and configured
- [ ] DNS records automatically created
- [ ] SSL certificate requested and validated
- [ ] HTTPS working with SSL redirect
- [ ] EBS CSI Driver installed
- [ ] Cluster Autoscaler installed
- [ ] Production application deployed
- [ ] HPA and PDB configured
- [ ] All components verified

---

## Next Steps

- Set up ArgoCD on EKS (from Lab 01)
- Configure monitoring with Prometheus/Grafana
- Implement network policies
- Set up centralized logging with CloudWatch or EFK
- Configure backup with Velero
