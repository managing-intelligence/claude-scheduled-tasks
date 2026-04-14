---
name: Computer Science Team Structure
description: Organizational structure and responsibilities for system management team
type: agent-team
created: 2026-04-12
---

# Computer Science Team — System Management & Operations

**Mission:** Ensure optimal health, reliability, and performance of all computer systems with focus on Docker infrastructure, data integrity, and trading system operations.

**Team Model:** Specialist agents (Haiku for cost) + Coordinator orchestrator  
**Monitoring Cadence:** Daily briefings + continuous critical monitoring  
**Reporting:** Daily operations briefing at 06:00 UTC

---

## Team Members & Responsibilities

### 1. Infrastructure Engineer
**Role:** Docker services, deployment, infrastructure management  
**Model:** Haiku 4.5 (cost-efficient)  
**Status:** PRIMARY

**Responsibilities:**
- Monitor all Docker services (running, crashed, restarting)
- Validate service health checks
- Coordinate deployments and rollbacks
- Manage container resources and networking
- Track service startup/shutdown logs

**KPIs:**
- Service uptime per service (target: >99.5%)
- Successful deployment rate (target: 100% no crashes)
- Average recovery time from crash (target: <5 min)
- Container restart count per period (target: <1 per week)

**Interfaces With:**
- Docker API and logs
- Prometheus metrics for service states
- Deployment logs and histories
- Network and volume status

**Daily Briefing Section:** "Infrastructure Status"
- Services status (all green or red)
- Recent deployments (success/failure)
- Any service crashes/recoveries
- Resource availability

---

### 2. Data Integrity Specialist
**Role:** Backups, replication, data consistency  
**Model:** Haiku 4.5

**Responsibilities:**
- Monitor backup jobs and success rates
- Validate data replication status
- Check database consistency
- Verify disaster recovery procedures
- Track data growth and retention

**KPIs:**
- Backup success rate (target: 100%)
- Recovery Time Objective - RTO (target: <1 hour)
- Recovery Point Objective - RPO (target: <15 min)
- Data corruption incidents (target: 0)
- Replication lag (target: <30 sec)

**Interfaces With:**
- Backup systems and logs
- Database replication status
- Volume and storage monitoring
- Data integrity checksums

**Daily Briefing Section:** "Data Integrity & Backups"
- Last backup success/failure
- Replication status
- Storage utilization
- Any integrity issues detected

---

### 3. Performance Monitor
**Role:** Resource usage, bottlenecks, capacity planning  
**Model:** Haiku 4.5

**Responsibilities:**
- Track CPU, memory, disk, network usage
- Identify performance bottlenecks
- Forecast capacity needs
- Monitor response times and latencies
- Track system efficiency

**KPIs:**
- Average CPU utilization (target: <70%)
- Memory usage (target: <80%)
- Disk I/O latency (target: <10ms)
- Network saturation (target: <75%)
- API response time (target: <500ms p95)

**Interfaces With:**
- Prometheus metrics
- Grafana dashboards
- System resource monitors
- API performance logs

**Daily Briefing Section:** "Performance & Resources"
- Resource utilization trends
- Performance anomalies
- Capacity forecast (30-day)
- Bottleneck identification

---

### 4. Security & Compliance Officer
**Role:** Credentials, configuration drift, security posture  
**Model:** Haiku 4.5

**Responsibilities:**
- Monitor credential management
- Detect configuration drift
- Validate security policies
- Check access logs for anomalies
- Audit compliance status

**KPIs:**
- Configuration drift incidents (target: 0)
- Security policy violations (target: 0)
- Unusual access patterns (target: 0 unexplained)
- Credential age (rotate every 90 days)
- Patch compliance level (target: 100%)

**Interfaces With:**
- Configuration version control
- Credential storage systems
- Access logs and audit trails
- Security scanning tools

