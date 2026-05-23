# Kubernetes Workloads and Services

## Learning Objectives
- Master Pod lifecycle and multi-container patterns
- Understand Deployments and rolling update strategies
- Configure Services for internal and external access
- Use ConfigMaps and Secrets for configuration management

---

## 1. Pods - The Atomic Unit

A **Pod** is the smallest deployable unit in Kubernetes, representing one or more containers that share storage and network.

### Why Pods, Not Containers?

```
┌─────────────────────────────────────────────────────────────┐
│                          POD                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Shared Network Namespace                │    │
│  │              (localhost communication)               │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │    │
│  │  │  Container  │  │  Container  │  │  Container  │  │    │
│  │  │    (app)    │  │  (sidecar)  │  │   (proxy)   │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │    │
│  └─────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Shared Storage Volumes                  │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Pod IP: 10.1.2.3 (all containers share this IP)            │
└─────────────────────────────────────────────────────────────┘
```

### Basic Pod Definition

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: default
  labels:
    app: nginx
    environment: development
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
      name: http
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
```

### Pod with Resource Management

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
  - name: app
    image: python:3.9-slim
    command: ["python", "-m", "http.server", "8080"]
    resources:
      # Requests: Used for scheduling decisions
      requests:
        memory: "128Mi"   # 128 Mebibytes
        cpu: "250m"       # 250 millicores (0.25 CPU)
      # Limits: Maximum resources container can use
      limits:
        memory: "256Mi"
        cpu: "500m"
    # Environment variables
    env:
    - name: APP_ENV
      value: "production"
    - name: LOG_LEVEL
      value: "info"
```

**Resource Units:**
```yaml
# CPU units
cpu: "1"      # 1 CPU core
cpu: "500m"   # 500 millicores = 0.5 CPU
cpu: "100m"   # 100 millicores = 0.1 CPU

# Memory units
memory: "128Mi"   # Mebibytes (1024-based)
memory: "1Gi"     # Gibibytes
memory: "128M"    # Megabytes (1000-based)
```

### Multi-Container Pod Patterns

#### Sidecar Pattern
```yaml
# Sidecar: Enhances main container functionality
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-example
spec:
  containers:
  # Main application
  - name: app
    image: nginx:1.21
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
      
  # Sidecar: Log shipper
  - name: log-shipper
    image: fluent/fluent-bit:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
      readOnly: true
    - name: fluent-config
      mountPath: /fluent-bit/etc
      
  volumes:
  - name: logs
    emptyDir: {}
  - name: fluent-config
    configMap:
      name: fluent-bit-config
```

#### Ambassador Pattern
```yaml
# Ambassador: Proxy for external services
apiVersion: v1
kind: Pod
metadata:
  name: ambassador-example
spec:
  containers:
  # Main application connects to localhost:6379
  - name: app
    image: myapp:latest
    env:
    - name: REDIS_HOST
      value: "localhost"
    - name: REDIS_PORT
      value: "6379"
      
  # Ambassador: Handles connection to actual Redis cluster
  - name: redis-ambassador
    image: redis-ambassador:latest
    env:
    - name: REDIS_CLUSTER
      value: "redis-cluster.prod.svc.cluster.local"
```

#### Adapter Pattern
```yaml
# Adapter: Transforms output format
apiVersion: v1
kind: Pod
metadata:
  name: adapter-example
spec:
  containers:
  # Main app outputs custom log format
  - name: app
    image: legacy-app:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
      
  # Adapter: Converts logs to standard format for monitoring
  - name: log-adapter
    image: log-adapter:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
      readOnly: true
    ports:
    - containerPort: 9090  # Prometheus metrics endpoint
```

### Init Containers

Run **before** main containers start. Used for setup tasks.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-container-demo
spec:
  # Init containers run sequentially before main containers
  initContainers:
  # Wait for database to be ready
  - name: wait-for-db
    image: busybox:1.35
    command: ['sh', '-c', 
      'until nc -z postgres-service 5432; do echo waiting for db; sleep 2; done']
      
  # Run database migrations
  - name: run-migrations
    image: myapp:latest
    command: ['python', 'manage.py', 'migrate']
    env:
    - name: DATABASE_URL
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: url
          
  # Download configuration from S3
  - name: download-config
    image: amazon/aws-cli:latest
    command: ['aws', 's3', 'cp', 's3://config-bucket/app.conf', '/config/']
    volumeMounts:
    - name: config
      mountPath: /config
      
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: config
      mountPath: /app/config
      
  volumes:
  - name: config
    emptyDir: {}
