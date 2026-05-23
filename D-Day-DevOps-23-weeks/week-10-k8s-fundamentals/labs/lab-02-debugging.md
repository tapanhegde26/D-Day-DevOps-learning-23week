# Lab 02: Kubernetes Debugging - CrashLoopBackOff and OOMKilled

## Lab Objectives
- Simulate and debug CrashLoopBackOff errors
- Simulate and debug OOMKilled errors
- Master kubectl debugging commands
- Understand Pod lifecycle and failure modes

---

## Prerequisites

- Minikube running (from Lab 01)
- kubectl configured
- Basic understanding of Pods and Deployments

---

## Part 1: Setup Debug Namespace

```bash
# Create namespace for debugging exercises
kubectl create namespace debug-lab

# Set as default
kubectl config set-context --current --namespace=debug-lab

# Verify
kubectl config view --minify | grep namespace
```

---

## Part 2: CrashLoopBackOff Scenarios

### What is CrashLoopBackOff?

```
CrashLoopBackOff occurs when:
1. Container starts
2. Container crashes/exits
3. Kubernetes restarts container
4. Container crashes again
5. Kubernetes applies exponential backoff (10s, 20s, 40s... up to 5min)

Common causes:
- Application errors (missing config, bad code)
- Missing dependencies
- Permission issues
- Resource constraints
- Failed health probes
```

### Scenario 1: Missing Environment Variable

Create `crash-missing-env.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-missing-env
  namespace: debug-lab
spec:
  containers:
  - name: app
    image: python:3.11-slim
    command: ["python", "-c"]
    args:
      - |
        import os
        import sys
        
        # This will crash if DATABASE_URL is not set
        db_url = os.environ['DATABASE_URL']
        print(f"Connected to: {db_url}")
        
        # Keep running
        import time
        while True:
            time.sleep(10)
```

Deploy and debug:

```bash
# Deploy the broken pod
kubectl apply -f crash-missing-env.yaml

# Watch the pod status
kubectl get pod crash-missing-env -w

# You'll see:
# NAME                STATUS              RESTARTS
# crash-missing-env   CrashLoopBackOff    3 (2m ago)

# Press Ctrl+C to stop watching
```

**Debug Steps:**

```bash
# Step 1: Check pod status
kubectl get pod crash-missing-env
# STATUS: CrashLoopBackOff, RESTARTS: increasing

# Step 2: Describe pod for events
kubectl describe pod crash-missing-env
# Look at Events section:
# Warning  BackOff  ... Back-off restarting failed container

# Step 3: Check logs
kubectl logs crash-missing-env
# KeyError: 'DATABASE_URL'

# Step 4: Check previous container logs (if restarted)
kubectl logs crash-missing-env --previous
```

**Fix the issue:**

```yaml
# crash-missing-env-fixed.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-missing-env-fixed
  namespace: debug-lab
spec:
  containers:
  - name: app
    image: python:3.11-slim
    command: ["python", "-c"]
    args:
      - |
        import os
        import sys
        
        db_url = os.environ['DATABASE_URL']
        print(f"Connected to: {db_url}")
        
        import time
        while True:
            time.sleep(10)
    env:
    - name: DATABASE_URL
      value: "postgresql://localhost:5432/mydb"
```

```bash
# Apply fix
kubectl apply -f crash-missing-env-fixed.yaml

# Verify it's running
kubectl get pod crash-missing-env-fixed
# STATUS: Running
```

### Scenario 2: Command Not Found

Create `crash-bad-command.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-bad-command
  namespace: debug-lab
spec:
  containers:
  - name: app
    image: nginx:alpine
    command: ["nonexistent-command"]
```

Debug:

```bash
kubectl apply -f crash-bad-command.yaml

# Check status
kubectl get pod crash-bad-command
# STATUS: CrashLoopBackOff

# Check logs - might be empty
kubectl logs crash-bad-command

# Describe for more details
kubectl describe pod crash-bad-command
# Look for: "Error: failed to start container"
# Or: "OCI runtime exec failed: exec: nonexistent-command: not found"
```

