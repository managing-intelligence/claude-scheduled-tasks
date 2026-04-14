---
name: Context Selector
description: Framework for intelligently selecting Tier 3 context based on work request
type: utility
created: 2026-04-12
---

# Context Selector — Smart Tier 3 Loading

**Purpose:** Reduce context bloat by loading only relevant Tier 3 memory for each work request.

**Usage:** Work Router uses this framework to decide what context to load.

---

## Context Selection Matrix

### Step 1: Analyze Work Request

Ask these questions:

```
1. What is the PRIMARY FOCUS?
   ├─ Trading/Market-related?
   ├─ Infrastructure/Docker?
   ├─ Documentation/Knowledge?
   ├─ Security/Operations?
   └─ Code/Implementation?

2. What PROJECT is involved?
   ├─ crypto-league-v2 (primary)
   ├─ Docker infrastructure
   ├─ Knowledge system (Obsidian)
   └─ Control plane

3. What SCOPE?
   ├─ Immediate execution (do it now)
   ├─ Planning/Design (prepare for later)
   ├─ Review/Analysis (understand status)
   └─ Strategic (long-term thinking)

4. What DECISION TYPE?
   ├─ Routine operation (use existing patterns)
   ├─ Complex multi-step (need GSD + full context)
   ├─ System design (need architecture context)
   └─ Troubleshooting (narrow focus)
```

### Step 2: Select Context by Category

| Work Category | Always Load | Load If Relevant | Skip |
|---|---|---|---|
| **Trading Operations** | PERSONAL, DECISIONS, GLOSSARY | LEARNINGS (trading patterns) | Archive files |
| **Infrastructure Work** | PERSONAL, DECISIONS, GLOSSARY | LEARNINGS (docker patterns) | Archive files |
| **Documentation** | PERSONAL, DECISIONS, GLOSSARY | LEARNINGS (project patterns) | Archive files |
| **Security/Compliance** | PERSONAL, DECISIONS, GLOSSARY | LEARNINGS (reliability patterns) | Archive files |
| **Strategic Planning** | PERSONAL, DECISIONS | LEARNINGS (cross-project) | Detailed files |
| **Troubleshooting** | PERSONAL, GLOSSARY | Specific decision | Archive files |
| **Knowledge Review** | PERSONAL, GLOSSARY | All relevant patterns | Archive full |

---

## Quick Reference by Work Type

### Trading System Work
```
✅ Always:
   - PERSONAL.md (goals, autonomy policy)
   - DECISIONS.md (critical system decisions)
   - GLOSSARY.md

✅ Include:
   - LEARNINGS.md → Trading patterns section
   - Relevant KPIs from team-kpis.md

❌ Skip:
   - Infrastructure patterns
   - Project organization patterns
   - LEARNINGS_FULL.md
   - DECISIONS_ARCHIVE.md
```

### Infrastructure/Docker Work
```
✅ Always:
   - PERSONAL.md
   - DECISIONS.md (Docker-First, Autonomy)
   - GLOSSARY.md

✅ Include:
   - LEARNINGS.md → Docker patterns section
   - LEARNINGS.md → Automation patterns section

❌ Skip:
   - Trading-specific patterns
   - Historical decisions
   - Archive files
```

### Documentation/Knowledge Work
```
✅ Always:
   - PERSONAL.md (goals)
   - GLOSSARY.md (terminology)

✅ Include:
   - LEARNINGS.md → Knowledge management patterns
   - DECISIONS.md (Obsidian decision)

❌ Skip:
   - Trading/Infrastructure specifics
   - Archive full details
   - Detailed decision history
```

### Security/Compliance Work
```
✅ Always:
   - PERSONAL.md (credentials, data handling)
   - DECISIONS.md (Credential Management, Git Safety)
   - GLOSSARY.md

✅ Include:
   - LEARNINGS.md → System reliability patterns
   - Alert rules from cs-team/

❌ Skip:
   - Market/trading patterns
   - Infrastructure details
   - Archive files
```

### Strategic Planning
```
✅ Always:
   - PERSONAL.md (goals, timeline)
   - DECISIONS.md (all critical decisions)

✅ Include:
   - LEARNINGS.md (all current patterns)
   - Project inventory overview

❌ Skip:
   - Detailed pattern archives
   - Historical decision archive
   - Implementation specifics
```

---

## Practical Examples

### Example 1: "Fix a trading bot error"
```
Analysis:
  Category: Trading Operations (troubleshooting)
  Scope: Immediate execution
  Decision: Routine operation
  
Context to Load:
  ✅ PERSONAL.md (autonomy policy, crypto-league-v2 goal)
  ✅ DECISIONS.md (live trading, full autonomy)
  ✅ GLOSSARY.md (terminology)
  ✅ LEARNINGS.md (trading patterns section only)
  ❌ Infrastructure patterns
  ❌ LEARNINGS_FULL.md
  
Total Context: ~50KB
```

### Example 2: "Design a monitoring dashboard"
```
Analysis:
  Category: Infrastructure (design)
  Scope: Planning
  Decision: Complex multi-step
  
Context to Load:
  ✅ PERSONAL.md (goals, Docker preference)
  ✅ DECISIONS.md (Docker-First, Obsidian)
  ✅ GLOSSARY.md
  ✅ LEARNINGS.md (docker, monitoring, project patterns)
  ✅ team-kpis.md (what to monitor)
  ❌ Trading-specific patterns
  ❌ LEARNINGS_FULL.md
  ❌ Historical decisions
  
Total Context: ~100KB
```

