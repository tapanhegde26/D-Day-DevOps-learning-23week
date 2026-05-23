# Lab 02: Zero-Trust Network Policies

## Overview

In this lab, you'll implement zero-trust networking in Kubernetes using Network Policies. You'll create default-deny policies, allow specific traffic flows, and achieve namespace isolation for multi-tenant environments.

## Prerequisites

- Kubernetes cluster with a CNI that supports Network Policies (Calico, Cilium, or Weave)
- kubectl configured
- Completed Lab 01 (Falco and Kyverno)

## Learning Objectives

- Understand Kubernetes Network Policy concepts
- Implement default-deny policies
- Create fine-grained ingress and egress rules
- Achieve namespace isolation
- Test and validate network policies

## Lab Duration

Estimated time: 2 hours

---

## Part 1: Environment Setup

### Step 1.1: Verify CNI Support

```bash
# Check if your CNI supports Network Policies
# For minikube with Calico:
minikube start --cni=calico

# For kind with Calico:
# Use a kind config with Calico

# Verify Calico is running
kubectl get pods -n kube-system | grep calico
```

### Step 1.2: Create Test Namespaces

```bash
# Create namespaces representing different environments
kubectl create namespace frontend
kubectl create namespace backend
kubectl create namespace database
kubectl create namespace external

# Label namespaces for policy selection
kubectl label namespace frontend tier=frontend
kubectl label namespace backend tier=backend
kubectl label namespace database tier=database
kubectl label namespace external tier=external
```

### Step 1.3: Deploy Test Applications

```yaml
# test-apps.yaml
---
# Frontend application
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: frontend
spec:
  replicas: 2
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
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: frontend
spec:
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
---
# Backend API
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api
  namespace: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend-api
  template:
    metadata:
      labels:
        app: backend-api
        tier: backend
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo
          args:
            - "-text=Backend API Response"
            - "-listen=:8080"
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: backend-api
  namespace: backend
spec:
  selector:
    app: backend-api
  ports:
    - port: 8080
      targetPort: 8080
---
# Database
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database
  namespace: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
        tier: database
    spec:
      containers:
        - name: postgres
          image: postgres:15
          env:
            - name: POSTGRES_PASSWORD
              value: "testpassword"
          ports:
            - containerPort: 5432
---
apiVersion: v1
kind: Service
metadata:
  name: database
  namespace: database
spec:
  selector:
    app: database
  ports:
    - port: 5432
      targetPort: 5432
---
# Test client pod
apiVersion: v1
kind: Pod
metadata:
  name: test-client
  namespace: external
  labels:
    app: test-client
spec:
  containers:
    - name: curl
      image: curlimages/curl
      command: ["sleep", "3600"]
```

```bash
# Deploy test applications
kubectl apply -f test-apps.yaml

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=frontend -n frontend --timeout=60s
kubectl wait --for=condition=ready pod -l app=backend-api -n backend --timeout=60s
kubectl wait --for=condition=ready pod -l app=database -n database --timeout=60s
kubectl wait --for=condition=ready pod -l app=test-client -n external --timeout=60s
```

### Step 1.4: Test Connectivity (Before Policies)

```bash
# Test: External -> Frontend (should work)
kubectl exec -n external test-client -- curl -s --max-time 5 frontend.frontend.svc.cluster.local

# Test: External -> Backend (should work)
kubectl exec -n external test-client -- curl -s --max-time 5 backend-api.backend.svc.cluster.local:8080

# Test: External -> Database (should work)
kubectl exec -n external test-client -- nc -zv database.database.svc.cluster.local 5432

# Test: Frontend -> Backend (should work)
FRONTEND_POD=$(kubectl get pods -n frontend -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n frontend $FRONTEND_POD -- curl -s --max-time 5 backend-api.backend.svc.cluster.local:8080

echo "All connections work without Network Policies"
```

---

## Part 2: Implement Default-Deny Policies

