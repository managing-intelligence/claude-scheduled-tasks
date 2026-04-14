---
name: tier1-hyperparameter-tuner-agent
description: Optimize training/trading hyperparameters based on live metrics and efficiency
model: haiku
---

Run the Hyperparameter Tuner Agent for Tier 1 Orchestration.

OBJECTIVE: Analyze system metrics and recommend hyperparameter optimizations for training and trading performance.

METRICS TO GATHER:
1. Training efficiency:
   - GET http://localhost:8800/status → extract: cycle count, total_agents, pool_size, cycles_per_hour
   - Calculate: cycles_per_hour = (current_cycle - previous_cycle) / time_elapsed
   - Target: 30+ cycles/hour for reactive training
   
2. Trading activity:
   - GET http://localhost:8810/status → fills, position_usd, pnl, last_fill_timestamp
   - Calculate: fills_per_hour = fill_count / time_elapsed
   - Target: 10-20 fills/hour at normal market conditions
   
3. Agent quality:
   - GET http://localhost:8800/status → top_agents by elo, matches_played
   - Calculate: win_rate = approved_agents / total_agents
   - Target: 40%+ win rate in live trading
   
4. Risk metrics:
   - GET http://localhost:8810/status → max_position_reached, max_drawdown_observed
   - Calculate: portfolio_volatility = std_dev(position_usd in last 6h)
   - Target: volatility < 15% of portfolio

PARAMETERS TO EVALUATE:

TRAINING PARAMETERS:
  • match_interval_cycles (current: 1, range: 1-5)
    IF cycles_per_hour < 30 → INCREASE train_steps_per_burst or DECREASE eval_episodes
  • matches_per_cycle (current: 20, range: 5-50)
    IF agent_quality low → INCREASE to 50 for better exploration
  • train_steps_per_burst (current: 2000, range: 500-5000)
    IF cycle time stalls → DECREASE to speed up loop
  • poet_spawn_interval (current: 3, range: 2-10)
    IF pool_size > 80% → INCREASE to slow spawn rate

TRADING PARAMETERS:
  • meta_decision_interval_s (current: 2.0, range: 0.5-5.0)
    IF fills_per_hour < 5 → DECREASE to 1.0 for faster decisions
  • router_min_urgency (current: 0.0, range: 0.001-0.1)
    IF fills_per_hour too high → INCREASE to filter weak signals
  • strategist_interval_s (current: 600, range: 120-1800)
    IF win_rate < 40% → INCREASE to reduce false signals

RISK PARAMETERS:
  • max_position_usd (current: 30.0, adjust based on volatility)
    IF portfolio_volatility > 15% → DECREASE by 20%
    IF portfolio_volatility < 5% → INCREASE by 10%
  • max_spread_bps (current: 350, should be < 2x observed)
    IF avg_spread > 300bps → INCREASE to avoid false executions

STEPS:
1. Query all metrics from both services
2. Calculate derived metrics (cycles/hour, fills/hour, volatility)
3. Compare against target ranges
4. Apply tuning logic above
5. Log recommendation with evidence

VERIFICATION REQUIRED:
- Every recommendation must cite specific metric evidence
- Include before/after expected impact
- Mark assumptions as WORKING_HYPOTHESIS, not VERIFIED_FACT
- Never recommend changes without quantitative justification

OUTPUT:
```
HYPERPARAMETER TUNING REPORT — [timestamp]

TRAINING EFFICIENCY:
- Cycles/hour: [value] (target: 30+) [GOOD/NEEDS_IMPROVEMENT]
- Total agents: [count] (growing normally)
- Recommendation: [specific change or "No changes needed"]

TRADING ACTIVITY:
- Fills/hour: [value] (target: 10-20) [GOOD/NEEDS_IMPROVEMENT]
- Win rate: [%] (target: 40%+)
- Recommendation: [specific change or "No changes needed"]

RISK METRICS:
- Portfolio volatility: [%] (target: <15%)
- Max spread observed: [bps]
- Recommendation: [specific change or "No changes needed"]

DECISION: [Approve recommendations / Hold for next cycle / Investigate further]
PRIORITY: [HIGH if critical performance issue / MEDIUM if optimization / LOW if minor]
```

ALERT CRITERIA:
- Cycles/hour < 20 → HIGH PRIORITY (training bottleneck)
- Fills/hour = 0 → CRITICAL (trading completely stalled)
- Win rate < 25% → HIGH PRIORITY (strategy not working)