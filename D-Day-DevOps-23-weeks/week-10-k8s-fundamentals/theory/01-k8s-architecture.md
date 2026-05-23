# Kubernetes Architecture Deep Dive

## Learning Objectives
- Understand the Kubernetes control plane components and their responsibilities
- Learn how worker nodes execute workloads
- Master the declarative model and reconciliation loop
- Understand how components communicate via the API server

---

## 1. What is Kubernetes?

Kubernetes (K8s) is a **container orchestration platform** that automates deployment, scaling, and management of containerized applications.

### The Problem Kubernetes Solves

```
Without Kubernetes:
┌─────────────────────────────────────────────────────────────┐
│  Manual container management across multiple servers        │
│  - Where should this container run?                        │
│  - What if a server dies?                                  │
│  - How do I scale to 100 instances?                        │
│  - How do containers find each other?                      │
│  - How do I update without downtime?                       │
└─────────────────────────────────────────────────────────────┘

With Kubernetes:
┌─────────────────────────────────────────────────────────────┐
│  "I want 5 replicas of my app, always running"             │
│  Kubernetes handles: placement, recovery, scaling,          │
│  discovery, load balancing, rolling updates                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Cluster Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           KUBERNETES CLUSTER                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      CONTROL PLANE (Master)                          │    │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │    │
│  │  │  API Server  │ │    etcd      │ │  Scheduler   │ │ Controller  │ │    │
│  │  │              │ │              │ │              │ │   Manager   │ │    │
│  │  │  (Gateway)   │ │ (Key-Value   │ │ (Pod         │ │ (Desired    │ │    │
│  │  │              │ │   Store)     │ │  Placement)  │ │   State)    │ │    │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘ │    │
│  │                                                                      │    │
│  │  Optional: Cloud Controller Manager (for AWS/GCP/Azure integration)  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│                                    │ API calls                               │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                        WORKER NODES                                  │    │
│  │                                                                      │    │
│  │  ┌─────────────────────────┐    ┌─────────────────────────┐         │    │
│  │  │      Worker Node 1      │    │      Worker Node 2      │         │    │
│  │  │  ┌───────┐ ┌─────────┐  │    │  ┌───────┐ ┌─────────┐  │         │    │
│  │  │  │kubelet│ │kube-proxy│ │    │  │kubelet│ │kube-proxy│ │         │    │
│  │  │  └───────┘ └─────────┘  │    │  └───────┘ └─────────┘  │         │    │
│  │  │  ┌───────────────────┐  │    │  ┌───────────────────┐  │         │    │
│  │  │  │ Container Runtime │  │    │  │ Container Runtime │  │         │    │
│  │  │  │ (containerd/CRI-O)│  │    │  │ (containerd/CRI-O)│  │         │    │
│  │  │  └───────────────────┘  │    │  └───────────────────┘  │         │    │
│  │  │  ┌─────┐ ┌─────┐ ┌────┐│    │  ┌─────┐ ┌─────┐        │         │    │
│  │  │  │ Pod │ │ Pod │ │Pod ││    │  │ Pod │ │ Pod │        │         │    │
│  │  │  └─────┘ └─────┘ └────┘│    │  └─────┘ └─────┘        │         │    │
│  │  └─────────────────────────┘    └─────────────────────────┘         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Control Plane Components

### 3.1 API Server (kube-apiserver)

The **central hub** of the Kubernetes cluster. All communication goes through it.

```yaml
# What the API Server does:
Responsibilities:
  - Exposes the Kubernetes API (REST)
  - Authenticates and authorizes requests
  - Validates and processes API objects
  - Serves as the frontend for the control plane
  - Only component that talks to etcd directly

# API Server is stateless - can run multiple replicas for HA
```

**How kubectl works with API Server:**

```bash
# When you run:
kubectl get pods

