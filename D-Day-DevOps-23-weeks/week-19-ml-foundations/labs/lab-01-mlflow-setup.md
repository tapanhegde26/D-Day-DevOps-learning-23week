# Lab 01: Deploy MLflow, Track Experiments, Promote Models

## Lab Overview

In this hands-on lab, you will:
1. Deploy MLflow on Kubernetes with PostgreSQL and S3
2. Track ML experiments with parameters, metrics, and artifacts
3. Register models and manage their lifecycle
4. Implement model promotion workflows

**Duration**: 4 hours

## Prerequisites

- Kubernetes cluster (EKS or local)
- kubectl configured
- Helm 3.x installed
- AWS CLI configured (for S3)
- Python 3.10+

## Part 1: Deploy MLflow Infrastructure

### Step 1.1: Create Namespace and Storage

```bash
# Create namespace
kubectl create namespace mlflow

# Create S3 bucket for artifacts (if using AWS)
aws s3 mb s3://mlflow-artifacts-${AWS_ACCOUNT_ID} --region us-west-2
```

### Step 1.2: Deploy PostgreSQL

```yaml
# postgres-deployment.yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: mlflow
type: Opaque
stringData:
  POSTGRES_USER: mlflow
  POSTGRES_PASSWORD: mlflow-secure-password
  POSTGRES_DB: mlflow
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: mlflow
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: gp3
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: mlflow
spec:
  replicas: 1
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
        envFrom:
        - secretRef:
            name: postgres-secret
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: mlflow
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

```bash
kubectl apply -f postgres-deployment.yaml
```

### Step 1.3: Create MLflow Configuration

```yaml
# mlflow-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mlflow-config
  namespace: mlflow
data:
  MLFLOW_BACKEND_STORE_URI: "postgresql://mlflow:mlflow-secure-password@postgres:5432/mlflow"
  MLFLOW_DEFAULT_ARTIFACT_ROOT: "s3://mlflow-artifacts-${AWS_ACCOUNT_ID}/artifacts"
---
apiVersion: v1
kind: Secret
metadata:
  name: mlflow-s3-credentials
  namespace: mlflow
type: Opaque
stringData:
  AWS_ACCESS_KEY_ID: "${AWS_ACCESS_KEY_ID}"
  AWS_SECRET_ACCESS_KEY: "${AWS_SECRET_ACCESS_KEY}"
  AWS_DEFAULT_REGION: "us-west-2"
```

### Step 1.4: Deploy MLflow Server

```yaml
# mlflow-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mlflow
  namespace: mlflow
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mlflow
  template:
    metadata:
      labels:
        app: mlflow
    spec:
      containers:
      - name: mlflow
        image: ghcr.io/mlflow/mlflow:v2.10.0
        command:
        - mlflow
        - server
        - --host=0.0.0.0
        - --port=5000
        - --backend-store-uri=$(MLFLOW_BACKEND_STORE_URI)
        - --default-artifact-root=$(MLFLOW_DEFAULT_ARTIFACT_ROOT)
        - --serve-artifacts
        ports:
        - containerPort: 5000
        envFrom:
        - configMapRef:
            name: mlflow-config
        - secretRef:
            name: mlflow-s3-credentials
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
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: mlflow
  namespace: mlflow
spec:
  selector:
    app: mlflow
  ports:
  - port: 5000
    targetPort: 5000
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mlflow
  namespace: mlflow
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - host: mlflow.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: mlflow
            port:
              number: 5000
```

```bash
kubectl apply -f mlflow-deployment.yaml

# Verify deployment
kubectl get pods -n mlflow
kubectl logs -n mlflow -l app=mlflow

# Port forward for local access
kubectl port-forward -n mlflow svc/mlflow 5000:5000
```

### Step 1.5: Verify MLflow Installation

```bash
# Test MLflow API
curl http://localhost:5000/health

