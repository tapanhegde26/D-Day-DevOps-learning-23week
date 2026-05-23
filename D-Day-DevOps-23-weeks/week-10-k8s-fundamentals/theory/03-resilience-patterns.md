# Kubernetes Resilience Patterns

## Learning Objectives
- Configure health probes for application reliability
- Implement Horizontal and Vertical Pod Autoscaling
- Use Pod Disruption Budgets for safe maintenance
- Understand StatefulSets for stateful applications

---

## 1. Health Probes

Kubernetes uses probes to determine container health and readiness.

### Probe Types

```yaml
Probe_Types:
  livenessProbe:
    - Is the container alive?
    - Failure: Container is restarted
    - Use case: Detect deadlocks, hung processes
    
  readinessProbe:
    - Is the container ready to serve traffic?
    - Failure: Removed from Service endpoints
    - Use case: Warm-up time, dependency checks
    
  startupProbe:
    - Has the container started successfully?
    - Failure: Container is restarted
    - Use case: Slow-starting applications
    - Disables liveness/readiness until success
```

### Probe Mechanisms

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
spec:
  containers:
  - name: app
    image: myapp:latest
    
    # HTTP GET probe
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
        httpHeaders:
        - name: Custom-Header
          value: "probe"
      initialDelaySeconds: 15
      periodSeconds: 10
      timeoutSeconds: 5
      successThreshold: 1
      failureThreshold: 3
      
    # TCP Socket probe
    readinessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      
    # Exec probe (command)
    startupProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 0
      periodSeconds: 5
      failureThreshold: 30  # 30 * 5 = 150 seconds to start
```

### Probe Configuration Parameters

```yaml
Probe_Parameters:
  initialDelaySeconds: 0
    # Seconds after container starts before probe begins
    
  periodSeconds: 10
    # How often to perform the probe
    
  timeoutSeconds: 1
    # Seconds after which probe times out
    
  successThreshold: 1
    # Consecutive successes needed to be considered healthy
    # Must be 1 for liveness and startup probes
    
  failureThreshold: 3
    # Consecutive failures needed to be considered unhealthy
```

### Probe Best Practices

```yaml
# Production-ready probe configuration
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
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
      containers:
      - name: app
        image: myapp:v1.0.0
        ports:
        - containerPort: 8080
        
        # Startup probe for slow-starting apps
        startupProbe:
          httpGet:
            path: /health/startup
            port: 8080
          initialDelaySeconds: 0
          periodSeconds: 5
          failureThreshold: 60  # 5 minutes to start
          
        # Liveness: Is the app alive?
        # Keep it simple - don't check dependencies
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 0  # Startup probe handles delay
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
          
        # Readiness: Can the app serve traffic?
        # Can check dependencies
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 0
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
```

### Health Endpoint Implementation

```python
# Example Flask health endpoints
from flask import Flask, jsonify
import redis

app = Flask(__name__)
redis_client = redis.Redis(host='redis-service', port=6379)

@app.route('/health/live')
def liveness():
    """Simple check - is the process running?"""
    return jsonify({"status": "alive"}), 200

@app.route('/health/ready')
def readiness():
    """Check if app can serve traffic (including dependencies)"""
    try:
        redis_client.ping()
        return jsonify({"status": "ready", "redis": "connected"}), 200
    except redis.ConnectionError:
        return jsonify({"status": "not ready", "redis": "disconnected"}), 503

@app.route('/health/startup')
def startup():
    """Check if app has completed initialization"""
    if app_initialized:
        return jsonify({"status": "started"}), 200
    return jsonify({"status": "starting"}), 503
```

---

## 2. Horizontal Pod Autoscaler (HPA)

Automatically scales the number of Pod replicas based on metrics.

### Basic HPA (CPU-based)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Target 70% CPU usage
```

### HPA with Multiple Metrics

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: advanced-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 3
  maxReplicas: 20
  
  metrics:
  # CPU utilization
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
        
  # Memory utilization
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
        
  # Custom metric (requires metrics adapter)
  - type: Pods
    pods:
      metric:
        name: requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
        
  # External metric (e.g., queue length)
  - type: External
    external:
      metric:
        name: sqs_queue_length
        selector:
          matchLabels:
            queue: orders
      target:
        type: AverageValue
        averageValue: "30"
        
  # Scaling behavior
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60  # Scale down max 10% per minute
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15  # Can double every 15 seconds
      - type: Pods
        value: 4
        periodSeconds: 15  # Or add 4 pods every 15 seconds
      selectPolicy: Max  # Use whichever allows more scaling