### Step 2.1: Default Deny All Ingress

```yaml
# default-deny-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: frontend
spec:
  podSelector: {}
  policyTypes:
    - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: database
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

```bash
# Apply default deny policies
kubectl apply -f default-deny-ingress.yaml

# Verify policies
kubectl get networkpolicy -A
```

### Step 2.2: Test Connectivity (After Default Deny)

```bash
# Test: External -> Frontend (should FAIL)
kubectl exec -n external test-client -- curl -s --max-time 5 frontend.frontend.svc.cluster.local || echo "Connection blocked as expected"

# Test: External -> Backend (should FAIL)
kubectl exec -n external test-client -- curl -s --max-time 5 backend-api.backend.svc.cluster.local:8080 || echo "Connection blocked as expected"

# Test: Frontend -> Backend (should FAIL)
kubectl exec -n frontend $FRONTEND_POD -- curl -s --max-time 5 backend-api.backend.svc.cluster.local:8080 || echo "Connection blocked as expected"

echo "All connections are now blocked by default"
```

### Step 2.3: Default Deny All Egress

```yaml
# default-deny-egress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: frontend
spec:
  podSelector: {}
  policyTypes:
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: database
spec:
  podSelector: {}
  policyTypes:
    - Egress
```

```bash
# Apply egress deny policies
kubectl apply -f default-deny-egress.yaml
```

---

## Part 3: Allow Specific Traffic Flows

### Step 3.1: Allow DNS for All Namespaces

```yaml
# allow-dns.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: frontend
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: database
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

```bash
# Apply DNS policies
kubectl apply -f allow-dns.yaml
```

### Step 3.2: Allow Frontend Ingress from External

```yaml
# allow-frontend-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-ingress
  namespace: frontend
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes:
    - Ingress
  ingress:
    # Allow from external namespace
    - from:
        - namespaceSelector:
            matchLabels:
              tier: external
      ports:
        - protocol: TCP
          port: 80
    # Allow from ingress controller (if using one)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 80
```

```bash
# Apply frontend ingress policy
kubectl apply -f allow-frontend-ingress.yaml

# Test: External -> Frontend (should work now)
kubectl exec -n external test-client -- curl -s --max-time 5 frontend.frontend.svc.cluster.local
```

### Step 3.3: Allow Frontend to Backend Communication

```yaml
# allow-frontend-to-backend.yaml
# Frontend egress to backend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-to-backend
  namespace: frontend
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              tier: backend
          podSelector:
            matchLabels:
              app: backend-api
      ports:
        - protocol: TCP
          port: 8080
---
# Backend ingress from frontend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-from-frontend
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: backend-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              tier: frontend
          podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

```bash
# Apply frontend-to-backend policies
kubectl apply -f allow-frontend-to-backend.yaml

# Test: Frontend -> Backend (should work now)
kubectl exec -n frontend $FRONTEND_POD -- curl -s --max-time 5 backend-api.backend.svc.cluster.local:8080
```

### Step 3.4: Allow Backend to Database Communication

```yaml
# allow-backend-to-database.yaml
# Backend egress to database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-to-database
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: backend-api
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              tier: database
          podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
---
# Database ingress from backend only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-from-backend
  namespace: database
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              tier: backend
          podSelector:
            matchLabels:
              app: backend-api
      ports:
        - protocol: TCP
          port: 5432
```

```bash
# Apply backend-to-database policies
kubectl apply -f allow-backend-to-database.yaml