# Open UI in browser
open http://localhost:5000
```

## Part 2: Track Experiments

### Step 2.1: Set Up Python Environment

```bash
# Create virtual environment
python -m venv mlflow-lab
source mlflow-lab/bin/activate

# Install dependencies
pip install mlflow scikit-learn pandas numpy matplotlib seaborn boto3
```

### Step 2.2: Create Training Script

```python
# train_churn_model.py
import mlflow
import mlflow.sklearn
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
from sklearn.preprocessing import StandardScaler
import matplotlib.pyplot as plt
import seaborn as sns
import argparse
import os

# Configure MLflow
MLFLOW_TRACKING_URI = os.getenv("MLFLOW_TRACKING_URI", "http://localhost:5000")
mlflow.set_tracking_uri(MLFLOW_TRACKING_URI)

def generate_sample_data(n_samples=10000):
    """Generate synthetic customer churn data"""
    np.random.seed(42)
    
    data = {
        'tenure': np.random.randint(1, 72, n_samples),
        'monthly_charges': np.random.uniform(20, 100, n_samples),
        'total_charges': np.random.uniform(100, 8000, n_samples),
        'contract_type': np.random.choice([0, 1, 2], n_samples),
        'payment_method': np.random.choice([0, 1, 2, 3], n_samples),
        'num_support_tickets': np.random.poisson(2, n_samples),
        'num_referrals': np.random.poisson(1, n_samples),
    }
    
    df = pd.DataFrame(data)
    
    # Create target with some logic
    churn_prob = (
        0.3 - 0.005 * df['tenure'] +
        0.005 * df['monthly_charges'] +
        0.05 * df['num_support_tickets'] -
        0.1 * df['contract_type']
    )
    churn_prob = np.clip(churn_prob, 0.05, 0.95)
    df['churn'] = (np.random.random(n_samples) < churn_prob).astype(int)
    
    return df

def train_model(model_type, params, X_train, X_test, y_train, y_test):
    """Train a model and return metrics"""
    
    if model_type == "random_forest":
        model = RandomForestClassifier(**params)
    elif model_type == "gradient_boosting":
        model = GradientBoostingClassifier(**params)
    elif model_type == "logistic_regression":
        model = LogisticRegression(**params)
    else:
        raise ValueError(f"Unknown model type: {model_type}")
    
    model.fit(X_train, y_train)
    
    y_pred = model.predict(X_test)
    
    metrics = {
        "accuracy": accuracy_score(y_test, y_pred),
        "precision": precision_score(y_test, y_pred),
        "recall": recall_score(y_test, y_pred),
        "f1_score": f1_score(y_test, y_pred)
    }
    
    cv_scores = cross_val_score(model, X_train, y_train, cv=5)
    metrics["cv_mean"] = cv_scores.mean()
    metrics["cv_std"] = cv_scores.std()
    
    return model, metrics

def plot_feature_importance(model, feature_names, output_path):
    """Plot and save feature importance"""
    if hasattr(model, 'feature_importances_'):
        importance = model.feature_importances_
    elif hasattr(model, 'coef_'):
        importance = np.abs(model.coef_[0])
    else:
        return None
    
    plt.figure(figsize=(10, 6))
    sorted_idx = np.argsort(importance)
    plt.barh(range(len(sorted_idx)), importance[sorted_idx])
    plt.yticks(range(len(sorted_idx)), [feature_names[i] for i in sorted_idx])
    plt.xlabel('Feature Importance')
    plt.title('Feature Importance')
    plt.tight_layout()
    plt.savefig(output_path)
    plt.close()
    return output_path

