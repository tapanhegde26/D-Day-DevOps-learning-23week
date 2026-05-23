# StatefulSets and Kubernetes Storage

## Learning Objectives
- Understand Persistent Volumes, Claims, and StorageClasses
- Master StatefulSet patterns for stateful applications
- Compare EBS vs EFS for different use cases
- Implement storage solutions for production workloads

---

## 1. Kubernetes Storage Concepts

### The Storage Problem

```yaml
Problem:
  - Containers are ephemeral
  - Data is lost when container restarts
  - Pods can be rescheduled to different nodes
  - Multiple pods may need shared storage

Solution:
  - Persistent Volumes (PV) - cluster storage resources
  - Persistent Volume Claims (PVC) - requests for storage
  - StorageClasses - dynamic provisioning templates
```

### Storage Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    KUBERNETES STORAGE ARCHITECTURE                           │
│                                                                              │
│  ┌─────────────────┐                                                        │
│  │      Pod        │                                                        │
│  │  ┌───────────┐  │                                                        │
│  │  │ Container │  │                                                        │
│  │  │  /data    │──┼──┐                                                     │
│  │  └───────────┘  │  │                                                     │
│  └─────────────────┘  │                                                     │
│                       │ volumeMount                                          │
│                       ▼                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Persistent Volume Claim (PVC)                     │    │
│  │                    "I need 10Gi of storage"                          │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                       │ binds to                                             │
│                       ▼                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Persistent Volume (PV)                            │    │
│  │                    "Here's 10Gi of EBS storage"                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                       │ backed by                                            │
│                       ▼                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Storage Backend                                   │    │
│  │                    (EBS, EFS, NFS, etc.)                             │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. StorageClass

StorageClass defines **how** storage is provisioned.

### Default StorageClass (gp2)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp2
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp2
  fsType: ext4
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### GP3 StorageClass (Recommended)

```yaml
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
  # GP3 specific parameters
  iops: "3000"      # Baseline IOPS
  throughput: "125" # MB/s
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### High-Performance StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: high-iops
provisioner: ebs.csi.aws.com
parameters:
  type: io2
  fsType: ext4
  encrypted: "true"
  iops: "10000"
reclaimPolicy: Retain  # Keep data on PVC deletion
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### StorageClass Parameters

```yaml
Parameters:
  type:
    - gp2: General purpose SSD (legacy)
    - gp3: General purpose SSD (recommended)
    - io1/io2: Provisioned IOPS SSD
    - st1: Throughput optimized HDD
    - sc1: Cold HDD
    
  volumeBindingMode:
    - Immediate: Create volume immediately
    - WaitForFirstConsumer: Wait until pod is scheduled
    
  reclaimPolicy:
    - Delete: Delete PV when PVC is deleted
    - Retain: Keep PV for manual cleanup
```

---

## 3. Persistent Volume Claims

### Basic PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce  # Single node read-write
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

### Access Modes

```yaml
Access_Modes:
  ReadWriteOnce (RWO):
    - Single node can mount read-write
    - Most common for EBS
    - Good for: databases, single-instance apps
    
  ReadOnlyMany (ROX):
    - Multiple nodes can mount read-only
    - Good for: shared config, static content
    
  ReadWriteMany (RWX):
    - Multiple nodes can mount read-write
    - Requires EFS or similar
    - Good for: shared uploads, CMS content
```

### Using PVC in Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-storage
spec:
  containers:
  - name: app
    image: myapp:v1
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-pvc
```

---

## 4. StatefulSets

StatefulSets manage **stateful applications** with stable identities and persistent storage.

### StatefulSet vs Deployment

```yaml
Deployment:
  - Pods are interchangeable
  - Random pod names (app-abc123)
  - Shared storage (if any)
  - Parallel scaling
  - No ordering guarantees

StatefulSet:
  - Pods have stable identity
  - Ordered names (app-0, app-1, app-2)
  - Each pod gets its own PVC
  - Ordered deployment/scaling
  - Stable network identity
```

### Basic StatefulSet

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: production
spec:
  clusterIP: None  # Headless service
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
  namespace: production
spec:
  serviceName: postgres-headless
  replicas: 3
  selector:
    matchLabels:
      app: postgres
      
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
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          initialDelaySeconds: 30
          periodSeconds: 10
          
  # Each pod gets its own PVC
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources:
        requests:
          storage: 20Gi
```

### StatefulSet Pod Identity

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    STATEFULSET POD IDENTITY                                  │
│                                                                              │
│  StatefulSet: postgres                                                       │
│  Service: postgres-headless                                                  │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  Pod: postgres-0                                                     │    │
│  │  DNS: postgres-0.postgres-headless.production.svc.cluster.local     │    │
│  │  PVC: data-postgres-0 (20Gi)                                        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  Pod: postgres-1                                                     │    │
│  │  DNS: postgres-1.postgres-headless.production.svc.cluster.local     │    │
│  │  PVC: data-postgres-1 (20Gi)                                        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  Pod: postgres-2                                                     │    │
│  │  DNS: postgres-2.postgres-headless.production.svc.cluster.local     │    │
│  │  PVC: data-postgres-2 (20Gi)                                        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### StatefulSet Update Strategies

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0      # Update all pods
      maxUnavailable: 1 # K8s 1.24+
      
  # Or OnDelete - manual updates
  # updateStrategy:
  #   type: OnDelete
```

### Canary Updates with Partition

```yaml
# Update only postgres-2 first (partition=2)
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

# Finally, update all pods (partition=0)
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0
```

