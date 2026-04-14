---
name: Alert Rules & Escalation
description: Alert definitions, thresholds, and escalation procedures
type: operations
created: 2026-04-12
---

# Alert Rules & Escalation Procedures

**Purpose:** Define when alerts trigger and how they escalate through the team.

---

## Alert Severity Levels

### CRITICAL 🔴
- Immediate escalation to all team + coordinator
- User notification required
- <5 minute response time expected
- Examples: Trading system down, data corruption, security breach

### HIGH 🟠
- Alert incident manager + assigned specialist  
- Team-level response
- <15 minute response time expected
- Examples: Single service crash, deployment failure, config drift

### MEDIUM 🟡
- Log to incident tracker
- Include in next briefing
- Specialist review within 1 hour
- Examples: Resource warnings, credential rotation due

### LOW 🟢
- Log for trend analysis
- Include in daily briefing
- No immediate action needed
- Examples: Forecasts, optimization suggestions

---

## Alert Rules by Category

### INFRASTRUCTURE ALERTS

#### A1: Service Crash
```
Trigger: Service health check fails 3 times in a row (>2 min)
Severity: CRITICAL (if trading) / HIGH (if supporting)
Action: 
  1. Alert Incident Manager + Infrastructure Engineer
  2. Check restart logs
  3. If restart fails: Escalate to user
Escalation: If not recovered within 5 min
```

#### A2: Service Not Responding
```
Trigger: API endpoint returns 5xx or timeout >3 times in 10 min
Severity: HIGH
Action:
  1. Alert Infrastructure Engineer
  2. Check service logs
  3. Attempt graceful restart if logs indicate issue
Escalation: If manual restart required
```

#### A3: Deployment Failure
```
Trigger: Deployment exits with non-zero code
Severity: HIGH
Action:
  1. Alert Infrastructure Engineer
  2. Check deployment logs
  3. Automatic rollback if configured
  4. Block further deployments
Escalation: After 5 min if not resolved
```

#### A4: High Container Restart Rate
```
Trigger: Service restarts >1 time per week (unplanned)
Severity: MEDIUM
Action:
  1. Add to incident log
  2. Infrastructure Engineer investigates root cause
  3. Include in briefing
Escalation: If frequency increases to >1 per day
```

---

### DATA INTEGRITY ALERTS

#### D1: Backup Failed
```
Trigger: Backup job completes with error or fails verification
Severity: CRITICAL
Action:
  1. Alert Data Integrity Specialist immediately
  2. Check logs for cause
  3. Attempt manual backup if automic recovery fails
  4. Escalate to user if unresolved within 10 min
Escalation: Yes, if unresolved in 10 min
Notification: "Backup failed - recovery in progress"
```

#### D2: Replication Lag >5 minutes
```
Trigger: Replica behind primary by >5 minutes
Severity: HIGH
Action:
  1. Alert Data Integrity Specialist
  2. Check replication logs
  3. Investigate network/database issues
Escalation: If lag increases to >15 minutes
```

#### D3: Data Corruption Detected
```
Trigger: Checksum mismatch or integrity violation
Severity: CRITICAL
Action:
  1. IMMEDIATE escalation to all team
  2. Data Integrity Specialist takes command
  3. Stop affected service
  4. Initiate recovery from backup
  5. Notify user immediately
Escalation: Yes, immediately
Notification: "Data corruption detected - recovery initiated"
```

#### D4: Disk Full
```
Trigger: Disk utilization >90%
Severity: CRITICAL
Action:
  1. Alert Infrastructure Engineer + Data Integrity Specialist
  2. Archive old logs/data
  3. Stop non-critical services if needed
  4. Escalate for manual intervention
Escalation: Yes, immediately
Notification: "Disk full - urgent intervention needed"
```

---

### PERFORMANCE ALERTS

#### P1: High CPU Utilization
```
Trigger: CPU >70% for >30 minutes sustained
Severity: MEDIUM → HIGH (if trending toward 85%+)
Action:
  1. Alert Performance Monitor
  2. Identify which processes consuming CPU
  3. Check if expected (training, trading spikes)
  4. Investigate if anomalous
Escalation: If continues >1 hour, escalate to coordinator
```

#### P2: High Memory Utilization
```
Trigger: Memory >75% or approaching OOM
Severity: HIGH
Action:
  1. Alert Performance Monitor
  2. Check memory usage by process
  3. Restart high-memory services if safe
  4. Escalate if recurring
Escalation: If memory >85%, escalate immediately
```