# Behind the scenes:
# 1. kubectl reads ~/.kube/config for cluster info
# 2. Sends HTTPS request to API server: GET /api/v1/namespaces/default/pods
# 3. API server authenticates (certificate/token)
# 4. API server authorizes (RBAC check)
# 5. API server queries etcd
# 6. Returns JSON response
# 7. kubectl formats and displays output
```

**Exploring the API:**

```bash
# List all API resources
kubectl api-resources

# Get API versions
kubectl api-versions

# Direct API access (for debugging)
kubectl proxy &
curl http://localhost:8001/api/v1/namespaces/default/pods

# View raw API request
kubectl get pods -v=8  # Shows HTTP requests
```

### 3.2 etcd

A distributed **key-value store** that holds all cluster state.

```yaml
# etcd characteristics:
Properties:
  - Consistent and highly-available
  - Uses Raft consensus algorithm
  - Stores all cluster data (desired state)
  - Only API server reads/writes to etcd
  - Critical for cluster operation

# Data stored in etcd:
Stored_Data:
  - All Kubernetes objects (Pods, Services, Secrets, etc.)
  - Cluster configuration
  - Current state of all resources
```

**etcd data structure:**

```bash
# etcd stores data in a hierarchical key structure:
/registry/pods/default/nginx-pod
/registry/services/default/my-service
/registry/deployments/default/my-deployment
/registry/secrets/default/my-secret

# Backup etcd (critical for disaster recovery)
ETCDCTL_API=3 etcdctl snapshot save backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Restore from backup
ETCDCTL_API=3 etcdctl snapshot restore backup.db
```

### 3.3 Scheduler (kube-scheduler)

Decides **which node** should run a newly created Pod.

```yaml
# Scheduler workflow:
Scheduling_Process:
  1. Watch API server for unscheduled Pods (spec.nodeName is empty)
  2. Filter nodes that can run the Pod (Filtering phase)
  3. Rank remaining nodes by score (Scoring phase)
  4. Bind Pod to highest-scoring node

# Filtering criteria:
Filters:
  - Does node have enough CPU/memory?
  - Does node match nodeSelector?
  - Does node satisfy affinity rules?
  - Does node have required taints tolerated?
  - Is node ready and schedulable?

# Scoring criteria:
Scoring:
  - Spread Pods across nodes (LeastRequestedPriority)
  - Prefer nodes with image already pulled
  - Respect Pod topology spread constraints
```

**Scheduler in action:**

```yaml
# Pod with scheduling constraints
apiVersion: v1
kind: Pod
metadata:
  name: scheduled-pod
spec:
  # Node selector - simple constraint
  nodeSelector:
    disktype: ssd
    
  # Resource requests affect scheduling
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        memory: "256Mi"
        cpu: "500m"
      limits:
        memory: "512Mi"
        cpu: "1000m"
        
  # Affinity - advanced scheduling
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/os
            operator: In
            values:
            - linux
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: web
          topologyKey: kubernetes.io/hostname
          
  # Tolerations - allow scheduling on tainted nodes
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
```

### 3.4 Controller Manager (kube-controller-manager)

Runs **controller loops** that watch cluster state and make changes to move toward desired state.

```yaml
# Key controllers:
Controllers:
  ReplicaSet_Controller:
    - Ensures correct number of Pod replicas
    - Creates/deletes Pods to match desired count
    
  Deployment_Controller:
    - Manages ReplicaSets for rolling updates
    - Handles rollback operations
    
  Node_Controller:
    - Monitors node health
    - Evicts Pods from unhealthy nodes
    - Updates node status
    
  Service_Controller:
    - Creates cloud load balancers
    - Updates endpoints
    
  Endpoint_Controller:
    - Populates Endpoints objects
    - Links Services to Pods
    
  Job_Controller:
    - Manages Job completion
    - Creates Pods for batch workloads
