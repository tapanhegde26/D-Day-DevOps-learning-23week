# Lab 01: Minikube Setup and 2-Tier Application Deployment

## Lab Objectives
- Install and configure Minikube
- Deploy a 2-tier application (Frontend + Backend)
- Practice kubectl commands
- Understand Service networking

---

## Prerequisites

- Docker Desktop installed
- 4GB+ RAM available
- Basic terminal knowledge

---

## Part 1: Install Minikube

### macOS Installation

```bash
# Install using Homebrew
brew install minikube

# Or download directly
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
```

### Linux Installation

```bash
# Download and install
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Windows Installation

```powershell
# Using Chocolatey
choco install minikube

# Or download installer from:
# https://minikube.sigs.k8s.io/docs/start/
```

### Verify Installation

```bash
minikube version
# minikube version: v1.32.0
```

---

## Part 2: Start Minikube Cluster

### Start with Docker Driver

```bash
# Start cluster with Docker driver (recommended)
minikube start --driver=docker --memory=4096 --cpus=2

# Expected output:
# 😄  minikube v1.32.0 on Darwin
# ✨  Using the docker driver based on user configuration
# 📌  Using Docker Desktop driver with root privileges
# 👍  Starting control plane node minikube in cluster minikube
# 🚜  Pulling base image ...
# 🔥  Creating docker container (CPUs=2, Memory=4096MB) ...
# 🐳  Preparing Kubernetes v1.28.3 on Docker 24.0.7 ...
# 🔎  Verifying Kubernetes components...
# 🌟  Enabled addons: storage-provisioner, default-storageclass
# 🏄  Done! kubectl is now configured to use "minikube" cluster
```

### Verify Cluster

```bash
# Check cluster status
minikube status

# Expected output:
# minikube
# type: Control Plane
# host: Running
# kubelet: Running
# apiserver: Running
# kubeconfig: Configured

# Check kubectl connection
kubectl cluster-info

# View nodes
kubectl get nodes
# NAME       STATUS   ROLES           AGE   VERSION
# minikube   Ready    control-plane   1m    v1.28.3
```

### Enable Useful Addons

```bash
# List available addons
minikube addons list

# Enable metrics-server (required for HPA)
minikube addons enable metrics-server

# Enable ingress controller
minikube addons enable ingress

# Enable dashboard
minikube addons enable dashboard

# Verify addons
minikube addons list | grep enabled
```

---

## Part 3: Explore the Cluster

### View Cluster Components

```bash
# View all pods in kube-system namespace
kubectl get pods -n kube-system

# Expected pods:
# coredns-*
# etcd-minikube
# kube-apiserver-minikube
# kube-controller-manager-minikube
# kube-proxy-*
# kube-scheduler-minikube
# storage-provisioner

# View all namespaces
kubectl get namespaces

# View all resources
kubectl get all --all-namespaces
```

### Access Kubernetes Dashboard

```bash
# Open dashboard in browser
minikube dashboard

# Or get dashboard URL
minikube dashboard --url
```

---

## Part 4: Deploy 2-Tier Application

We'll deploy a simple application with:
- **Backend**: Redis for data storage
- **Frontend**: Python Flask web application

### Create Project Directory

```bash
mkdir -p ~/k8s-lab/2-tier-app
cd ~/k8s-lab/2-tier-app
```

### Step 1: Create Namespace

```bash
# Create namespace for our application
kubectl create namespace two-tier-app

# Set as default namespace for this session
kubectl config set-context --current --namespace=two-tier-app

# Verify
kubectl config view --minify | grep namespace
```

### Step 2: Deploy Redis Backend

Create `redis-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: two-tier-app
  labels:
    app: redis
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        tier: backend
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
          name: redis
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
        # Simple liveness check
        livenessProbe:
          tcpSocket:
            port: 6379
          initialDelaySeconds: 10
          periodSeconds: 5
        readinessProbe:
          tcpSocket:
            port: 6379
          initialDelaySeconds: 5
          periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: redis-service
  namespace: two-tier-app
  labels:
    app: redis
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
    name: redis
  type: ClusterIP
```

Apply Redis deployment:

```bash
kubectl apply -f redis-deployment.yaml

# Verify deployment
kubectl get deployment redis
kubectl get pods -l app=redis
kubectl get service redis-service

# Check Redis is working
kubectl exec -it $(kubectl get pod -l app=redis -o jsonpath='{.items[0].metadata.name}') -- redis-cli ping
# Should return: PONG
```

### Step 3: Deploy Frontend Application

Create `frontend-deployment.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
  namespace: two-tier-app
