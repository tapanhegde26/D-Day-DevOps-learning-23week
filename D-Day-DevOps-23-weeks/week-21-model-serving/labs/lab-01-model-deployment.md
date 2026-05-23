# Lab 01: Deploy Model with BentoML and SageMaker

## Lab Overview

Deploy the same ML model using both BentoML on Kubernetes and AWS SageMaker, then compare performance, cost, and operational characteristics.

**Duration**: 4 hours

## Prerequisites

- Trained model in MLflow (from Week 19-20)
- Kubernetes cluster with ingress
- AWS account with SageMaker access
- Python 3.10+, Docker

## Part 1: BentoML Deployment

### Step 1.1: Install BentoML

```bash
pip install bentoml mlflow scikit-learn numpy
```

### Step 1.2: Create BentoML Service

```python
# service.py
import bentoml
from bentoml.io import JSON
import numpy as np
from pydantic import BaseModel

# Import model from MLflow
bentoml.mlflow.import_model(
    "churn_model",
    model_uri="models:/churn-model/Production"
)

# Get runner
churn_runner = bentoml.mlflow.get("churn_model:latest").to_runner()

# Create service
svc = bentoml.Service("churn_service", runners=[churn_runner])

class Features(BaseModel):
    tenure: int
    monthly_charges: float
    total_charges: float
    contract_type: int
    num_support_tickets: int

class Prediction(BaseModel):
    prediction: int
    model_version: str

@svc.api(input=JSON(pydantic_model=Features), output=JSON(pydantic_model=Prediction))
async def predict(features: Features) -> Prediction:
    input_array = np.array([[
        features.tenure,
        features.monthly_charges,
        features.total_charges,
        features.contract_type,
        features.num_support_tickets
    ]])
    
    result = await churn_runner.predict.async_run(input_array)
    
    return Prediction(
        prediction=int(result[0]),
        model_version="v1.0"
    )

@svc.api(input=JSON(), output=JSON(), route="/health")
def health():
    return {"status": "healthy"}
```

### Step 1.3: Create Bento Configuration

```yaml
# bentofile.yaml
service: "service:svc"
labels:
  owner: ml-platform
include:
  - "*.py"
python:
  packages:
    - scikit-learn==1.3.0
    - mlflow==2.8.0
    - numpy
docker:
  base_image: python:3.10-slim
```

### Step 1.4: Build and Push

```bash
# Build bento
bentoml build

# Containerize
bentoml containerize churn_service:latest -t your-registry/churn-service:v1.0

# Push
docker push your-registry/churn-service:v1.0
```

### Step 1.5: Deploy to Kubernetes

```yaml
# bentoml-k8s.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: churn-service
  namespace: ml-serving
spec:
  replicas: 2
  selector:
    matchLabels:
      app: churn-service
  template:
    metadata:
      labels:
        app: churn-service
    spec:
      containers:
      - name: bento
        image: your-registry/churn-service:v1.0
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: churn-service
  namespace: ml-serving
spec:
  selector:
    app: churn-service
  ports:
  - port: 80
    targetPort: 3000
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: churn-service
  namespace: ml-serving
spec:
  rules:
  - host: churn.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: churn-service
            port:
              number: 80
```

```bash
kubectl apply -f bentoml-k8s.yaml
```

### Step 1.6: Test BentoML Endpoint

```python
# test_bentoml.py
import requests
import time

ENDPOINT = "http://churn.example.com/predict"

def test_prediction():
    payload = {
        "tenure": 12,
        "monthly_charges": 50.0,
        "total_charges": 600.0,
        "contract_type": 1,
        "num_support_tickets": 2
    }
    
    start = time.time()
    response = requests.post(ENDPOINT, json=payload)
    latency = (time.time() - start) * 1000
    
    print(f"Status: {response.status_code}")
    print(f"Response: {response.json()}")
    print(f"Latency: {latency:.2f}ms")

def benchmark(n_requests=100):
    latencies = []
    
    for _ in range(n_requests):
        payload = {
            "tenure": 12,
            "monthly_charges": 50.0,
            "total_charges": 600.0,
            "contract_type": 1,
            "num_support_tickets": 2
        }
        
        start = time.time()
        requests.post(ENDPOINT, json=payload)
        latencies.append((time.time() - start) * 1000)
    
    print(f"Requests: {n_requests}")
    print(f"Avg Latency: {sum(latencies)/len(latencies):.2f}ms")
    print(f"P95 Latency: {sorted(latencies)[int(n_requests*0.95)]:.2f}ms")
    print(f"P99 Latency: {sorted(latencies)[int(n_requests*0.99)]:.2f}ms")

if __name__ == "__main__":
    test_prediction()
    print("\n--- Benchmark ---")
    benchmark(100)
```

