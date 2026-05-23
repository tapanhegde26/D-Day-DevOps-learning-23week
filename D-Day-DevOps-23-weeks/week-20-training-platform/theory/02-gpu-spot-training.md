# GPU Nodes and Spot Training with Karpenter

## Introduction

Training ML models efficiently requires proper GPU infrastructure management. This guide covers NVIDIA device plugin configuration, GPU node provisioning with Karpenter, and cost optimization using Spot instances.

## GPU Instance Types on AWS

| Instance Type | GPUs | GPU Memory | Use Case |
|---------------|------|------------|----------|
| g4dn.xlarge | 1x T4 | 16 GB | Development, inference |
| g4dn.12xlarge | 4x T4 | 64 GB | Multi-GPU training |
| g5.xlarge | 1x A10G | 24 GB | Training, inference |
| g5.48xlarge | 8x A10G | 192 GB | Large model training |
| p3.2xlarge | 1x V100 | 16 GB | Training |
| p3.16xlarge | 8x V100 | 128 GB | Distributed training |
| p4d.24xlarge | 8x A100 | 320 GB | Large-scale training |

## NVIDIA Device Plugin

### Installation

```bash
# Add NVIDIA Helm repo
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update

# Install device plugin
helm install nvidia-device-plugin nvdp/nvidia-device-plugin \
  --namespace kube-system \
  --set gfd.enabled=true \
  --set nfd.enabled=true
```

### Manual Installation

```yaml
# nvidia-device-plugin.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nvidia-device-plugin-daemonset
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: nvidia-device-plugin-ds
  updateStrategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        name: nvidia-device-plugin-ds
    spec:
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
      priorityClassName: system-node-critical
      containers:
      - image: nvcr.io/nvidia/k8s-device-plugin:v0.14.3
        name: nvidia-device-plugin-ctr
        env:
        - name: FAIL_ON_INIT_ERROR
          value: "false"
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop: ["ALL"]
        volumeMounts:
        - name: device-plugin
          mountPath: /var/lib/kubelet/device-plugins
      volumes:
      - name: device-plugin
        hostPath:
          path: /var/lib/kubelet/device-plugins
      nodeSelector:
        node-type: gpu
```

### Verify GPU Detection

```bash
# Check GPU nodes
kubectl get nodes -l node-type=gpu

# Verify GPU resources
kubectl describe node <gpu-node-name> | grep -A5 "Allocatable:"

# Expected output:
# nvidia.com/gpu: 1
```

## Karpenter for GPU Provisioning

### Karpenter Installation

```bash
# Set environment variables
export KARPENTER_VERSION=v0.32.0
export CLUSTER_NAME=ml-platform
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Install Karpenter
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version ${KARPENTER_VERSION} \
  --namespace karpenter --create-namespace \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::${AWS_ACCOUNT_ID}:role/KarpenterControllerRole-${CLUSTER_NAME} \
  --set settings.clusterName=${CLUSTER_NAME} \
  --set settings.clusterEndpoint=$(aws eks describe-cluster --name ${CLUSTER_NAME} --query "cluster.endpoint" --output text) \
  --wait
```

### GPU NodePool Configuration

```yaml
# gpu-nodepool.yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-training
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values:
            - g4dn.xlarge
            - g4dn.2xlarge
            - g4dn.4xlarge
            - g4dn.12xlarge
            - g5.xlarge
            - g5.2xlarge
            - g5.4xlarge
        - key: "karpenter.k8s.aws/instance-gpu-count"
          operator: Gt
          values: ["0"]
      nodeClassRef:
        name: gpu-nodes
      taints:
        - key: nvidia.com/gpu
          value: "true"
          effect: NoSchedule
  limits:
    cpu: 1000
    memory: 4000Gi
    nvidia.com/gpu: 100
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 5m
---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: gpu-nodes
spec:
  amiFamily: AL2
  role: KarpenterNodeRole-${CLUSTER_NAME}
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: ${CLUSTER_NAME}
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: ${CLUSTER_NAME}
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 200Gi
        volumeType: gp3
        iops: 10000
        throughput: 500
        deleteOnTermination: true
  userData: |
    #!/bin/bash
    # Install NVIDIA drivers
    amazon-linux-extras install -y epel
    yum install -y nvidia-driver-latest-dkms
    # Configure containerd for GPU
    nvidia-ctk runtime configure --runtime=containerd
    systemctl restart containerd
  tags:
    Environment: ml-platform
    NodeType: gpu
```

### Spot-Optimized NodePool

```yaml
# spot-gpu-nodepool.yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-spot-training
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]  # Spot only
        - key: node.kubernetes.io/instance-type
          operator: In
          values:
            # Multiple instance types for better Spot availability
            - g4dn.xlarge
            - g4dn.2xlarge
            - g5.xlarge
            - g5.2xlarge
            - p3.2xlarge
      nodeClassRef:
        name: gpu-nodes
      taints:
        - key: nvidia.com/gpu
          value: "true"
          effect: NoSchedule
        - key: karpenter.sh/capacity-type
          value: spot
          effect: NoSchedule
  limits:
    nvidia.com/gpu: 50
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 1m
  weight: 100  # Prefer this pool over on-demand
```

