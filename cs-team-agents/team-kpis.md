---
name: Computer Science Team KPIs
description: Complete KPI framework, definitions, and measurement methodology
type: metrics
created: 2026-04-12
---

# Computer Science Team — KPI Framework

**Purpose:** Quantify system health and team effectiveness through objective metrics.

---

## KPI Categories

### 1. INFRASTRUCTURE & RELIABILITY

#### 1.1 Service Uptime
**Definition:** Percentage of time each Docker service is available and responding to health checks.

**Calculation:**
```
Uptime % = (Total Time - Downtime) / Total Time × 100

Where:
- Total Time = 24 hours (or period measured)
- Downtime = Time service was unreachable or failed health check
```

**Measurement:**
- Tool: Docker health check API + Prometheus metrics
- Frequency: Check every 5 minutes
- Alert Thresholds:
  - WARNING: <99% uptime (≥14 min downtime per day)
  - CRITICAL: <95% uptime (>72 min downtime per day)

**Target:** >99.5% (≤7 min downtime per day)

**Services Tracked:**
- crypto-league-v2 (trading)
- control-plane (orchestration)
- trainer (RL engine)
- live-trading (order execution)
- Each supporting service (Redis, Prometheus, Grafana, etc.)

---

#### 1.2 Service Recovery Time (MTTR)
**Definition:** Mean Time To Recovery - average time from crash/failure to service restoration.

**Calculation:**
```
MTTR = Sum of all recovery times / Number of incidents

Example:
- Incident 1: 3 min recovery
- Incident 2: 5 min recovery
- Incident 3: 2 min recovery
- MTTR = (3 + 5 + 2) / 3 = 3.3 min
```

**Measurement:**
- Tool: Docker restart logs, Prometheus event data
- Frequency: Calculated daily
- Alert Thresholds:
  - WARNING: >5 min MTTR
  - CRITICAL: >15 min MTTR

**Target:** <3 minutes average

---

#### 1.3 Deployment Success Rate
**Definition:** Percentage of deployments that complete without rolling back or causing crashes.

**Calculation:**
```
Success Rate = Successful Deployments / Total Deployments × 100

Where:
- Successful = Deployed, services healthy within 5 min, no rollback
- Failed = Rolled back OR caused service crashes
```

**Measurement:**
- Tool: Docker deployment logs, service health logs
- Frequency: Tracked per deployment
- Alert Thresholds:
  - WARNING: <95% success rate
  - CRITICAL: <90% success rate

**Target:** 100% success rate (or 99%+ after 1000+ deployments)

---

#### 1.4 Crash Frequency
**Definition:** Number of unplanned container restarts per service per week.

**Calculation:**
```
Crash Frequency = Number of unplanned restarts per week

Unplanned = Service crashed/killed (excludes graceful restarts)
```

**Measurement:**
- Tool: Docker restart event logs
- Frequency: Counted daily, reported weekly
- Alert Thresholds:
  - WARNING: >1 crash per week
  - CRITICAL: >2 crashes per week

**Target:** <1 crash per week (goal: 0)

---

### 2. DATA INTEGRITY & BACKUP

#### 2.1 Backup Success Rate
**Definition:** Percentage of scheduled backups that complete successfully without errors.

**Calculation:**
```
Success Rate = Successful Backups / Scheduled Backups × 100

Where:
- Successful = Completed, verified, stored successfully
- Failed = Incomplete, verification failed, or storage failed
```

**Measurement:**
- Tool: Backup logs, verification checksums
- Frequency: Tracked per backup job
- Alert Thresholds:
  - WARNING: <95% success rate
  - CRITICAL: <90% success rate

**Target:** 100% success rate

**Backup Categories Tracked:**
- Database snapshots
- Volume/data snapshots
- Configuration backups
- Log archives

---

#### 2.2 Recovery Time Objective (RTO)
**Definition:** Maximum acceptable time to recover from data loss to running state.

**Calculation:**
```
RTO = Time from failure to full service recovery

Measured: How long does recovery take?
Target: How long can we tolerate?
```

**Measurement:**
- Tool: Disaster recovery test results
- Frequency: Tested monthly, reported in briefing
- Alert Thresholds:
  - WARNING: RTO >1 hour
  - CRITICAL: RTO >4 hours