```

---

## 2. Deployments

Deployments manage **ReplicaSets** and provide declarative updates for Pods.

### Basic Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

### Deployment with Rolling Update Strategy

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  annotations:
    kubernetes.io/change-cause: "Initial deployment"
spec:
  replicas: 4
  
  # Rolling update configuration
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max pods above desired during update
      maxUnavailable: 1  # Max pods unavailable during update
      
  # How long to wait for pod to be ready
  minReadySeconds: 10
  
  # Revision history limit
  revisionHistoryLimit: 5
  
  selector:
    matchLabels:
      app: web-app
      
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: web
        image: myapp:v1.0.0
        ports:
        - containerPort: 8080
        
        # Readiness probe - when to add to service
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
          
        # Liveness probe - when to restart
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 10
```

### Rolling Update Visualization

```
Initial State (4 replicas v1):
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│ v1  │ │ v1  │ │ v1  │ │ v1  │
└─────┘ └─────┘ └─────┘ └─────┘

Step 1 (maxSurge=1, maxUnavailable=1):
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│ v1  │ │ v1  │ │ v1  │ │ v1  │ │ v2  │  ← New pod starting
└─────┘ └─────┘ └─────┘ └─────┘ └─────┘

Step 2:
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│ v1  │ │ v1  │ │ v1  │ │ v2  │  ← Old pod terminated
└─────┘ └─────┘ └─────┘ └─────┘

... continues until all pods are v2 ...

Final State:
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│ v2  │ │ v2  │ │ v2  │ │ v2  │
└─────┘ └─────┘ └─────┘ └─────┘
```

### Deployment Commands

```bash
# Create deployment
kubectl apply -f deployment.yaml

# Check rollout status
kubectl rollout status deployment/web-app

# View rollout history
kubectl rollout history deployment/web-app
kubectl rollout history deployment/web-app --revision=2

# Update image (triggers rolling update)
kubectl set image deployment/web-app web=myapp:v2.0.0

# Rollback to previous version
kubectl rollout undo deployment/web-app

# Rollback to specific revision
kubectl rollout undo deployment/web-app --to-revision=2

# Pause/resume rollout
kubectl rollout pause deployment/web-app
kubectl rollout resume deployment/web-app

# Scale deployment
kubectl scale deployment/web-app --replicas=10

# Autoscale (creates HPA)
kubectl autoscale deployment/web-app --min=3 --max=10 --cpu-percent=80
```

### Recreate Strategy

```yaml
# All old pods terminated before new ones created
# Use when you can't run multiple versions simultaneously
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database-migration
spec:
  replicas: 1
  strategy:
    type: Recreate  # Downtime during update
  selector:
    matchLabels:
      app: db-migration
  template:
    metadata:
      labels:
        app: db-migration
    spec:
      containers:
      - name: migration
        image: db-migration:v2
```

---

## 3. Services

Services provide **stable networking** for Pods.

### Why Services?

```
Problem: Pod IPs are ephemeral
┌─────────────────────────────────────────────────────────────┐
│  Pod nginx-abc123 (IP: 10.1.2.3) → Dies                     │
│  Pod nginx-xyz789 (IP: 10.1.2.7) → New pod, different IP    │
│                                                              │
│  How do other pods find the nginx pods?                     │
└─────────────────────────────────────────────────────────────┘

Solution: Service provides stable endpoint
┌─────────────────────────────────────────────────────────────┐
│  Service: nginx-service                                      │
│  ClusterIP: 10.96.0.100 (stable)                            │
│  DNS: nginx-service.default.svc.cluster.local               │
│                                                              │
│  Routes to: Any pod with label app=nginx                    │
└─────────────────────────────────────────────────────────────┘
```

### ClusterIP Service (Default)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP  # Default, internal only
  selector:
    app: backend
  ports:
  - name: http
    port: 80         # Service port
    targetPort: 8080 # Container port
    protocol: TCP
```

### NodePort Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080  # Accessible on <NodeIP>:30080
```

```
┌─────────────────────────────────────────────────────────────┐
│                     NodePort Service                         │
│                                                              │
│  External Traffic → Node IP:30080                           │
│                          │                                   │
│                          ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              kube-proxy (on each node)               │    │
│  │              Routes to Service ClusterIP             │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                   │
│                          ▼                                   │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│  │  Pod 1  │  │  Pod 2  │  │  Pod 3  │                     │
│  └─────────┘  └─────────┘  └─────────┘                     │
└─────────────────────────────────────────────────────────────┘
```

