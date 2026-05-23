# Week 10: Kubernetes Fundamentals + Minikube

## Overview

This week introduces Kubernetes fundamentals, from architecture concepts to hands-on deployment with Minikube. You'll learn how Kubernetes orchestrates containers and practice deploying real applications.

## Learning Objectives

By the end of this week, you will be able to:
- Explain Kubernetes architecture and component responsibilities
- Deploy applications using Pods, Deployments, and Services
- Configure applications with ConfigMaps and Secrets
- Implement health probes and autoscaling
- Debug common Kubernetes issues

## Prerequisites

- Docker fundamentals (Week 8-9)
- Basic Linux command line
- Understanding of containers and images

## Content Structure

### Theory (3-4 hours)

| File | Topic | Duration |
|------|-------|----------|
| [01-k8s-architecture.md](theory/01-k8s-architecture.md) | Control plane, worker nodes, core objects | 60-90 min |
| [02-workloads-services.md](theory/02-workloads-services.md) | Pods, Deployments, Services, ConfigMaps, Secrets | 60-90 min |
| [03-resilience-patterns.md](theory/03-resilience-patterns.md) | Probes, HPA, VPA, PDB, StatefulSets | 60-90 min |

### Labs (4-5 hours)

| File | Topic | Duration |
|------|-------|----------|
| [lab-01-minikube-setup.md](labs/lab-01-minikube-setup.md) | Install Minikube, deploy 2-tier app | 2-3 hours |
| [lab-02-debugging.md](labs/lab-02-debugging.md) | Simulate and debug CrashLoopBackOff, OOMKilled | 2 hours |

## Quick Start

```bash
# Install Minikube
brew install minikube  # macOS
# or
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube  # Linux

# Start cluster
minikube start --driver=docker --memory=4096 --cpus=2

# Verify
kubectl get nodes
kubectl cluster-info
```

## Key Concepts

### Kubernetes Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      CONTROL PLANE                           │
│  ┌──────────┐ ┌──────┐ ┌───────────┐ ┌──────────────────┐  │
│  │API Server│ │ etcd │ │ Scheduler │ │Controller Manager│  │
│  └──────────┘ └──────┘ └───────────┘ └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                      WORKER NODES                            │
│  ┌─────────┐  ┌───────────┐  ┌──────────────────────────┐  │
│  │ kubelet │  │kube-proxy │  │ Container Runtime (CRI)  │  │
│  └─────────┘  └───────────┘  └──────────────────────────┘  │
│  ┌─────┐ ┌─────┐ ┌─────┐                                   │
│  │ Pod │ │ Pod │ │ Pod │                                   │
│  └─────┘ └─────┘ └─────┘                                   │
└─────────────────────────────────────────────────────────────┘
```

### Core Objects

| Object | Purpose | Example Use Case |
|--------|---------|------------------|
| Pod | Smallest deployable unit | Run a container |
| Deployment | Manage replica sets | Stateless applications |
| Service | Stable network endpoint | Load balancing |
| ConfigMap | Non-sensitive config | Environment variables |
| Secret | Sensitive data | Passwords, API keys |
| StatefulSet | Stateful applications | Databases |

### Essential Commands

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes

# Workloads
kubectl get pods [-o wide] [-w]
kubectl describe pod <name>
kubectl logs <pod> [-f] [--previous]
kubectl exec -it <pod> -- /bin/sh

# Deployments
kubectl get deployments
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>
kubectl scale deployment/<name> --replicas=5

# Services
kubectl get services
kubectl get endpoints
kubectl port-forward svc/<name> 8080:80

# Debugging
kubectl get events --sort-by='.lastTimestamp'
kubectl top pods
kubectl describe pod <name> | grep -A 10 Events
```

## Study Path

### Day 1-2: Architecture
1. Read `01-k8s-architecture.md`
2. Install Minikube
3. Explore cluster components

### Day 3-4: Workloads
1. Read `02-workloads-services.md`
2. Complete Lab 01 (2-tier app)
3. Practice kubectl commands

### Day 5-6: Resilience
1. Read `03-resilience-patterns.md`
2. Complete Lab 02 (debugging)
3. Experiment with probes and HPA

### Day 7: Review
1. Review all concepts
2. Practice debugging scenarios
3. Prepare for Week 11 (GitOps)

## Hands-On Exercises

### Exercise 1: Deploy nginx
```bash
kubectl create deployment nginx --image=nginx:alpine --replicas=3
kubectl expose deployment nginx --port=80 --type=NodePort
minikube service nginx --url
```

### Exercise 2: Rolling Update
```bash
kubectl set image deployment/nginx nginx=nginx:1.21
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
```

### Exercise 3: Debug a Failing Pod
```bash
kubectl run failing --image=busybox --command -- /nonexistent
kubectl get pod failing
kubectl describe pod failing
kubectl logs failing
```

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| CrashLoopBackOff | App crashes repeatedly | Check logs with `--previous` |
| ImagePullBackOff | Can't pull image | Verify image name/tag |
| Pending | No schedulable node | Check node resources |
| OOMKilled | Memory limit exceeded | Increase memory limit |

## Resources

### Official Documentation
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [Minikube Docs](https://minikube.sigs.k8s.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

### Practice Environments
- [Killercoda](https://killercoda.com/playgrounds/scenario/kubernetes)
- [Play with Kubernetes](https://labs.play-with-k8s.com/)

## Assessment Checklist

- [ ] Can explain control plane components
- [ ] Can explain worker node components
- [ ] Can deploy a multi-container application
- [ ] Can configure Services (ClusterIP, NodePort)
- [ ] Can use ConfigMaps and Secrets
- [ ] Can configure health probes
- [ ] Can debug CrashLoopBackOff
- [ ] Can debug OOMKilled
- [ ] Can scale deployments manually
- [ ] Can perform rolling updates

## Next Week Preview

**Week 11: GitOps + Production EKS**
- GitOps principles and ArgoCD
- Production EKS setup with eksctl
- GitHub Actions + ArgoCD pipeline