data:
  REDIS_HOST: "redis-service"
  REDIS_PORT: "6379"
  APP_ENV: "development"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: two-tier-app
  labels:
    app: frontend
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: frontend
    spec:
      containers:
      - name: frontend
        image: guestbook:v1
        # Using Google's sample guestbook image
        # Alternative: Use nginx for testing
        # image: nginx:alpine
        ports:
        - containerPort: 80
          name: http
        envFrom:
        - configMapRef:
            name: frontend-config
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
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
  name: frontend-service
  namespace: two-tier-app
  labels:
    app: frontend
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
    name: http
  type: NodePort
```

Apply frontend deployment:

```bash
kubectl apply -f frontend-deployment.yaml

# Verify deployment
kubectl get deployment frontend
kubectl get pods -l app=frontend
kubectl get service frontend-service
```

### Alternative: Simple Counter App

If the guestbook image isn't available, create a simple counter app:

Create `counter-app.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: counter-app-code
  namespace: two-tier-app
data:
  app.py: |
    from flask import Flask, jsonify
    import redis
    import os

    app = Flask(__name__)
    
    redis_host = os.environ.get('REDIS_HOST', 'redis-service')
    redis_port = int(os.environ.get('REDIS_PORT', 6379))
    
    try:
        r = redis.Redis(host=redis_host, port=redis_port, decode_responses=True)
    except:
        r = None

    @app.route('/')
    def index():
        return '''
        <html>
        <head><title>Counter App</title></head>
        <body style="font-family: Arial; text-align: center; padding: 50px;">
            <h1>Kubernetes Counter App</h1>
            <p>Visit <a href="/count">/count</a> to increment counter</p>
            <p>Visit <a href="/health">/health</a> for health check</p>
        </body>
        </html>
        '''

    @app.route('/count')
    def count():
        if r:
            count = r.incr('hits')
            return jsonify({
                'message': 'Counter incremented!',
                'count': count,
                'hostname': os.environ.get('HOSTNAME', 'unknown')
            })
        return jsonify({'error': 'Redis not available'}), 503

    @app.route('/health')
    def health():
        try:
            if r and r.ping():
                return jsonify({'status': 'healthy', 'redis': 'connected'})
        except:
            pass
        return jsonify({'status': 'unhealthy', 'redis': 'disconnected'}), 503

    if __name__ == '__main__':
        app.run(host='0.0.0.0', port=5000)
  
  requirements.txt: |
    flask==3.0.0
    redis==5.0.1
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: counter-app
  namespace: two-tier-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: counter-app
  template:
    metadata:
      labels:
        app: counter-app
    spec:
      containers:
      - name: counter
        image: python:3.11-slim
        command: ["/bin/sh", "-c"]
        args:
          - |
            pip install -r /app/requirements.txt &&
            python /app/app.py
        ports:
        - containerPort: 5000
        env:
        - name: REDIS_HOST
          value: "redis-service"
        - name: REDIS_PORT
          value: "6379"
        volumeMounts:
        - name: app-code
          mountPath: /app
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        readinessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 30
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 45
          periodSeconds: 10
      volumes:
      - name: app-code
        configMap:
          name: counter-app-code
---
apiVersion: v1
kind: Service
metadata:
  name: counter-service
  namespace: two-tier-app
spec:
  selector:
    app: counter-app
  ports:
  - port: 80
    targetPort: 5000
  type: NodePort
```

Apply counter app:

```bash
kubectl apply -f counter-app.yaml

# Wait for pods to be ready (takes ~1 minute for pip install)
kubectl get pods -l app=counter-app -w

# Once ready, get the service URL
minikube service counter-service -n two-tier-app --url
```

---

## Part 5: Access the Application

### Method 1: Minikube Service Command

```bash
# Get URL and open in browser
minikube service counter-service -n two-tier-app

# Or just get the URL
minikube service counter-service -n two-tier-app --url
```

### Method 2: Port Forward

```bash
# Forward local port to service
kubectl port-forward service/counter-service 8080:80 -n two-tier-app

# Access at http://localhost:8080
```

### Method 3: NodePort Direct Access

```bash
# Get Minikube IP
minikube ip

# Get NodePort
kubectl get service counter-service -n two-tier-app -o jsonpath='{.spec.ports[0].nodePort}'

# Access at http://<minikube-ip>:<nodeport>
```

### Test the Application

```bash
# Test counter endpoint
curl $(minikube service counter-service -n two-tier-app --url)/count