**Target:** <1 hour RTO

---

#### 2.3 Recovery Point Objective (RPO)
**Definition:** Maximum acceptable data loss in case of disaster.

**Calculation:**
```
RPO = Time between backups

More frequent backups = Smaller RPO = Less data loss possible

Example:
- Hourly backups = 1 hour RPO
- Backup every 15 min = 15 min RPO
```

**Measurement:**
- Tool: Backup frequency configuration + gap detection
- Frequency: Validated daily
- Alert Thresholds:
  - WARNING: Any missed backup window
  - CRITICAL: >1 hour since last backup

**Target:** <15 minutes RPO

---

#### 2.4 Data Corruption Incidents
**Definition:** Number of detected data corruption events.

**Calculation:**
```
Corruption Incidents = Count of detected corruptions

Detection methods:
- Checksum mismatches
- Integrity constraint violations
- Replication inconsistencies
- Backup verification failures
```

**Measurement:**
- Tool: Checksum verification, database integrity checks, replication monitoring
- Frequency: Continuous, alerted immediately
- Alert Thresholds:
  - WARNING: Any incident detected
  - CRITICAL: Multiple incidents in short period

**Target:** 0 incidents

---

#### 2.5 Replication Lag
**Definition:** Maximum delay in data replication across systems.

**Calculation:**
```
Replication Lag = Time(latest in primary) - Time(latest in replica)

Example:
- Primary has data from 14:30:45
- Replica has data from 14:30:20
- Lag = 25 seconds
```

**Measurement:**
- Tool: Replication monitoring, timestamp tracking
- Frequency: Continuous monitoring, sampled every 30 seconds
- Alert Thresholds:
  - WARNING: >1 minute lag
  - CRITICAL: >5 minute lag

**Target:** <30 seconds replication lag

---

### 3. PERFORMANCE & RESOURCES

#### 3.1 CPU Utilization
**Definition:** Average CPU usage as percentage of available capacity.

**Calculation:**
```
CPU % = (CPU Used / CPU Available) × 100

Measured over period:
- Last 24 hours: Daily average
- Last 7 days: Weekly average
- Last 30 days: Monthly average
```

**Measurement:**
- Tool: Prometheus `node_cpu_seconds_total`, Docker stats
- Frequency: Sampled every 1 minute, aggregated hourly
- Alert Thresholds:
  - WARNING: >70% sustained for >30 min
  - CRITICAL: >85% sustained for >15 min

**Target:** <70% average utilization (headroom for spikes)

---

#### 3.2 Memory Utilization
**Definition:** Memory usage as percentage of available capacity.

**Calculation:**
```
Memory % = (Memory Used / Memory Available) × 100

Includes:
- Container memory
- System cache
- Buffers
```

**Measurement:**
- Tool: Prometheus `node_memory_*`, Docker stats
- Frequency: Sampled every 1 minute, aggregated hourly
- Alert Thresholds:
  - WARNING: >75% utilization
  - CRITICAL: >85% utilization (risk of OOM)

**Target:** <75% average utilization

---

#### 3.3 Disk Utilization
**Definition:** Disk usage as percentage of total capacity.

**Calculation:**
```
Disk % = (Disk Used / Disk Total) × 100

Tracked per volume:
- Root/system
- Docker data volumes
- Database volumes
- Backup volumes
```

**Measurement:**
- Tool: Prometheus `node_filesystem_*`, `df` commands
- Frequency: Sampled every 1 hour
- Alert Thresholds:
  - WARNING: >75% capacity
  - CRITICAL: >90% capacity (risk of failure)

**Target:** <75% utilization

---

#### 3.4 Disk I/O Latency
**Definition:** Time required to complete disk read/write operations.

**Calculation:**
```
Latency = Time from request to completion

Percentiles reported:
- P50 (median)
- P95 (95% of requests faster than this)
- P99 (99% of requests faster than this)
```

**Measurement:**
- Tool: Prometheus `node_disk_io_time_seconds_total`
- Frequency: Aggregated every 5 minutes
- Alert Thresholds:
  - WARNING: P95 latency >20ms
  - CRITICAL: P95 latency >50ms