---

## 5. EBS vs EFS

### Comparison

```yaml
EBS (Elastic Block Store):
  Access_Mode: ReadWriteOnce (single node)
  Performance: High IOPS, low latency
  Use_Cases:
    - Databases
    - Single-instance applications
    - High-performance workloads
  Pricing: Per GB provisioned + IOPS
  Availability: Single AZ
  
EFS (Elastic File System):
  Access_Mode: ReadWriteMany (multi-node)
  Performance: Lower IOPS, higher latency
  Use_Cases:
    - Shared file storage
    - CMS uploads
    - Machine learning datasets
  Pricing: Per GB used (no provisioning)
  Availability: Multi-AZ
```

### EBS CSI Driver

```bash
# Install EBS CSI Driver
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster production-eks \
  --service-account-role-arn arn:aws:iam::ACCOUNT:role/EBS_CSI_DriverRole \
  --force
```

### EFS CSI Driver

```bash
# Create EFS file system
aws efs create-file-system \
  --performance-mode generalPurpose \
  --throughput-mode bursting \
  --encrypted \
  --tags Key=Name,Value=eks-efs

# Get file system ID
EFS_ID=$(aws efs describe-file-systems --query "FileSystems[?Name=='eks-efs'].FileSystemId" --output text)

# Create mount targets in each subnet
for SUBNET in subnet-a subnet-b subnet-c; do
  aws efs create-mount-target \
    --file-system-id $EFS_ID \
    --subnet-id $SUBNET \
    --security-groups sg-xxx
done

# Install EFS CSI Driver
helm repo add aws-efs-csi-driver https://kubernetes-sigs.github.io/aws-efs-csi-driver/
helm install aws-efs-csi-driver aws-efs-csi-driver/aws-efs-csi-driver \
  --namespace kube-system
```

### EFS StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-xxxxxxxxx
  directoryPerms: "700"
  gidRangeStart: "1000"
  gidRangeEnd: "2000"
  basePath: "/dynamic_provisioning"
```

### EFS PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-storage
  namespace: production
spec:
  accessModes:
    - ReadWriteMany  # Multiple pods can write
  storageClassName: efs-sc
  resources:
    requests:
      storage: 5Gi  # EFS is elastic, this is just a request
```

### Using EFS for Shared Storage

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
spec:
  replicas: 3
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
        image: nginx:alpine
        volumeMounts:
        - name: shared-uploads
          mountPath: /var/www/uploads
      volumes:
      - name: shared-uploads
        persistentVolumeClaim:
          claimName: shared-storage  # All 3 pods share this
```

---

## 6. Storage Best Practices

### Production Storage Configuration

```yaml
Best_Practices:
  StorageClass:
    - Use gp3 instead of gp2 (better price/performance)
    - Enable encryption for all volumes
    - Use WaitForFirstConsumer binding mode
    - Enable volume expansion
    
  PVC:
    - Set appropriate size (can expand later)
    - Use correct access mode for workload
    - Label PVCs for easy management
    
  StatefulSet:
    - Always use headless service
    - Configure proper update strategy
    - Set resource limits
    - Use PodDisruptionBudget
    
  Backup:
    - Use Velero for PV backups
    - Enable EBS snapshots
    - Test restore procedures
```

### Volume Expansion

```yaml
# Expand PVC (StorageClass must have allowVolumeExpansion: true)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  resources:
    requests:
      storage: 20Gi  # Increased from 10Gi
```

```bash
# Verify expansion
kubectl get pvc data-pvc
kubectl describe pvc data-pvc
```

### Backup with Velero

```bash
# Install Velero
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.8.0 \
  --bucket my-velero-bucket \
  --backup-location-config region=us-west-2 \
  --snapshot-location-config region=us-west-2 \
  --secret-file ./credentials-velero

# Create backup
velero backup create my-backup --include-namespaces production

# Restore
velero restore create --from-backup my-backup
```

---

## 7. Knowledge Check

### Questions

1. What's the difference between RWO and RWX access modes?
2. When would you use EFS instead of EBS?
3. Why do StatefulSets need a headless service?
4. What does `volumeBindingMode: WaitForFirstConsumer` do?
5. How do you expand a PVC?

### Answers

1. **RWO** allows single node read-write; **RWX** allows multiple nodes read-write simultaneously
2. **EFS** when multiple pods need to write to the same storage (shared uploads, CMS content)
3. **Headless service** provides stable DNS names for each pod (pod-0.service.namespace.svc.cluster.local)
4. **WaitForFirstConsumer** delays volume creation until a pod using the PVC is scheduled, ensuring the volume is created in the correct AZ
5. **Edit the PVC** to increase `spec.resources.requests.storage` (StorageClass must have `allowVolumeExpansion: true`)

---

## Summary

| Component | Purpose | Key Configuration |
|-----------|---------|-------------------|
| StorageClass | Define provisioning rules | provisioner, parameters, reclaimPolicy |
| PVC | Request storage | accessModes, storageClassName, resources |
| StatefulSet | Stateful workloads | serviceName, volumeClaimTemplates |
| EBS | Single-node storage | High IOPS, RWO only |
| EFS | Multi-node storage | RWX support, elastic |

**Key Takeaways:**
- Use gp3 StorageClass for better price/performance
- StatefulSets provide stable identity and per-pod storage
- EBS for databases, EFS for shared storage
- Always enable encryption and volume expansion
- Use Velero for backup and disaster recovery