## Spot Instance Best Practices

### Handling Spot Interruptions

```yaml
# spot-interrupt-handler.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: aws-node-termination-handler
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: aws-node-termination-handler
  template:
    metadata:
      labels:
        app: aws-node-termination-handler
    spec:
      serviceAccountName: aws-node-termination-handler
      containers:
      - name: aws-node-termination-handler
        image: public.ecr.aws/aws-ec2/aws-node-termination-handler:v1.19.0
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: ENABLE_SPOT_INTERRUPTION_DRAINING
          value: "true"
        - name: ENABLE_SCHEDULED_EVENT_DRAINING
          value: "true"
        - name: ENABLE_REBALANCE_MONITORING
          value: "true"
        - name: ENABLE_REBALANCE_DRAINING
          value: "true"
```

### Checkpointing for Spot Training

```python
# checkpoint_training.py
import torch
import os
import signal
import boto3
from datetime import datetime

class SpotCheckpointManager:
    def __init__(self, model, optimizer, s3_bucket, checkpoint_prefix):
        self.model = model
        self.optimizer = optimizer
        self.s3_bucket = s3_bucket
        self.checkpoint_prefix = checkpoint_prefix
        self.s3_client = boto3.client('s3')
        self.current_epoch = 0
        self.best_loss = float('inf')
        
        # Register signal handlers for Spot interruption
        signal.signal(signal.SIGTERM, self._handle_interruption)
        signal.signal(signal.SIGINT, self._handle_interruption)
    
    def _handle_interruption(self, signum, frame):
        print(f"Received signal {signum}, saving checkpoint...")
        self.save_checkpoint(is_interrupt=True)
        exit(0)
    
    def save_checkpoint(self, epoch=None, loss=None, is_interrupt=False):
        """Save checkpoint to S3"""
        if epoch is not None:
            self.current_epoch = epoch
        
        checkpoint = {
            'epoch': self.current_epoch,
            'model_state_dict': self.model.state_dict(),
            'optimizer_state_dict': self.optimizer.state_dict(),
            'loss': loss or self.best_loss,
            'timestamp': datetime.now().isoformat(),
            'is_interrupt': is_interrupt
        }
        
        # Save locally first
        local_path = '/tmp/checkpoint.pt'
        torch.save(checkpoint, local_path)
        
        # Upload to S3
        s3_key = f"{self.checkpoint_prefix}/checkpoint_epoch_{self.current_epoch}.pt"
        self.s3_client.upload_file(local_path, self.s3_bucket, s3_key)
        
        # Also save as 'latest'
        latest_key = f"{self.checkpoint_prefix}/checkpoint_latest.pt"
        self.s3_client.upload_file(local_path, self.s3_bucket, latest_key)
        
        print(f"Checkpoint saved to s3://{self.s3_bucket}/{s3_key}")
        
        if loss and loss < self.best_loss:
            self.best_loss = loss
            best_key = f"{self.checkpoint_prefix}/checkpoint_best.pt"
            self.s3_client.upload_file(local_path, self.s3_bucket, best_key)
    
    def load_checkpoint(self):
        """Load latest checkpoint from S3"""
        latest_key = f"{self.checkpoint_prefix}/checkpoint_latest.pt"
        local_path = '/tmp/checkpoint.pt'
        
        try:
            self.s3_client.download_file(self.s3_bucket, latest_key, local_path)
            checkpoint = torch.load(local_path)
            
            self.model.load_state_dict(checkpoint['model_state_dict'])
            self.optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
            self.current_epoch = checkpoint['epoch']
            self.best_loss = checkpoint.get('loss', float('inf'))
            
            print(f"Resumed from epoch {self.current_epoch}")
            return self.current_epoch
        except Exception as e:
            print(f"No checkpoint found, starting fresh: {e}")
            return 0

# Usage in training loop
def train_with_checkpointing():
    model = MyModel()
    optimizer = torch.optim.Adam(model.parameters())
    
    checkpoint_mgr = SpotCheckpointManager(
        model=model,
        optimizer=optimizer,
        s3_bucket="ml-checkpoints",
        checkpoint_prefix="training-job-123"
    )
    
    # Resume from checkpoint if exists
    start_epoch = checkpoint_mgr.load_checkpoint()
    
    for epoch in range(start_epoch, 100):
        loss = train_epoch(model, optimizer, train_loader)
        
        # Save checkpoint every epoch
        checkpoint_mgr.save_checkpoint(epoch=epoch, loss=loss)
        
        print(f"Epoch {epoch}: Loss = {loss:.4f}")
```

### Training Job with Spot Tolerance

