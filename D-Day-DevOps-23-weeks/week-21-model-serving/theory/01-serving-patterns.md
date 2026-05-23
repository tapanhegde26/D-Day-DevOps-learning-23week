# Model Serving Patterns

## Introduction

Choosing the right serving pattern is critical for ML system success. This guide covers the four main patterns: batch, REST/gRPC, async queue, and streaming, with guidance on when to use each.

## Pattern Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Model Serving Patterns                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         BATCH INFERENCE                              │   │
│  │                                                                      │   │
│  │   ┌──────┐    ┌──────────┐    ┌──────┐    ┌──────────┐            │   │
│  │   │ Data │───▶│  Spark/  │───▶│Model │───▶│  Output  │            │   │
│  │   │ Lake │    │   K8s    │    │      │    │   Store  │            │   │
│  │   └──────┘    └──────────┘    └──────┘    └──────────┘            │   │
│  │                                                                      │   │
│  │   Latency: Minutes-Hours | Throughput: Very High | Cost: Low        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      REST/gRPC INFERENCE                             │   │
│  │                                                                      │   │
│  │   ┌──────┐    ┌──────────┐    ┌──────┐    ┌──────────┐            │   │
│  │   │Client│───▶│   API    │───▶│Model │───▶│ Response │            │   │
│  │   │      │    │ Gateway  │    │Server│    │          │            │   │
│  │   └──────┘    └──────────┘    └──────┘    └──────────┘            │   │
│  │                                                                      │   │
│  │   Latency: Milliseconds | Throughput: Medium | Cost: Medium         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      ASYNC QUEUE INFERENCE                           │   │
│  │                                                                      │   │
│  │   ┌──────┐    ┌──────────┐    ┌──────┐    ┌──────────┐            │   │
│  │   │Client│───▶│  Queue   │───▶│Worker│───▶│ Callback │            │   │
│  │   │      │    │(SQS/Kafka)│   │ Pool │    │  /Store  │            │   │
│  │   └──────┘    └──────────┘    └──────┘    └──────────┘            │   │
│  │                                                                      │   │
│  │   Latency: Seconds | Throughput: High | Cost: Low-Medium            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      STREAMING INFERENCE                             │   │
│  │                                                                      │   │
│  │   ┌──────┐    ┌──────────┐    ┌──────┐    ┌──────────┐            │   │
│  │   │Stream│───▶│  Flink/  │───▶│Model │───▶│  Output  │            │   │
│  │   │Source│    │  Spark   │    │      │    │  Stream  │            │   │
│  │   └──────┘    └──────────┘    └──────┘    └──────────┘            │   │
│  │                                                                      │   │
│  │   Latency: Sub-second | Throughput: High | Cost: Medium-High        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Pattern 1: Batch Inference

### When to Use
- Predictions needed periodically (daily, hourly)
- Large volumes of data to score
- Latency not critical
- Cost optimization is priority

### Architecture

```yaml
# batch-inference-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-inference
  namespace: ml-inference
spec:
  parallelism: 10
  completions: 10
  template:
    spec:
      containers:
      - name: inference
        image: ml-platform/batch-inference:v1.0
        command: ["python", "batch_predict.py"]
        args:
        - "--input=s3://data-lake/features/2024-01-15/"
        - "--output=s3://predictions/2024-01-15/"
        - "--model=s3://models/churn-model/v2/"
        - "--partition=$(JOB_COMPLETION_INDEX)"
        resources:
          requests:
            memory: "8Gi"
            cpu: "4"
          limits:
            memory: "16Gi"
            cpu: "8"
      restartPolicy: OnFailure
```

### Implementation

```python
# batch_predict.py
import pandas as pd
import mlflow
import boto3
from concurrent.futures import ProcessPoolExecutor
import argparse

def load_model(model_uri):
    """Load model from MLflow or S3"""
    return mlflow.pyfunc.load_model(model_uri)

def predict_partition(args):
    """Process a single partition"""
    partition_path, model_uri, output_path = args
    
    model = load_model(model_uri)
    df = pd.read_parquet(partition_path)
    
    predictions = model.predict(df)
    df['prediction'] = predictions
    
    output_file = output_path + partition_path.split('/')[-1]
    df.to_parquet(output_file)
    
    return len(df)

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--input", required=True)
    parser.add_argument("--output", required=True)
    parser.add_argument("--model", required=True)
    parser.add_argument("--partition", type=int, default=0)
    args = parser.parse_args()
    
    s3 = boto3.client('s3')
    
    # List partitions
    bucket, prefix = args.input.replace("s3://", "").split("/", 1)
    response = s3.list_objects_v2(Bucket=bucket, Prefix=prefix)
    partitions = [f"s3://{bucket}/{obj['Key']}" for obj in response['Contents']]
    
    # Process assigned partition
    partition = partitions[args.partition]
    count = predict_partition((partition, args.model, args.output))
    
    print(f"Processed {count} records from partition {args.partition}")

if __name__ == "__main__":
    main()
```

