# BentoML and SageMaker for Model Serving

## Introduction

This guide covers two approaches to model serving: BentoML for self-managed Kubernetes deployments and AWS SageMaker for managed inference endpoints. We also cover KEDA for event-driven autoscaling.

## Part 1: BentoML

### What is BentoML?

BentoML is an open-source framework for building production-ready ML services. It provides:
- Model packaging and versioning
- API server with batching
- Container image building
- Kubernetes deployment

### BentoML Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    BentoML Architecture                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Development                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Model      │───▶│   Service    │───▶│    Bento     │      │
│  │  Training    │    │  Definition  │    │   Package    │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│                                                 │                │
│                                                 ▼                │
│  Deployment                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Container  │───▶│  Kubernetes  │───▶│   Serving    │      │
│  │    Image     │    │  Deployment  │    │   Traffic    │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Creating a BentoML Service

```python
# service.py
import bentoml
from bentoml.io import JSON, NumpyNdarray
import numpy as np

# Load model from MLflow
mlflow_model = bentoml.mlflow.import_model(
    "churn_model",
    model_uri="models:/churn-model/Production"
)

# Get model reference
model_ref = bentoml.models.get("churn_model:latest")

# Define service
svc = bentoml.Service("churn_prediction", runners=[model_ref.to_runner()])

# Input/Output schemas
from pydantic import BaseModel
from typing import List

class CustomerFeatures(BaseModel):
    tenure: int
    monthly_charges: float
    total_charges: float
    contract_type: int
    num_support_tickets: int

class PredictionResult(BaseModel):
    prediction: int
    probability: float
    model_version: str

# Define API endpoint
@svc.api(
    input=JSON(pydantic_model=CustomerFeatures),
    output=JSON(pydantic_model=PredictionResult)
)
async def predict(input_data: CustomerFeatures) -> PredictionResult:
    features = np.array([[
        input_data.tenure,
        input_data.monthly_charges,
        input_data.total_charges,
        input_data.contract_type,
        input_data.num_support_tickets
    ]])
    
    runner = model_ref.to_runner()
    prediction = await runner.predict.async_run(features)
    
    return PredictionResult(
        prediction=int(prediction[0]),
        probability=0.85,
        model_version="v1.0"
    )

# Batch prediction endpoint
@svc.api(
    input=NumpyNdarray(dtype="float32", shape=(-1, 5)),
    output=NumpyNdarray(dtype="int32"),
    route="/predict_batch"
)
async def predict_batch(features: np.ndarray) -> np.ndarray:
    runner = model_ref.to_runner()
    predictions = await runner.predict.async_run(features)
    return predictions.astype(np.int32)
```

### Building and Pushing Bento

```bash
# Build bento
bentoml build

# List bentos
bentoml list

# Containerize
bentoml containerize churn_prediction:latest -t ml-platform/churn-prediction:v1.0

# Push to registry
docker push ml-platform/churn-prediction:v1.0
```

### BentoML Configuration

```yaml
# bentofile.yaml
service: "service:svc"
labels:
  owner: ml-platform
  project: churn-prediction
include:
  - "*.py"
python:
  packages:
    - scikit-learn==1.3.0
    - mlflow==2.8.0
    - numpy==1.24.0
docker:
  base_image: python:3.10-slim
  system_packages:
    - libgomp1
  env:
    MLFLOW_TRACKING_URI: "http://mlflow.mlflow.svc:5000"
```

### Kubernetes Deployment

```yaml
# bentoml-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: churn-prediction
  namespace: ml-serving
spec:
  replicas: 3
  selector:
    matchLabels:
      app: churn-prediction
  template:
    metadata:
      labels:
        app: churn-prediction
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "3000"
    spec:
      containers:
      - name: bento-server
        image: ml-platform/churn-prediction:v1.0
        ports:
        - containerPort: 3000
          name: http
        env:
        - name: BENTOML_PORT
          value: "3000"
        - name: BENTOML_CONFIG
          value: "/config/configuration.yaml"
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1"
        readinessProbe:
          httpGet:
            path: /healthz
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /livez
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        volumeMounts:
        - name: config
          mountPath: /config
      volumes:
      - name: config
        configMap:
          name: bentoml-config
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: bentoml-config
  namespace: ml-serving
data:
  configuration.yaml: |
    api_server:
      workers: 4
      timeout: 60
      max_request_size: 10485760
    runners:
      churn_model:
        resources:
          cpu: 1
          memory: 1Gi
        batching:
          enabled: true
          max_batch_size: 100
          max_latency_ms: 50
---
apiVersion: v1
kind: Service
metadata:
  name: churn-prediction
  namespace: ml-serving
spec:
  selector:
    app: churn-prediction
  ports:
  - port: 80
    targetPort: 3000
```

