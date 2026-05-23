# Lab 01: SLO Dashboards and Error Budgets

## Overview

In this lab, you'll define Service Level Objectives (SLOs) for a sample application, implement SLI metrics collection, create error budget dashboards in Grafana, and configure burn rate alerts.

## Prerequisites

- Kubernetes cluster with Prometheus and Grafana installed
- kubectl configured
- Helm installed
- Basic understanding of PromQL

## Learning Objectives

- Define meaningful SLIs and SLOs
- Implement SLI metrics in Prometheus
- Create SLO dashboards in Grafana
- Configure multi-window burn rate alerts
- Track and visualize error budgets

## Lab Duration

Estimated time: 2.5 hours

---

## Part 1: Deploy Sample Application

### Step 1.1: Create Namespace and Deploy Application

```yaml
# sample-app.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: slo-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-api
  namespace: slo-lab
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sample-api
  template:
    metadata:
      labels:
        app: sample-api
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      containers:
        - name: api
          image: quay.io/brancz/prometheus-example-app:v0.5.0
          ports:
            - containerPort: 8080
          resources:
            limits:
              cpu: "200m"
              memory: "128Mi"
            requests:
              cpu: "100m"
              memory: "64Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: sample-api
  namespace: slo-lab
  labels:
    app: sample-api
spec:
  selector:
    app: sample-api
  ports:
    - port: 80
      targetPort: 8080
---
# Load generator
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load-generator
  namespace: slo-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: load-generator
  template:
    metadata:
      labels:
        app: load-generator
    spec:
      containers:
        - name: load
          image: busybox
          command:
            - /bin/sh
            - -c
            - |
              while true; do
                # Normal requests
                wget -q -O- http://sample-api/
                wget -q -O- http://sample-api/
                wget -q -O- http://sample-api/
                # Occasional slow endpoint
                wget -q -O- http://sample-api/ --timeout=5 || true
                sleep 0.1
              done
```

```bash
# Deploy the application
kubectl apply -f sample-app.yaml

# Verify deployment
kubectl get pods -n slo-lab

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=sample-api -n slo-lab --timeout=60s
```

### Step 1.2: Verify Metrics Collection

```bash
# Port-forward to check metrics
kubectl port-forward svc/sample-api 8080:80 -n slo-lab &

# Check metrics endpoint
curl http://localhost:8080/metrics | grep http_request

# Kill port-forward
kill %1
```

---

## Part 2: Define SLOs

### Step 2.1: SLO Specification Document

```yaml
# slo-specification.yaml
service: sample-api
owner: platform-team
version: "1.0"

slos:
  - name: availability
    description: "API requests should succeed"
    sli:
      type: availability
      good_events: "HTTP requests with status < 500"
      valid_events: "All HTTP requests"
    target: 99.9%
    window: 30d
    
  - name: latency
    description: "API requests should be fast"
    sli:
      type: latency
      good_events: "HTTP requests completing in < 200ms"
      valid_events: "All HTTP requests"
    target: 99%
    window: 30d
    
error_budget:
  availability:
    budget: 0.1%  # 43.2 minutes per 30 days
  latency:
    budget: 1%    # 432 minutes per 30 days
```

### Step 2.2: Create Prometheus Recording Rules