#### P3: High Disk I/O Latency
```
Trigger: Disk I/O P95 latency >20ms for >10 minutes
Severity: MEDIUM
Action:
  1. Alert Performance Monitor
  2. Check what's generating I/O
  3. Monitor trend
Escalation: If P95 >50ms or increasing, escalate
```

#### P4: API Response Time Degradation
```
Trigger: API P95 latency >500ms for >15 minutes
Severity: MEDIUM → HIGH (if affecting trading)
Action:
  1. Alert Performance Monitor
  2. Check if correlated with other metrics
  3. Identify slow endpoints
Escalation: If P95 >2 seconds, escalate immediately
```

---

### SECURITY ALERTS

#### S1: Configuration Drift Detected
```
Trigger: Running config differs from version control
Severity: HIGH
Action:
  1. Alert Security Officer + Incident Manager
  2. Identify what changed
  3. If unauthorized: CRITICAL → escalate immediately
  4. If authorized: Document and update version control
Escalation: CRITICAL if unauthorized, resolve within 5 min
```

#### S2: Suspicious Access Pattern
```
Trigger: Failed login attempts >5 in 10 min OR off-hours access
Severity: HIGH
Action:
  1. Alert Security Officer
  2. Investigate source
  3. Check for compromise
  4. Lock account if suspicious
Escalation: If confirmed attack, escalate immediately as CRITICAL
```

#### S3: Credential Age >90 Days
```
Trigger: Any credential not rotated in 90 days
Severity: MEDIUM
Action:
  1. Alert Security Officer
  2. Schedule rotation
  3. Include in briefing
Escalation: If credential is critical API key, escalate to HIGH
```

#### S4: Security Policy Violation
```
Trigger: Any policy violation detected (encryption, access control, etc.)
Severity: HIGH → CRITICAL depending on type
Action:
  1. Alert Security Officer
  2. Assess impact
  3. Remediate immediately
Escalation: Yes, within 5 minutes
```

---

### TRADING SYSTEM ALERTS

#### T1: Trading System Down
```
Trigger: Trading service not accepting orders for >1 minute
Severity: CRITICAL
Action:
  1. IMMEDIATE: Alert all team members
  2. Trading Monitor + Infrastructure Engineer + Coordinator
  3. Attempt to restore
  4. Notify user if >5 min
Escalation: Yes, critical path
Notification: "Trading system offline - team investigating"
```

#### T2: Risk Limit Violation
```
Trigger: RiskGate triggers: position size or notional limit exceeded
Severity: CRITICAL (if actual violation) / HIGH (if gate activation)
Action:
  1. IMMEDIATE escalation
  2. Trading Monitor investigates
  3. Risk limit enforced (positions closed if exceeded)
  4. Root cause analysis
Escalation: Yes, trading system critical
Notification: "Risk limit triggered - positions protected"
```

#### T3: P&L Anomaly
```
Trigger: Daily P&L deviation >50% from expected OR unexplained gap >$500
Severity: CRITICAL
Action:
  1. Alert Trading Monitor + Incident Manager
  2. Investigate trades and fills
  3. Verify market data
  4. Check for logic errors
Escalation: Yes, if root cause unclear, escalate within 5 min
```

#### T4: Trade Fill Failure
```
Trigger: Fill rate <90% sustained for >1 hour
Severity: HIGH
Action:
  1. Alert Trading Monitor
  2. Check order logs
  3. Check market connectivity
  4. Investigate exchange-side issues
Escalation: If market connectivity lost, escalate immediately
```

#### T5: Market Connectivity Lost
```
Trigger: Kraken API or data feed unavailable for >30 seconds
Severity: CRITICAL
Action:
  1. IMMEDIATE alert to all team
  2. Trading Monitor confirms loss
  3. Check network connectivity
  4. Attempt reconnect
  5. If >2 min disconnected: halt trading
Escalation: Yes, immediately
Notification: "Market connection lost - trading halted for safety"
```

---

### OPERATIONS ALERTS

#### O1: Briefing Not Completed on Time
```
Trigger: Daily briefing not complete by 06:35 UTC
Severity: MEDIUM
Action:
  1. Coordinator checks which specialists are missing
  2. Resend data collection request
  3. Document delay
Escalation: If specialist completely unreachable, escalate as HIGH
```