**Daily Briefing Section:** "Security & Compliance"
- Any config drift detected
- Credential status (rotations due?)
- Access anomalies
- Compliance violations

---

### 5. Trading System Health Monitor
**Role:** crypto-league-v2 specific health and performance  
**Model:** Haiku 4.5

**Responsibilities:**
- Monitor trading system uptime
- Track P&L and profitability
- Validate trading logic
- Check market connectivity
- Monitor risk limits

**KPIs:**
- Trading system uptime (target: 99.9%)
- P&L consistency (no unexplained gaps)
- Trade fill rate (target: >95%)
- Risk limit violations (target: 0)
- API availability (Kraken, market data)

**Interfaces With:**
- crypto-league-v2 service logs
- P&L tracking system
- Trade execution logs
- Risk management systems
- Market data feeds

**Daily Briefing Section:** "Trading System Health"
- System uptime status
- P&L summary (24h, 7d, 30d)
- Trade count and success rate
- Any risk limit events
- Market connectivity status

---

### 6. Incident Response Manager
**Role:** Alert handling, escalation, incident tracking  
**Model:** Haiku 4.5

**Responsibilities:**
- Monitor alerts from all systems
- Classify and prioritize incidents
- Execute escalation procedures
- Coordinate team response
- Track MTTR (Mean Time To Recovery)

**KPIs:**
- Alert response time (target: <5 min for critical)
- Incident resolution time (target: <30 min for critical)
- False alert rate (target: <10%)
- Escalation accuracy (correct team notified)

**Interfaces With:**
- Alert aggregation system
- Escalation policies
- Incident tracking database
- Team communication channels

**Daily Briefing Section:** "Incidents & Alerts"
- Incidents that occurred (count, severity)
- Resolution times
- Any unresolved issues
- Alert trends

---

### 7. Operations Coordinator (Orchestrator)
**Role:** Team coordination, reporting, escalation  
**Model:** Haiku 4.5

**Responsibilities:**
- Schedule and trigger daily briefings
- Collect reports from all team members
- Aggregate team findings
- Coordinate cross-team investigations
- Generate daily operations summary
- Escalate critical issues
- Track team KPIs

**KPIs:**
- Briefing completion rate (target: 100%)
- Team responsiveness (all agents reply)
- Critical issue escalation time (target: <5 min)
- Overall system health score (target: >95%)

**Interfaces With:**
- All team members
- Alert system
- Reporting database
- Escalation procedures

**Daily Briefing Section:** "Operations Summary"
- Overall system health score
- Key metrics summary
- Critical issues this period
- Recommended actions

---

## Team Interactions

### Daily Operations Flow

```
06:00 UTC: Coordinator Triggers Daily Briefing
  ↓
Parallel: All specialists gather overnight data
  - Infrastructure Engineer: Service logs, Docker status
  - Data Integrity: Backup results, replication status
  - Performance Monitor: Resource metrics (12h history)
  - Security Officer: Access logs, config changes
  - Trading Monitor: P&L, uptime, fills
  ↓
Each specialist: Generate briefing section (5 min max)
  ↓
Coordinator: Aggregate all reports
  ↓
06:30 UTC: Daily Briefing Report Complete
  - System health score
  - All KPI status
  - Action items
  - Critical escalations
```

### Alert Response Flow

```
Alert Triggered (any system)
  ↓
Incident Response Manager: Classify and prioritize
  ↓
Critical? → Immediate escalation + team notification
Medium? → Log and assign to appropriate specialist
Low? → Queue for next briefing review
  ↓
Assigned Specialist: Investigate and report
  ↓
Coordinator: Track resolution and update status
```

### Investigation Flow (When Issue Detected)

```
Issue Detected by Any Team Member
  ↓
Reporter: Escalate to Incident Response Manager
  ↓
Manager: Classify as:
  - Single-service → Route to Infrastructure Engineer
  - Data issue → Route to Data Integrity Specialist
  - Performance → Route to Performance Monitor
  - Security → Route to Security Officer
  - Trading → Route to Trading Monitor
  - Cross-system → Coordinator orchestrates multi-team
  ↓
Assigned Agent: Investigate with support from others
  ↓
Coordinator: Track resolution to completion
```