```yaml
# prometheus-slo-rules.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-slo-rules
  namespace: monitoring
  labels:
    prometheus: main
    role: alert-rules
data:
  slo-rules.yaml: |
    groups:
      # SLI Recording Rules
      - name: slo-sli-recordings
        interval: 30s
        rules:
          # Availability SLI - Error ratio
          - record: slo:sli_error:ratio_rate5m
            expr: |
              sum(rate(http_requests_total{job="sample-api",status=~"5.."}[5m]))
              /
              sum(rate(http_requests_total{job="sample-api"}[5m]))
            labels:
              service: sample-api
              slo: availability
              
          - record: slo:sli_error:ratio_rate30m
            expr: |
              sum(rate(http_requests_total{job="sample-api",status=~"5.."}[30m]))
              /
              sum(rate(http_requests_total{job="sample-api"}[30m]))
            labels:
              service: sample-api
              slo: availability
              
          - record: slo:sli_error:ratio_rate1h
            expr: |
              sum(rate(http_requests_total{job="sample-api",status=~"5.."}[1h]))
              /
              sum(rate(http_requests_total{job="sample-api"}[1h]))
            labels:
              service: sample-api
              slo: availability
              
          - record: slo:sli_error:ratio_rate6h
            expr: |
              sum(rate(http_requests_total{job="sample-api",status=~"5.."}[6h]))
              /
              sum(rate(http_requests_total{job="sample-api"}[6h]))
            labels:
              service: sample-api
              slo: availability
              
          - record: slo:sli_error:ratio_rate1d
            expr: |
              sum(rate(http_requests_total{job="sample-api",status=~"5.."}[1d]))
              /
              sum(rate(http_requests_total{job="sample-api"}[1d]))
            labels:
              service: sample-api
              slo: availability
              
          # Latency SLI - Requests slower than threshold
          - record: slo:sli_error:ratio_rate5m
            expr: |
              1 - (
                sum(rate(http_request_duration_seconds_bucket{job="sample-api",le="0.2"}[5m]))
                /
                sum(rate(http_request_duration_seconds_count{job="sample-api"}[5m]))
              )
            labels:
              service: sample-api
              slo: latency
              
          - record: slo:sli_error:ratio_rate1h
            expr: |
              1 - (
                sum(rate(http_request_duration_seconds_bucket{job="sample-api",le="0.2"}[1h]))
                /
                sum(rate(http_request_duration_seconds_count{job="sample-api"}[1h]))
              )
            labels:
              service: sample-api
              slo: latency

      # Error Budget Recording Rules
      - name: slo-error-budget
        interval: 1m
        rules:
          # Error budget remaining (availability)
          - record: slo:error_budget:ratio
            expr: |
              1 - (
                slo:sli_error:ratio_rate1d{slo="availability"}
                /
                0.001  # 1 - 0.999 = 0.001 error budget
              )
            labels:
              service: sample-api
              slo: availability
              
          # Error budget remaining (latency)
          - record: slo:error_budget:ratio
            expr: |
              1 - (
                slo:sli_error:ratio_rate1d{slo="latency"}
                /
                0.01  # 1 - 0.99 = 0.01 error budget
              )
            labels:
              service: sample-api
              slo: latency

      # Burn Rate Alerts
      - name: slo-burn-rate-alerts
        rules:
          # Fast burn - 2% budget in 1 hour (14.4x burn rate)
          - alert: SLOAvailabilityFastBurn
            expr: |
              (
                slo:sli_error:ratio_rate5m{slo="availability"} > (14.4 * 0.001)
                and
                slo:sli_error:ratio_rate1h{slo="availability"} > (14.4 * 0.001)
              )
            for: 2m
            labels:
              severity: critical
              slo: availability
            annotations:
              summary: "High error rate burning SLO budget fast"
              description: "Service {{ $labels.service }} is burning through availability error budget at 14.4x rate"
              runbook_url: "https://runbooks.example.com/slo-availability"
              
          # Slow burn - 5% budget in 6 hours (6x burn rate)
          - alert: SLOAvailabilitySlowBurn
            expr: |
              (
                slo:sli_error:ratio_rate30m{slo="availability"} > (6 * 0.001)
                and
                slo:sli_error:ratio_rate6h{slo="availability"} > (6 * 0.001)
              )
            for: 5m
            labels:
              severity: warning
              slo: availability
            annotations:
              summary: "Elevated error rate burning SLO budget"
              description: "Service {{ $labels.service }} is burning through availability error budget at 6x rate"
              
          # Latency fast burn
          - alert: SLOLatencyFastBurn
            expr: |
              (
                slo:sli_error:ratio_rate5m{slo="latency"} > (14.4 * 0.01)
                and
                slo:sli_error:ratio_rate1h{slo="latency"} > (14.4 * 0.01)
              )
            for: 2m
            labels:
              severity: critical
              slo: latency
            annotations:
              summary: "High latency burning SLO budget fast"
              description: "Service {{ $labels.service }} is burning through latency error budget at 14.4x rate"
```