```

### HPA Commands

```bash
# Create HPA imperatively
kubectl autoscale deployment webapp --min=2 --max=10 --cpu-percent=70

# View HPA status
kubectl get hpa
kubectl describe hpa webapp-hpa

# Watch HPA in action
kubectl get hpa -w

# View HPA events
kubectl get events --field-selector involvedObject.name=webapp-hpa
```

### HPA Requirements

```yaml
Requirements:
  1. Metrics Server must be installed:
     kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
     
  2. Pods must have resource requests defined:
     resources:
       requests:
         cpu: "100m"
         memory: "128Mi"
         
  3. For custom metrics:
     - Install Prometheus Adapter or similar
     - Configure custom metrics API
```

### HPA Scaling Algorithm

```
desiredReplicas = ceil[currentReplicas * (currentMetricValue / desiredMetricValue)]

Example:
- Current replicas: 3
- Current CPU: 90%
- Target CPU: 70%
- Desired replicas = ceil[3 * (90/70)] = ceil[3.86] = 4
```

---

## 3. Vertical Pod Autoscaler (VPA)

Automatically adjusts CPU and memory requests/limits.

### VPA Installation

```bash
# Clone VPA repository
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler

# Install VPA
./hack/vpa-up.sh

# Verify installation
kubectl get pods -n kube-system | grep vpa
```

### VPA Configuration

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: webapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
    
  updatePolicy:
    updateMode: "Auto"  # Auto, Recreate, Initial, Off
    
  resourcePolicy:
    containerPolicies:
    - containerName: webapp
      minAllowed:
        cpu: "100m"
        memory: "128Mi"
      maxAllowed:
        cpu: "2"
        memory: "4Gi"
      controlledResources: ["cpu", "memory"]
      controlledValues: RequestsAndLimits
```

### VPA Update Modes

```yaml
Update_Modes:
  "Off":
    - VPA only provides recommendations
    - No automatic updates
    - Good for initial analysis
    
  "Initial":
    - Sets resources only at pod creation
    - No updates to running pods
    
  "Recreate":
    - Updates by evicting and recreating pods
    - Causes brief downtime
    
  "Auto":
    - Currently same as Recreate
    - Future: in-place updates
```

### VPA Recommendations

```bash
# View VPA recommendations
kubectl describe vpa webapp-vpa

# Example output:
# Recommendation:
#   Container Recommendations:
#     Container Name: webapp
#     Lower Bound:
#       Cpu:     100m
#       Memory:  128Mi
#     Target:
#       Cpu:     250m
#       Memory:  256Mi
#     Upper Bound:
#       Cpu:     500m
#       Memory:  512Mi
```

### VPA vs HPA

```yaml
Comparison:
  HPA:
    - Scales number of replicas
    - Good for stateless workloads
    - Responds to load changes
    
  VPA:
    - Scales resource requests/limits
    - Good for right-sizing
    - Responds to actual usage patterns
    
  Using_Together:
    - Don't use both on CPU for same deployment
    - Can use HPA on CPU + VPA on memory
    - Or use HPA with custom metrics + VPA
```

---

## 4. Pod Disruption Budgets (PDB)

Ensure minimum availability during voluntary disruptions.

### What are Voluntary Disruptions?

```yaml
Voluntary_Disruptions:
  - Node drain (kubectl drain)
  - Cluster upgrades
  - Deployment updates
  - Autoscaler scale-down
  
Involuntary_Disruptions:
  - Hardware failure
  - Kernel panic
  - Node out of resources
  - Cloud provider issues
  # PDB does NOT protect against these
```

### PDB Configuration

```yaml
# Minimum available pods
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-pdb
spec:
  minAvailable: 2  # At least 2 pods must be available
  selector:
    matchLabels:
      app: webapp
---
# Maximum unavailable pods
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-pdb-v2
spec:
  maxUnavailable: 1  # At most 1 pod can be unavailable
  selector:
    matchLabels:
      app: webapp
---
# Percentage-based
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-pdb-percent
spec:
  minAvailable: "50%"  # At least 50% must be available
  selector:
    matchLabels:
      app: webapp
```