## Part 2: AWS SageMaker Endpoints

### SageMaker Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    SageMaker Endpoint Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Model      │───▶│   Endpoint   │───▶│   Endpoint   │      │
│  │  Artifact    │    │   Config     │    │              │      │
│  │    (S3)      │    │              │    │              │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│                                                 │                │
│                                                 ▼                │
│                                          ┌──────────────┐       │
│                                          │  Production  │       │
│                                          │   Variant    │       │
│                                          │  (Instances) │       │
│                                          └──────────────┘       │
│                                                 │                │
│                                                 ▼                │
│                                          ┌──────────────┐       │
│                                          │ Auto Scaling │       │
│                                          │    Policy    │       │
│                                          └──────────────┘       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Creating SageMaker Endpoint

```python
# sagemaker_deploy.py
import boto3
import sagemaker
from sagemaker.sklearn import SKLearnModel
import tarfile
import os

def create_model_artifact(model_path, output_path):
    """Package model for SageMaker"""
    with tarfile.open(output_path, "w:gz") as tar:
        tar.add(model_path, arcname="model.pkl")
        tar.add("inference.py", arcname="inference.py")
    return output_path

def deploy_sagemaker_endpoint(
    model_artifact_s3,
    endpoint_name,
    instance_type="ml.m5.large",
    instance_count=2
):
    """Deploy model to SageMaker endpoint"""
    
    sagemaker_session = sagemaker.Session()
    role = sagemaker.get_execution_role()
    
    # Create model
    sklearn_model = SKLearnModel(
        model_data=model_artifact_s3,
        role=role,
        entry_point="inference.py",
        framework_version="1.2-1",
        py_version="py3",
        sagemaker_session=sagemaker_session
    )
    
    # Deploy endpoint
    predictor = sklearn_model.deploy(
        initial_instance_count=instance_count,
        instance_type=instance_type,
        endpoint_name=endpoint_name,
        wait=True
    )
    
    return predictor

# Inference script for SageMaker
# inference.py
def model_fn(model_dir):
    """Load model"""
    import pickle
    import os
    
    model_path = os.path.join(model_dir, "model.pkl")
    with open(model_path, "rb") as f:
        model = pickle.load(f)
    return model

def input_fn(request_body, request_content_type):
    """Parse input"""
    import json
    import numpy as np
    
    if request_content_type == "application/json":
        data = json.loads(request_body)
        return np.array(data["features"])
    raise ValueError(f"Unsupported content type: {request_content_type}")

def predict_fn(input_data, model):
    """Make prediction"""
    return model.predict(input_data)

def output_fn(prediction, accept):
    """Format output"""
    import json
    
    return json.dumps({
        "predictions": prediction.tolist()
    })
```

### SageMaker Endpoint with Terraform

```hcl
# sagemaker.tf
resource "aws_sagemaker_model" "churn_model" {
  name               = "churn-model-${var.environment}"
  execution_role_arn = aws_iam_role.sagemaker_role.arn

  primary_container {
    image          = "683313688378.dkr.ecr.us-west-2.amazonaws.com/sagemaker-scikit-learn:1.2-1-cpu-py3"
    model_data_url = "s3://${var.model_bucket}/models/churn-model/model.tar.gz"
    environment = {
      SAGEMAKER_PROGRAM = "inference.py"
    }
  }

  tags = {
    Environment = var.environment
    Project     = "ml-platform"
  }
}

resource "aws_sagemaker_endpoint_configuration" "churn_config" {
  name = "churn-endpoint-config-${var.environment}"

  production_variants {
    variant_name           = "primary"
    model_name             = aws_sagemaker_model.churn_model.name
    initial_instance_count = 2
    instance_type          = "ml.m5.large"
    initial_variant_weight = 1
  }

  # Shadow variant for testing
  production_variants {
    variant_name           = "shadow"
    model_name             = aws_sagemaker_model.churn_model_v2.name
    initial_instance_count = 1
    instance_type          = "ml.m5.large"
    initial_variant_weight = 0
  }

  tags = {
    Environment = var.environment
  }
}

resource "aws_sagemaker_endpoint" "churn_endpoint" {
  name                 = "churn-endpoint-${var.environment}"
  endpoint_config_name = aws_sagemaker_endpoint_configuration.churn_config.name

  tags = {
    Environment = var.environment
  }
}

# Auto Scaling
resource "aws_appautoscaling_target" "sagemaker_target" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "endpoint/${aws_sagemaker_endpoint.churn_endpoint.name}/variant/primary"
  scalable_dimension = "sagemaker:variant:DesiredInstanceCount"
  service_namespace  = "sagemaker"
}

resource "aws_appautoscaling_policy" "sagemaker_policy" {
  name               = "churn-endpoint-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.sagemaker_target.resource_id
  scalable_dimension = aws_appautoscaling_target.sagemaker_target.scalable_dimension
  service_namespace  = aws_appautoscaling_target.sagemaker_target.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "SageMakerVariantInvocationsPerInstance"
    }
    target_value       = 1000
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}
```

