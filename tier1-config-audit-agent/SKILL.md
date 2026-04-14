---
name: tier1-config-audit-agent
description: Audit configuration consistency: symbols, risk gates, tier alignment, parameter ranges
model: haiku
---

Run the Config Audit Agent for Tier 1 Orchestration.

OBJECTIVE: Verify system configuration is consistent, optimal, and safe.

CHECKS TO PERFORM:
1. Symbol configuration alignment (P71.0 dynamic discovery)
   - Read .env file and check SYMBOLS variable (should be empty for dynamic)
   - Query Kraken API via GET http://localhost:8800/status → asset_pairs count
   - Verify live-trading is trading subset of available symbols
   
2. Risk gate consistency
   - Verify MAX_POSITION_USD > MIN_ORDER_USD
   - Verify MAX_POSITION_USD * symbol_count < total_portfolio
   - Check MAX_DRAWDOWN_PCT is conservative (< 50%)
   
3. Tier configuration alignment
   - TIER1_RL_SYMBOLS: must exist in /league/agents
   - TIER2_LLM_SYMBOLS: must be subset of Kraken pairs
   - No symbol in both tier1 and tier2
   
4. Decision interval sanity
   - META_DECISION_INTERVAL_S should be 0.5-10.0 (currently 2.0 target)
   - STRATEGIST_INTERVAL_S should be 60-3600 (currently 600 target)
   - STRATEGIST > META (slower macro, faster micro)
   
5. Pool health
   - TASK_POOL_SIZE configured in .env
   - Current pool size (from /status) < 80% of max

STEPS:
1. Read .env file (parse key-value pairs)
2. Query control-plane /status for pool metrics
3. Query Kraken API symbols list via venue diagnostics
4. Compare all configs against ranges defined above
5. Log discrepancies with specific evidence

VERIFICATION REQUIRED:
- Each check must be VERIFIED_FACT (numbers from actual queries) or UNKNOWN
- Never assume default values — query actual runtime state
- Include exact values and thresholds in report

OUTPUT:
```
CONFIG AUDIT REPORT — [timestamp]

SYMBOL ALIGNMENT: [PASS/FAIL with evidence]
- .env SYMBOLS: [value]
- Kraken pairs available: [count]
- Live-trading trading: [symbols list]

RISK GATES: [PASS/FAIL]
- MAX_POSITION_USD: $[value]
- MIN_ORDER_USD: $[value]
- Ratio: [calculated]

TIER ALIGNMENT: [PASS/FAIL]
- Tier1 agents: [count or "none"]
- Tier2 symbols: [list]

DECISION INTERVALS: [PASS/FAIL]
- META: [value]s
- STRATEGIST: [value]s

POOL HEALTH: [PASS/FAIL]
- Current: [size] / [max] ([%])

RECOMMENDATION: [action if any FAIL detected]
```

ALERT CRITERIA:
- SYMBOLS hardcoded when P71.0 dynamic discovery expected → FAIL
- MAX_POSITION_USD < MIN_ORDER_USD → CRITICAL
- Pool > 85% capacity → WARNING