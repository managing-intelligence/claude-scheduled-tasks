---
name: tier1-health-check-agent
description: Verify system health: Docker services, trainer cycles, Kraken API, fills
model: haiku
---

Run the Health Check Agent for Tier 1 Orchestration.

OBJECTIVE: Verify the crypto-league-v2 system is operational and healthy.

INPUTS TO CHECK:
1. Docker services status (redis, trainer, live-trading, control-plane, prometheus, grafana)
2. Trainer cycle progress: GET http://localhost:8800/status → check cycle count advanced since last run
3. Live-trading activity: GET http://localhost:8810/status → check fill_count increasing
4. Kraken API connectivity: GET http://localhost:8800/governor/report/latest → check venue diagnostics
5. Redis connectivity: docker exec crypto-league-v2-redis-1 redis-cli PING

STEPS:
1. Use docker-compose ps to verify all services show "Up" status
2. Query control-plane /status endpoint for trainer cycle count and total agents
3. Query live-trading /status endpoint for current fills and positions
4. Test Kraken API via governor reports (should show recent activity)
5. Log all findings with exact timestamps and values

VERIFICATION REQUIRED:
- Mark each check as VERIFIED_FACT (tested and confirmed) or UNKNOWN (not testable)
- Never guess or assume — only report what you can verify
- Include specific numbers: cycle count, fill count, service uptime
- If any service is down or metric is missing, flag as ALERT

OUTPUT:
Save findings to a timestamped markdown file with structure:
```
HEALTH CHECK REPORT — [timestamp]
✓ Docker services: [list status of each]
✓ Trainer cycles: [count and delta]
✓ Live fills: [count in last hour]
✓ Kraken API: [latency and status]
STATUS: HEALTHY / WARNING / CRITICAL
```

ALERT CRITERIA:
- Any Docker service not in "Up" state → CRITICAL
- Trainer cycle count not advancing → CRITICAL
- No fills in last 2 hours → WARNING
- Kraken API latency > 5s → WARNING