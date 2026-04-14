---
name: crypto-league-dev-sprint
description: Autonomous 10-minute development sprint for crypto-league-v2 trading system
model: haiku
---

CRYPTO-LEAGUE AUTONOMOUS DEVELOPMENT SPRINT

OBJECTIVE: Execute a 10-minute sprint targeting the next blocker in crypto-league-v2 trading system, following CLAUDE.md Phase 1→2→3 workflow.

SPRINT SEQUENCE (targeting these blockers in order):
1. P57.0: Order minimum validation (kraken_broker.py)
2. Config validation: MIN_ORDER_USD floor for all symbols
3. Order rounding: Precision alignment with Kraken API
4. Risk gates: Position limit enforcement
5. UI dashboard: Real-time trading metrics
6. RL agents: Deployment readiness

PHASE 1: DIAGNOSTICS (2 min)
1. Invoke Agent tool with subagent_type="system-monitor":
   - Check Docker services (trainer, live-trading, control-plane, redis, prometheus, grafana)
   - Verify API endpoints responding (/health, /status)
   - Report current blockers or health issues

2. Invoke Agent tool with subagent_type for code-analyzer:
   - Review services/live-trading/app/kraken_broker.py
   - Review services/live-trading/app/config.py
   - Check docker-compose.yml for recent changes
   - Report code consistency issues or misconfigurations

3. Invoke Agent tool with subagent_type for kraken-verifier:
   - Test Kraken API connectivity
   - Check live-trading logs for order errors (grep for "volume minimum", "insufficient", "error")
   - Execute test order and verify fill
   - Report API status and any order failures

PHASE 2: EXECUTION (6 min)
Based on the current sprint number (track via git log or sprint_results.jsonl):

SPRINT 1 (P57.0 fix):
- Invoke trader-deployer agent with prompt:
  "Fix P57.0: Orders failing with 'volume minimum not met' errors.
  - Root cause: kraken_broker.py order qty doesn't validate against symbol minimums
  - Fix: Update _fetch_order_mins() to initialize conservative defaults (DOGE=100.0)
  - Then: Rebuild docker image, restart live-trading service
  - Verify: Test orders placed without minimum errors"
- Rebuild: docker-compose build --no-cache live-trading
- Restart: docker-compose up -d live-trading

SPRINT 2 (Config validation):
- Invoke trader-deployer: "Update MIN_ORDER_USD in config.py and .env
  - Calculate: For each symbol, min_usd = ordermin × current_price
  - Ensure MIN_ORDER_USD >= max(calculated minimums across all symbols)
  - Rebuild and restart services"

SPRINT 3 (Order rounding):
- Invoke code-analyzer: "Review kraken_broker.py execute() method for quantity precision
  - Fetch pair_decimals from Kraken AssetPairs API
  - Ensure qty_base rounded to correct decimal places
  - Test orders placed with various quantities"

SPRINT 4 (Risk gates):
- Invoke system-monitor: "Verify RiskGate enforcement in live-trading
  - Check logs for RiskGate rejection messages
  - Verify MAX_POSITION_USD limits are active
  - Test by triggering position limit (place order > limit)"

SPRINT 5 (UI dashboard):
- Invoke system-monitor: "Check dashboard service health
  - Verify /status endpoint responding with fills, positions, P&L
  - Check port 5006 (Panel UI) and 8810 (API) are accessible
  - Test real-time updates (place test order, watch dashboard)"

SPRINT 6 (RL agents):
- Invoke code-analyzer: "Check agent graduation and deployment readiness
  - Query trainer logs for graduation rate
  - Check POET pool size vs configured max
  - Verify MetaStrategist can load RL agents"

PHASE 3: QC GATE (2 min)
1. Collect evidence from all phases:
   - Agent diagnostic outputs (logs, API responses)
   - Execution results (git diffs, docker build logs, restart status)
   - Verification outputs (test results, order fills, error checks)

2. Invoke /qc-gate skill with:
   - Description of sprint work (component, fix applied, changes)
   - Evidence section (file paths: kraken_broker.py line X, config.py line Y)
   - Test results (orders placed? fills executed? no errors?)
   - Git diff showing exact changes

3. Wait for response:
   - If APPROVED: Create git commit with sprint results
   - If BLOCKED: Document issues for next sprint

REPORTING:
1. Git commit (only if APPROVED):
   Subject: "P5X-Sprint-N: [Component] brief description"
   Body: List changes, verification results, metrics

2. Update /status endpoint to include:
   - sprint_number, status (APPROVED/BLOCKED), duration_s
   - changes_deployed: [list of files modified]
   - verification_results: {test_orders, fills, errors}

3. Append to shared/reports/sprint_results.jsonl:
   {ts: ISO timestamp, sprint: N, component: "...", status: "APPROVED/BLOCKED", changes: [...], metrics: {...}}

CRITICAL CONSTRAINTS:
- Follow CLAUDE.md Phase 1→2→3 EXACTLY - no shortcuts
- Use status labels: VERIFIED_FACT, UNVERIFIED, WORKING_HYPOTHESIS
- All claims require evidence (file paths, logs, test outputs)
- NO git commits without APPROVED QC gate status
- If validation fails, mark BLOCKED and identify specific issues

SUCCESS = All 3 phases completed + QC gate APPROVED + progress tracked in git + metrics reported