### PDB in Action

```
Scenario: 5 replicas, PDB minAvailable: 3

Node drain requested:
┌─────────────────────────────────────────────────────────────┐
│  Node 1: [Pod1, Pod2]  ← Drain requested                    │
│  Node 2: [Pod3, Pod4]                                       │
│  Node 3: [Pod5]                                             │
│                                                              │
│  Step 1: Evict Pod1 → 4 pods available (OK, >= 3)           │
│  Step 2: Evict Pod2 → 3 pods available (OK, >= 3)           │
│  Step 3: Wait for Pod1/Pod2 to reschedule                   │
│  Step 4: Continue drain when pods are rescheduled           │
└─────────────────────────────────────────────────────────────┘
```

### PDB Commands

```bash
# View PDBs
kubectl get pdb
kubectl describe pdb webapp-pdb

# Check PDB status
kubectl get pdb webapp-pdb -o yaml

# Example output:
# status:
#   currentHealthy: 5
#   desiredHealthy: 3
#   disruptionsAllowed: 2
#   expectedPods: 5
```

### PDB Best Practices

```yaml
Best_Practices:
  1. Always create PDBs for production workloads
  
  2. Set appropriate values:
     - minAvailable: N-1 for N replicas (allows 1 disruption)
     - maxUnavailable: 1 (simple and safe)
     
  3. Don't set minAvailable = replicas:
     - Blocks all voluntary disruptions
     - Prevents node maintenance
     
  4. Consider with HPA:
     - PDB should work with minimum HPA replicas
     - minAvailable < minReplicas
```

---

## 5. StatefulSets

For applications that require stable identity and persistent storage.

### StatefulSet vs Deployment

```yaml
Comparison:
  Deployment:
    - Pods are interchangeable
    - Random pod names (webapp-abc123)
    - No stable network identity
    - Shared storage (if any)
    
  StatefulSet:
    - Pods have stable identity
    - Ordered pod names (webapp-0, webapp-1, webapp-2)
    - Stable network identity via headless service
    - Each pod can have its own storage
    - Ordered deployment and scaling
```

### StatefulSet Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None  # Headless service required
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless  # Must match headless service
  replicas: 3
  selector:
    matchLabels:
      app: postgres
      
  # Pod management policy
  podManagementPolicy: OrderedReady  # or Parallel
  
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
            
  # Volume claim templates - each pod gets its own PVC
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: standard
      resources:
        requests:
          storage: 10Gi
```

### StatefulSet Pod Identity

```
┌─────────────────────────────────────────────────────────────┐
│                    StatefulSet: postgres                     │
│                                                              │
│  Pod: postgres-0                                             │
│  DNS: postgres-0.postgres-headless.default.svc.cluster.local│
│  PVC: data-postgres-0                                        │
│                                                              │
│  Pod: postgres-1                                             │
│  DNS: postgres-1.postgres-headless.default.svc.cluster.local│
│  PVC: data-postgres-1                                        │
│                                                              │
│  Pod: postgres-2                                             │
│  DNS: postgres-2.postgres-headless.default.svc.cluster.local│
│  PVC: data-postgres-2                                        │
└─────────────────────────────────────────────────────────────┘
```

### StatefulSet Ordering

```yaml
# Deployment order (OrderedReady policy):
# 1. postgres-0 created and becomes Ready
# 2. postgres-1 created and becomes Ready
# 3. postgres-2 created and becomes Ready

# Scale down order:
# 1. postgres-2 terminated
# 2. postgres-1 terminated
# 3. postgres-0 terminated

# Parallel policy (podManagementPolicy: Parallel):
# All pods created/deleted simultaneously
# Use when ordering doesn't matter
```

### StatefulSet Update Strategies

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  updateStrategy:
    type: RollingUpdate  # or OnDelete
    rollingUpdate:
      partition: 0  # Only update pods with ordinal >= partition
      maxUnavailable: 1  # K8s 1.24+
```

### Canary Updates with Partition

