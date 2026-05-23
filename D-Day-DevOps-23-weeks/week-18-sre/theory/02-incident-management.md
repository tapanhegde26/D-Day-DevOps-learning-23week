# Incident Management: On-Call, Runbooks, and Postmortems

## Table of Contents

1. [Incident Management Overview](#incident-management-overview)
2. [On-Call Best Practices](#on-call-best-practices)
3. [Writing Effective Runbooks](#writing-effective-runbooks)
4. [Blameless Postmortems](#blameless-postmortems)
5. [Building a Learning Culture](#building-a-learning-culture)

---

## Incident Management Overview

### What is Incident Management?

Incident management is the process of detecting, responding to, and resolving service disruptions to minimize impact on users and business operations.

### Incident Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                    Incident Lifecycle                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐ │
│  │  Detect  │──▶│ Respond  │──▶│ Resolve  │──▶│  Learn   │ │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘ │
│       │              │              │              │        │
│       ▼              ▼              ▼              ▼        │
│  • Monitoring    • Triage       • Mitigate    • Postmortem │
│  • Alerting      • Escalate     • Fix root    • Action     │
│  • User reports  • Communicate    cause         items      │
│                  • War room     • Verify      • Share      │
│                                                             │
│  Metrics:                                                   │
│  ─────────                                                  │
│  MTTD: Mean Time to Detect                                 │
│  MTTA: Mean Time to Acknowledge                            │
│  MTTR: Mean Time to Resolve                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Incident Severity Levels

```yaml
severity_levels:
  sev1_critical:
    description: "Complete service outage or data loss"
    examples:
      - Production database down
      - Security breach
      - Complete API unavailability
    response_time: "< 5 minutes"
    communication: "Every 15 minutes"
    escalation: "Immediate to leadership"
    
  sev2_major:
    description: "Significant degradation affecting many users"
    examples:
      - Partial outage
      - Major feature broken
      - Significant latency increase
    response_time: "< 15 minutes"
    communication: "Every 30 minutes"
    escalation: "After 1 hour if unresolved"
    
  sev3_minor:
    description: "Limited impact, workaround available"
    examples:
      - Single feature degraded
      - Non-critical service down
      - Intermittent errors
    response_time: "< 1 hour"
    communication: "Every 2 hours"
    escalation: "After 4 hours if unresolved"
    
  sev4_low:
    description: "Minimal impact, cosmetic issues"
    examples:
      - UI glitches
      - Non-user-facing issues
      - Performance not meeting SLO
    response_time: "Next business day"
    communication: "Daily updates"
    escalation: "As needed"
```

### Incident Roles

```
┌─────────────────────────────────────────────────────────────┐
│                    Incident Roles                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Incident Commander (IC)                                    │
│  ───────────────────────                                    │
│  • Owns the incident                                        │
│  • Coordinates response                                     │
│  • Makes decisions                                          │
│  • Delegates tasks                                          │
│                                                             │
│  Communications Lead                                        │
│  ───────────────────                                        │
│  • Updates stakeholders                                     │
│  • Manages status page                                      │
│  • Handles customer communication                           │
│                                                             │
│  Operations Lead                                            │
│  ───────────────                                            │
│  • Executes technical response                              │
│  • Investigates root cause                                  │
│  • Implements fixes                                         │
│                                                             │
│  Scribe                                                     │
│  ──────                                                     │
│  • Documents timeline                                       │
│  • Records decisions                                        │
│  • Captures action items                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## On-Call Best Practices

### On-Call Philosophy

```yaml
on_call_principles:
  sustainable:
    - Maximum 1 week on-call per month
    - Minimum 2 people in rotation
    - Compensate for on-call time
    - Allow recovery time after incidents
    
  effective:
    - Clear escalation paths
    - Actionable alerts only
    - Good documentation
    - Proper tooling access
    
  supportive:
    - No blame for incidents
    - Support from team
    - Training and shadowing
    - Regular rotation reviews
```

### On-Call Rotation Design

```yaml
# On-call rotation configuration
rotation:
  name: platform-team-oncall
  
  schedule:
    type: weekly
    handoff_time: "09:00"
    handoff_day: Monday
    timezone: "America/Los_Angeles"
  
  participants:
    primary:
      - alice@example.com
      - bob@example.com
      - carol@example.com
      - dave@example.com
    secondary:
      - eve@example.com
      - frank@example.com
  
  escalation:
    - level: 1
      target: primary
      timeout: 5m
    - level: 2
      target: secondary
      timeout: 10m
    - level: 3
      target: engineering-manager
      timeout: 15m
    - level: 4
      target: vp-engineering
      timeout: 30m
  
  overrides:
    - user: alice@example.com
      start: "2024-12-24"
      end: "2024-12-26"
      replacement: bob@example.com
```

### Alert Design

```yaml
# Good alert design
alert_guidelines:
  actionable:
    description: "Every alert should have a clear action"
    bad_example: "CPU is high"
    good_example: "API latency exceeds SLO - scale up or investigate"
    
  relevant:
    description: "Alert on symptoms, not causes"
    bad_example: "Disk usage at 80%"
    good_example: "Service degraded - users experiencing errors"
    
  timely:
    description: "Alert before users notice"
    bad_example: "Alert after 30 minutes of errors"
    good_example: "Alert on burn rate before budget exhausted"
    
  deduplicated:
    description: "One alert per incident"
    bad_example: "100 alerts for same issue"
    good_example: "Single alert with affected scope"
```

### Alertmanager Configuration

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/XXX'
  pagerduty_url: 'https://events.pagerduty.com/v2/enqueue'

route:
  receiver: 'default'
  group_by: ['alertname', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  
  routes:
    # Critical alerts go to PagerDuty
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      continue: true
      
    # All alerts go to Slack
    - match_re:
        severity: critical|warning
      receiver: 'slack-alerts'

receivers:
  - name: 'default'
    slack_configs:
      - channel: '#alerts-default'
        
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: '<pagerduty-service-key>'
        severity: critical
        description: '{{ .CommonAnnotations.summary }}'
        details:
          firing: '{{ template "pagerduty.default.instances" .Alerts.Firing }}'
          
  - name: 'slack-alerts'
    slack_configs:
      - channel: '#alerts'
        send_resolved: true
        title: '{{ .Status | toUpper }}: {{ .CommonAnnotations.summary }}'
        text: '{{ .CommonAnnotations.description }}'
        actions:
          - type: button
            text: 'Runbook'
            url: '{{ .CommonAnnotations.runbook_url }}'
          - type: button
            text: 'Dashboard'
            url: '{{ .CommonAnnotations.dashboard_url }}'

inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'service']
```

### On-Call Handoff

```yaml
# On-call handoff checklist
handoff_checklist:
  outgoing:
    - Review active incidents
    - Document ongoing issues
    - Update runbooks if needed
    - Share context on recent changes
    - Highlight any concerns
    
  incoming:
    - Review recent deployments
    - Check error budget status
    - Review open alerts
    - Verify access to all systems
    - Confirm contact information
    
  handoff_document:
    template: |
      ## On-Call Handoff: {{ date }}
      
      ### Active Issues
      - [ ] Issue 1: Description, status, next steps
      
      ### Recent Changes
      - Deployment X at Y time
      - Config change Z
      
      ### Upcoming Events
      - Maintenance window on X
      - Expected traffic spike on Y
      
      ### Notes
      - Any context for incoming on-call
```

---

## Writing Effective Runbooks

### Runbook Structure

```yaml
# Runbook template
runbook:
  metadata:
    title: "API Gateway High Latency"
    alert_name: "APIGatewayLatencyHigh"
    service: api-gateway
    owner: platform-team
    last_updated: "2024-01-15"
    version: "2.1"
    
  overview:
    description: |
      This runbook addresses high latency alerts for the API Gateway.
      High latency impacts user experience and may indicate upstream
      issues or resource constraints.
    
    impact: |
      - Users experience slow page loads
      - API timeouts may occur
      - Downstream services may be affected
    
    slo_impact: |
      Latency SLO: 99% of requests < 200ms
      Current burn rate indicates SLO breach in X hours
  
  diagnosis:
    steps:
      - step: 1
        action: "Check current latency metrics"
        command: |
          # Grafana dashboard
          https://grafana.example.com/d/api-gateway
          
          # Prometheus query
          histogram_quantile(0.99, 
            rate(http_request_duration_seconds_bucket[5m]))
        expected: "p99 latency should be < 200ms"
        
      - step: 2
        action: "Check upstream service health"
        command: |
          kubectl get pods -n backend
          kubectl top pods -n backend
        expected: "All pods running, resource usage normal"
        
      - step: 3
        action: "Check for recent deployments"
        command: |
          kubectl rollout history deployment/api-gateway -n production
        expected: "Note any recent changes"
        
      - step: 4
        action: "Check resource utilization"
        command: |
          kubectl top pods -n production -l app=api-gateway
        expected: "CPU < 80%, Memory < 80%"
  
  mitigation:
    immediate:
      - step: 1
        action: "Scale up API Gateway"
        command: |
          kubectl scale deployment/api-gateway --replicas=10 -n production
        rollback: |
          kubectl scale deployment/api-gateway --replicas=5 -n production
          
      - step: 2
        action: "Enable rate limiting"
        command: |
          kubectl apply -f /runbooks/configs/rate-limit-strict.yaml
        rollback: |
          kubectl apply -f /runbooks/configs/rate-limit-normal.yaml
    
    if_deployment_related:
      - step: 1
        action: "Rollback to previous version"
        command: |
          kubectl rollout undo deployment/api-gateway -n production
        verification: |
          kubectl rollout status deployment/api-gateway -n production
  
  escalation:
    when_to_escalate:
      - "Mitigation steps don't reduce latency"
      - "Root cause is in upstream service"
      - "Incident duration > 30 minutes"
    
    contacts:
      - role: "Backend Team Lead"
        slack: "@backend-lead"
        phone: "+1-555-0100"
      - role: "Platform Team Lead"
        slack: "@platform-lead"
        phone: "+1-555-0101"
  
  post_incident:
    - Verify latency returned to normal
    - Check error budget consumption
    - Create incident ticket if not exists
    - Schedule postmortem if Sev1/Sev2
```

### Runbook Best Practices

```
┌─────────────────────────────────────────────────────────────┐
│                  Runbook Best Practices                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DO:                                                        │
│  ───                                                        │
│  ✓ Keep runbooks up to date                                │
│  ✓ Include copy-paste commands                             │
│  ✓ Provide expected outputs                                │
│  ✓ Include rollback procedures                             │
│  ✓ Link to dashboards and logs                             │
│  ✓ Test runbooks regularly                                 │
│  ✓ Version control runbooks                                │
│                                                             │
│  DON'T:                                                     │
│  ─────                                                      │
│  ✗ Assume prior knowledge                                  │
│  ✗ Use ambiguous language                                  │
│  ✗ Skip verification steps                                 │
│  ✗ Forget escalation paths                                 │
│  ✗ Leave outdated information                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Automated Runbooks

```yaml
# Kubernetes Job for automated remediation
apiVersion: batch/v1
kind: Job
metadata:
  name: auto-remediate-high-latency
  namespace: automation
spec:
  template:
    spec:
      serviceAccountName: remediation-sa
      containers:
        - name: remediate
          image: remediation-tools:latest
          env:
            - name: ALERT_NAME
              value: "APIGatewayLatencyHigh"
            - name: NAMESPACE
              value: "production"
          command:
            - /bin/sh
            - -c
            - |
              # Check current replica count
              CURRENT=$(kubectl get deployment api-gateway -n $NAMESPACE -o jsonpath='{.spec.replicas}')
              
              # Scale up by 50%
              NEW=$((CURRENT * 3 / 2))
              
              # Cap at maximum
              if [ $NEW -gt 20 ]; then
                NEW=20
              fi
              
              echo "Scaling api-gateway from $CURRENT to $NEW replicas"
              kubectl scale deployment/api-gateway --replicas=$NEW -n $NAMESPACE
              
              # Wait and verify
              sleep 60
              kubectl rollout status deployment/api-gateway -n $NAMESPACE
      restartPolicy: Never
  backoffLimit: 1
```

---

## Blameless Postmortems

### What is a Blameless Postmortem?

A blameless postmortem is a structured review of an incident that focuses on understanding what happened and how to prevent recurrence, without assigning blame to individuals.

### Postmortem Culture

```
┌─────────────────────────────────────────────────────────────┐
│                  Blameless Culture Principles                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Assume Good Intent                                      │
│     People made the best decisions with available info      │
│                                                             │
│  2. Focus on Systems, Not People                           │
│     "The system allowed this to happen"                     │
│     Not "Person X caused this"                              │
│                                                             │
│  3. Encourage Honesty                                       │
│     Full disclosure leads to better learning                │
│                                                             │
│  4. Celebrate Learning                                      │
│     Postmortems are opportunities, not punishments          │
│                                                             │
│  5. Follow Through                                          │
│     Action items must be completed                          │
│                                                             │
│  Language Guide:                                            │
│  ───────────────                                            │
│  Instead of: "John deployed bad code"                       │
│  Say: "The deployment process didn't catch the issue"       │
│                                                             │
│  Instead of: "The team failed to monitor"                   │
│  Say: "Our monitoring didn't alert on this condition"       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Postmortem Template

```markdown
# Incident Postmortem: [Title]

## Metadata
- **Date**: YYYY-MM-DD
- **Duration**: X hours Y minutes
- **Severity**: Sev1/Sev2/Sev3
- **Author**: [Name]
- **Reviewers**: [Names]
- **Status**: Draft/In Review/Final

## Executive Summary
[2-3 sentence summary of what happened and impact]

## Impact
- **Users Affected**: X users / Y% of traffic
- **Revenue Impact**: $X estimated
- **SLO Impact**: X% of error budget consumed
- **Duration**: From HH:MM to HH:MM (X hours)

## Timeline (All times in UTC)

| Time | Event |
|------|-------|
| 14:00 | Deployment of version X.Y.Z started |
| 14:05 | Deployment completed |
| 14:15 | First user reports of errors |
| 14:20 | Alert fired: APIErrorRateHigh |
| 14:22 | On-call engineer acknowledged |
| 14:30 | Incident declared, war room started |
| 14:45 | Root cause identified |
| 15:00 | Rollback initiated |
| 15:10 | Rollback completed |
| 15:15 | Service restored |
| 15:30 | Incident resolved |

## Root Cause Analysis

### What Happened
[Detailed technical explanation of the failure]

### Why It Happened
[Use 5 Whys or similar technique]

1. **Why did the service fail?**
   - Database connections were exhausted

2. **Why were connections exhausted?**
   - New code didn't properly close connections

3. **Why wasn't this caught in testing?**
   - Load tests don't run long enough to exhaust pool

4. **Why don't load tests run longer?**
   - Time constraints in CI pipeline

5. **Why are there time constraints?**
   - Pipeline optimization prioritized speed over thoroughness

### Contributing Factors
- [ ] Recent code change
- [ ] Configuration change
- [ ] Infrastructure change
- [ ] External dependency
- [ ] Capacity/scaling
- [ ] Monitoring gap

## What Went Well
- Alert fired within 5 minutes of issue starting
- On-call responded quickly
- Rollback procedure worked as expected
- Communication was clear and timely

## What Went Poorly
- Root cause took 25 minutes to identify
- No runbook for this specific scenario
- Staging environment didn't reproduce the issue

## Action Items

| Priority | Action | Owner | Due Date | Status |
|----------|--------|-------|----------|--------|
| P0 | Add connection pool monitoring | @alice | 2024-01-20 | Open |
| P1 | Extend load test duration | @bob | 2024-01-25 | Open |
| P1 | Create runbook for DB connection issues | @carol | 2024-01-22 | Open |
| P2 | Add connection leak detection | @dave | 2024-02-01 | Open |

## Lessons Learned
1. Connection pool exhaustion can happen gradually and be hard to detect
2. Staging environment needs to better mirror production load patterns
3. Runbooks should cover database-related failure modes

## Supporting Information
- [Link to incident Slack channel]
- [Link to relevant dashboards]
- [Link to deployment logs]
- [Link to related PRs]
```

### 5 Whys Analysis

```yaml
# 5 Whys Template
five_whys:
  incident: "API returned 500 errors for 30 minutes"
  
  analysis:
    - level: 1
      question: "Why did the API return 500 errors?"
      answer: "The database connection pool was exhausted"
      
    - level: 2
      question: "Why was the connection pool exhausted?"
      answer: "Connections were not being returned to the pool"
      
    - level: 3
      question: "Why weren't connections returned?"
      answer: "Error handling code didn't close connections on exception"
      
    - level: 4
      question: "Why didn't we catch this in code review?"
      answer: "No automated check for connection handling patterns"
      
    - level: 5
      question: "Why don't we have automated checks?"
      answer: "Haven't prioritized static analysis tooling"
  
  root_cause: |
    Lack of automated code analysis for resource management patterns
    allowed a connection leak to be introduced.
  
  systemic_fixes:
    - Add static analysis rules for connection handling
    - Implement connection pool monitoring and alerting
    - Add integration tests for connection lifecycle
```

### Postmortem Review Meeting

```yaml
# Postmortem meeting agenda
meeting_agenda:
  duration: 60 minutes
  
  sections:
    - name: "Introduction"
      duration: 5 min
      content:
        - Meeting purpose and ground rules
        - Reminder of blameless culture
        
    - name: "Timeline Review"
      duration: 15 min
      content:
        - Walk through incident timeline
        - Clarify any gaps or questions
        - Add missing details
        
    - name: "Root Cause Discussion"
      duration: 15 min
      content:
        - Review 5 Whys analysis
        - Discuss contributing factors
        - Identify systemic issues
        
    - name: "Action Items"
      duration: 15 min
      content:
        - Review proposed actions
        - Assign owners and due dates
        - Prioritize items
        
    - name: "Lessons Learned"
      duration: 10 min
      content:
        - What can we share with other teams?
        - What processes need updating?
        - What went well that we should continue?
```

---

## Building a Learning Culture

### Incident Metrics

```yaml
# Incident metrics to track
metrics:
  volume:
    - Total incidents per month
    - Incidents by severity
    - Incidents by service
    
  response:
    - Mean Time to Detect (MTTD)
    - Mean Time to Acknowledge (MTTA)
    - Mean Time to Resolve (MTTR)
    
  quality:
    - Postmortem completion rate
    - Action item completion rate
    - Repeat incidents (same root cause)
    
  learning:
    - Runbooks created/updated
    - Alerts improved
    - Automation implemented
```

### Sharing Learnings

```yaml
# Knowledge sharing practices
sharing_practices:
  weekly_review:
    frequency: Weekly
    audience: Engineering team
    content:
      - Notable incidents
      - Key learnings
      - Action item progress
      
  monthly_report:
    frequency: Monthly
    audience: Leadership
    content:
      - Incident trends
      - SLO performance
      - Reliability improvements
      
  postmortem_library:
    location: Internal wiki
    organization:
      - By service
      - By failure mode
      - By root cause category
    searchable: true
    
  incident_retrospective:
    frequency: Quarterly
    content:
      - Pattern analysis
      - Systemic improvements
      - Process updates
```

### Continuous Improvement

```
┌─────────────────────────────────────────────────────────────┐
│              Continuous Improvement Cycle                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│         ┌─────────────┐                                     │
│         │   Incident  │                                     │
│         └──────┬──────┘                                     │
│                │                                            │
│                ▼                                            │
│         ┌─────────────┐                                     │
│         │  Postmortem │                                     │
│         └──────┬──────┘                                     │
│                │                                            │
│                ▼                                            │
│         ┌─────────────┐                                     │
│         │   Actions   │                                     │
│         └──────┬──────┘                                     │
│                │                                            │
│                ▼                                            │
│         ┌─────────────┐                                     │
│         │   Improve   │──────┐                              │
│         └─────────────┘      │                              │
│                              │                              │
│    ┌─────────────────────────┘                              │
│    │                                                        │
│    ▼                                                        │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ • Better monitoring    • Improved runbooks            │ │
│  │ • Automated remediation • Enhanced testing            │ │
│  │ • Process improvements  • Knowledge sharing           │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Summary

### Key Takeaways

1. **Incident management** is a structured process for handling service disruptions
2. **On-call** should be sustainable, effective, and supportive
3. **Runbooks** provide actionable guidance during incidents
4. **Blameless postmortems** focus on learning, not blame
5. **Continuous improvement** turns incidents into opportunities

### Best Practices Checklist

- [ ] Clear severity definitions
- [ ] Defined incident roles
- [ ] Sustainable on-call rotation
- [ ] Actionable alerts with runbooks
- [ ] Blameless postmortem culture
- [ ] Action item tracking
- [ ] Regular knowledge sharing
- [ ] Metrics-driven improvement

### Next Steps

1. Complete the SLO dashboard lab
2. Practice chaos engineering
3. Conduct a mock incident exercise
4. Review and update existing runbooks