### LoadBalancer Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-loadbalancer
  annotations:
    # AWS-specific annotations
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-internal: "false"
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

### Headless Service

```yaml
# For StatefulSets or direct pod access
apiVersion: v1
kind: Service
metadata:
  name: database-headless
spec:
  clusterIP: None  # Headless - no load balancing
  selector:
    app: database
  ports:
  - port: 5432
    targetPort: 5432
```

```bash
# Headless service DNS returns all pod IPs
nslookup database-headless.default.svc.cluster.local

# Individual pod DNS (with StatefulSet)
# pod-0.database-headless.default.svc.cluster.local
# pod-1.database-headless.default.svc.cluster.local
```

### ExternalName Service

```yaml
# Maps to external DNS name
apiVersion: v1
kind: Service
metadata:
  name: external-database
spec:
  type: ExternalName
  externalName: database.example.com
```

### Service DNS

```yaml
# DNS patterns in Kubernetes:
DNS_Patterns:
  Service:
    - <service>.<namespace>.svc.cluster.local
    - <service>.<namespace>.svc
    - <service>.<namespace>
    - <service>  # Same namespace only
    
  Pod (with hostname set):
    - <hostname>.<service>.<namespace>.svc.cluster.local
```

```bash
# From within a pod
curl http://backend-service              # Same namespace
curl http://backend-service.production   # Different namespace
curl http://backend-service.production.svc.cluster.local  # FQDN
```

---

## 4. ConfigMaps

Store **non-sensitive** configuration data.

### Creating ConfigMaps

```yaml
# From YAML
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # Simple key-value pairs
  DATABASE_HOST: "postgres-service"
  DATABASE_PORT: "5432"
  LOG_LEVEL: "info"
  
  # File-like keys
  app.properties: |
    server.port=8080
    server.timeout=30
    feature.flag.new-ui=true
    
  nginx.conf: |
    server {
        listen 80;
        location / {
            proxy_pass http://backend:8080;
        }
    }
```

```bash
# Create from literal values
kubectl create configmap app-config \
  --from-literal=DATABASE_HOST=postgres \
  --from-literal=LOG_LEVEL=debug

# Create from file
kubectl create configmap nginx-config --from-file=nginx.conf

# Create from directory
kubectl create configmap config-dir --from-file=./config/

# Create from env file
kubectl create configmap env-config --from-env-file=app.env
```

### Using ConfigMaps

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo
spec:
  containers:
  - name: app
    image: myapp:latest
    
    # Method 1: Environment variables from specific keys
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DATABASE_HOST
    - name: DB_PORT
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DATABASE_PORT
          
    # Method 2: All keys as environment variables
    envFrom:
    - configMapRef:
        name: app-config
        
    # Method 3: Mount as files
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
    - name: nginx-volume
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf  # Mount single file
      
  volumes:
  - name: config-volume
    configMap:
      name: app-config
  - name: nginx-volume
    configMap:
      name: app-config
      items:
      - key: nginx.conf
        path: nginx.conf
```

### ConfigMap Updates

```yaml
# ConfigMaps mounted as volumes update automatically (kubelet sync period)
# Environment variables do NOT update - requires pod restart

# Immutable ConfigMap (cannot be changed after creation)
apiVersion: v1
kind: ConfigMap
metadata:
  name: immutable-config
immutable: true
data:
  key: value
```

---

## 5. Secrets

Store **sensitive** data (passwords, tokens, keys).

### Creating Secrets

```yaml
# Generic secret (base64 encoded)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  # Values must be base64 encoded
  username: YWRtaW4=        # echo -n 'admin' | base64
  password: cGFzc3dvcmQxMjM= # echo -n 'password123' | base64
  
---
# Using stringData (auto-encoded)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials-v2
type: Opaque
stringData:
  username: admin
  password: password123
```

```bash
# Create from literal
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secret123

# Create from file
kubectl create secret generic tls-secret \
  --from-file=tls.crt=./server.crt \
  --from-file=tls.key=./server.key

# Create TLS secret
kubectl create secret tls my-tls-secret \
  --cert=./server.crt \
  --key=./server.key

# Create docker registry secret
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=myemail@example.com
```

### Secret Types

```yaml
Secret_Types:
  Opaque:
    - Default type
    - Arbitrary user-defined data
    
  kubernetes.io/service-account-token:
    - Service account token
    - Auto-created for service accounts
    
  kubernetes.io/dockerconfigjson:
    - Docker registry credentials
    
  kubernetes.io/tls:
    - TLS certificate and key
    
  kubernetes.io/basic-auth:
    - Basic authentication credentials