def run_experiment(experiment_name, model_type, params, run_name=None):
    """Run a single experiment with MLflow tracking"""
    
    mlflow.set_experiment(experiment_name)
    
    # Generate data
    df = generate_sample_data()
    X = df.drop('churn', axis=1)
    y = df['churn']
    
    # Split data
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42, stratify=y
    )
    
    # Scale features
    scaler = StandardScaler()
    X_train_scaled = scaler.fit_transform(X_train)
    X_test_scaled = scaler.transform(X_test)
    
    with mlflow.start_run(run_name=run_name):
        # Log parameters
        mlflow.log_param("model_type", model_type)
        mlflow.log_params(params)
        mlflow.log_param("train_size", len(X_train))
        mlflow.log_param("test_size", len(X_test))
        
        # Train model
        model, metrics = train_model(
            model_type, params,
            X_train_scaled, X_test_scaled,
            y_train, y_test
        )
        
        # Log metrics
        mlflow.log_metrics(metrics)
        
        # Log feature importance plot
        plot_path = plot_feature_importance(model, X.columns.tolist(), "feature_importance.png")
        if plot_path:
            mlflow.log_artifact(plot_path)
        
        # Log model
        mlflow.sklearn.log_model(
            model,
            "model",
            registered_model_name=f"{experiment_name}-model" if run_name else None
        )
        
        # Log tags
        mlflow.set_tags({
            "model_type": model_type,
            "framework": "sklearn",
            "task": "binary_classification"
        })
        
        run_id = mlflow.active_run().info.run_id
        print(f"Run ID: {run_id}")
        print(f"Metrics: {metrics}")
        
        return run_id, metrics

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--experiment", default="customer-churn")
    parser.add_argument("--model", default="random_forest")
    parser.add_argument("--n-estimators", type=int, default=100)
    parser.add_argument("--max-depth", type=int, default=10)
    args = parser.parse_args()
    
    if args.model == "random_forest":
        params = {
            "n_estimators": args.n_estimators,
            "max_depth": args.max_depth,
            "random_state": 42
        }
    elif args.model == "gradient_boosting":
        params = {
            "n_estimators": args.n_estimators,
            "max_depth": args.max_depth,
            "random_state": 42
        }
    else:
        params = {"random_state": 42, "max_iter": 1000}
    
    run_experiment(args.experiment, args.model, params, f"{args.model}-run")
```

### Step 2.3: Run Multiple Experiments

```bash
# Run baseline experiments
python train_churn_model.py --experiment customer-churn --model random_forest --n-estimators 50 --max-depth 5
python train_churn_model.py --experiment customer-churn --model random_forest --n-estimators 100 --max-depth 10
python train_churn_model.py --experiment customer-churn --model random_forest --n-estimators 200 --max-depth 15

# Try different model types
python train_churn_model.py --experiment customer-churn --model gradient_boosting --n-estimators 100 --max-depth 5
python train_churn_model.py --experiment customer-churn --model logistic_regression
```

### Step 2.4: Compare Experiments in UI

1. Open MLflow UI at http://localhost:5000
2. Navigate to "customer-churn" experiment
3. Select multiple runs and click "Compare"
4. Analyze metrics and parameters

## Part 3: Model Registry and Promotion

### Step 3.1: Create Model Registry Manager

```python
# model_registry_manager.py
import mlflow
from mlflow.tracking import MlflowClient
import os

MLFLOW_TRACKING_URI = os.getenv("MLFLOW_TRACKING_URI", "http://localhost:5000")
mlflow.set_tracking_uri(MLFLOW_TRACKING_URI)