**Target:** P95 latency <10ms

---

#### 3.5 Network Saturation
**Definition:** Network bandwidth usage as percentage of available capacity.

**Calculation:**
```
Saturation % = (Bandwidth Used / Bandwidth Available) × 100

Measured per interface:
- Inbound traffic
- Outbound traffic
- Aggregate per service
```

**Measurement:**
- Tool: Prometheus `node_network_*`, Docker network stats
- Frequency: Sampled every 1 minute
- Alert Thresholds:
  - WARNING: >60% sustained for >5 min
  - CRITICAL: >80% sustained for >2 min

**Target:** <75% average utilization

---

#### 3.6 API Response Time
**Definition:** Time from request receipt to response delivery.

**Calculation:**
```
Response Time = End Time - Start Time

Percentiles reported:
- P50 (median)
- P95 (95% of requests)
- P99 (99% of requests)
```

**Measurement:**
- Tool: Application logs, request/response timestamps
- Frequency: Aggregated every 5 minutes
- Alert Thresholds:
  - WARNING: P95 >500ms
  - CRITICAL: P95 >2000ms

**Target:** P95 <500ms, P99 <1000ms

---

### 4. SECURITY & COMPLIANCE

#### 4.1 Configuration Drift
**Definition:** Number of unauthorized changes to configuration from version control.

**Calculation:**
```
Drift Incidents = Count of detected unauthorized changes

Detection:
- Compare running config to source control
- Check for manual modifications
- Verify container images match expected versions
```

**Measurement:**
- Tool: Configuration comparison, container image audits
- Frequency: Daily scan at 07:00 UTC
- Alert Thresholds:
  - WARNING: Any drift detected
  - CRITICAL: Drift in critical services

**Target:** 0 drift incidents

---

#### 4.2 Security Policy Violations
**Definition:** Number of detected violations of security policies.

**Calculation:**
```
Violations = Count of policy breaches

Policies checked:
- Access controls
- Encryption requirements
- Credential usage
- Network policies
```

**Measurement:**
- Tool: Security scanning tools, access log analysis
- Frequency: Continuous monitoring, reviewed daily
- Alert Thresholds:
  - WARNING: Any minor violation
  - CRITICAL: Any major violation or compromise

**Target:** 0 violations

---

#### 4.3 Credential Age
**Definition:** Days since last rotation of critical credentials.

**Calculation:**
```
Age = Today - Last Rotation Date

Tracked for:
- API keys (Kraken, OpenAI, etc.)
- Database passwords
- SSH keys
- Certificates
```

**Measurement:**
- Tool: Credential metadata tracking
- Frequency: Daily check
- Alert Thresholds:
  - WARNING: >60 days old
  - CRITICAL: >90 days old (policy violation)

**Target:** Rotate all credentials every 90 days max

---

#### 4.4 Patch Compliance
**Definition:** Percentage of systems with all security patches applied.

**Calculation:**
```
Compliance % = (Systems Patched / Total Systems) × 100

Where:
- Systems = Container images, base OS, dependencies
- Patched = All available security patches applied
```

**Measurement:**
- Tool: Image scanning, vulnerability databases
- Frequency: Weekly scan
- Alert Thresholds:
  - WARNING: <95% compliance
  - CRITICAL: <90% compliance

**Target:** 100% compliance

---

#### 4.5 Unusual Access Patterns
**Definition:** Login attempts or access patterns that deviate from normal.

**Calculation:**
```
Anomalies = Count of flagged unusual patterns

Detection:
- Failed login attempts
- Access from unexpected locations
- Off-hours access
- Privilege escalation attempts
```

**Measurement:**
- Tool: Access log analysis, anomaly detection
- Frequency: Real-time with daily summary
- Alert Thresholds:
  - WARNING: >5 anomalies per day
  - CRITICAL: Any confirmed security event

**Target:** 0 unexplained anomalies

---

### 5. TRADING SYSTEM SPECIFIC

#### 5.1 Trading System Uptime
**Definition:** Percentage of time trading system is live and accepting orders.