# Test: Backend -> Database (should work)
BACKEND_POD=$(kubectl get pods -n backend -l app=backend-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n backend $BACKEND_POD -- nc -zv database.database.svc.cluster.local 5432
```

---

## Part 4: Verify Zero-Trust Implementation

### Step 4.1: Test Allowed Flows

```bash
echo "=== Testing Allowed Traffic Flows ==="

# External -> Frontend (ALLOWED)
echo -n "External -> Frontend: "
kubectl exec -n external test-client -- curl -s --max-time 5 frontend.frontend.svc.cluster.local > /dev/null && echo "PASS" || echo "FAIL"

# Frontend -> Backend (ALLOWED)
echo -n "Frontend -> Backend: "
kubectl exec -n frontend $FRONTEND_POD -- curl -s --max-time 5 backend-api.backend.svc.cluster.local:8080 > /dev/null && echo "PASS" || echo "FAIL"

# Backend -> Database (ALLOWED)
echo -n "Backend -> Database: "
kubectl exec -n backend $BACKEND_POD -- nc -zv -w 5 database.database.svc.cluster.local 5432 2>&1 | grep -q "succeeded" && echo "PASS" || echo "FAIL"
```

### Step 4.2: Test Blocked Flows

```bash
echo "=== Testing Blocked Traffic Flows ==="

# External -> Backend (BLOCKED)
echo -n "External -> Backend (should be blocked): "
kubectl exec -n external test-client -- curl -s --max-time 3 backend-api.backend.svc.cluster.local:8080 > /dev/null 2>&1 && echo "FAIL - Connection allowed!" || echo "PASS - Blocked"

# External -> Database (BLOCKED)
echo -n "External -> Database (should be blocked): "
kubectl exec -n external test-client -- nc -zv -w 3 database.database.svc.cluster.local 5432 2>&1 | grep -q "succeeded" && echo "FAIL - Connection allowed!" || echo "PASS - Blocked"

# Frontend -> Database (BLOCKED)
echo -n "Frontend -> Database (should be blocked): "
kubectl exec -n frontend $FRONTEND_POD -- nc -zv -w 3 database.database.svc.cluster.local 5432 2>&1 | grep -q "succeeded" && echo "FAIL - Connection allowed!" || echo "PASS - Blocked"

# Backend -> Frontend (BLOCKED)
echo -n "Backend -> Frontend (should be blocked): "
kubectl exec -n backend $BACKEND_POD -- curl -s --max-time 3 frontend.frontend.svc.cluster.local > /dev/null 2>&1 && echo "FAIL - Connection allowed!" || echo "PASS - Blocked"
```

### Step 4.3: Visualize Network Policies

```bash
# List all network policies
echo "=== Network Policies by Namespace ==="
for ns in frontend backend database; do
  echo "--- $ns ---"
  kubectl get networkpolicy -n $ns
done

# Describe policies for detailed view
kubectl describe networkpolicy -n frontend
kubectl describe networkpolicy -n backend
kubectl describe networkpolicy -n database
```

---

## Part 5: Advanced Network Policies

### Step 5.1: CIDR-Based Policies

```yaml
# allow-external-api.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-external-api
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: backend-api
  policyTypes:
    - Egress
  egress:
    # Allow HTTPS to external APIs
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
      ports:
        - protocol: TCP
          port: 443
```

### Step 5.2: Label-Based Policies

```yaml
# allow-monitoring.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  ingress:
    # Allow Prometheus scraping
    - from:
        - namespaceSelector:
            matchLabels:
              name: monitoring
          podSelector:
            matchLabels:
              app: prometheus
      ports:
        - protocol: TCP
          port: 9090
        - protocol: TCP
          port: 8080
```

### Step 5.3: Multi-Tenant Isolation

```yaml
# tenant-isolation.yaml
# This policy isolates namespaces by tenant label
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tenant-isolation
  namespace: tenant-a
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    # Only allow traffic from same tenant
    - from:
        - namespaceSelector:
            matchLabels:
              tenant: tenant-a
  egress:
    # Allow DNS
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
    # Only allow traffic to same tenant
    - to:
        - namespaceSelector:
            matchLabels:
              tenant: tenant-a
```

---

## Part 6: Auto-Generate Network Policies with Kyverno

### Step 6.1: Create Kyverno Generate Policy

```yaml
# kyverno-generate-netpol.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-default-deny
spec:
  background: false
  rules:
    - name: generate-default-deny-ingress
      match:
        any:
          - resources:
              kinds:
                - Namespace
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
                - kube-public
                - kyverno
                - falco
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny-ingress
        namespace: "{{request.object.metadata.name}}"
        synchronize: true
        data:
          spec:
            podSelector: {}
            policyTypes:
              - Ingress
    - name: generate-default-deny-egress
      match:
        any:
          - resources:
              kinds:
                - Namespace
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
                - kube-public
                - kyverno
                - falco
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny-egress
        namespace: "{{request.object.metadata.name}}"
        synchronize: true
        data:
          spec:
            podSelector: {}
            policyTypes:
              - Egress
    - name: generate-allow-dns
      match:
        any:
          - resources:
              kinds:
                - Namespace
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
                - kube-public
                - kyverno
                - falco
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: allow-dns
        namespace: "{{request.object.metadata.name}}"
        synchronize: true
        data:
          spec:
            podSelector: {}
            policyTypes:
              - Egress
            egress:
              - to:
                  - namespaceSelector:
                      matchLabels:
                        kubernetes.io/metadata.name: kube-system
                ports:
                  - protocol: UDP
                    port: 53
                  - protocol: TCP
                    port: 53
```

```bash
# Apply Kyverno generate policy
kubectl apply -f kyverno-generate-netpol.yaml

# Test by creating a new namespace
kubectl create namespace test-auto-netpol

# Verify network policies were auto-generated
kubectl get networkpolicy -n test-auto-netpol
```

---

## Part 7: Cleanup

```bash
# Delete test namespaces
kubectl delete namespace frontend backend database external test-auto-netpol

# Delete Kyverno generate policy
kubectl delete clusterpolicy generate-default-deny
```

---

## Verification Checklist

After completing this lab, verify:

- [ ] Default-deny policies block all traffic by default
- [ ] DNS resolution works in all namespaces
- [ ] Frontend accepts traffic from external sources
- [ ] Frontend can communicate with Backend
- [ ] Backend can communicate with Database
- [ ] Direct access to Database from external is blocked
- [ ] Direct access to Backend from external is blocked
- [ ] Kyverno auto-generates network policies for new namespaces

---

## Network Policy Best Practices

### Design Principles

1. **Start with Default Deny**: Always begin with default-deny policies
2. **Least Privilege**: Only allow necessary traffic flows
3. **Label Everything**: Use consistent labeling for policy selection
4. **Document Flows**: Maintain documentation of allowed traffic patterns
5. **Test Thoroughly**: Verify both allowed and blocked flows

### Common Patterns

```yaml
# Pattern 1: Allow same-namespace communication
ingress:
  - from:
      - podSelector: {}

# Pattern 2: Allow from specific namespace
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            name: trusted-namespace

# Pattern 3: Allow from specific pod in specific namespace
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            name: frontend
        podSelector:
          matchLabels:
            app: web

# Pattern 4: Allow to external HTTPS only
egress:
  - to:
      - ipBlock:
          cidr: 0.0.0.0/0
          except:
            - 10.0.0.0/8
    ports:
      - protocol: TCP
        port: 443
```

---

## Summary

In this lab, you implemented zero-trust networking by:

1. Creating default-deny policies for all namespaces
2. Explicitly allowing only required traffic flows
3. Implementing namespace isolation
4. Using Kyverno to auto-generate baseline policies
5. Testing and validating the network segmentation

This approach ensures that:
- No unauthorized lateral movement is possible
- Database is only accessible from backend
- External traffic can only reach frontend
- All traffic flows are explicitly defined and auditable

## Next Steps

- Explore Cilium for advanced network policies
- Implement service mesh (Istio) for mTLS
- Add network policy monitoring and alerting
- Integrate with Falco for network anomaly detection
