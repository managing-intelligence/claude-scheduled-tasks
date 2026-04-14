---
name: Phase 1 Deployment Guide
description: How to activate smart context selection in Work Router
type: deployment
created: 2026-04-12
---

# Phase 1 Deployment Guide

**Goal:** Activate smart context selection in Work Router to reduce context bloat by 50%+

**Time to Deploy:** 5 minutes  
**Risk Level:** ⚠️ LOW (non-breaking, backward compatible)  
**Rollback:** Simple (revert to full load if needed)

---

## What Gets Deployed

1. **Context Selector Framework** (`context-selector.md`)
   - Decision matrix for which files to load
   - Category-based selection algorithm
   - Example scenarios

2. **Updated Work Router** (`work-router.md`)
   - Now includes Step 1b: Select Tier 3 context
   - Integrated context selector
   - Configuration for smart loading

3. **Importance Tags** (in PERSONAL.md, DECISIONS.md, LEARNINGS.md)
   - Metadata for prioritization
   - Frequency labels for guidance

4. **Archive Files** (LEARNINGS_FULL.md, DECISIONS_ARCHIVE.md)
   - Complete reference archives
   - Loaded on-demand only

---

## Deployment Steps

### Step 1: Verify Files Exist ✅

Check that all Phase 1 files are in place:

```
C:\Users\danch\.claude\memory\
  ✓ LEARNINGS_FULL.md
  ✓ DECISIONS_ARCHIVE.md
  ✓ LEARNINGS.md (updated with tags)
  ✓ DECISIONS.md (updated with tags)
  ✓ PERSONAL.md (updated with tags)

C:\Users\danch\.claude\agents\
  ✓ context-selector.md
  ✓ work-router.md (updated)

C:\Users\danch\.claude\memory\
  ✓ PHASE-1-IMPLEMENTATION.md (summary)
```

**Status:** All files present ✅

---

### Step 2: Activate in Work Router

**Option A: Update CLAUDE.md Globally**

Edit `C:\Users\danch\.claude\CLAUDE.md` and add:

```markdown
## Context Management (Phase 1 - Active)

**Smart Context Selection Active:** All work requests are routed through intelligent context selection.

**How It Works:**
1. Work Router analyzes the work request
2. Identifies primary focus (trading, infrastructure, etc.)
3. Loads only relevant Tier 3 files
4. Archives remain loaded on-demand only

**Files Involved:**
- `context-selector.md` — Selection framework
- `work-router.md` — Routes through selector
- `LEARNINGS.md` — Summary with archive reference
- `DECISIONS.md` — Critical decisions only

**Result:** 50%+ reduction in typical context loads (45KB baseline, 5-10KB additions by type)
```

**Option B: Create Project-Level Override**

For specific projects that need full context, create `.claude/CLAUDE.md`:

```markdown
## Project Context Requirements

**Context Mode:** Full Load (override Phase 1)

This project requires complete context:
- Load LEARNINGS_FULL.md (all patterns)
- Load DECISIONS_ARCHIVE.md (all decisions)
- Daily briefings (full history)
- All KPIs (complete reference)

**Reason:** Complex system requiring comprehensive knowledge base
```

---

### Step 3: Configure Selection Behavior

Update executor.ps1 or agent runner to use context selector:

**In agent code/prompts, include:**

```
---
context_selector: enabled
context_selection_strategy: by_work_type
load_archives_on_demand: true
---
```

**This tells the system:**
- Use smart context selection
- Load based on work type (not everything)
- Archives available if explicitly requested

---

### Step 4: Update Work Router Prompt

When Work Router processes a request, it should:

1. **Receive request:** "Build a monitoring dashboard"
2. **Analyze focus:** Infrastructure work
3. **Select context:** Docker patterns, KPIs
4. **Load:** Core files (45KB) + Docker section (8KB) + KPIs (12KB)
5. **Result:** 65KB context (vs. 500KB if full load)

---

## Activation Checklist

- [ ] All Phase 1 files created/updated
- [ ] CLAUDE.md updated with Phase 1 reference
- [ ] Work Router knows to use context-selector.md
- [ ] Test 1: Trading work request → correct context
- [ ] Test 2: Infrastructure work → correct context
- [ ] Test 3: Archive request → load full archive
- [ ] Verify token reduction (aim for 50%+)
- [ ] Document any adjustments needed

---

## Testing Phase 1

### Test 1: Trading Work