**Calculation:**
```
Uptime % = Time trading / Total time

Where:
- Trading = System accepting orders and executing
- Not trading = Maintenance, deployment, or crashes
```

**Measurement:**
- Tool: Trading system status API, order logs
- Frequency: Continuous, aggregated hourly
- Alert Thresholds:
  - WARNING: <99% uptime
  - CRITICAL: <95% uptime

**Target:** >99.5% uptime

---

#### 5.2 P&L Consistency
**Definition:** Variance in daily P&L from expected/historical range.

**Calculation:**
```
Consistency Score = 100 - (Deviation / Expected) × 100

Where:
- Deviation = |Actual P&L - Expected P&L|
- Expected = Historical average or model prediction
```

**Measurement:**
- Tool: Trading system P&L API, historical data
- Frequency: Daily, with intra-day checks every 4 hours
- Alert Thresholds:
  - WARNING: >20% deviation from expected
  - CRITICAL: >50% deviation OR negative when expected positive

**Target:** <10% deviation from expected

---

#### 5.3 Trade Fill Rate
**Definition:** Percentage of intended orders that execute successfully.

**Calculation:**
```
Fill Rate % = (Filled Orders / Submitted Orders) × 100

Where:
- Filled = Order executed at market
- Submitted = Order sent to exchange
```

**Measurement:**
- Tool: Order logs, exchange trade history
- Frequency: Aggregated hourly
- Alert Thresholds:
  - WARNING: <95% fill rate
  - CRITICAL: <90% fill rate

**Target:** >95% fill rate

---

#### 5.4 Risk Limit Violations
**Definition:** Number of times risk management limits were exceeded or triggered.

**Calculation:**
```
Violations = Count of RiskGate triggered events

Types:
- Position size exceeded
- Notional exposure exceeded
- Spread guard triggered
- Circuit breaker activated
```

**Measurement:**
- Tool: Risk management system logs
- Frequency: Real-time alerts, aggregated daily
- Alert Thresholds:
  - WARNING: >1 violation per week
  - CRITICAL: Any violation per day

**Target:** 0 violations

---

#### 5.5 Market Connectivity Status
**Definition:** Percentage of time market data feeds and order APIs are available.

**Calculation:**
```
Availability % = (Connected Time / Total Time) × 100

Tracked per:
- Kraken WebSocket (market data)
- Kraken REST API (order placement)
- Data feed aggregators
```

**Measurement:**
- Tool: Connection status monitoring, heartbeat checks
- Frequency: Continuous, aggregated hourly
- Alert Thresholds:
  - WARNING: <99% availability
  - CRITICAL: <95% availability or zero availability

**Target:** >99.5% availability

---

### 6. OPERATIONS & TEAM EFFECTIVENESS

#### 6.1 Incident Response Time
**Definition:** Time from incident detection to team notification and initial investigation start.

**Calculation:**
```
Response Time = Alert Time - Detection Time

Where:
- Detection = Metric violation first detected
- Alert Time = Team notified and responding
```

**Measurement:**
- Tool: Alert timestamps, team response logs
- Frequency: Tracked per incident
- Alert Thresholds:
  - WARNING: >5 min response time
  - CRITICAL: >15 min response time

**Target:** <5 minutes for critical incidents

---

#### 6.2 Incident Resolution Time (MTTR for Ops)
**Definition:** Time from incident detection to system restored and issue resolved.

**Calculation:**
```
Resolution Time = Resolved Time - Detection Time

Example:
- Alert: 14:32:00
- Resolved: 14:47:30
- Resolution Time: 15.5 minutes
```

**Measurement:**
- Tool: Incident tracking, system recovery logs
- Frequency: Tracked per incident, aggregated daily
- Alert Thresholds:
  - WARNING: >30 min resolution for critical
  - CRITICAL: >60 min resolution for critical

**Target:** <30 minutes for critical incidents

---

#### 6.3 Daily Briefing Completion Rate
**Definition:** Percentage of days where all team members submitted briefing reports.

**Calculation:**
```
Completion % = (Days briefing completed / Total days) × 100

Where:
- Completed = All 6 specialists reported by 06:30
```