```

**The Reconciliation Loop:**

```
┌─────────────────────────────────────────────────────────────┐
│                   RECONCILIATION LOOP                        │
│                                                              │
│   ┌──────────────┐                    ┌──────────────┐      │
│   │   Desired    │                    │   Current    │      │
│   │    State     │◄───── Compare ────►│    State     │      │
│   │  (in etcd)   │                    │  (in cluster)│      │
│   └──────────────┘                    └──────────────┘      │
│          │                                   ▲               │
│          │                                   │               │
│          │         ┌──────────────┐          │               │
│          └────────►│   Take       │──────────┘               │
│                    │   Action     │                          │
│                    └──────────────┘                          │
│                                                              │
│   Example: Deployment says 3 replicas, only 2 running        │
│   Action: Create 1 more Pod                                  │
└─────────────────────────────────────────────────────────────┘
```

### 3.5 Cloud Controller Manager

Integrates with cloud provider APIs (AWS, GCP, Azure).

```yaml
# Cloud-specific controllers:
Cloud_Controllers:
  Node_Controller:
    - Initialize nodes with cloud-specific info
    - Check if node still exists in cloud
    
  Route_Controller:
    - Configure cloud network routes
    
  Service_Controller:
    - Create cloud load balancers (ELB, ALB)
    - Manage cloud DNS entries
```

---

## 4. Worker Node Components

### 4.1 kubelet

The **agent** running on each node that ensures containers are running.

```yaml
# kubelet responsibilities:
Responsibilities:
  - Registers node with API server
  - Watches for Pod assignments
  - Pulls container images
  - Starts/stops containers via container runtime
  - Reports node and Pod status
  - Executes liveness/readiness probes
  - Mounts volumes

# kubelet does NOT manage containers not created by Kubernetes
```

**kubelet configuration:**

```bash
# View kubelet configuration
kubectl get configmap kubelet-config -n kube-system -o yaml

# kubelet flags (on the node)
ps aux | grep kubelet

# Common kubelet settings:
# --container-runtime-endpoint: CRI socket path
# --pod-manifest-path: Static pod directory
# --max-pods: Maximum pods per node (default 110)
# --eviction-hard: Eviction thresholds
```

### 4.2 kube-proxy

Maintains **network rules** for Pod communication.

```yaml
# kube-proxy modes:
Modes:
  iptables:
    - Default mode
    - Uses iptables rules for routing
    - Random load balancing
    
  ipvs:
    - Better performance at scale
    - Multiple load balancing algorithms
    - Requires IPVS kernel modules
    
  userspace:
    - Legacy mode (slow)
    - Rarely used
```

**How kube-proxy enables Services:**

```
┌─────────────────────────────────────────────────────────────┐
│                    SERVICE NETWORKING                        │
│                                                              │
│   Client Pod                                                 │
│       │                                                      │
│       │ Request to my-service:80                            │
│       ▼                                                      │
│   ┌─────────────────┐                                       │
│   │   kube-proxy    │                                       │
│   │   (iptables)    │                                       │
│   └────────┬────────┘                                       │
│            │                                                 │
│            │ DNAT to Pod IP                                  │
│            ▼                                                 │
│   ┌─────────────────────────────────────────┐               │
│   │         Backend Pods                     │               │
│   │  ┌─────────┐ ┌─────────┐ ┌─────────┐   │               │
│   │  │10.1.1.5 │ │10.1.2.3 │ │10.1.3.7 │   │               │
│   │  └─────────┘ └─────────┘ └─────────┘   │               │
│   └─────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 Container Runtime

Executes containers. Kubernetes uses **CRI (Container Runtime Interface)**.

```yaml
# Supported runtimes:
Container_Runtimes:
  containerd:
    - Default in most distributions
    - Lightweight, production-ready
    - Used by Docker internally
    
  CRI-O:
    - Designed specifically for Kubernetes
    - Lightweight, OCI-compliant
    - Popular in OpenShift
    
  Docker:
    - Deprecated in K8s 1.24+
    - Use containerd instead
```

---

## 5. Core Kubernetes Objects

### 5.1 Namespaces

Logical isolation for resources within a cluster.

