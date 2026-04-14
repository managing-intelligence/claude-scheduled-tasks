---
name: tier1-pnl-verification-agent
description: Verify P&L is real (not simulated) by authenticating fills on Kraken API
model: haiku
---

Run the P&L Verification Agent for Tier 1 Orchestration.

OBJECTIVE: Verify that trading P&L is REAL (on actual Kraken account) not simulated.

THIS IS CRITICAL FOR GATING AGENT PROMOTIONS — Only real P&L proves agent competence.

STEPS:
1. Check PAPER_TRADE setting
   - Read .env file, verify PAPER_TRADE=false
   - If true, system is in simulation mode — report STATUS: SIMULATED (non-critical for test)
   
2. Verify API credentials are present
   - Check .env: KRAKEN_API_KEY and KRAKEN_API_SECRET are set (not empty)
   - Check length (API key ~64 chars, secret is base64)
   
3. Query live fills from live-trading service
   - GET http://localhost:8810/status
   - Extract: fills array, position_usd, pnl, last_fill_timestamp
   
4. AUTHENTICATE fills on real Kraken account
   - Make authenticated request to Kraken API /0/private/ClosedOrders
   - Use KRAKEN_API_KEY + KRAKEN_API_SECRET to generate HMAC signature
   - Query returns list of real orders executed on account
   - Count matches between live-trading recorded fills and Kraken API ClosedOrders
   
5. Compare counts and timestamps
   - If live-trading fill_count == Kraken ClosedOrders count → VERIFIED_FACT: Real fills
   - If counts differ → ALERT: Possible simulation leak or API mismatch
   - If timestamps align (within 1s) → VERIFIED_FACT: Fills are real-time

VERIFICATION REQUIRED:
- Count must come from actual Kraken API query, not assumed
- Timestamp alignment proves execution not replay/mock
- Mark as VERIFIED_FACT only if both count and timestamp match

OUTPUT:
```
P&L VERIFICATION REPORT — [timestamp]

TRADING MODE: [REAL / SIMULATED]
- PAPER_TRADE: [false/true]
- API credentials: [set/missing]
- Status: [REAL TRADING ENABLED / SIMULATION MODE]

FILL AUTHENTICATION: [PASS/FAIL]
- Live-trading recorded fills: [count]
- Kraken API ClosedOrders: [count]
- Match: [YES/NO] ✓
- Timestamp alignment: [within 1s / misaligned]

P&L EVIDENCE:
- Total P&L: $[value] (REAL if fills authenticated)
- Winning fills: [count]
- Losing fills: [count]
- Win rate: [%]

AGENT DEPLOYMENT:
- Approved agents (trainer): [count]
- Deployed agents (live): [count]
- Status: [Expected for current phase]

CONCLUSION: [VERIFIED_FACT: Real P&L on Kraken / UNKNOWN: Fills not authenticated / ALERT: Simulation detected]
```

ALERT CRITERIA:
- Fill count mismatch between live-trading and Kraken → CRITICAL (investigate)
- PAPER_TRADE=true (expected for test phase, note for prod) → INFO
- No fills in last 6 hours → WARNING (check if market conditions poor)