```bash
# Apply the recording rules
kubectl apply -f prometheus-slo-rules.yaml

# Reload Prometheus configuration
kubectl rollout restart deployment/prometheus -n monitoring
```

---

## Part 3: Create Grafana Dashboards

### Step 3.1: SLO Overview Dashboard

```json
{
  "dashboard": {
    "title": "SLO Dashboard - Sample API",
    "uid": "slo-sample-api",
    "tags": ["slo", "sample-api"],
    "timezone": "browser",
    "refresh": "30s",
    "panels": [
      {
        "title": "Availability SLO Status",
        "type": "stat",
        "gridPos": { "x": 0, "y": 0, "w": 6, "h": 4 },
        "targets": [
          {
            "expr": "(1 - slo:sli_error:ratio_rate1d{slo=\"availability\"}) * 100",
            "legendFormat": "Current"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "red", "value": null },
                { "color": "yellow", "value": 99.5 },
                { "color": "green", "value": 99.9 }
              ]
            }
          }
        },
        "options": {
          "colorMode": "background"
        }
      },
      {
        "title": "Latency SLO Status",
        "type": "stat",
        "gridPos": { "x": 6, "y": 0, "w": 6, "h": 4 },
        "targets": [
          {
            "expr": "(1 - slo:sli_error:ratio_rate1d{slo=\"latency\"}) * 100",
            "legendFormat": "Current"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "red", "value": null },
                { "color": "yellow", "value": 98 },
                { "color": "green", "value": 99 }
              ]
            }
          }
        }
      },
      {
        "title": "Availability Error Budget Remaining",
        "type": "gauge",
        "gridPos": { "x": 12, "y": 0, "w": 6, "h": 4 },
        "targets": [
          {
            "expr": "slo:error_budget:ratio{slo=\"availability\"} * 100",
            "legendFormat": "Budget"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "min": 0,
            "max": 100,
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "red", "value": null },
                { "color": "yellow", "value": 25 },
                { "color": "green", "value": 50 }
              ]
            }
          }
        }
      },
      {
        "title": "Latency Error Budget Remaining",
        "type": "gauge",
        "gridPos": { "x": 18, "y": 0, "w": 6, "h": 4 },
        "targets": [
          {
            "expr": "slo:error_budget:ratio{slo=\"latency\"} * 100",
            "legendFormat": "Budget"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "min": 0,
            "max": 100,
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "red", "value": null },
                { "color": "yellow", "value": 25 },
                { "color": "green", "value": 50 }
              ]
            }
          }
        }
      },
      {
        "title": "Availability Over Time",
        "type": "timeseries",
        "gridPos": { "x": 0, "y": 4, "w": 12, "h": 8 },
        "targets": [
          {
            "expr": "(1 - slo:sli_error:ratio_rate5m{slo=\"availability\"}) * 100",
            "legendFormat": "5m"
          },
          {
            "expr": "(1 - slo:sli_error:ratio_rate1h{slo=\"availability\"}) * 100",
            "legendFormat": "1h"
          },
          {
            "expr": "(1 - slo:sli_error:ratio_rate1d{slo=\"availability\"}) * 100",
            "legendFormat": "1d"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "custom": {
              "lineWidth": 2
            }
          },
          "overrides": [
            {
              "matcher": { "id": "byName", "options": "SLO Target" },
              "properties": [
                { "id": "custom.lineStyle", "value": { "fill": "dash" } },
                { "id": "color", "value": { "fixedColor": "red" } }
              ]
            }
          ]
        },
        "options": {
          "legend": { "displayMode": "table", "placement": "right" }
        }
      },
      {
        "title": "Latency Distribution",
        "type": "timeseries",
        "gridPos": { "x": 12, "y": 4, "w": 12, "h": 8 },
        "targets": [
          {
            "expr": "histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket{job=\"sample-api\"}[5m])) by (le))",
            "legendFormat": "p50"
          },
          {
            "expr": "histogram_quantile(0.90, sum(rate(http_request_duration_seconds_bucket{job=\"sample-api\"}[5m])) by (le))",
            "legendFormat": "p90"
          },
          {
            "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{job=\"sample-api\"}[5m])) by (le))",
            "legendFormat": "p99"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "s"
          }
        }
      },
      {
        "title": "Error Budget Burn Rate",
        "type": "timeseries",
        "gridPos": { "x": 0, "y": 12, "w": 12, "h": 8 },
        "targets": [
          {
            "expr": "slo:sli_error:ratio_rate1h{slo=\"availability\"} / 0.001",
            "legendFormat": "Availability Burn Rate"
          },
          {
            "expr": "slo:sli_error:ratio_rate1h{slo=\"latency\"} / 0.01",
            "legendFormat": "Latency Burn Rate"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "x",
            "custom": {
              "thresholdsStyle": { "mode": "line" }
            },
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "green", "value": null },
                { "color": "yellow", "value": 1 },
                { "color": "red", "value": 6 }
              ]
            }
          }
        }
      },
      {
        "title": "Request Rate",
        "type": "timeseries",
        "gridPos": { "x": 12, "y": 12, "w": 12, "h": 8 },
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{job=\"sample-api\"}[5m]))",
            "legendFormat": "Total"
          },
          {
            "expr": "sum(rate(http_requests_total{job=\"sample-api\",status=~\"5..\"}[5m]))",
            "legendFormat": "Errors (5xx)"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "reqps"
          }
        }
      }
    ]
  }
}
```