#### O2: Critical Incident Not Resolved in 5 Minutes
```
Trigger: Any CRITICAL alert remains open after 5 minutes
Severity: CRITICAL (escalation action)
Action:
  1. Escalate to user with current status
  2. Provide ETA to resolution
  3. Request manual intervention if needed
Escalation: Yes, automatic after 5 min
Notification: "Critical incident ongoing - manual intervention may be needed"
```

#### O3: Multiple Alerts Simultaneously
```
Trigger: 3+ alerts triggered within 5 minutes
Severity: HIGH (may indicate cascade failure)
Action:
  1. Coordinator takes incident command
  2. All specialists focus on root cause
  3. Identify if one failure triggered others
Escalation: Yes, flag as potential cascade
```

---

## Escalation Procedures

### CRITICAL Alert Escalation
```
CRITICAL Alert Triggered
  ↓
Immediate Actions (Incident Manager):
  1. Notify all 6 team members in parallel (0-30 sec)
  2. Route to appropriate specialist (0-1 min)
  3. Activate incident command (Coordinator takes charge)
  ↓
Team Response (0-5 min):
  1. All specialists focus on resolution
  2. Coordinate efforts through Coordinator
  3. Report status updates every 2 minutes
  ↓
If Not Resolved by 5 Minutes:
  1. Escalate to user with:
     - What happened
     - Team's current action
     - ETA to resolution
     - What user should do
  ↓
Continue Response:
  1. Every 5 minutes: status update to user
  2. Continue until resolved
  3. Post-incident review after resolution
```

### HIGH Alert Escalation
```
HIGH Alert Triggered
  ↓
Alert Specialist (0-5 min):
  - Incident Manager + Assigned Specialist
  - Other specialists on standby
  ↓
Investigation (5-15 min):
  - Specialist investigates root cause
  - Coordinator monitors progress
  ↓
If Not Resolved by 15 Minutes:
  - Escalate to CRITICAL
  - Other specialists may join
  - Possible user notification
```

### MEDIUM Alert Escalation
```
MEDIUM Alert Triggered
  ↓
Log to Incident Tracker
  ↓
Alert Specialist:
  - Include in next routine task
  - Investigate when convenient
  ↓
Include in Next Briefing:
  - Report status and resolution (if any)
  - Track trends
```

---

## Alert Routing Rules

```
IF service == "crypto-league-v2":
  PRIMARY: Trading Monitor
  SUPPORT: Infrastructure Engineer, Incident Manager
  ESCALATION: All team + Coordinator

ELIF data_integrity == true:
  PRIMARY: Data Integrity Specialist
  SUPPORT: Infrastructure Engineer
  ESCALATION: All team if unresolved >10 min

ELIF security == true:
  PRIMARY: Security Officer
  SUPPORT: All team (for critical)
  ESCALATION: Immediate if compromise suspected

ELIF performance == true:
  PRIMARY: Performance Monitor
  SUPPORT: Infrastructure Engineer
  ESCALATION: Coordinator if >1 hour unresolved

ELSE infrastructure == true:
  PRIMARY: Infrastructure Engineer
  SUPPORT: Incident Manager
  ESCALATION: All team if service critical
```

---

## Implementation

### Prometheus Alert Rules (Example)
```yaml
groups:
- name: critical_alerts
  rules:
  
  # Service Down
  - alert: ServiceDown
    expr: up{job="trading"} == 0
    for: 2m
    severity: critical
    
  # High CPU
  - alert: HighCPU
    expr: rate(cpu[5m]) > 0.7
    for: 30m
    severity: medium
    
  # Disk Full
  - alert: DiskFull
    expr: disk_free / disk_total < 0.1
    severity: critical
```

### Alert Aggregation & Routing
```yaml
alerting:
  routes:
  
  - match:
      severity: critical
    receiver: all_team_critical
    repeat_interval: 5m
    
  - match:
      severity: high
    receiver: incident_manager
    repeat_interval: 15m
    
  - match:
      severity: medium
    receiver: briefing_log
    repeat_interval: 1h
```

---

## Related Documentation

- **Team Structure:** `team-structure.md` (team responsibilities)
- **KPI Framework:** `team-kpis.md` (alert thresholds defined here)
- **Operations Coordinator:** `operations-coordinator.md` (escalation management)
- **Incident Log:** `incident-log.md` (historical tracking)

---

**These alert rules ensure the team responds appropriately to all system conditions.**