**Measurement:**
- Tool: Briefing submission logs
- Frequency: Daily check at 06:35 UTC
- Alert Thresholds:
  - WARNING: <95% completion (1 missed per month)
  - CRITICAL: <90% completion

**Target:** 100% completion rate

---

#### 6.4 Overall System Health Score
**Definition:** Weighted aggregate of all KPI targets being met.

**Calculation:**
```
Health Score = (Weight_A × KPI_A + Weight_B × KPI_B + ... ) / 100

Where each KPI is scored:
- 100 = Target met
- 50 = Warning threshold met
- 0 = Critical threshold breached
```

**Weights:**
```
Infrastructure (30%):
  - Uptime: 15%
  - MTTR: 7.5%
  - Deployment Success: 7.5%

Data Integrity (20%):
  - Backup Success: 10%
  - Corruption Incidents: 10%

Performance (20%):
  - Resource Utilization: 10%
  - Response Times: 10%

Security (15%):
  - Configuration Drift: 5%
  - Policy Violations: 5%
  - Credentials: 5%

Trading (10%):
  - Uptime: 5%
  - Risk Violations: 5%

Operations (5%):
  - Response Time: 2.5%
  - Briefing Completion: 2.5%
```

**Measurement:**
- Tool: Aggregated KPI data
- Frequency: Calculated daily at 06:30 UTC
- Alert Thresholds:
  - WARNING: <95% health score
  - CRITICAL: <90% health score

**Target:** >95% overall health score

---

## KPI Dashboard

### Daily Report Format
```
Date: 2026-04-12
Time: 06:30 UTC

OVERALL SYSTEM HEALTH: 96.2% ✅

INFRASTRUCTURE:
  Service Uptime:         99.8% ✅ (target 99.5%)
  MTTR:                   2.4 min ✅ (target 3 min)
  Deployments:            100% ✅ (target 100%)
  Crashes:                0 this week ✅ (target 0)

DATA INTEGRITY:
  Backup Success:         100% ✅
  RTO:                    45 min ✅ (target 1 hour)
  RPO:                    12 min ✅ (target 15 min)
  Corruption:             0 ✅ (target 0)
  Replication Lag:        18 sec ✅ (target 30 sec)

PERFORMANCE:
  CPU:                    52% ⚠️ (target <70%)
  Memory:                 68% ✅ (target <75%)
  Disk:                   71% ✅ (target <75%)
  Disk I/O P95:           7ms ✅ (target <10ms)
  API Response P95:       287ms ✅ (target <500ms)

SECURITY:
  Config Drift:           0 ✅ (target 0)
  Policy Violations:      0 ✅ (target 0)
  Credential Age:         45 days ✅ (target <90 days)
  Patch Compliance:       100% ✅

TRADING SYSTEM:
  Uptime:                 99.9% ✅ (target 99.5%)
  P&L:                    +$847 ✅ (consistent)
  Fill Rate:              96.3% ✅ (target >95%)
  Risk Violations:        0 ✅
  Market Connectivity:    100% ✅

OPERATIONS:
  Response Time:          3.2 min ✅ (target <5 min)
  Critical Incidents:     0 today ✅
  Briefing Status:        Complete ✅

TRENDS:
  Most Improved:          API Response Time (was 450ms avg, now 287ms)
  Attention Needed:       CPU trending upward (42% → 52% this week)
  Capacity Alert:         Disk approaching 75%, plan expansion in 30 days

RECOMMENDATIONS:
  1. CPU trending up - Monitor trainer service performance
  2. Schedule disk expansion for next maintenance window
  3. All systems nominal - Continue current monitoring
```

---

## Reporting Schedule

- **Hourly:** Critical KPI status (automated check)
- **Daily:** Full briefing report at 06:30 UTC
- **Weekly:** Trend analysis and capacity planning
- **Monthly:** Deep dive analysis and optimization review

---

## Related Documentation

- **Alert Rules:** `alert-rules.md` (defines thresholds)
- **Team Structure:** `team-structure.md` (team KPI responsibilities)
- **Daily Briefing:** `daily-briefing-template.md`
- **Incident Log:** `incident-log.md` (historical tracking)

---

**These KPIs provide objective measurement of system health and team effectiveness.**