class ModelRegistryManager:
    def __init__(self):
        self.client = MlflowClient()
    
    def list_registered_models(self):
        """List all registered models"""
        models = self.client.search_registered_models()
        for model in models:
            print(f"Model: {model.name}")
            for version in model.latest_versions:
                print(f"  Version {version.version}: {version.current_stage}")
        return models
    
    def get_model_versions(self, model_name):
        """Get all versions of a model"""
        versions = self.client.search_model_versions(f"name='{model_name}'")
        return versions
    
    def promote_to_staging(self, model_name, version):
        """Promote model version to Staging"""
        self.client.transition_model_version_stage(
            name=model_name,
            version=version,
            stage="Staging"
        )
        print(f"Promoted {model_name} v{version} to Staging")
    
    def promote_to_production(self, model_name, version, archive_existing=True):
        """Promote model version to Production"""
        if archive_existing:
            # Archive current production model
            prod_versions = self.client.get_latest_versions(model_name, stages=["Production"])
            for v in prod_versions:
                self.client.transition_model_version_stage(
                    name=model_name,
                    version=v.version,
                    stage="Archived"
                )
                print(f"Archived {model_name} v{v.version}")
        
        self.client.transition_model_version_stage(
            name=model_name,
            version=version,
            stage="Production"
        )
        print(f"Promoted {model_name} v{version} to Production")
    
    def add_model_description(self, model_name, version, description):
        """Add description to model version"""
        self.client.update_model_version(
            name=model_name,
            version=version,
            description=description
        )
    
    def load_model(self, model_name, stage="Production"):
        """Load model from registry"""
        model_uri = f"models:/{model_name}/{stage}"
        model = mlflow.pyfunc.load_model(model_uri)
        return model
    
    def compare_versions(self, model_name, v1, v2):
        """Compare two model versions"""
        version1 = self.client.get_model_version(model_name, v1)
        version2 = self.client.get_model_version(model_name, v2)
        
        run1 = self.client.get_run(version1.run_id)
        run2 = self.client.get_run(version2.run_id)
        
        print(f"\nComparing {model_name} v{v1} vs v{v2}")
        print("-" * 50)
        
        metrics1 = run1.data.metrics
        metrics2 = run2.data.metrics
        
        for metric in metrics1:
            val1 = metrics1.get(metric, "N/A")
            val2 = metrics2.get(metric, "N/A")
            diff = ""
            if isinstance(val1, (int, float)) and isinstance(val2, (int, float)):
                diff = f" ({val2 - val1:+.4f})"
            print(f"{metric}: {val1:.4f} -> {val2:.4f}{diff}")

if __name__ == "__main__":
    manager = ModelRegistryManager()
    
    print("=== Registered Models ===")
    manager.list_registered_models()
    
    model_name = "customer-churn-model"
    
    print(f"\n=== Versions of {model_name} ===")
    versions = manager.get_model_versions(model_name)
    for v in versions:
        print(f"Version {v.version}: {v.current_stage} (run: {v.run_id[:8]})")
```

### Step 3.2: Implement Promotion Workflow

```python
# promote_model.py
from model_registry_manager import ModelRegistryManager
import mlflow
import numpy as np
import argparse

def validate_model(model, threshold=0.80):
    """Validate model meets minimum requirements"""
    # Generate test data
    np.random.seed(123)
    X_test = np.random.randn(100, 7)
    
    # Test prediction works
    try:
        predictions = model.predict(X_test)
        assert len(predictions) == 100
        print("✓ Model prediction works")
    except Exception as e:
        print(f"✗ Model prediction failed: {e}")
        return False
    
    # Check prediction distribution
    unique_preds = np.unique(predictions)
    if len(unique_preds) < 2:
        print("✗ Model only predicts one class")
        return False
    print("✓ Model predicts multiple classes")
    
    return True

def promote_best_model(model_name, target_stage):
    """Find and promote the best model version"""
    manager = ModelRegistryManager()
    client = mlflow.tracking.MlflowClient()
    
    # Get all versions
    versions = manager.get_model_versions(model_name)
    
    if not versions:
        print(f"No versions found for {model_name}")
        return
    
    # Find best version by f1_score
    best_version = None
    best_f1 = 0
    
    for v in versions:
        run = client.get_run(v.run_id)
        f1 = run.data.metrics.get("f1_score", 0)
        if f1 > best_f1:
            best_f1 = f1
            best_version = v
    
    if not best_version:
        print("No valid version found")
        return
    
    print(f"Best version: {best_version.version} (F1: {best_f1:.4f})")
    
    # Load and validate
    model_uri = f"models:/{model_name}/{best_version.version}"
    model = mlflow.pyfunc.load_model(model_uri)
    
    if not validate_model(model):
        print("Model validation failed, not promoting")
        return
    
    # Promote
    if target_stage == "Staging":
        manager.promote_to_staging(model_name, best_version.version)
    elif target_stage == "Production":
        manager.promote_to_production(model_name, best_version.version)
    
    # Add description
    manager.add_model_description(
        model_name,
        best_version.version,
        f"Promoted to {target_stage}. F1 Score: {best_f1:.4f}"
    )

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--model", required=True)
    parser.add_argument("--stage", choices=["Staging", "Production"], required=True)
    args = parser.parse_args()
    
    promote_best_model(args.model, args.stage)