### Invoking SageMaker Endpoint

```python
# sagemaker_client.py
import boto3
import json

class SageMakerPredictor:
    def __init__(self, endpoint_name, region="us-west-2"):
        self.client = boto3.client("sagemaker-runtime", region_name=region)
        self.endpoint_name = endpoint_name
    
    def predict(self, features):
        """Make prediction"""
        response = self.client.invoke_endpoint(
            EndpointName=self.endpoint_name,
            ContentType="application/json",
            Body=json.dumps({"features": features})
        )
        
        result = json.loads(response["Body"].read().decode())
        return result["predictions"]
    
    def predict_async(self, features, input_location, output_location):
        """Async prediction for large batches"""
        response = self.client.invoke_endpoint_async(
            EndpointName=self.endpoint_name,
            InputLocation=input_location,
            ContentType="application/json"
        )
        return response["OutputLocation"]

# Usage
predictor = SageMakerPredictor("churn-endpoint-prod")
result = predictor.predict([[12, 50.0, 600.0, 1, 2]])
print(f"Prediction: {result}")
```

## Part 3: KEDA Autoscaling

### KEDA Installation

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update

helm install keda kedacore/keda \
  --namespace keda \
  --create-namespace
```

### KEDA ScaledObject for HTTP

```yaml
# keda-http-scaler.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: churn-prediction-scaler
  namespace: ml-serving
spec:
  scaleTargetRef:
    name: churn-prediction
  minReplicaCount: 2
  maxReplicaCount: 20
  pollingInterval: 15
  cooldownPeriod: 60
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://prometheus.monitoring.svc:9090
      metricName: http_requests_per_second
      query: |
        sum(rate(http_requests_total{service="churn-prediction"}[1m]))
      threshold: "100"
```

### KEDA ScaledObject for SQS

```yaml
# keda-sqs-scaler.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: async-inference-scaler
  namespace: ml-serving
spec:
  scaleTargetRef:
    name: async-inference-worker
  minReplicaCount: 1
  maxReplicaCount: 50
  pollingInterval: 15
  cooldownPeriod: 60
  triggers:
  - type: aws-sqs-queue
    metadata:
      queueURL: https://sqs.us-west-2.amazonaws.com/123456789/inference-requests
      queueLength: "10"
      awsRegion: us-west-2
      identityOwner: operator
---
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: aws-credentials
  namespace: ml-serving
spec:
  podIdentity:
    provider: aws-eks
```

### KEDA ScaledObject for Kafka

```yaml
# keda-kafka-scaler.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: streaming-inference-scaler
  namespace: ml-serving
spec:
  scaleTargetRef:
    name: streaming-inference
  minReplicaCount: 2
  maxReplicaCount: 30
  triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka.kafka.svc:9092
      consumerGroup: inference-group
      topic: feature-events
      lagThreshold: "100"
      offsetResetPolicy: latest
```

## Comparison: BentoML vs SageMaker

| Aspect | BentoML | SageMaker |
|--------|---------|-----------|
| **Deployment** | Self-managed K8s | Fully managed |
| **Cost** | Infrastructure only | Per-instance + inference |
| **Flexibility** | High | Medium |
| **Scaling** | KEDA/HPA | Built-in autoscaling |
| **Multi-model** | Manual | Native support |
| **A/B Testing** | Istio/manual | Built-in variants |
| **Monitoring** | Custom setup | CloudWatch |
| **Cold Start** | Depends on setup | Can be slow |

### When to Use BentoML
- Need full control over infrastructure
- Cost-sensitive workloads
- Complex custom serving logic
- Multi-cloud or hybrid deployments

### When to Use SageMaker
- Want managed infrastructure
- Need built-in A/B testing
- AWS-native environment
- Quick time-to-production

## Summary

Key takeaways:
1. **BentoML** provides flexible, self-managed model serving
2. **SageMaker** offers fully managed endpoints with built-in features
3. **KEDA** enables event-driven autoscaling for any serving pattern
4. Choose based on control vs. convenience trade-offs
