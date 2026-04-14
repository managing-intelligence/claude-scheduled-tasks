---
name: tier1-orchestration-report-agent
description: Aggregate orchestration findings and generate executive summary report
model: haiku
---

Run the Orchestration Report Agent for Tier 1 Orchestration.

OBJECTIVE: Aggregate findings from all other Tier 1 agents and generate executive summary of system state and decisions.

THIS AGENT RUNS LAST — After health check, config audit, P&L verification, and hyperparameter tuning have completed.

STEPS:
1. Gather latest reports from all other agents
   - Find most recent: health-check report (last 4h)
   - Find most recent: config-audit report (last 24h)
   - Find most recent: pnl-verification report (last 6h)
   - Find most recent: hyperparameter-tuner report (last 48h)
   
2. Query current system state (for context)
   - GET http://localhost:8800/status (trainer state, agents, pool)
   - GET http://localhost:8810/status (trading state, fills, P&L)
   - GET http://localhost:8800/governor/report/latest (autonomous governor decisions)
   
3. Aggregate findings into executive summary
   - Health status (✓ all systems operational / ⚠️ warnings / ✗ critical)
   - Configuration status (aligned/misaligned, consistent/drifting)
   - P&L verification (real fills authenticated / simulation detected)
   - Performance metrics (cycles/hour, fills/hour, win rate vs targets)
   - Governance decisions taken by autonomous governor
   - Recommendations from hyperparameter tuner (pending/approved)
   
4. Identify any discrepancies or contradictions
   - If health says "OK" but fills are zero → INVESTIGATE
   - If config is "drifted" but governor says "nominal" → INVESTIGATE
   - If P&L verified but governor stuck → FLAG
   
5. Synthesize next actions
   - What needs human review?
   - What can autonomous governor handle?
   - What metrics are trending up/down?

VERIFICATION REQUIRED:
- Every status claim tied to specific agent report or query
- Mark unknowns explicitly (no agent data available)
- Highlight contradictions between agents for investigation
- Use VERIFIED_FACT only for direct query results

OUTPUT FORMAT (Save to timestamped markdown file):
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TIER 1 ORCHESTRATION REPORT — [timestamp]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. SYSTEM HEALTH
   ✓ Docker services: [all up / some warnings / critical failure]
   ✓ Trainer cycles: [advancing normally / stalled]
   ✓ Live fills: [active / slowing / stopped]
   ✓ Kraken API: [responsive / slow / down]
   → Status: [HEALTHY / CAUTION / CRITICAL]

2. CONFIGURATION ALIGNMENT
   ✓ Symbols (P71.0): [dynamic enabled / hardcoded / drifted]
   ✓ Risk gates: [within bounds / marginal / violated]
   ✓ Tier config: [correct / misaligned]
   ✓ Decision intervals: [optimal / suboptimal]
   → Status: [ALIGNED / DRIFTING / CORRECTIVE_NEEDED]

3. P&L VERIFICATION
   ✓ Trading mode: [real Kraken / simulated / unknown]
   ✓ Fill authentication: [verified / unverified / mismatched]
   ✓ Agent deployment: [ready / not_deployed / stalled]
   → Status: [VERIFIED_REAL / SIMULATED / UNKNOWN]

4. PERFORMANCE METRICS
   ✓ Training: [cycles/hour vs target]
   ✓ Trading: [fills/hour vs target]
   ✓ Quality: [win rate vs 40% target]
   ✓ Risk: [volatility vs 15% target]
   → Status: [EXCEEDING / MEETING / BELOW_TARGET]

5. GOVERNANCE DECISIONS THIS CYCLE
   • Autonomous governor actions: [list of changes made]
   • Hyperparameter recommendations: [pending from tuner]
   • Issues flagged for human review: [list or "none"]

6. NEXT CYCLE PRIORITIES
   1. [Most important action]
   2. [Secondary action]
   3. [Monitoring point]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Post summary to control-plane /chat endpoint:
- Bearer token: use CONTROL_PLANE_API_KEY from environment
- Message: "Orchestration Report [timestamp]: [brief 1-line status]"
- Allow governor to acknowledge or suggest actions

ALERT CRITERIA:
- If any agent status is CRITICAL → POST urgent message to chat
- If contradictions detected → Flag "needs investigation"
- If recommendations > 3 pending → Suggest grouping related changes