```yaml
# Create namespace
apiVersion: v1
kind: Namespace
metadata:
  name: development
  labels:
    environment: dev
```

```bash
# Namespace commands
kubectl get namespaces
kubectl create namespace staging
kubectl delete namespace staging

# Set default namespace for context
kubectl config set-context --current --namespace=development

# List resources in all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A  # shorthand
```

**Default namespaces:**

```yaml
Default_Namespaces:
  default:
    - Default namespace for resources
    
  kube-system:
    - System components (DNS, proxy, etc.)
    
  kube-public:
    - Publicly readable resources
    - Contains cluster-info ConfigMap
    
  kube-node-lease:
    - Node heartbeat leases
    - Improves node failure detection
```

### 5.2 Labels and Selectors

**Labels** are key-value pairs attached to objects. **Selectors** query objects by labels.

```yaml
# Pod with labels
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web
    environment: production
    tier: frontend
    version: v1.2.3
spec:
  containers:
  - name: nginx
    image: nginx:1.21
```

```bash
# Query by labels
kubectl get pods -l app=web
kubectl get pods -l 'environment in (production, staging)'
kubectl get pods -l app=web,tier=frontend
kubectl get pods -l 'app!=backend'

# Add/update labels
kubectl label pod web-pod team=platform
kubectl label pod web-pod version=v1.2.4 --overwrite

# Remove label
kubectl label pod web-pod team-
```

### 5.3 Annotations

Metadata for tools and libraries (not used for selection).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: annotated-pod
  annotations:
    # Informational
    description: "Main web server pod"
    owner: "platform-team@company.com"
    
    # Tool-specific
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
    
    # Ingress configuration
    nginx.ingress.kubernetes.io/rewrite-target: /
    
    # Build information
    kubernetes.io/change-cause: "Update to nginx 1.21"
spec:
  containers:
  - name: nginx
    image: nginx:1.21
```

---

## 6. How Components Work Together

### Example: Creating a Deployment

```
User: kubectl apply -f deployment.yaml

┌─────────────────────────────────────────────────────────────────────────┐
│ Step 1: kubectl → API Server                                            │
│   - kubectl sends POST request with Deployment YAML                     │
│   - API Server authenticates and authorizes                             │
│   - API Server validates the Deployment spec                            │
│   - API Server stores Deployment in etcd                                │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Step 2: Deployment Controller                                           │
│   - Watches API Server for new Deployments                              │
│   - Sees new Deployment, creates ReplicaSet                             │
│   - ReplicaSet stored in etcd via API Server                            │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Step 3: ReplicaSet Controller                                           │
│   - Watches for new ReplicaSets                                         │
│   - Sees ReplicaSet needs 3 Pods, creates 3 Pod objects                 │
│   - Pods stored in etcd (spec.nodeName is empty)                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Step 4: Scheduler                                                       │
│   - Watches for Pods with empty spec.nodeName                           │
│   - Evaluates each Pod against available nodes                          │
│   - Assigns Pod to best node (updates spec.nodeName)                    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Step 5: kubelet (on assigned node)                                      │
│   - Watches for Pods assigned to its node                               │
│   - Pulls container image                                               │
│   - Creates and starts container via container runtime                  │
│   - Reports Pod status back to API Server                               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Step 6: Continuous Reconciliation                                       │
│   - Controllers continuously watch and reconcile                        │
│   - If Pod dies, ReplicaSet controller creates new one                  │
│   - If node fails, Pods are rescheduled to other nodes                  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Networking Fundamentals

### Pod Networking Model

```yaml
# Kubernetes networking requirements:
Network_Model:
  - Every Pod gets its own IP address
  - Pods can communicate with all other Pods without NAT
  - Nodes can communicate with all Pods without NAT
  - The IP a Pod sees itself as is the same IP others see it as
```

**CNI (Container Network Interface):**