### Scheduling with Airflow

```python
# batch_inference_dag.py
from airflow import DAG
from airflow.providers.cncf.kubernetes.operators.kubernetes_pod import KubernetesPodOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'ml-platform',
    'depends_on_past': False,
    'start_date': datetime(2024, 1, 1),
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    'batch_inference',
    default_args=default_args,
    schedule_interval='0 6 * * *',  # Daily at 6 AM
    catchup=False
)

batch_inference = KubernetesPodOperator(
    task_id='run_batch_inference',
    name='batch-inference',
    namespace='ml-inference',
    image='ml-platform/batch-inference:v1.0',
    cmds=['python', 'batch_predict.py'],
    arguments=[
        '--input=s3://data-lake/features/{{ ds }}/',
        '--output=s3://predictions/{{ ds }}/',
        '--model=s3://models/churn-model/production/'
    ],
    resources={
        'request_memory': '8Gi',
        'request_cpu': '4',
        'limit_memory': '16Gi',
        'limit_cpu': '8'
    },
    dag=dag
)
```

## Pattern 2: REST/gRPC Inference

### When to Use
- Real-time predictions required
- Low latency critical (< 100ms)
- Synchronous request/response needed
- User-facing applications

### REST API Implementation

```python
# rest_serving.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import mlflow
import numpy as np
from prometheus_client import Counter, Histogram, generate_latest
import time

app = FastAPI(title="ML Prediction API")

# Metrics
PREDICTION_COUNTER = Counter(
    'predictions_total', 'Total predictions', ['model', 'status']
)
PREDICTION_LATENCY = Histogram(
    'prediction_latency_seconds', 'Prediction latency', ['model']
)

# Load model at startup
model = None
model_version = None

@app.on_event("startup")
async def load_model():
    global model, model_version
    model = mlflow.pyfunc.load_model("models:/churn-model/Production")
    model_version = "production"

class PredictionRequest(BaseModel):
    features: dict

class PredictionResponse(BaseModel):
    prediction: int
    probability: float
    model_version: str
    latency_ms: float

@app.post("/predict", response_model=PredictionResponse)
async def predict(request: PredictionRequest):
    start_time = time.time()
    
    try:
        features = np.array([list(request.features.values())])
        prediction = model.predict(features)[0]
        
        latency = (time.time() - start_time) * 1000
        
        PREDICTION_COUNTER.labels(model=model_version, status="success").inc()
        PREDICTION_LATENCY.labels(model=model_version).observe(latency / 1000)
        
        return PredictionResponse(
            prediction=int(prediction),
            probability=0.85,  # Simplified
            model_version=model_version,
            latency_ms=latency
        )
    except Exception as e:
        PREDICTION_COUNTER.labels(model=model_version, status="error").inc()
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/health")
async def health():
    return {"status": "healthy", "model_version": model_version}

@app.get("/metrics")
async def metrics():
    return generate_latest()
```

### gRPC Implementation

```protobuf
// prediction.proto
syntax = "proto3";

package prediction;

service PredictionService {
    rpc Predict(PredictionRequest) returns (PredictionResponse);
    rpc PredictBatch(BatchPredictionRequest) returns (BatchPredictionResponse);
}

message PredictionRequest {
    map<string, float> features = 1;
}

message PredictionResponse {
    int32 prediction = 1;
    float probability = 2;
    string model_version = 3;
}

message BatchPredictionRequest {
    repeated PredictionRequest requests = 1;
}

message BatchPredictionResponse {
    repeated PredictionResponse responses = 1;
}
```