### Scenario 3: Failed Liveness Probe

Create `crash-liveness.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-liveness
  namespace: debug-lab
spec:
  containers:
  - name: app
    image: nginx:alpine
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /nonexistent-health-endpoint
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 3
      failureThreshold: 3
```

Debug:

```bash
kubectl apply -f crash-liveness.yaml

# Watch the pod
kubectl get pod crash-liveness -w

# After ~15 seconds, you'll see restarts
# NAME             READY   STATUS    RESTARTS
# crash-liveness   1/1     Running   1 (5s ago)

# Describe to see probe failures
kubectl describe pod crash-liveness
# Events:
# Warning  Unhealthy  Liveness probe failed: HTTP probe failed with statuscode: 404
# Normal   Killing    Container app failed liveness probe, will be restarted
```

**Fix:**

```yaml
# Use correct health endpoint
livenessProbe:
  httpGet:
    path: /  # nginx default page returns 200
    port: 80
```

### Scenario 4: Application Crash After Startup

Create `crash-delayed.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-delayed
  namespace: debug-lab
spec:
  containers:
  - name: app
    image: python:3.11-slim
    command: ["python", "-c"]
    args:
      - |
        import time
        print("Application starting...")
        time.sleep(10)
        print("Simulating crash after 10 seconds")
        raise Exception("Simulated application error!")
```

Debug:

```bash
kubectl apply -f crash-delayed.yaml

# Watch - initially Running, then CrashLoopBackOff
kubectl get pod crash-delayed -w

# Check logs
kubectl logs crash-delayed
# Application starting...
# Simulating crash after 10 seconds
# Exception: Simulated application error!

# Check previous logs after restart
kubectl logs crash-delayed --previous
```

---

## Part 3: OOMKilled Scenarios

### What is OOMKilled?

```
OOMKilled (Out Of Memory Killed) occurs when:
1. Container exceeds its memory limit
2. Linux OOM killer terminates the process
3. Container exits with code 137

Exit codes:
- 137 = 128 + 9 (SIGKILL from OOM)
- 143 = 128 + 15 (SIGTERM, graceful shutdown)
```

### Scenario 1: Memory Limit Exceeded

Create `oom-memory-hog.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-memory-hog
  namespace: debug-lab
spec:
  containers:
  - name: memory-hog
    image: python:3.11-slim
    command: ["python", "-c"]
    args:
      - |
        import time
        print("Starting memory allocation...")
        
        # Allocate memory in chunks
        data = []
        chunk_size = 10 * 1024 * 1024  # 10MB chunks
        
        while True:
            data.append('x' * chunk_size)
            print(f"Allocated {len(data) * 10}MB")
            time.sleep(0.5)
    resources:
      requests:
        memory: "64Mi"
      limits:
        memory: "128Mi"  # Will be killed when exceeding this
```

Debug:

```bash
kubectl apply -f oom-memory-hog.yaml

# Watch the pod
kubectl get pod oom-memory-hog -w

# You'll see:
# NAME             READY   STATUS      RESTARTS
# oom-memory-hog   0/1     OOMKilled   0
# oom-memory-hog   0/1     CrashLoopBackOff   1

# Describe to confirm OOM
kubectl describe pod oom-memory-hog
# Look for:
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137

# Check logs before OOM
kubectl logs oom-memory-hog --previous
# Allocated 10MB
# Allocated 20MB
# ...
# Allocated 120MB
# (then killed)
```

**Fix - Increase memory limit:**

```yaml
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "512Mi"
```

### Scenario 2: Memory Leak Simulation