### Example 3: "Review system health"
```
Analysis:
  Category: Operations (review/analysis)
  Scope: Status understanding
  Decision: Reporting
  
Context to Load:
  ✅ PERSONAL.md (goals)
  ✅ GLOSSARY.md (KPI terminology)
  ✅ DECISIONS.md (brief overview only)
  ✅ Daily briefing (most recent)
  ✅ team-kpis.md (targets)
  ❌ LEARNINGS
  ❌ Detailed decisions
  
Total Context: ~40KB
```

### Example 4: "Build a new agent from scratch"
```
Analysis:
  Category: Implementation (complex)
  Scope: Design + execution
  Decision: Complex multi-step, needs GSD
  
Context to Load:
  ✅ PERSONAL.md (working style, autonomy)
  ✅ DECISIONS.md (all critical)
  ✅ GLOSSARY.md
  ✅ LEARNINGS.md (agent patterns, architecture)
  ✅ GSD Framework (from Obsidian)
  ✅ Existing agent templates
  ❌ LEARNINGS_FULL.md (unless requesting specific pattern)
  ❌ DECISIONS_ARCHIVE.md
  
Total Context: ~80KB
```

---

## Context Selection Algorithm

```python
def select_context(work_request):
    """
    Algorithm: Smart context selection based on work request
    """
    
    # Step 1: Always include
    context = [
        "PERSONAL.md",      # Working style, goals, preferences
        "GLOSSARY.md",      # Terminology (small, always useful)
    ]
    
    # Step 2: Analyze work type
    if is_critical_system_work(work_request):
        context.append("DECISIONS.md")  # Always for critical work
    else:
        context.append("DECISIONS.md")  # Actually always needed
    
    # Step 3: Conditional additions based on focus
    focus = analyze_primary_focus(work_request)
    
    if focus in ["trading", "market", "P&L", "fills"]:
        context.append("LEARNINGS.md (trading patterns)")
        context.append("team-kpis.md (trading KPIs)")
        
    elif focus in ["docker", "infrastructure", "deploy", "service"]:
        context.append("LEARNINGS.md (docker patterns)")
        context.append("team-kpis.md (infrastructure KPIs)")
        
    elif focus in ["monitoring", "health", "status"]:
        context.append("team-kpis.md")
        context.append("alert-rules.md")
        context.append("latest daily briefing")
        
    elif focus in ["security", "credentials", "compliance"]:
        context.append("DECISIONS.md (credential, git safety)")
        context.append("LEARNINGS.md (reliability patterns)")
        
    elif focus in ["knowledge", "vault", "documentation"]:
        context.append("LEARNINGS.md (knowledge patterns)")
        context.append("DECISIONS.md (Obsidian decision)")
        
    elif focus in ["agent", "skill", "automation"]:
        context.append("LEARNINGS.md (automation patterns)")
        context.append("Existing agent definitions")
    
    # Step 4: Skip archives unless explicitly requested
    if "archive" not in work_request.lower():
        exclude = [
            "LEARNINGS_FULL.md",
            "DECISIONS_ARCHIVE.md",
            "historical files"
        ]
    
    return context
```

---

## Benefits

**Context Bloat Reduction:**
- Default load: ~50KB (vs. 500KB if loading everything)
- 90% reduction in typical cases
- Scales as system grows

**Token Efficiency:**
- Fewer tokens loaded = faster response
- More context budget for actual work
- Especially important for Haiku (cost-sensitive)

**Relevance:**
- Only loaded what's applicable
- Reduces noise and distraction
- Improves decision quality

---

## Integration with Work Router

Work Router uses this selector at Step 1:

```
Step 1: CHECK OBSIDIAN + SELECT TIER 3 CONTEXT
  ├─ Analyze work request
  ├─ Determine primary focus
  ├─ Select only relevant Tier 3 files
  └─ Load selected context (not everything)
  
Result: Focused context, 50-100KB instead of 500KB
```

---

## When to Request Full Context

User can explicitly override selection:

```
Request: "Review everything about Project X"
  → Load all Tier 3 files
  → Include LEARNINGS_FULL.md
  → Include DECISIONS_ARCHIVE.md
  → Full context mode
```

```
Request: "I need complete knowledge on Docker patterns"
  → Load LEARNINGS_FULL.md (docker section)
  → Include all infrastructure-related patterns
  → Historical context available
```

---

## Monitoring Context Load

Each session should report:

```
Context Selected:
  - PERSONAL.md (15KB)
  - DECISIONS.md (20KB)
  - GLOSSARY.md (10KB)
  - LEARNINGS.md [trading section] (8KB)
  - team-kpis.md (12KB)
  ─────────────
  Total: 65KB (vs. 500KB if full load)
  Reduction: 87%
```

---

## Related Files

- **work-router.md** — Uses this selector
- **PERSONAL.md** — Importance tags guide selection
- **DECISIONS.md** — Always loaded for critical decisions
- **LEARNINGS.md** — Selected based on focus area