```python
# grpc_server.py
import grpc
from concurrent import futures
import prediction_pb2
import prediction_pb2_grpc
import mlflow
import numpy as np

class PredictionServicer(prediction_pb2_grpc.PredictionServiceServicer):
    def __init__(self):
        self.model = mlflow.pyfunc.load_model("models:/churn-model/Production")
    
    def Predict(self, request, context):
        features = np.array([list(request.features.values())])
        prediction = self.model.predict(features)[0]
        
        return prediction_pb2.PredictionResponse(
            prediction=int(prediction),
            probability=0.85,
            model_version="production"
        )
    
    def PredictBatch(self, request, context):
        responses = []
        for req in request.requests:
            features = np.array([list(req.features.values())])
            prediction = self.model.predict(features)[0]
            responses.append(prediction_pb2.PredictionResponse(
                prediction=int(prediction),
                probability=0.85,
                model_version="production"
            ))
        return prediction_pb2.BatchPredictionResponse(responses=responses)

def serve():
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    prediction_pb2_grpc.add_PredictionServiceServicer_to_server(
        PredictionServicer(), server
    )
    server.add_insecure_port('[::]:50051')
    server.start()
    server.wait_for_termination()

if __name__ == '__main__':
    serve()
```

### Kubernetes Deployment

```yaml
# rest-serving-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: model-serving
  namespace: ml-serving
spec:
  replicas: 3
  selector:
    matchLabels:
      app: model-serving
  template:
    metadata:
      labels:
        app: model-serving
    spec:
      containers:
      - name: server
        image: ml-platform/model-server:v1.0
        ports:
        - containerPort: 8080
        env:
        - name: MLFLOW_TRACKING_URI
          value: "http://mlflow.mlflow.svc:5000"
        resources:
          requests:
            memory: "2Gi"
            cpu: "1"
          limits:
            memory: "4Gi"
            cpu: "2"
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 60
---
apiVersion: v1
kind: Service
metadata:
  name: model-serving
  namespace: ml-serving
spec:
  selector:
    app: model-serving
  ports:
  - port: 80
    targetPort: 8080
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: model-serving-hpa
  namespace: ml-serving
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: model-serving
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: prediction_latency_seconds
      target:
        type: AverageValue
        averageValue: "100m"
```

## Pattern 3: Async Queue Inference

### When to Use
- High throughput needed
- Latency tolerance (seconds)
- Decoupled producers/consumers
- Spike handling required

### Architecture with SQS

```python
# async_worker.py
import boto3
import json
import mlflow
import numpy as np
from concurrent.futures import ThreadPoolExecutor

class AsyncInferenceWorker:
    def __init__(self, input_queue, output_queue, model_uri):
        self.sqs = boto3.client('sqs')
        self.input_queue = input_queue
        self.output_queue = output_queue
        self.model = mlflow.pyfunc.load_model(model_uri)
    
    def process_message(self, message):
        """Process a single message"""
        try:
            body = json.loads(message['Body'])
            request_id = body['request_id']
            features = np.array([body['features']])
            
            prediction = self.model.predict(features)[0]
            
            # Send result to output queue
            self.sqs.send_message(
                QueueUrl=self.output_queue,
                MessageBody=json.dumps({
                    'request_id': request_id,
                    'prediction': int(prediction),
                    'status': 'success'
                })
            )
            
            # Delete processed message
            self.sqs.delete_message(
                QueueUrl=self.input_queue,
                ReceiptHandle=message['ReceiptHandle']
            )
            
        except Exception as e:
            print(f"Error processing message: {e}")
    
    def run(self, num_workers=4):
        """Run worker loop"""
        with ThreadPoolExecutor(max_workers=num_workers) as executor:
            while True:
                response = self.sqs.receive_message(
                    QueueUrl=self.input_queue,
                    MaxNumberOfMessages=10,
                    WaitTimeSeconds=20
                )
                
                messages = response.get('Messages', [])
                if messages:
                    executor.map(self.process_message, messages)

if __name__ == "__main__":
    worker = AsyncInferenceWorker(
        input_queue="https://sqs.us-west-2.amazonaws.com/123456789/inference-requests",
        output_queue="https://sqs.us-west-2.amazonaws.com/123456789/inference-results",
        model_uri="models:/churn-model/Production"
    )
    worker.run()
```

### KEDA Scaling for Queue

```yaml
# keda-scaledobject.yaml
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
    authenticationRef:
      name: aws-credentials
```

## Pattern 4: Streaming Inference

### When to Use
- Continuous data streams
- Real-time event processing
- Low latency at scale
- Complex event processing

### Kafka Streams Implementation