## Part 2: SageMaker Deployment

### Step 2.1: Prepare Model Artifact

```python
# prepare_sagemaker.py
import pickle
import tarfile
import boto3
import mlflow

# Download model from MLflow
mlflow.set_tracking_uri("http://mlflow:5000")
model_path = mlflow.artifacts.download_artifacts("models:/churn-model/Production")

# Create inference script
inference_code = '''
import pickle
import os
import json
import numpy as np

def model_fn(model_dir):
    with open(os.path.join(model_dir, "model.pkl"), "rb") as f:
        return pickle.load(f)

def input_fn(request_body, content_type):
    if content_type == "application/json":
        data = json.loads(request_body)
        return np.array([data["features"]])
    raise ValueError(f"Unsupported content type: {content_type}")

def predict_fn(input_data, model):
    return model.predict(input_data)

def output_fn(prediction, accept):
    return json.dumps({"prediction": int(prediction[0])})
'''

with open("inference.py", "w") as f:
    f.write(inference_code)

# Create tarball
with tarfile.open("model.tar.gz", "w:gz") as tar:
    tar.add(f"{model_path}/model.pkl", arcname="model.pkl")
    tar.add("inference.py", arcname="inference.py")

# Upload to S3
s3 = boto3.client("s3")
s3.upload_file("model.tar.gz", "ml-models-bucket", "churn-model/model.tar.gz")

print("Model artifact uploaded to S3")
```

### Step 2.2: Deploy SageMaker Endpoint

```python
# deploy_sagemaker.py
import boto3
import sagemaker
from sagemaker.sklearn import SKLearnModel

def deploy_endpoint():
    session = sagemaker.Session()
    role = "arn:aws:iam::123456789:role/SageMakerExecutionRole"
    
    model = SKLearnModel(
        model_data="s3://ml-models-bucket/churn-model/model.tar.gz",
        role=role,
        entry_point="inference.py",
        framework_version="1.2-1",
        py_version="py3"
    )
    
    predictor = model.deploy(
        initial_instance_count=2,
        instance_type="ml.m5.large",
        endpoint_name="churn-endpoint"
    )
    
    print(f"Endpoint deployed: {predictor.endpoint_name}")
    return predictor

if __name__ == "__main__":
    deploy_endpoint()
```

### Step 2.3: Configure Auto Scaling

```python
# configure_autoscaling.py
import boto3

def setup_autoscaling(endpoint_name, min_capacity=2, max_capacity=10):
    client = boto3.client("application-autoscaling")
    
    # Register scalable target
    client.register_scalable_target(
        ServiceNamespace="sagemaker",
        ResourceId=f"endpoint/{endpoint_name}/variant/AllTraffic",
        ScalableDimension="sagemaker:variant:DesiredInstanceCount",
        MinCapacity=min_capacity,
        MaxCapacity=max_capacity
    )
    
    # Create scaling policy
    client.put_scaling_policy(
        PolicyName=f"{endpoint_name}-scaling-policy",
        ServiceNamespace="sagemaker",
        ResourceId=f"endpoint/{endpoint_name}/variant/AllTraffic",
        ScalableDimension="sagemaker:variant:DesiredInstanceCount",
        PolicyType="TargetTrackingScaling",
        TargetTrackingScalingPolicyConfiguration={
            "TargetValue": 1000,
            "PredefinedMetricSpecification": {
                "PredefinedMetricType": "SageMakerVariantInvocationsPerInstance"
            },
            "ScaleInCooldown": 300,
            "ScaleOutCooldown": 60
        }
    )
    
    print(f"Auto scaling configured for {endpoint_name}")

if __name__ == "__main__":
    setup_autoscaling("churn-endpoint")
```

### Step 2.4: Test SageMaker Endpoint