# Run multiple times to see counter increment
for i in {1..5}; do
  curl -s $(minikube service counter-service -n two-tier-app --url)/count | jq .
  sleep 1
done

# Notice different hostnames (load balancing across pods)
```

---

## Part 6: Explore and Verify

### View All Resources

```bash
# View all resources in namespace
kubectl get all -n two-tier-app

# Expected output:
# NAME                              READY   STATUS    RESTARTS   AGE
# pod/counter-app-xxx               1/1     Running   0          5m
# pod/counter-app-yyy               1/1     Running   0          5m
# pod/counter-app-zzz               1/1     Running   0          5m
# pod/redis-xxx                     1/1     Running   0          10m
#
# NAME                      TYPE        CLUSTER-IP      PORT(S)
# service/counter-service   NodePort    10.96.xxx.xxx   80:3xxxx/TCP
# service/redis-service     ClusterIP   10.96.xxx.xxx   6379/TCP
#
# NAME                          READY   UP-TO-DATE   AVAILABLE
# deployment.apps/counter-app   3/3     3            3
# deployment.apps/redis         1/1     1            1
```

### View Pod Details

```bash
# Describe a pod
kubectl describe pod -l app=counter-app | head -50

# View pod logs
kubectl logs -l app=counter-app --tail=20

# Follow logs
kubectl logs -l app=counter-app -f
```

### Test Service Discovery

```bash
# Exec into a pod and test DNS
kubectl exec -it $(kubectl get pod -l app=counter-app -o jsonpath='{.items[0].metadata.name}') -n two-tier-app -- /bin/sh

# Inside the pod:
# Test DNS resolution
nslookup redis-service
# Or
cat /etc/resolv.conf
ping redis-service

# Test Redis connection
python -c "import redis; r=redis.Redis('redis-service'); print(r.ping())"

# Exit
exit
```

### View Endpoints

```bash
# View service endpoints (Pod IPs)
kubectl get endpoints -n two-tier-app

# Detailed endpoint info
kubectl describe endpoints counter-service -n two-tier-app
```

---

## Part 7: Scale the Application

### Manual Scaling

```bash
# Scale up frontend
kubectl scale deployment counter-app --replicas=5 -n two-tier-app

# Watch pods scale
kubectl get pods -l app=counter-app -w

# Scale down
kubectl scale deployment counter-app --replicas=2 -n two-tier-app
```

### Test Load Balancing

```bash
# Make multiple requests and observe different pod hostnames
for i in {1..10}; do
  curl -s $(minikube service counter-service -n two-tier-app --url)/count | jq -r '.hostname'
done
```

---

## Part 8: Clean Up

### Delete Application Resources

```bash
# Delete all resources in namespace
kubectl delete namespace two-tier-app

# Or delete individual resources
kubectl delete -f counter-app.yaml
kubectl delete -f redis-deployment.yaml
```

### Stop Minikube

```bash
# Stop cluster (preserves state)
minikube stop

# Delete cluster completely
minikube delete

# Delete all clusters
minikube delete --all
```

---

## Troubleshooting

### Common Issues

```bash
# Pod stuck in Pending
kubectl describe pod <pod-name>
# Check: Events section for scheduling issues
# Fix: Check resource requests vs available resources

# Pod in CrashLoopBackOff
kubectl logs <pod-name> --previous
# Check: Application startup errors
# Fix: Check image, command, environment variables

# Service not accessible
kubectl get endpoints <service-name>
# Check: Are there endpoints? Do labels match?
# Fix: Verify selector labels match pod labels

# Minikube won't start
minikube delete
minikube start --driver=docker
```

### Useful Debug Commands

```bash
# View events
kubectl get events --sort-by='.lastTimestamp' -n two-tier-app

# View resource usage
kubectl top pods -n two-tier-app
kubectl top nodes

# Debug networking
kubectl run debug --image=busybox -it --rm -- /bin/sh
# Inside: wget -qO- http://counter-service.two-tier-app/health
```

---

## Lab Checklist

- [ ] Minikube installed and running
- [ ] kubectl connected to cluster
- [ ] Metrics-server addon enabled
- [ ] Redis backend deployed and healthy
- [ ] Counter app deployed with 3 replicas
- [ ] Services created and accessible
- [ ] Tested counter increment functionality
- [ ] Observed load balancing across pods
- [ ] Successfully scaled deployment
- [ ] Cleaned up resources

---

## Next Steps

- Proceed to Lab 02 for debugging exercises
- Explore Kubernetes Dashboard
- Try deploying your own application
- Experiment with different service types
