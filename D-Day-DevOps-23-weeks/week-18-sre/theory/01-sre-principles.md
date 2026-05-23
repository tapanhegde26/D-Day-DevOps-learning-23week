# SRE Principles: SLIs, SLOs, SLAs, and Error Budgets

## Table of Contents

1. [Introduction to SRE](#introduction-to-sre)
2. [Service Level Indicators (SLIs)](#service-level-indicators-slis)
3. [Service Level Objectives (SLOs)](#service-level-objectives-slos)
4. [Service Level Agreements (SLAs)](#service-level-agreements-slas)
5. [Error Budgets](#error-budgets)
6. [DORA Metrics](#dora-metrics)
7. [Implementing SLOs](#implementing-slos)

---

## Introduction to SRE

### What is Site Reliability Engineering?

Site Reliability Engineering (SRE) is a discipline that applies software engineering principles to infrastructure and operations problems. Created at Google, SRE aims to create scalable and highly reliable software systems.

### Core Principles

```
┌─────────────────────────────────────────────────────────────┐
│                    SRE Core Principles                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Embrace Risk                                            │
│     • 100% reliability is wrong target                      │
│     • Balance reliability with velocity                     │
│                                                             │
│  2. Service Level Objectives                                │
│     • Define what "reliable enough" means                   │
│     • Measure what matters to users                         │
│                                                             │
│  3. Eliminate Toil                                          │
│     • Automate repetitive operational work                  │
│     • Focus on engineering, not operations                  │
│                                                             │
│  4. Monitoring and Alerting                                 │
│     • Symptoms, not causes                                  │
│     • Actionable alerts only                                │
│                                                             │
│  5. Release Engineering                                     │
│     • Frequent, small releases                              │
│     • Automated, repeatable deployments                     │
│                                                             │
│  6. Simplicity                                              │
│     • Simple systems are more reliable                      │
│     • Reduce complexity proactively                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### SRE vs Traditional Ops

| Aspect | Traditional Ops | SRE |
|--------|-----------------|-----|
| Focus | Stability | Reliability + Velocity |
| Approach | Manual processes | Automation first |
| Metrics | Uptime | SLOs, Error Budgets |
| Incidents | Blame | Blameless postmortems |
| Change | Risk averse | Managed risk |
| Team | Separate from Dev | Embedded with Dev |

---

## Service Level Indicators (SLIs)

### What is an SLI?

A Service Level Indicator is a carefully defined quantitative measure of some aspect of the level of service being provided. SLIs are the metrics that matter most to your users.

### Types of SLIs

```
┌─────────────────────────────────────────────────────────────┐
│                    Common SLI Categories                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Availability                                               │
│  ────────────                                               │
│  • Could the user complete their request?                   │
│  • Formula: successful_requests / total_requests            │
│                                                             │
│  Latency                                                    │
│  ───────                                                    │
│  • How long did the request take?                          │
│  • Formula: requests_faster_than_threshold / total         │
│                                                             │
│  Throughput                                                 │
│  ──────────                                                 │
│  • How many requests can be processed?                     │
│  • Formula: requests_per_second                            │
│                                                             │
│  Quality                                                    │
│  ───────                                                    │
│  • Was the response correct/complete?                      │
│  • Formula: correct_responses / total_responses            │
│                                                             │
│  Freshness                                                  │
│  ─────────                                                  │
│  • How recent is the data?                                 │
│  • Formula: data_updated_within_threshold / total          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Choosing Good SLIs

#### The Four Golden Signals

```yaml
golden_signals:
  latency:
    description: Time to service a request
    good_sli: Request latency at p50, p95, p99
    bad_sli: Average latency (hides outliers)
    
  traffic:
    description: Demand on the system
    good_sli: Requests per second, concurrent users
    bad_sli: Total requests (not rate-based)
    
  errors:
    description: Rate of failed requests
    good_sli: Error rate by type (5xx, 4xx)
    bad_sli: Total error count
    
  saturation:
    description: How "full" the service is
    good_sli: CPU utilization, memory usage, queue depth
    bad_sli: Single resource metric
```

### SLI Specifications

```yaml
# SLI Specification Template
sli:
  name: API Availability
  description: Proportion of successful API requests
  
  specification:
    # What we're measuring
    event: HTTP request to /api/*
    
    # What counts as "good"
    good_event: Response status code is not 5xx
    
    # Valid events (denominator)
    valid_event: All HTTP requests to /api/*
    
  implementation:
    # Prometheus query
    query: |
      sum(rate(http_requests_total{status!~"5.."}[5m]))
      /
      sum(rate(http_requests_total[5m]))
    
    # Data source
    source: prometheus
    
  metadata:
    owner: platform-team
    service: api-gateway
```

### Prometheus SLI Examples

```promql
# Availability SLI
# Ratio of successful requests
sum(rate(http_requests_total{status!~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# Latency SLI
# Ratio of requests faster than 200ms
sum(rate(http_request_duration_seconds_bucket{le="0.2"}[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))

# Error Rate SLI
# Ratio of errors
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# Throughput SLI
# Requests per second
sum(rate(http_requests_total[5m]))
```

---

## Service Level Objectives (SLOs)

### What is an SLO?

A Service Level Objective is a target value or range for a service level measured by an SLI. SLOs define what "good enough" means for your service.

### SLO Structure

```yaml
# SLO Definition
slo:
  name: API Availability SLO
  description: API should be available 99.9% of the time
  
  # The SLI this SLO is based on
  sli: api_availability
  
  # Target value
  target: 99.9%
  
  # Time window
  window:
    type: rolling
    duration: 30d
  
  # Alerting thresholds
  alerting:
    burn_rate_alerts:
      - severity: critical
        burn_rate: 14.4  # 2% budget in 1 hour
        window: 1h
      - severity: warning
        burn_rate: 6     # 5% budget in 6 hours
        window: 6h
```

### Choosing SLO Targets

```
┌─────────────────────────────────────────────────────────────┐
│                    SLO Target Guidelines                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Target    Monthly Downtime    Use Case                     │
│  ──────    ────────────────    ────────                     │
│  99%       7.3 hours           Internal tools               │
│  99.5%     3.6 hours           Non-critical services        │
│  99.9%     43.8 minutes        Standard production          │
│  99.95%    21.9 minutes        Important services           │
│  99.99%    4.4 minutes         Critical infrastructure      │
│  99.999%   26 seconds          Life-critical systems        │
│                                                             │
│  Considerations:                                            │
│  • User expectations                                        │
│  • Business requirements                                    │
│  • Technical feasibility                                    │
│  • Cost of achieving target                                 │
│  • Dependencies' reliability                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Multi-Window SLOs

```yaml
# Multi-window SLO for different perspectives
slo:
  name: API Latency SLO
  
  windows:
    # Short-term: Catch acute issues
    - duration: 1h
      target: 99%
      
    # Medium-term: Operational view
    - duration: 24h
      target: 99.5%
      
    # Long-term: Business view
    - duration: 30d
      target: 99.9%
```

### SLO Documentation

```yaml
# Complete SLO Document
service: payment-api
version: "1.0"
owner: payments-team
last_updated: "2024-01-15"

slos:
  - name: Payment Success Rate
    description: >
      Proportion of payment requests that complete successfully.
      This is our primary reliability indicator.
    
    sli:
      type: availability
      good_events: "Payments with status=success"
      valid_events: "All payment attempts"
      
    target: 99.95%
    window: 30d
    
    rationale: >
      Based on user research, payment failures significantly
      impact user trust. 99.95% allows ~22 minutes of issues
      per month while maintaining user confidence.
    
    consequences:
      budget_exhausted:
        - Freeze non-critical deployments
        - Prioritize reliability work
        - Escalate to leadership
        
    dependencies:
      - service: database
        slo: 99.99%
      - service: payment-gateway
        slo: 99.9%
```

---

## Service Level Agreements (SLAs)

### What is an SLA?

A Service Level Agreement is a contract between a service provider and customer that defines the expected level of service, including consequences for not meeting targets.

### SLA vs SLO

```
┌─────────────────────────────────────────────────────────────┐
│                      SLA vs SLO                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SLO (Internal)              SLA (External)                 │
│  ──────────────              ──────────────                 │
│  • Engineering target        • Legal contract               │
│  • Aspirational              • Minimum acceptable           │
│  • No penalties              • Financial penalties          │
│  • Can be aggressive         • Must be achievable           │
│                                                             │
│  Best Practice:                                             │
│  SLO Target > SLA Target                                    │
│                                                             │
│  Example:                                                   │
│  SLO: 99.95% availability                                   │
│  SLA: 99.9% availability (with credits)                     │
│                                                             │
│  This buffer protects against SLA breaches                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### SLA Structure

```yaml
# SLA Document Structure
sla:
  service: Cloud Storage API
  effective_date: "2024-01-01"
  
  commitments:
    - metric: Monthly Uptime Percentage
      target: 99.9%
      measurement: |
        (Total Minutes - Downtime Minutes) / Total Minutes × 100
      
      credits:
        - threshold: "< 99.9%"
          credit: "10% of monthly bill"
        - threshold: "< 99.0%"
          credit: "25% of monthly bill"
        - threshold: "< 95.0%"
          credit: "50% of monthly bill"
      
      exclusions:
        - Scheduled maintenance (with 7 days notice)
        - Customer-caused issues
        - Force majeure events
        - Beta features
  
  claim_process:
    deadline: "30 days from incident"
    required_info:
      - Account ID
      - Incident dates and times
      - Description of impact
```

---

## Error Budgets

### What is an Error Budget?

An error budget is the maximum amount of time a service can be unreliable before users become unhappy. It's calculated as `1 - SLO`.

### Error Budget Calculation

```
┌─────────────────────────────────────────────────────────────┐
│                  Error Budget Calculation                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SLO: 99.9% availability                                    │
│  Error Budget: 1 - 0.999 = 0.001 = 0.1%                    │
│                                                             │
│  Time-based calculation (30-day month):                     │
│  ─────────────────────────────────────                      │
│  Total minutes: 30 × 24 × 60 = 43,200 minutes              │
│  Error budget: 43,200 × 0.001 = 43.2 minutes               │
│                                                             │
│  Request-based calculation:                                 │
│  ──────────────────────────                                 │
│  Total requests: 1,000,000/month                           │
│  Error budget: 1,000,000 × 0.001 = 1,000 failed requests   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Error Budget Policy

```yaml
# Error Budget Policy
error_budget_policy:
  service: api-gateway
  slo: 99.9%
  window: 30d
  
  thresholds:
    healthy:
      remaining: "> 50%"
      actions:
        - Normal development velocity
        - Feature work prioritized
        - Experimentation allowed
    
    caution:
      remaining: "25-50%"
      actions:
        - Increase monitoring
        - Review recent changes
        - Prepare rollback plans
    
    critical:
      remaining: "< 25%"
      actions:
        - Freeze non-critical deployments
        - Focus on reliability improvements
        - Daily error budget reviews
    
    exhausted:
      remaining: "0%"
      actions:
        - Complete deployment freeze
        - All hands on reliability
        - Escalate to leadership
        - Postmortem required
  
  burn_rate_alerts:
    - name: fast_burn
      description: "Burning 2% of monthly budget per hour"
      burn_rate: 14.4
      window: 1h
      severity: critical
      
    - name: slow_burn
      description: "Burning 5% of monthly budget per 6 hours"
      burn_rate: 6
      window: 6h
      severity: warning
```

### Error Budget Burn Rate

```
┌─────────────────────────────────────────────────────────────┐
│                    Burn Rate Alerting                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Burn Rate = (Error Rate) / (Error Budget Rate)             │
│                                                             │
│  Example: 99.9% SLO over 30 days                           │
│  Error Budget Rate = 0.1% / 30 days = 0.00333% per day     │
│                                                             │
│  If current error rate = 0.5%                              │
│  Burn Rate = 0.5% / 0.00333% = 150x                        │
│  → Budget exhausted in 30/150 = 0.2 days = 4.8 hours       │
│                                                             │
│  Multi-window burn rate alerts:                             │
│  ─────────────────────────────                              │
│  │ Severity │ Burn Rate │ Window │ Budget Consumed │       │
│  │──────────│───────────│────────│─────────────────│       │
│  │ Critical │ 14.4x     │ 1h     │ 2% in 1 hour    │       │
│  │ Critical │ 6x        │ 6h     │ 5% in 6 hours   │       │
│  │ Warning  │ 3x        │ 1d     │ 10% in 1 day    │       │
│  │ Warning  │ 1x        │ 3d     │ 10% in 3 days   │       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Prometheus Burn Rate Queries

```promql
# Error budget remaining (30-day window)
1 - (
  (
    1 - (
      sum(rate(http_requests_total{status!~"5.."}[30d]))
      /
      sum(rate(http_requests_total[30d]))
    )
  )
  /
  (1 - 0.999)  # Error budget (1 - SLO)
)

# Burn rate (1-hour window)
(
  1 - (
    sum(rate(http_requests_total{status!~"5.."}[1h]))
    /
    sum(rate(http_requests_total[1h]))
  )
)
/
(1 - 0.999)  # Error budget
*
(30 * 24)    # Hours in window

# Alert: Fast burn (14.4x burn rate over 1 hour)
(
  sum(rate(http_requests_total{status=~"5.."}[1h]))
  /
  sum(rate(http_requests_total[1h]))
)
> (14.4 * (1 - 0.999))
```

---

## DORA Metrics

### What are DORA Metrics?

DORA (DevOps Research and Assessment) metrics are four key measures that indicate software delivery performance and organizational effectiveness.

### The Four Key Metrics

```
┌─────────────────────────────────────────────────────────────┐
│                      DORA Metrics                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Deployment Frequency                                    │
│     How often code is deployed to production                │
│     ┌────────┬─────────────────────────────────┐           │
│     │ Elite  │ On-demand (multiple per day)    │           │
│     │ High   │ Daily to weekly                 │           │
│     │ Medium │ Weekly to monthly               │           │
│     │ Low    │ Monthly to every 6 months       │           │
│     └────────┴─────────────────────────────────┘           │
│                                                             │
│  2. Lead Time for Changes                                   │
│     Time from commit to production                          │
│     ┌────────┬─────────────────────────────────┐           │
│     │ Elite  │ Less than one hour              │           │
│     │ High   │ One day to one week             │           │
│     │ Medium │ One week to one month           │           │
│     │ Low    │ One month to six months         │           │
│     └────────┴─────────────────────────────────┘           │
│                                                             │
│  3. Mean Time to Restore (MTTR)                            │
│     Time to recover from failures                           │
│     ┌────────┬─────────────────────────────────┐           │
│     │ Elite  │ Less than one hour              │           │
│     │ High   │ Less than one day               │           │
│     │ Medium │ One day to one week             │           │
│     │ Low    │ More than one week              │           │
│     └────────┴─────────────────────────────────┘           │
│                                                             │
│  4. Change Failure Rate                                     │
│     Percentage of deployments causing failures              │
│     ┌────────┬─────────────────────────────────┐           │
│     │ Elite  │ 0-15%                           │           │
│     │ High   │ 16-30%                          │           │
│     │ Medium │ 16-30%                          │           │
│     │ Low    │ 46-60%                          │           │
│     └────────┴─────────────────────────────────┘           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Measuring DORA Metrics

```yaml
# DORA Metrics Collection
dora_metrics:
  deployment_frequency:
    source: CI/CD pipeline
    query: |
      count(deployments) / time_period
    labels:
      - service
      - environment
      
  lead_time_for_changes:
    source: Git + CI/CD
    calculation: |
      deployment_timestamp - commit_timestamp
    percentiles: [p50, p90, p95]
    
  mean_time_to_restore:
    source: Incident management
    calculation: |
      incident_resolved_timestamp - incident_detected_timestamp
    filter: severity in [critical, high]
    
  change_failure_rate:
    source: CI/CD + Incidents
    calculation: |
      failed_deployments / total_deployments
    definition:
      failed: "Deployment caused incident or rollback"
```

### DORA Dashboard Queries

```promql
# Deployment Frequency (deployments per day)
sum(increase(deployments_total[24h]))

# Lead Time (average in hours)
avg(deployment_lead_time_seconds) / 3600

# MTTR (average in hours)
avg(incident_resolution_time_seconds{severity=~"critical|high"}) / 3600

# Change Failure Rate
sum(deployments_total{result="failure"})
/
sum(deployments_total)
```

---

## Implementing SLOs

### SLO Implementation Checklist

```yaml
implementation_checklist:
  phase_1_define:
    - Identify critical user journeys
    - Define SLIs for each journey
    - Set initial SLO targets
    - Document rationale
    
  phase_2_measure:
    - Implement SLI instrumentation
    - Create dashboards
    - Validate data accuracy
    - Calculate baseline
    
  phase_3_alert:
    - Configure burn rate alerts
    - Set up notification channels
    - Create runbooks
    - Test alert paths
    
  phase_4_operate:
    - Track error budget
    - Review SLOs regularly
    - Conduct postmortems
    - Iterate on targets
```

### Sloth: SLO Generator

```yaml
# sloth.yaml - SLO definition for Sloth
version: "prometheus/v1"
service: "api-gateway"
labels:
  owner: platform-team
  tier: "1"

slos:
  - name: "requests-availability"
    objective: 99.9
    description: "API requests availability"
    sli:
      events:
        error_query: sum(rate(http_requests_total{status=~"5.."}[{{.window}}]))
        total_query: sum(rate(http_requests_total[{{.window}}]))
    alerting:
      name: APIGatewayAvailability
      labels:
        category: availability
      annotations:
        summary: "API Gateway availability SLO burn rate alert"
      page_alert:
        labels:
          severity: critical
      ticket_alert:
        labels:
          severity: warning

  - name: "requests-latency"
    objective: 99
    description: "API requests latency"
    sli:
      events:
        error_query: |
          sum(rate(http_request_duration_seconds_count[{{.window}}]))
          -
          sum(rate(http_request_duration_seconds_bucket{le="0.3"}[{{.window}}]))
        total_query: sum(rate(http_request_duration_seconds_count[{{.window}}]))
    alerting:
      name: APIGatewayLatency
      labels:
        category: latency
```

```bash
# Generate Prometheus rules from Sloth
sloth generate -i sloth.yaml -o prometheus-rules.yaml
```

### Generated Prometheus Rules

```yaml
# prometheus-rules.yaml (generated by Sloth)
groups:
  - name: sloth-slo-sli-recordings-api-gateway-requests-availability
    rules:
      - record: slo:sli_error:ratio_rate5m
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m]))
        labels:
          sloth_service: api-gateway
          sloth_slo: requests-availability

      - record: slo:sli_error:ratio_rate30m
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[30m]))
          /
          sum(rate(http_requests_total[30m]))
        labels:
          sloth_service: api-gateway
          sloth_slo: requests-availability

  - name: sloth-slo-alerts-api-gateway-requests-availability
    rules:
      - alert: APIGatewayAvailabilityFastBurn
        expr: |
          (
            slo:sli_error:ratio_rate5m{sloth_slo="requests-availability"} > (14.4 * 0.001)
            and
            slo:sli_error:ratio_rate1h{sloth_slo="requests-availability"} > (14.4 * 0.001)
          )
        labels:
          severity: critical
          sloth_severity: page
        annotations:
          summary: "API Gateway availability burning budget fast"
```

---

## Summary

### Key Takeaways

1. **SLIs** measure what matters to users
2. **SLOs** define reliability targets
3. **SLAs** are contractual commitments
4. **Error budgets** balance reliability and velocity
5. **DORA metrics** measure delivery performance

### SLO Best Practices

| Practice | Description |
|----------|-------------|
| Start simple | Begin with 1-2 SLOs per service |
| User-centric | Measure user experience, not system metrics |
| Achievable | Set targets you can actually meet |
| Actionable | SLOs should drive decisions |
| Reviewed | Regularly assess and adjust targets |

### Next Steps

1. Learn about incident management in the next module
2. Complete the SLO dashboard lab
3. Practice defining SLOs for your services