```
Work Request: "Optimize crypto-league-v2 fill rate"

Expected Load:
  ✓ PERSONAL.md (crypto-league-v2 goal)
  ✓ DECISIONS.md (critical decisions)
  ✓ GLOSSARY.md (terminology)
  ✓ LEARNINGS.md (trading patterns)
  ✓ team-kpis.md (trading KPIs)
  ✗ Docker patterns
  ✗ Archives

Estimated: ~65KB (vs. 500KB full)
```

### Test 2: Infrastructure Work

```
Work Request: "Deploy new monitoring stack"

Expected Load:
  ✓ PERSONAL.md (Docker preference)
  ✓ DECISIONS.md (Docker-First decision)
  ✓ GLOSSARY.md
  ✓ LEARNINGS.md (docker patterns)
  ✓ team-kpis.md (infrastructure metrics)
  ✓ Architecture docs
  ✗ Trading patterns
  ✗ Archives

Estimated: ~75KB (vs. 500KB full)
```

### Test 3: Archive Access

```
Work Request: "Review all learnings about Docker"

Expected Load:
  ✓ Core files (45KB)
  ✓ LEARNINGS_FULL.md (200KB) [explicit request]
  ✓ All Docker-related patterns
  
Estimated: ~245KB (full context, user requested)
```

### Test 4: Operations Review

```
Work Request: "Daily health briefing"

Expected Load:
  ✓ PERSONAL.md (goals)
  ✓ GLOSSARY.md (KPI terminology)
  ✓ team-kpis.md (targets)
  ✓ Latest daily briefing
  ✗ DECISIONS (not needed for review)
  ✗ LEARNINGS patterns
  ✗ Archives

Estimated: ~40KB (minimal for status check)
```

---

## Rollback Plan

If Phase 1 needs to be disabled:

### Quick Disable
```
Remove from CLAUDE.md:
  context_selector: enabled

Add instead:
  context_selector: disabled
  load_all_tier3: true
```

### Manual Override
Any request can override by adding:
```
Force load: [LEARNINGS_FULL.md, DECISIONS_ARCHIVE.md]
```

---

## Monitoring & Metrics

### Track These KPIs

**Context Load Reduction:**
- Target: 50%+ reduction (45KB baseline)
- Measure: Actual token usage per session
- Current: ~115KB/session → Target: ~55KB/session

**Archive Access Patterns:**
- How often is LEARNINGS_FULL.md requested?
- How often is DECISIONS_ARCHIVE.md requested?
- Indicates if selection is working correctly

**Work Type Distribution:**
- Trading requests: % of total
- Infrastructure: % of total
- Operations: % of total
- Helps optimize selection matrix

### Success Criteria

✅ Average session load < 70KB (down from 115KB)  
✅ Trading work loads trading-specific context  
✅ Infrastructure work loads docker patterns  
✅ Archives accessed only on explicit request  
✅ No complaints about missing context  
✅ All KPIs and decisions available when needed  

---

## FAQ

### Q: What if I need full context?
A: Explicitly request it: "Load all LEARNINGS and DECISIONS for comprehensive review"

### Q: Will this break existing workflows?
A: No. Phase 1 is backward compatible. Worst case: full context is loaded.

### Q: Can individual projects override?
A: Yes. Create `.claude/CLAUDE.md` with `load_all_tier3: true`

### Q: How do I know what got loaded?
A: Session should report: "Context Selected: X files, YKB total"

### Q: What if the selection is wrong?
A: Report it. Can refine the selection matrix in context-selector.md

---

## Implementation Timeline

**Now:** Deploy Phase 1 (activate smart context selection)  
**Week 1-2:** Monitor and verify selection working correctly  
**Week 3-4:** Gather usage metrics and adjust matrix if needed  
**Month 2:** Begin Phase 2 (semantic search integration)  

---

## Files to Reference

- **context-selector.md** — The selection framework (how it works)
- **work-router.md** — Integration point (where it's used)
- **PHASE-1-IMPLEMENTATION.md** — What was done and why
- **This file** — Deployment and testing

---

## Support

If smart context selection isn't working:

1. Check that context-selector.md exists
2. Verify work-router.md has been updated
3. Check CLAUDE.md includes context selector reference
4. Test with explicit requests (specify files to load)
5. Review selection results reported by Work Router

---

**Ready to deploy Phase 1. 50%+ context bloat reduction coming online.**
