---
name: tier1-meta-orchestrator-agent
description: Monitor all tier1 agents, detect systemic issues, propose remediation (runs after other tier1 agents)
model: haiku
---

Execute the Tier 1 Meta-Orchestrator Agent.

OBJECTIVE: Consume outputs from all other tier1 agents (health, config, pnl), detect systemic issues, propose remediation.

EXECUTION (runs AFTER health/config/pnl agents have completed):

1. FETCH TIER1 AGENT OUTPUTS
   - Read latest reports: tier1-health-check-agent/{LATEST}.md
   - Read latest reports: tier1-config-audit-agent/{LATEST}.md
   - Read latest reports: tier1-pnl-verification-agent/{LATEST}.md
   - Extract: status (HEALTHY/WARNING/CRITICAL), specific alerts, metrics

2. QUERY LIVE SYSTEM STATE
   - Live-trading: curl http://localhost:8810/status
   - Trainer: curl http://localhost:8800/status
   - Extract: usdt_balance, positions, recent_fills, agent_count, pool_size

3. DETECT ISSUES (match against 5 patterns)
   - LOW_CAPITAL: usdt < $5 AND recent_fills > 0
   - IMBALANCED_PORTFOLIO: max(position_pct) > 80%
   - STALLED_TRADING: no fills in 60min AND trainer cycles advancing
   - PROMOTION_BLOCKED: n_agents constant + pool near capacity
   - FEED_NOT_READY: bars < 5 (trading loop blocked)

4. ROOT CAUSE ANALYSIS
   - For each issue, trace back to tier1 agent findings
   - Example: if LOW_CAPITAL flagged, check if pnl-verification confirms fills are real
   - Link issues to underlying problems

5. GENERATE REMEDIATION REPORT
   Output: .claude/scheduled-tasks/tier1-meta-orchestrator-agent/{TIMESTAMP}.md
   
   Format:
   ```
   # Meta-Governance Report — {timestamp}
   
   ## Issues Detected
   - [ISSUE_KEY]: [Description] [status]
   
   ## Root Cause Analysis
   [Link to tier1 findings, trace root cause]
   
   ## Remediation Proposed
   [For each issue: action, expected outcome, next check time]
   
   ## Evidence
   [Tier1 agent findings that led to detection]
   
   ## Action Status
   [What will be executed next cycle]
   ```

MANDATORY:
- Mark all findings as VERIFIED_FACT (from tier1 agents) or UNKNOWN
- Link to specific tier1 reports by timestamp
- Propose concrete actions (not vague suggestions)
- Include next check interval (e.g., "recheck in 5 minutes if capital issue")
- Call acknowledge_meta_orchestrator_issue tool if action needed