```python
# test_sagemaker.py
import boto3
import json
import time

def test_sagemaker():
    client = boto3.client("sagemaker-runtime")
    
    payload = {
        "features": [12, 50.0, 600.0, 1, 2]
    }
    
    start = time.time()
    response = client.invoke_endpoint(
        EndpointName="churn-endpoint",
        ContentType="application/json",
        Body=json.dumps(payload)
    )
    latency = (time.time() - start) * 1000
    
    result = json.loads(response["Body"].read())
    
    print(f"Response: {result}")
    print(f"Latency: {latency:.2f}ms")

def benchmark_sagemaker(n_requests=100):
    client = boto3.client("sagemaker-runtime")
    latencies = []
    
    for _ in range(n_requests):
        payload = {"features": [12, 50.0, 600.0, 1, 2]}
        
        start = time.time()
        client.invoke_endpoint(
            EndpointName="churn-endpoint",
            ContentType="application/json",
            Body=json.dumps(payload)
        )
        latencies.append((time.time() - start) * 1000)
    
    print(f"Requests: {n_requests}")
    print(f"Avg Latency: {sum(latencies)/len(latencies):.2f}ms")
    print(f"P95 Latency: {sorted(latencies)[int(n_requests*0.95)]:.2f}ms")

if __name__ == "__main__":
    test_sagemaker()
    print("\n--- Benchmark ---")
    benchmark_sagemaker(100)
```

## Part 3: Comparison

### Step 3.1: Run Comparison Tests

```python
# compare_endpoints.py
import requests
import boto3
import json
import time
from concurrent.futures import ThreadPoolExecutor
import statistics

def test_bentoml(n=100):
    latencies = []
    endpoint = "http://churn.example.com/predict"
    
    for _ in range(n):
        payload = {
            "tenure": 12,
            "monthly_charges": 50.0,
            "total_charges": 600.0,
            "contract_type": 1,
            "num_support_tickets": 2
        }
        start = time.time()
        requests.post(endpoint, json=payload)
        latencies.append((time.time() - start) * 1000)
    
    return latencies

def test_sagemaker(n=100):
    client = boto3.client("sagemaker-runtime")
    latencies = []
    
    for _ in range(n):
        payload = {"features": [12, 50.0, 600.0, 1, 2]}
        start = time.time()
        client.invoke_endpoint(
            EndpointName="churn-endpoint",
            ContentType="application/json",
            Body=json.dumps(payload)
        )
        latencies.append((time.time() - start) * 1000)
    
    return latencies

def print_stats(name, latencies):
    print(f"\n{name}:")
    print(f"  Mean: {statistics.mean(latencies):.2f}ms")
    print(f"  Median: {statistics.median(latencies):.2f}ms")
    print(f"  Std Dev: {statistics.stdev(latencies):.2f}ms")
    print(f"  P95: {sorted(latencies)[int(len(latencies)*0.95)]:.2f}ms")
    print(f"  P99: {sorted(latencies)[int(len(latencies)*0.99)]:.2f}ms")

if __name__ == "__main__":
    print("Running comparison (100 requests each)...")
    
    bentoml_latencies = test_bentoml(100)
    sagemaker_latencies = test_sagemaker(100)
    
    print_stats("BentoML", bentoml_latencies)
    print_stats("SageMaker", sagemaker_latencies)
```

### Step 3.2: Document Results

Create a comparison table:

| Metric | BentoML | SageMaker |
|--------|---------|-----------|
| Mean Latency | ___ ms | ___ ms |
| P95 Latency | ___ ms | ___ ms |
| P99 Latency | ___ ms | ___ ms |
| Setup Time | ___ min | ___ min |
| Monthly Cost (2 instances) | $___ | $___ |

## Part 4: Cleanup

```bash
# Delete BentoML deployment
kubectl delete -f bentoml-k8s.yaml

# Delete SageMaker endpoint
aws sagemaker delete-endpoint --endpoint-name churn-endpoint
aws sagemaker delete-endpoint-config --endpoint-config-name churn-endpoint
aws sagemaker delete-model --model-name churn-model
```

## Lab Checklist

- [ ] BentoML service created and containerized
- [ ] BentoML deployed to Kubernetes
- [ ] SageMaker model artifact prepared
- [ ] SageMaker endpoint deployed
- [ ] Auto scaling configured
- [ ] Benchmark tests completed
- [ ] Comparison documented

## Summary

You have deployed the same model using two different approaches:
- **BentoML**: Self-managed, flexible, lower cost
- **SageMaker**: Managed, integrated, faster setup

Choose based on your operational requirements and cost constraints.