### Step 3.2: Import Dashboard to Grafana

```bash
# Port-forward to Grafana
kubectl port-forward svc/grafana 3000:80 -n monitoring &

# Save the dashboard JSON to a file
cat > slo-dashboard.json << 'EOF'
# (paste the JSON above)
EOF

# Import via Grafana API
curl -X POST \
  -H "Content-Type: application/json" \
  -d @slo-dashboard.json \
  http://admin:admin@localhost:3000/api/dashboards/db
```

### Step 3.3: Create Error Budget Burn Down Chart

```json
{
  "title": "Error Budget Burn Down (30 days)",
  "type": "timeseries",
  "gridPos": { "x": 0, "y": 20, "w": 24, "h": 8 },
  "targets": [
    {
      "expr": "slo:error_budget:ratio{slo=\"availability\"} * 100",
      "legendFormat": "Availability Budget Remaining"
    },
    {
      "expr": "slo:error_budget:ratio{slo=\"latency\"} * 100",
      "legendFormat": "Latency Budget Remaining"
    }
  ],
  "fieldConfig": {
    "defaults": {
      "unit": "percent",
      "min": 0,
      "max": 100,
      "custom": {
        "fillOpacity": 10
      }
    }
  },
  "options": {
    "legend": {
      "displayMode": "table",
      "placement": "right",
      "calcs": ["last", "min"]
    }
  }
}
```

---

## Part 4: Test SLO Monitoring

### Step 4.1: Simulate Normal Operation

```bash
# Check current SLO status
kubectl port-forward svc/prometheus 9090:9090 -n monitoring &

# Query availability SLI
curl -s "http://localhost:9090/api/v1/query?query=slo:sli_error:ratio_rate5m{slo=\"availability\"}" | jq '.data.result[0].value[1]'

# Query error budget
curl -s "http://localhost:9090/api/v1/query?query=slo:error_budget:ratio{slo=\"availability\"}" | jq '.data.result[0].value[1]'
```

### Step 4.2: Simulate Degradation

```yaml
# error-injection.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: error-injection
  namespace: slo-lab
data:
  inject.sh: |
    #!/bin/sh
    # Inject errors by killing pods randomly
    while true; do
      POD=$(kubectl get pods -n slo-lab -l app=sample-api -o jsonpath='{.items[0].metadata.name}')
      kubectl delete pod $POD -n slo-lab
      sleep 30
    done
```