Create `oom-memory-leak.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-memory-leak
  namespace: debug-lab
spec:
  containers:
  - name: leaky-app
    image: python:3.11-slim
    command: ["python", "-c"]
    args:
      - |
        import time
        
        # Simulating a memory leak
        cache = {}
        counter = 0
        
        print("Application started - simulating memory leak")
        
        while True:
            # Each iteration adds data that's never cleaned up
            cache[counter] = 'x' * (1024 * 100)  # 100KB per entry
            counter += 1
            
            if counter % 100 == 0:
                print(f"Cache entries: {counter}, ~{counter * 100}KB used")
            
            time.sleep(0.1)
    resources:
      requests:
        memory: "64Mi"
      limits:
        memory: "100Mi"
```

Debug:

```bash
kubectl apply -f oom-memory-leak.yaml

# Monitor memory usage (requires metrics-server)
kubectl top pod oom-memory-leak -n debug-lab --containers

# Watch for OOM
kubectl get pod oom-memory-leak -w

# Check events
kubectl describe pod oom-memory-leak | grep -A 10 "Last State"
```

### Scenario 3: Java Heap OOM

Create `oom-java.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-java
  namespace: debug-lab
spec:
  containers:
  - name: java-app
    image: openjdk:17-slim
    command: ["java"]
    args:
      - "-Xmx64m"  # Max heap 64MB
      - "-Xms64m"  # Initial heap 64MB
      - "-XX:+ExitOnOutOfMemoryError"
      - "-cp"
      - "/app"
      - "MemoryHog"
    resources:
      requests:
        memory: "128Mi"
      limits:
        memory: "128Mi"
    volumeMounts:
    - name: app
      mountPath: /app
  initContainers:
  - name: create-java-app
    image: openjdk:17-slim
    command: ["/bin/sh", "-c"]
    args:
      - |
        cat > /app/MemoryHog.java << 'EOF'
        import java.util.ArrayList;
        import java.util.List;

        public class MemoryHog {
            public static void main(String[] args) throws InterruptedException {
                List<byte[]> list = new ArrayList<>();
                System.out.println("Starting memory allocation...");
                
                while (true) {
                    // Allocate 1MB chunks
                    list.add(new byte[1024 * 1024]);
                    System.out.println("Allocated " + list.size() + "MB");
                    Thread.sleep(500);
                }
            }
        }
        EOF
        javac /app/MemoryHog.java
    volumeMounts:
    - name: app
      mountPath: /app
  volumes:
  - name: app
    emptyDir: {}
```

Debug:

```bash
kubectl apply -f oom-java.yaml

# Watch for OOM
kubectl get pod oom-java -w

# Check logs
kubectl logs oom-java
# java.lang.OutOfMemoryError: Java heap space

# Describe pod
kubectl describe pod oom-java
```

---

## Part 4: Advanced Debugging Techniques

### Using Debug Containers (Ephemeral Containers)

```bash
# Add a debug container to a running pod (K8s 1.23+)
kubectl debug -it oom-memory-leak --image=busybox --target=leaky-app

# Inside debug container, you can:
# - Check process memory: cat /proc/1/status | grep Vm
# - Check cgroup limits: cat /sys/fs/cgroup/memory/memory.limit_in_bytes
```

### Using kubectl exec for Investigation

```bash
# Exec into a running container
kubectl exec -it <pod-name> -- /bin/sh

# Check memory usage inside container
cat /proc/meminfo
free -m

# Check process memory
ps aux
cat /proc/1/status | grep -E "(VmRSS|VmSize)"

# Check cgroup memory limit
cat /sys/fs/cgroup/memory/memory.limit_in_bytes
cat /sys/fs/cgroup/memory/memory.usage_in_bytes
```

### Analyzing Events

```bash
# Get all events sorted by time
kubectl get events --sort-by='.lastTimestamp' -n debug-lab

# Filter for specific pod
kubectl get events --field-selector involvedObject.name=oom-memory-hog

# Watch events in real-time
kubectl get events -w -n debug-lab
```

### Using kubectl top