```python
# streaming_inference.py
from kafka import KafkaConsumer, KafkaProducer
import json
import mlflow
import numpy as np

class StreamingInference:
    def __init__(self, input_topic, output_topic, bootstrap_servers, model_uri):
        self.consumer = KafkaConsumer(
            input_topic,
            bootstrap_servers=bootstrap_servers,
            value_deserializer=lambda m: json.loads(m.decode('utf-8')),
            group_id='inference-group',
            auto_offset_reset='latest'
        )
        
        self.producer = KafkaProducer(
            bootstrap_servers=bootstrap_servers,
            value_serializer=lambda m: json.dumps(m).encode('utf-8')
        )
        
        self.output_topic = output_topic
        self.model = mlflow.pyfunc.load_model(model_uri)
    
    def process_stream(self):
        """Process incoming stream"""
        for message in self.consumer:
            try:
                data = message.value
                features = np.array([data['features']])
                
                prediction = self.model.predict(features)[0]
                
                result = {
                    'event_id': data['event_id'],
                    'timestamp': data['timestamp'],
                    'prediction': int(prediction),
                    'features': data['features']
                }
                
                self.producer.send(self.output_topic, value=result)
                
            except Exception as e:
                print(f"Error processing message: {e}")

if __name__ == "__main__":
    inference = StreamingInference(
        input_topic='feature-events',
        output_topic='prediction-events',
        bootstrap_servers=['kafka:9092'],
        model_uri='models:/churn-model/Production'
    )
    inference.process_stream()
```

## Pattern Selection Guide

```
┌─────────────────────────────────────────────────────────────────┐
│                    Pattern Selection Decision Tree               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Is real-time response required?                                │
│  │                                                               │
│  ├── YES: Is latency < 100ms critical?                          │
│  │   │                                                           │
│  │   ├── YES: Use REST/gRPC                                     │
│  │   │   └── Consider: Model optimization, caching              │
│  │   │                                                           │
│  │   └── NO: Is throughput > 10K/sec needed?                    │
│  │       │                                                       │
│  │       ├── YES: Use Streaming                                 │
│  │       │   └── Consider: Kafka, Flink                         │
│  │       │                                                       │
│  │       └── NO: Use Async Queue                                │
│  │           └── Consider: SQS, RabbitMQ                        │
│  │                                                               │
│  └── NO: Is data volume > 1M records?                           │
│      │                                                           │
│      ├── YES: Use Batch                                         │
│      │   └── Consider: Spark, K8s Jobs                          │
│      │                                                           │
│      └── NO: Use REST with batching                             │
│          └── Consider: Batch endpoints                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Performance Optimization

### Model Optimization

```python
# Quantization for faster inference
import torch

def quantize_model(model_path, output_path):
    model = torch.load(model_path)
    quantized_model = torch.quantization.quantize_dynamic(
        model, {torch.nn.Linear}, dtype=torch.qint8
    )
    torch.save(quantized_model, output_path)
```

### Batching Requests

```python
# Request batching for throughput
from collections import deque
import asyncio

class RequestBatcher:
    def __init__(self, model, batch_size=32, max_wait_ms=50):
        self.model = model
        self.batch_size = batch_size
        self.max_wait_ms = max_wait_ms
        self.queue = deque()
        self.lock = asyncio.Lock()
    
    async def predict(self, features):
        future = asyncio.Future()
        
        async with self.lock:
            self.queue.append((features, future))
            
            if len(self.queue) >= self.batch_size:
                await self._process_batch()
        
        # Wait for result or timeout
        await asyncio.wait_for(future, timeout=self.max_wait_ms / 1000)
        return future.result()
    
    async def _process_batch(self):
        batch = []
        futures = []
        
        while self.queue and len(batch) < self.batch_size:
            features, future = self.queue.popleft()
            batch.append(features)
            futures.append(future)
        
        predictions = self.model.predict(batch)
        
        for future, pred in zip(futures, predictions):
            future.set_result(pred)
```

## Summary

| Pattern | Latency | Throughput | Complexity | Cost |
|---------|---------|------------|------------|------|
| Batch | High | Very High | Low | Low |
| REST/gRPC | Low | Medium | Medium | Medium |
| Async Queue | Medium | High | Medium | Low |
| Streaming | Low | High | High | High |

Choose based on:
1. Latency requirements
2. Throughput needs
3. Cost constraints
4. Operational complexity tolerance