```bash
# Create a pod that injects errors (for testing)
kubectl run error-injector -n slo-lab --image=bitnami/kubectl --command -- sleep 3600

# Exec into the pod and cause some failures
kubectl exec -it error-injector -n slo-lab -- sh -c "
  for i in \$(seq 1 10); do
    kubectl delete pod \$(kubectl get pods -n slo-lab -l app=sample-api -o jsonpath='{.items[0].metadata.name}') -n slo-lab
    sleep 5
  done
"
```

### Step 4.3: Observe SLO Impact

```bash
# Watch error budget consumption
watch -n 5 'curl -s "http://localhost:9090/api/v1/query?query=slo:error_budget:ratio{slo=\"availability\"}" | jq ".data.result[0].value[1]"'

# Check if alerts fired
curl -s "http://localhost:9090/api/v1/alerts" | jq '.data.alerts[] | select(.labels.slo != null)'
```

---

## Part 5: Advanced SLO Configurations

### Step 5.1: Multi-Window Burn Rate Alerts

```yaml
# multi-window-alerts.yaml
groups:
  - name: slo-multi-window-alerts
    rules:
      # Page-worthy: Fast burn (2% in 1h) AND sustained (5% in 6h)
      - alert: SLOBudgetBurnCritical
        expr: |
          (
            slo:sli_error:ratio_rate5m{slo="availability"} > (14.4 * 0.001)
            and
            slo:sli_error:ratio_rate1h{slo="availability"} > (14.4 * 0.001)
          )
          or
          (
            slo:sli_error:ratio_rate30m{slo="availability"} > (6 * 0.001)
            and
            slo:sli_error:ratio_rate6h{slo="availability"} > (6 * 0.001)
          )
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "SLO budget burning critically"
          
      # Ticket-worthy: Slow burn (10% in 3d)
      - alert: SLOBudgetBurnWarning
        expr: |
          (
            slo:sli_error:ratio_rate2h{slo="availability"} > (3 * 0.001)
            and
            slo:sli_error:ratio_rate1d{slo="availability"} > (3 * 0.001)
          )
          or
          (
            slo:sli_error:ratio_rate6h{slo="availability"} > (1 * 0.001)
            and
            slo:sli_error:ratio_rate3d{slo="availability"} > (1 * 0.001)
          )
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "SLO budget burning slowly"
```

### Step 5.2: SLO Report Query

```promql
# Weekly SLO Report Queries

# Availability for the week
1 - (
  sum(increase(http_requests_total{job="sample-api",status=~"5.."}[7d]))
  /
  sum(increase(http_requests_total{job="sample-api"}[7d]))
)

# Error budget consumed this week
(
  sum(increase(http_requests_total{job="sample-api",status=~"5.."}[7d]))
  /
  sum(increase(http_requests_total{job="sample-api"}[7d]))
)
/
0.001 * 100

# Time to budget exhaustion at current burn rate
(slo:error_budget:ratio{slo="availability"} * 30 * 24)
/
(slo:sli_error:ratio_rate1h{slo="availability"} / 0.001)
```

---

## Part 6: Cleanup

```bash
# Delete test resources
kubectl delete namespace slo-lab

# Remove Prometheus rules (optional)
kubectl delete configmap prometheus-slo-rules -n monitoring
```

---

## Verification Checklist

After completing this lab, verify:

- [ ] Sample application is deployed and generating metrics
- [ ] Prometheus recording rules are working
- [ ] SLI metrics are being calculated correctly
- [ ] Grafana dashboard shows SLO status
- [ ] Error budget gauges display correctly
- [ ] Burn rate alerts are configured
- [ ] Simulated degradation triggers alerts
- [ ] Error budget consumption is visible

---

## Summary

In this lab, you:

1. Deployed a sample application with Prometheus metrics
2. Defined SLIs and SLOs for availability and latency
3. Created Prometheus recording rules for SLI calculation
4. Built Grafana dashboards for SLO visualization
5. Configured multi-window burn rate alerts
6. Tested the SLO monitoring with simulated degradation

## Next Steps

- Complete Lab 02: Chaos Engineering
- Implement SLOs for your production services
- Set up automated SLO reporting
- Integrate with incident management tools