```bash
# Ensure metrics-server is running
kubectl get pods -n kube-system | grep metrics-server

# View pod resource usage
kubectl top pods -n debug-lab

# View container-level usage
kubectl top pods -n debug-lab --containers

# View node resource usage
kubectl top nodes
```

---

## Part 5: Debugging Checklist

### CrashLoopBackOff Debugging Checklist

```bash
# 1. Get pod status
kubectl get pod <pod-name> -o wide

# 2. Check events
kubectl describe pod <pod-name> | grep -A 20 Events

# 3. Check current logs
kubectl logs <pod-name>

# 4. Check previous container logs
kubectl logs <pod-name> --previous

# 5. Check container exit code
kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'

# 6. Check if it's a probe failure
kubectl describe pod <pod-name> | grep -i probe

# 7. Verify image exists
kubectl describe pod <pod-name> | grep -i image

# 8. Check resource constraints
kubectl describe pod <pod-name> | grep -A 5 Limits
```

### OOMKilled Debugging Checklist

```bash
# 1. Confirm OOM
kubectl describe pod <pod-name> | grep -i oom

# 2. Check exit code (137 = OOM)
kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'

# 3. Check memory limits
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[0].resources.limits.memory}'

# 4. Check actual memory usage before crash
kubectl logs <pod-name> --previous

# 5. Monitor memory in real-time
kubectl top pod <pod-name> --containers

# 6. Check node memory pressure
kubectl describe node | grep -A 5 "Allocated resources"
```

---

## Part 6: Prevention Best Practices

### Proper Resource Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: well-configured-pod
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      # Always set requests and limits
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "512Mi"  # 2x request is common
        cpu: "500m"
    
    # Proper health probes
    startupProbe:
      httpGet:
        path: /health
        port: 8080
      failureThreshold: 30
      periodSeconds: 10
    
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 0
      periodSeconds: 10
      failureThreshold: 3
    
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 0
      periodSeconds: 5
      failureThreshold: 3
```

### Environment Variable Validation

```yaml
# Use init containers to validate config
initContainers:
- name: validate-config
  image: busybox
  command: ['sh', '-c']
  args:
    - |
      if [ -z "$DATABASE_URL" ]; then
        echo "ERROR: DATABASE_URL not set"
        exit 1
      fi
      echo "Configuration validated"
  env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: url
```

---

## Part 7: Clean Up

```bash
# Delete all resources in debug namespace
kubectl delete namespace debug-lab

# Or delete individual pods
kubectl delete pod crash-missing-env crash-bad-command crash-liveness -n debug-lab
kubectl delete pod oom-memory-hog oom-memory-leak -n debug-lab
```

---

## Lab Checklist

- [ ] Created debug namespace
- [ ] Simulated CrashLoopBackOff with missing env var
- [ ] Simulated CrashLoopBackOff with bad command
- [ ] Simulated CrashLoopBackOff with failed liveness probe
- [ ] Simulated OOMKilled with memory limit exceeded
- [ ] Used `kubectl logs` and `kubectl logs --previous`
- [ ] Used `kubectl describe` to analyze events
- [ ] Used `kubectl top` to monitor resources
- [ ] Applied fixes and verified resolution
- [ ] Cleaned up resources

---

## Quick Reference

| Issue | Exit Code | Key Indicator | Debug Command |
|-------|-----------|---------------|---------------|
| CrashLoopBackOff | Various | RESTARTS increasing | `kubectl logs --previous` |
| OOMKilled | 137 | Reason: OOMKilled | `kubectl describe pod` |
| ImagePullBackOff | N/A | ErrImagePull | `kubectl describe pod` |
| Pending | N/A | No node available | `kubectl describe pod` |
| Failed Probe | N/A | Unhealthy events | `kubectl describe pod` |

---

## Next Steps

- Practice with real applications
- Set up monitoring with Prometheus
- Learn about resource quotas and limit ranges
- Explore Pod priority and preemption