```

```bash
# Promote best model to staging
python promote_model.py --model customer-churn-model --stage Staging

# After validation, promote to production
python promote_model.py --model customer-churn-model --stage Production
```

### Step 3.3: Create Model Serving Script

```python
# serve_model.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import mlflow
import numpy as np
import os

app = FastAPI(title="Customer Churn Prediction API")

MLFLOW_TRACKING_URI = os.getenv("MLFLOW_TRACKING_URI", "http://localhost:5000")
MODEL_NAME = os.getenv("MODEL_NAME", "customer-churn-model")
MODEL_STAGE = os.getenv("MODEL_STAGE", "Production")

mlflow.set_tracking_uri(MLFLOW_TRACKING_URI)

# Load model at startup
model = None

@app.on_event("startup")
async def load_model():
    global model
    model_uri = f"models:/{MODEL_NAME}/{MODEL_STAGE}"
    model = mlflow.pyfunc.load_model(model_uri)
    print(f"Loaded model: {model_uri}")

class PredictionRequest(BaseModel):
    tenure: int
    monthly_charges: float
    total_charges: float
    contract_type: int
    payment_method: int
    num_support_tickets: int
    num_referrals: int

class PredictionResponse(BaseModel):
    churn_prediction: int
    churn_probability: float

@app.post("/predict", response_model=PredictionResponse)
async def predict(request: PredictionRequest):
    if model is None:
        raise HTTPException(status_code=503, detail="Model not loaded")
    
    features = np.array([[
        request.tenure,
        request.monthly_charges,
        request.total_charges,
        request.contract_type,
        request.payment_method,
        request.num_support_tickets,
        request.num_referrals
    ]])
    
    prediction = model.predict(features)[0]
    
    return PredictionResponse(
        churn_prediction=int(prediction),
        churn_probability=0.0  # Simplified
    )

@app.get("/health")
async def health():
    return {"status": "healthy", "model": MODEL_NAME, "stage": MODEL_STAGE}
```

## Part 4: Cleanup

```bash
# Delete MLflow resources
kubectl delete -f mlflow-deployment.yaml
kubectl delete -f postgres-deployment.yaml
kubectl delete namespace mlflow

# Clean up S3 bucket (optional)
aws s3 rb s3://mlflow-artifacts-${AWS_ACCOUNT_ID} --force
```

## Lab Checklist

- [ ] MLflow server deployed and accessible
- [ ] PostgreSQL backend configured
- [ ] S3 artifact storage working
- [ ] At least 5 experiments tracked
- [ ] Model registered in registry
- [ ] Model promoted through Staging to Production
- [ ] Model serving endpoint working

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MLflow can't connect to PostgreSQL | Check service name and credentials |
| Artifacts not uploading to S3 | Verify AWS credentials and bucket permissions |
| Model registry not showing | Ensure `registered_model_name` is set when logging |
| UI not loading | Check pod logs and ingress configuration |

## Summary

You have successfully:
1. Deployed MLflow with production-grade storage
2. Tracked experiments with comprehensive metadata
3. Managed model lifecycle through the registry
4. Implemented automated promotion workflows

This foundation enables reproducible ML workflows and model governance.