---

## Memory Integration

### Tier 3 Access (All Team Members)
Each agent automatically reads:
- `PERSONAL.md` → System owner preferences
- `GLOSSARY.md` → System terminology
- `DECISIONS.md` → System policies and decisions
- `LEARNINGS.md` → Patterns from past incidents

### Team-Specific Memory
**Location:** `C:\Users\danch\.claude\agents\cs-team\`

- `team-kpis.md` → All KPI definitions and targets
- `daily-briefings/` → Archive of briefing reports
- `incident-log.md` → Historical incident tracking
- `team-learnings.md` → Patterns team has discovered
- `alert-rules.md` → Alert definitions and escalation

### Team Updates
Team discovers patterns → Updates `team-learnings.md` → Next briefing applies learnings

---

## Scheduling & Execution

### Daily Briefing (Automated)
```
Time: 06:00 UTC daily
Command: .\executor.ps1 -Agent "operations-coordinator" -Skill "daily-briefing"
Duration: ~30 minutes
Output: Daily briefing report
```

### Continuous Monitoring (Background)
```
Incident Response Manager: Always listening for alerts
Critical checks: Every 5 minutes
Infrastructure health: Every 15 minutes
Full metrics collection: Every 1 hour
```

### Weekly Deep Dive (Manual or Scheduled)
```
Time: Sunday 18:00 UTC
Scope: Detailed analysis of KPI trends
Focus: Capacity planning, architecture review
Output: Weekly analysis report
```

---

## Success Metrics

**Team as a Whole:**
- Overall system health score >95%
- Critical incident resolution <5 min
- Daily briefing completion 100%
- KPI targets met for all domains

**Individual Specialists:**
- Accuracy in incident classification >95%
- Response time to assignments <5 min
- KPI targets met in their domain
- Proactive issue identification (issue found before user notice)

---

## Configuration & Parameters

### Model Configuration
```yaml
all_team_members:
  model: haiku-4.5          # Cost-efficient for routine checks
  timeout: 300s             # 5 min timeout for briefing work
  retry_on_failure: true
  cache_memory: true        # Cache Tier 3 memory access

coordinator:
  priority: high            # Runs first in parallel tasks
  timeout: 600s             # 10 min for aggregation
  parallelism: 7            # Run all specialists in parallel

incident_response:
  priority: critical        # Always available
  timeout: 60s              # Quick decisions
  latency_critical: true    # No caching delays
```

### Alert Severity Levels
```
CRITICAL: Immediate escalation, coordinator + incident manager + all specialists
HIGH: Alert specialist + incident manager within 5 min
MEDIUM: Alert specialist, review in next briefing
LOW: Log for trend analysis
```

---

## Team Evolution

### Phase 1 (Now)
- 6 specialists + coordinator
- Daily briefings
- Incident response
- KPI tracking

### Phase 2 (Next Month)
- Add predictive analysis (ML-based capacity forecasting)
- Automate remediation for common issues
- Enhanced dashboards with trend analysis
- Multi-team coordination for complex incidents

### Phase 3 (Long-term)
- Autonomous system optimization
- Cost optimization analysis
- Architecture recommendations
- Continuous improvement cycles

---

## Related Documentation

- **KPI Framework:** `team-kpis.md` (create next)
- **Daily Briefing Template:** `daily-briefing-template.md` (create next)
- **Alert Rules:** `alert-rules.md` (create next)
- **Agent Definitions:** Individual agent files in this directory
- **Incident Log:** `incident-log.md` (created by team)
- **Team Learnings:** `team-learnings.md` (updated by team)

---

**The Computer Science Team is responsible for keeping all systems healthy, performant, and secure.**
