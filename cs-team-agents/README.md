# Computer Science Team — System Management & Operations

**Team Purpose:** Ensure optimal health, reliability, and performance of all computer systems.

**Team Model:** 6 Specialists + 1 Coordinator (all using Haiku 4.5 for cost efficiency)  
**Monitoring:** Daily briefings at 06:00 UTC + continuous critical monitoring  
**Status:** 🟢 Ready for deployment

---

## Team Members

### Specialists (Focus Areas)

1. **Infrastructure Engineer** - Docker services, deployments, infrastructure
2. **Data Integrity Specialist** - Backups, replication, data consistency
3. **Performance Monitor** - Resources, bottlenecks, capacity planning
4. **Security & Compliance Officer** - Credentials, configuration drift, security posture
5. **Trading System Health Monitor** - crypto-league-v2 uptime, P&L, risk management
6. **Incident Response Manager** - Alert handling, escalation, incident tracking

### Leadership

7. **Operations Coordinator** - Team orchestration, daily briefings, escalation management

---

## Key Documents

- **team-structure.md** - Complete team organization and responsibilities
- **team-kpis.md** - 30+ KPIs with definitions, targets, and measurement methodology
- **operations-coordinator.md** - Daily briefing workflow, escalation procedures, sample report
- **alert-rules.md** - 20+ alert definitions with thresholds and escalation rules
- **daily-briefings/** - Archive of all daily operational briefings

---

## Quick Start

### Daily Briefing (Automated)
```bash
# Runs automatically at 06:00 UTC every day
Time: 06:00-06:30 UTC
Output: C:\Users\danch\.claude\agents\cs-team\daily-briefings\YYYY-MM-DD.md
Content: All KPI status, critical findings, recommendations
```

### Manual Team Invocation
```bash
# Run a specific specialist
claude run --skill infrastructure-engineer --input "service status check"

# Trigger daily briefing manually
.\executor.ps1 -Agent "operations-coordinator" -Skill "daily-briefing"
```

### Review Briefings
```bash
# View latest briefing
type C:\Users\danch\.claude\agents\cs-team\daily-briefings\2026-04-12.md

# View all briefings this week
ls C:\Users\danch\.claude\agents\cs-team\daily-briefings\
```

---

## Key Metrics (What We Track)

### Infrastructure (30%)
- Service uptime per service (target: 99.5%+)
- Mean Time To Recovery - MTTR (target: <3 min)
- Deployment success rate (target: 100%)
- Unplanned crash frequency (target: 0)

### Data Integrity (20%)
- Backup success rate (target: 100%)
- Recovery Time Objective - RTO (target: <1 hour)
- Recovery Point Objective - RPO (target: <15 min)
- Data corruption incidents (target: 0)

### Performance (20%)
- Resource utilization (CPU, memory, disk, network)
- Disk I/O latency (target: <10ms p95)
- API response time (target: <500ms p95)

### Security (15%)
- Configuration drift incidents (target: 0)
- Security policy violations (target: 0)
- Credential age (target: rotate every 90 days)
- Patch compliance (target: 100%)

### Trading System (10%)
- System uptime (target: 99.5%+)
- Trade fill rate (target: >95%)
- Risk limit violations (target: 0)
- P&L consistency (no unexplained gaps)

### Operations (5%)
- Critical incident response time (target: <5 min)
- Briefing completion rate (target: 100%)
- Overall system health score (target: >95%)

---

## Daily Briefing Overview

### What Happens
**06:00-06:05:** Coordinator triggers all specialists to gather data  
**06:05-06:20:** Each specialist collects metrics and prepares briefing section  
**06:20-06:30:** Coordinator aggregates all reports into unified briefing  
**06:30:** Daily briefing complete and archived

### What's Included
- Infrastructure status (all services)
- Data integrity (backups, replication)
- Performance metrics (CPU, memory, disk)
- Security status (credentials, drift, compliance)
- Trading system health (uptime, P&L, fills)
- Incidents & alerts summary
- Recommendations & action items
- Overall system health score

### Example Format
```
═══════════════════════════════════════════════════════════════════
      DAILY OPERATIONS BRIEFING — 2026-04-12 at 06:30 UTC
═══════════════════════════════════════════════════════════════════

OVERALL SYSTEM HEALTH SCORE: 96.2% ✅

INFRASTRUCTURE STATUS:
  crypto-league-v2-live          ✅ 99.9% uptime
  control-plane                  ✅ 100% uptime
  [all other services...]

DATA INTEGRITY & BACKUPS:
  Last backup:                   ✅ 02:00 UTC SUCCESS
  Replication lag:               ✅ 18 seconds
  Storage:                       ✅ 71% full (room for growth)

PERFORMANCE:
  CPU:                           ✅ 52% avg (target: <70%)
  Memory:                        ✅ 68% avg (target: <75%)
  API Response:                  ✅ 287ms p95 (target: <500ms)

SECURITY:
  Config drift:                  ✅ NONE detected
  Credentials:                   ✅ 45 days old (rotate by day 90)
  Patch compliance:              ✅ 100%

TRADING SYSTEM:
  Uptime:                        ✅ 99.9%
  P&L (24h):                     ✅ +$847
  Fill rate:                     ✅ 96.3%
  Risk violations:               ✅ 0

RECOMMENDATIONS:
  1. Schedule disk expansion (30 days out)
  2. Monitor CPU trend (slightly upward)
  3. All systems nominal

═══════════════════════════════════════════════════════════════════
```

---

## Alert Levels & Response

### CRITICAL 🔴
- **Response:** <5 minutes
- **Action:** All team members mobilized
- **Escalation:** User notified immediately
- **Examples:** Trading system down, data corruption, security breach

### HIGH 🟠
- **Response:** <15 minutes  
- **Action:** Incident manager + assigned specialist
- **Escalation:** After 15 min if unresolved
- **Examples:** Service crash, deployment failure, config drift

### MEDIUM 🟡
- **Response:** <1 hour
- **Action:** Specialist investigates
- **Escalation:** If recurring or critical

### LOW 🟢
- **Response:** Next briefing
- **Action:** Include in daily report
- **Examples:** Forecasts, optimization suggestions

---

## System Health Score Calculation

```
Health Score = Weighted average of all KPI targets

Infrastructure (30%):      30 × [KPI status]
Data Integrity (20%):      20 × [KPI status]
Performance (20%):         20 × [KPI status]
Security (15%):            15 × [KPI status]
Trading System (10%):      10 × [KPI status]
Operations (5%):            5 × [KPI status]
─────────────────────────
TOTAL HEALTH SCORE: [0-100]%

Target: >95% (green) | Warning: 90-95% (yellow) | Critical: <90% (red)
```

---

## Integration with Broader System

### Part of Larger Ecosystem
- Part of Claude Code unified environment (Tier 3 memory access)
- Uses all 70+ available skills
- Coordinates with quality assurance agents (Completion-Auditor, Truth-Checker, Verification-Checker)
- Reports to Operations Coordinator which escalates to user as needed

### Memory Integration
- Reads: Tier 3 memory (PERSONAL, GLOSSARY, DECISIONS, LEARNINGS)
- Updates: Team-specific memory (`team-learnings.md`)
- Access: All agents can coordinate through shared context

### Scheduled Execution
```
Daily at 06:00 UTC → Full briefing report
Continuous → Critical monitoring (5-min checks)
Weekly → Trend analysis and capacity planning
Monthly → Deep dive analysis and optimization
```

---

## Getting Started

### 1. Review Documentation
- **team-structure.md** — Understand each team member's role
- **team-kpis.md** — See all metrics being tracked
- **alert-rules.md** — Understand what triggers alerts
- **operations-coordinator.md** — See daily briefing format

### 2. Watch First Daily Briefing
```bash
# Wait until 06:00 UTC tomorrow
# Then review the report:
type C:\Users\danch\.claude\agents\cs-team\daily-briefings\2026-04-XX.md
```

### 3. Set Up Scheduling
Windows Task Scheduler:
```
Task: Daily Operations Briefing
Schedule: 06:00 UTC every day
Command: PowerShell -File C:\Users\danch\.claude\agents\executor.ps1 `
         -Agent "operations-coordinator" -Skill "daily-briefing"
Enabled: Yes
```

### 4. Configure Alerts
- Update alert rules in `alert-rules.md` if thresholds need adjustment
- Set up Prometheus/monitoring integration
- Configure escalation contacts (email, SMS, etc.)

---

## Typical Day with Team

### 06:00 UTC — Daily Briefing Starts
- Coordinator triggers all specialists
- All 6 specialists gather overnight metrics

### 06:15 UTC — Specialists Report
- Infrastructure Engineer: Service status, deployments, crashes
- Data Integrity: Backup results, replication status
- Performance Monitor: Resource metrics, bottlenecks
- Security Officer: Access logs, config changes, credentials
- Trading Monitor: P&L, fills, risk status
- Incident Manager: Overnight incidents

### 06:30 UTC — Briefing Complete
- Health score calculated
- Action items identified
- Any critical issues escalated
- Report archived

### Throughout Day
- Continuous monitoring (critical checks every 5 min)
- Specialists available for investigations
- Incident manager watches for alerts
- Any CRITICAL alert: All team mobilized

### Weekly/Monthly
- Trend analysis
- Capacity planning
- Optimization recommendations
- Team performance review

---

## Key Files

```
C:\Users\danch\.claude\agents\cs-team\
├── README.md                         [This file]
├── team-structure.md                 [Organization & responsibilities]
├── team-kpis.md                      [30+ KPI definitions]
├── operations-coordinator.md         [Daily briefing, escalation]
├── alert-rules.md                    [20+ alert definitions]
├── daily-briefings/                  [Archive of all briefings]
│   ├── 2026-04-12.md
│   ├── 2026-04-13.md
│   └── [daily report files]
├── incident-log.md                   [Historical incidents]
└── team-learnings.md                 [Discovered patterns]
```

---

## Support & Escalation

### If Critical Issue Occurs
1. Team automatically mobilizes
2. Coordinator manages response
3. User escalation happens automatically after 5 min if unresolved
4. Escalation includes: What happened, who's investigating, ETA

### If You Want To Check Status
```bash
# View latest briefing
type C:\Users\danch\.claude\agents\cs-team\daily-briefings\latest.md

# Manual briefing trigger
.\executor.ps1 -Agent "operations-coordinator" -Skill "daily-briefing"

# Check incident log
type C:\Users\danch\.claude\agents\cs-team\incident-log.md
```

### If You Want To Adjust Thresholds
- Edit `team-kpis.md` (alert thresholds)
- Edit `alert-rules.md` (alert definitions)
- Update Prometheus rules for metric-based alerts
- Notify Coordinator of changes

---

## Success Metrics

The Computer Science Team will be successful when:

✅ Overall system health score >95% consistently  
✅ Critical incidents resolved within 5 minutes  
✅ Daily briefing completion rate 100%  
✅ Zero data corruption incidents  
✅ Zero security breaches  
✅ Service uptime >99.5%  
✅ Trading system runs autonomously with profitability  
✅ No manual interventions needed for routine operations  

---

**The Computer Science Team provides visibility and coordinated management of all critical systems.**

Next: Deploy the team, watch first briefing, adjust as needed.