```yaml
# Update only postgres-2 (partition=2)
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 2

# After verification, update postgres-1 and postgres-2 (partition=1)
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 1

# Finally, update all (partition=0)
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0
```

### StatefulSet Commands

```bash
# View StatefulSet
kubectl get statefulsets
kubectl describe statefulset postgres

# Scale StatefulSet
kubectl scale statefulset postgres --replicas=5

# View pods (note ordered names)
kubectl get pods -l app=postgres

# Access specific pod
kubectl exec -it postgres-0 -- psql -U postgres

# View PVCs (one per pod)
kubectl get pvc -l app=postgres
```

---

## 6. Combining Resilience Patterns

### Production-Ready Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-webapp
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # Zero downtime
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      # Spread across nodes
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: webapp
            
      containers:
      - name: webapp
        image: myapp:v1.0.0
        ports:
        - containerPort: 8080
        
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
            
        # All three probes
        startupProbe:
          httpGet:
            path: /health/startup
            port: 8080
          failureThreshold: 30
          periodSeconds: 5
          
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          periodSeconds: 10
          failureThreshold: 3
          
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          periodSeconds: 5
          failureThreshold: 3
          
      # Graceful shutdown
      terminationGracePeriodSeconds: 60
---
# HPA for auto-scaling
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: production-webapp
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
---
# PDB for safe maintenance
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: webapp
```

---

## 7. Troubleshooting Resilience Issues

### Common Probe Issues

```bash
# Pod stuck in CrashLoopBackOff
kubectl describe pod <pod-name>
# Check: Events section for probe failures
# Fix: Increase initialDelaySeconds or failureThreshold

# Pod not receiving traffic
kubectl get endpoints <service-name>
# Check: If pod IP is in endpoints
# Fix: Check readinessProbe configuration

# Frequent restarts
kubectl get pods
# Check: RESTARTS column
# Fix: Review livenessProbe - may be too aggressive
```

### HPA Issues

```bash
# HPA shows <unknown> for metrics
kubectl describe hpa <hpa-name>
# Check: Is metrics-server running?
# Check: Do pods have resource requests?

# HPA not scaling
kubectl get hpa -w
# Check: Current vs target metrics
# Check: Are min/max replicas appropriate?
```

### PDB Issues

```bash
# Node drain blocked
kubectl drain <node> --ignore-daemonsets
# Check: kubectl get pdb
# Fix: Ensure PDB allows at least 1 disruption

# Eviction stuck
kubectl get events
# Check: For PDB-related events
# Fix: Scale up deployment or adjust PDB
```

---

## 8. Knowledge Check

### Questions

1. What's the difference between liveness and readiness probes?
2. When would you use a startup probe?
3. How does HPA calculate desired replicas?
4. What happens if PDB minAvailable equals replica count?
5. Why do StatefulSets need a headless service?

### Answers

1. **Liveness** checks if container should be restarted; **readiness** checks if container should receive traffic
2. **Startup probe** is for slow-starting applications - it disables liveness/readiness until the app starts
3. **HPA formula**: `desiredReplicas = ceil[currentReplicas * (currentMetric / targetMetric)]`
4. **All voluntary disruptions are blocked** - node drains will hang, cluster upgrades will fail
5. **Headless service** provides stable DNS names for each pod (pod-0.service.namespace.svc.cluster.local)

---

## Summary

| Pattern | Purpose | Key Configuration |
|---------|---------|-------------------|
| Liveness Probe | Restart unhealthy containers | httpGet, tcpSocket, exec |
| Readiness Probe | Control traffic routing | initialDelaySeconds, periodSeconds |
| Startup Probe | Handle slow starts | failureThreshold * periodSeconds |
| HPA | Scale replicas | minReplicas, maxReplicas, metrics |
| VPA | Right-size resources | updateMode, resourcePolicy |
| PDB | Safe maintenance | minAvailable, maxUnavailable |
| StatefulSet | Stateful workloads | serviceName, volumeClaimTemplates |

**Key Takeaways:**
- Always configure probes for production workloads
- Use HPA for dynamic scaling based on load
- Use VPA for right-sizing resource requests
- Always create PDBs to ensure availability during maintenance
- Use StatefulSets when pods need stable identity or storage