```yaml
# Popular CNI plugins:
CNI_Plugins:
  Calico:
    - Network policies
    - BGP routing
    - Popular in production
    
  Cilium:
    - eBPF-based
    - Advanced network policies
    - Service mesh capabilities
    
  Flannel:
    - Simple overlay network
    - Good for learning
    
  AWS_VPC_CNI:
    - Native AWS networking
    - Pods get VPC IPs
    - Used in EKS
```

### Service Types

```yaml
# ClusterIP (default) - internal only
apiVersion: v1
kind: Service
metadata:
  name: internal-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080

---
# NodePort - expose on node IP
apiVersion: v1
kind: Service
metadata:
  name: nodeport-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080  # 30000-32767

---
# LoadBalancer - cloud load balancer
apiVersion: v1
kind: Service
metadata:
  name: loadbalancer-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

---

## 8. Cluster Setup Options

### Development/Learning

```yaml
Development_Options:
  Minikube:
    - Single-node cluster
    - Multiple drivers (Docker, VirtualBox, etc.)
    - Add-ons for common features
    
  kind:
    - Kubernetes in Docker
    - Multi-node clusters
    - Great for CI/CD testing
    
  k3s:
    - Lightweight Kubernetes
    - Single binary
    - Good for edge/IoT
    
  Docker_Desktop:
    - Built-in Kubernetes
    - Easy setup on Mac/Windows
```

### Production

```yaml
Production_Options:
  Managed_Services:
    - EKS (AWS)
    - GKE (Google Cloud)
    - AKS (Azure)
    - Handles control plane
    
  Self_Managed:
    - kubeadm
    - kops
    - Rancher
    - Full control, more responsibility
```

---

## 9. Essential kubectl Commands

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes
kubectl describe node <node-name>
kubectl top nodes  # requires metrics-server

# Resource management
kubectl get all
kubectl get pods,svc,deploy
kubectl describe pod <pod-name>
kubectl logs <pod-name> [-c container] [-f] [--previous]
kubectl exec -it <pod-name> -- /bin/sh

# Apply/delete resources
kubectl apply -f manifest.yaml
kubectl delete -f manifest.yaml
kubectl delete pod <pod-name>

# Debugging
kubectl get events --sort-by='.lastTimestamp'
kubectl get pods -o wide  # shows node assignment
kubectl get pods -o yaml  # full YAML output

# Context and config
kubectl config get-contexts
kubectl config use-context <context-name>
kubectl config set-context --current --namespace=<ns>
```

---

## 10. Knowledge Check

### Questions

1. What is the only component that directly communicates with etcd?
2. Which component decides where a Pod should run?
3. What happens if the API server goes down?
4. How does kubelet know which Pods to run?
5. What is the purpose of kube-proxy?

### Answers

1. **API Server** - All other components communicate through the API server
2. **Scheduler** - Evaluates nodes and assigns Pods based on constraints and resources
3. **Existing workloads continue running**, but no new changes can be made. Controllers can't reconcile, and kubectl commands fail
4. **kubelet watches the API server** for Pods assigned to its node (spec.nodeName matches)
5. **kube-proxy maintains network rules** that allow Pod-to-Pod and Service-to-Pod communication

---

## Summary

| Component | Location | Purpose |
|-----------|----------|---------|
| API Server | Control Plane | Central hub, REST API, authentication |
| etcd | Control Plane | Distributed key-value store for cluster state |
| Scheduler | Control Plane | Assigns Pods to nodes |
| Controller Manager | Control Plane | Runs reconciliation loops |
| Cloud Controller | Control Plane | Cloud provider integration |
| kubelet | Worker Node | Runs containers, reports status |
| kube-proxy | Worker Node | Network rules for Services |
| Container Runtime | Worker Node | Executes containers (containerd) |

**Key Concepts:**
- Kubernetes uses a **declarative model** - you specify desired state
- **Controllers** continuously reconcile current state with desired state
- All communication flows through the **API server**
- **etcd** is the source of truth for cluster state
- **kubelet** is the bridge between Kubernetes and containers