```yaml
# spot-training-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: gpu-training-job
  namespace: ml-training
spec:
  backoffLimit: 3  # Retry on Spot interruption
  template:
    metadata:
      labels:
        app: gpu-training
    spec:
      restartPolicy: OnFailure
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
      - key: karpenter.sh/capacity-type
        operator: Equal
        value: spot
        effect: NoSchedule
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values:
                - spot
      containers:
      - name: trainer
        image: ml-platform/trainer:v1.0
        command: ["python", "train.py"]
        args:
        - "--checkpoint-bucket=ml-checkpoints"
        - "--checkpoint-prefix=job-$(JOB_ID)"
        - "--resume-from-checkpoint"
        env:
        - name: JOB_ID
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        resources:
          requests:
            nvidia.com/gpu: 1
            memory: "16Gi"
            cpu: "4"
          limits:
            nvidia.com/gpu: 1
            memory: "32Gi"
            cpu: "8"
        volumeMounts:
        - name: dshm
          mountPath: /dev/shm
      volumes:
      - name: dshm
        emptyDir:
          medium: Memory
          sizeLimit: 8Gi
      nodeSelector:
        node-type: gpu
```

## Cost Optimization Strategies

### Mixed Instance Strategy

```yaml
# mixed-capacity-nodepool.yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-mixed
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values:
            - g4dn.xlarge
            - g4dn.2xlarge
            - g5.xlarge
      nodeClassRef:
        name: gpu-nodes
  # Karpenter will prefer Spot when available
  disruption:
    consolidationPolicy: WhenUnderutilized
```

### Scheduled Scaling

```yaml
# scale-down-nights.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scale-down-gpu-nodes
  namespace: kube-system
spec:
  schedule: "0 20 * * 1-5"  # 8 PM weekdays
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: karpenter-scaler
          containers:
          - name: scaler
            image: bitnami/kubectl:latest
            command:
            - /bin/sh
            - -c
            - |
              # Cordon GPU nodes
              kubectl get nodes -l node-type=gpu -o name | xargs -I {} kubectl cordon {}
              # Delete idle training pods
              kubectl delete pods -n ml-training -l status=idle
          restartPolicy: OnFailure
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scale-up-gpu-nodes
  namespace: kube-system
spec:
  schedule: "0 8 * * 1-5"  # 8 AM weekdays
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: karpenter-scaler
          containers:
          - name: scaler
            image: bitnami/kubectl:latest
            command:
            - /bin/sh
            - -c
            - |
              # Uncordon GPU nodes
              kubectl get nodes -l node-type=gpu -o name | xargs -I {} kubectl uncordon {}
          restartPolicy: OnFailure
```

## Monitoring GPU Utilization

### DCGM Exporter for Prometheus

```yaml
# dcgm-exporter.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: dcgm-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  template:
    metadata:
      labels:
        app: dcgm-exporter
    spec:
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
      containers:
      - name: dcgm-exporter
        image: nvcr.io/nvidia/k8s/dcgm-exporter:3.2.5-3.1.8-ubuntu22.04
        ports:
        - containerPort: 9400
          name: metrics
        securityContext:
          runAsNonRoot: false
          runAsUser: 0
        volumeMounts:
        - name: pod-resources
          mountPath: /var/lib/kubelet/pod-resources
      volumes:
      - name: pod-resources
        hostPath:
          path: /var/lib/kubelet/pod-resources
      nodeSelector:
        node-type: gpu
---
apiVersion: v1
kind: Service
metadata:
  name: dcgm-exporter
  namespace: monitoring
  labels:
    app: dcgm-exporter
spec:
  selector:
    app: dcgm-exporter
  ports:
  - port: 9400
    targetPort: 9400
    name: metrics
```

### Grafana Dashboard Queries

```promql
# GPU Utilization
DCGM_FI_DEV_GPU_UTIL{pod=~".*training.*"}

# GPU Memory Used
DCGM_FI_DEV_FB_USED{pod=~".*training.*"}

# GPU Temperature
DCGM_FI_DEV_GPU_TEMP{pod=~".*training.*"}

# Training throughput (samples/sec)
rate(training_samples_total[5m])

# Cost per training hour
sum(karpenter_nodes_total_pod_requests{resource="nvidia.com/gpu"}) * 0.526  # g4dn.xlarge Spot price
```

## Summary

Key takeaways for GPU training infrastructure:

1. **NVIDIA Device Plugin** enables GPU scheduling in Kubernetes
2. **Karpenter** provides dynamic, cost-optimized node provisioning
3. **Spot instances** can reduce costs by 60-90%
4. **Checkpointing** is essential for Spot training resilience
5. **Monitoring** GPU utilization helps optimize resource usage

Best practices:
- Use multiple instance types for better Spot availability
- Implement checkpointing for all training jobs
- Set appropriate resource requests and limits
- Monitor GPU utilization and costs
- Use node taints to isolate GPU workloads