```

### Using Secrets

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
  - name: app
    image: myapp:latest
    
    # Method 1: Environment variables
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
          
    # Method 2: All keys as env vars
    envFrom:
    - secretRef:
        name: db-credentials
        
    # Method 3: Mount as files
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
      
  volumes:
  - name: secret-volume
    secret:
      secretName: db-credentials
      defaultMode: 0400  # Read-only for owner
```

### Image Pull Secrets

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-image-pod
spec:
  containers:
  - name: app
    image: private-registry.io/myapp:latest
  imagePullSecrets:
  - name: regcred
```

### Secret Best Practices

```yaml
Best_Practices:
  1. Enable encryption at rest:
     - Configure etcd encryption
     - Use KMS provider (AWS KMS, etc.)
     
  2. Use external secret management:
     - AWS Secrets Manager
     - HashiCorp Vault
     - External Secrets Operator
     
  3. RBAC for secrets:
     - Limit who can read secrets
     - Audit secret access
     
  4. Avoid secrets in:
     - Git repositories
     - Container images
     - Environment variable logs
```

---

## 6. Complete Application Example

### 2-Tier Application

```yaml
# ConfigMap for application configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
data:
  REDIS_HOST: "redis-service"
  REDIS_PORT: "6379"
  APP_ENV: "production"
---
# Secret for sensitive data
apiVersion: v1
kind: Secret
metadata:
  name: webapp-secrets
type: Opaque
stringData:
  REDIS_PASSWORD: "redis-secret-password"
---
# Redis Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        command: ["redis-server", "--requirepass", "$(REDIS_PASSWORD)"]
        env:
        - name: REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: webapp-secrets
              key: REDIS_PASSWORD
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
---
# Redis Service
apiVersion: v1
kind: Service
metadata:
  name: redis-service
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
---
# Web Application Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: mywebapp:v1.0.0
        ports:
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: webapp-config
        - secretRef:
            name: webapp-secrets
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 10
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
---
# Web Application Service
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: LoadBalancer
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 8080
```

---

## 7. kubectl Commands Reference

```bash
# Pods
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name> [-c container] [-f] [--previous]
kubectl exec -it <pod-name> -- /bin/sh
kubectl port-forward pod/<pod-name> 8080:80
kubectl cp <pod-name>:/path/to/file ./local-file

# Deployments
kubectl get deployments
kubectl describe deployment <name>
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl scale deployment/<name> --replicas=5
kubectl set image deployment/<name> container=image:tag

# Services
kubectl get services
kubectl describe service <name>
kubectl get endpoints <service-name>

# ConfigMaps
kubectl get configmaps
kubectl describe configmap <name>
kubectl get configmap <name> -o yaml

# Secrets
kubectl get secrets
kubectl describe secret <name>
kubectl get secret <name> -o jsonpath='{.data.password}' | base64 -d
```

---

## 8. Knowledge Check

### Questions

1. What is the difference between `requests` and `limits` for resources?
2. When would you use a Headless Service?
3. How do ConfigMap updates propagate to pods?
4. What's the difference between `maxSurge` and `maxUnavailable` in rolling updates?
5. Why should you use Secrets instead of ConfigMaps for sensitive data?

### Answers

1. **Requests** are used for scheduling (guaranteed resources), **limits** are maximum resources a container can use
2. **Headless Services** are used when you need direct pod access (StatefulSets) or client-side load balancing
3. **Volume-mounted ConfigMaps** update automatically (kubelet sync), **environment variables** require pod restart
4. **maxSurge** is extra pods above desired count during update, **maxUnavailable** is how many can be down
5. **Secrets** are base64 encoded, can be encrypted at rest, and have separate RBAC controls

---

## Summary

| Resource | Purpose | Key Features |
|----------|---------|--------------|
| Pod | Run containers | Shared network/storage, init containers |
| Deployment | Manage replicas | Rolling updates, rollback, scaling |
| Service | Stable networking | ClusterIP, NodePort, LoadBalancer |
| ConfigMap | Configuration | Environment vars, mounted files |
| Secret | Sensitive data | Base64 encoded, encryption at rest |

**Key Patterns:**
- Use **Deployments** for stateless applications
- Use **Services** for stable endpoints
- Use **ConfigMaps** for configuration
- Use **Secrets** for sensitive data
- Use **init containers** for setup tasks
- Use **sidecars** for cross-cutting concerns
