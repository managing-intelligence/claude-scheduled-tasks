# Work Router — Quick Start

**What It Does:** Routes ALL work through Obsidian first before execution.

**How To Use:** Instead of asking directly, use Work Router:

```bash
# ✅ DO THIS:
claude run --skill work-router --input "
  Work Request: [What you want to build]
  
  Context: [Brief context about why/where/what system]
"

# ❌ DON'T DO THIS:
claude run --skill some-random-agent [direct execution]
```

---

## The Four Steps Work Router Takes

### 1️⃣ Check Obsidian Vault
- Is there already a spec for this? (GSD format)
- Are there patterns/templates?
- Does this belong in an existing project?
- Extract relevant context

### 2️⃣ Route to GSD if Needed
- Complex work? → Create formal spec
- Architectural decision? → GSD framework
- Multi-system impact? → Plan it first

### 3️⃣ Check Skill Composition
- Can 3-4 existing skills solve this?
- Don't rebuild what already exists
- Compose skills into workflow

### 4️⃣ Plan Obsidian Integration
- Where does this live in the vault?
- What docs need updating?
- What memory (Tier 2/3) updates?
- What links needed?

---

## Then You Get

A complete routing plan with:
- ✅ GSD spec (if complex)
- ✅ Skill composition strategy
- ✅ Obsidian integration plan
- ✅ Where to execute it
- ✅ Full system context

---

## Why This Matters

Without Work Router:
```
❌ Build → Document → Hope it integrates
❌ Reinvent skills that already exist
❌ Obsidian updated as afterthought
❌ Memory not synced
❌ System fragmented
```

With Work Router:
```
✅ Check vault → Plan → Compose → Execute → Integrate
✅ Leverage 70+ existing skills
✅ Obsidian integrated from day 1
✅ Memory synced automatically
✅ Unified system maintained
```

---

## Work Router Is Now MANDATORY

Updated in PERSONAL.md:
- Every Claude instance should use it
- It's not optional - it's how the system works
- All work routes through Obsidian first

---

## Files

- **Full Definition:** `work-router.md`
- **This Quick Start:** `WORK-ROUTER-QUICK-START.md`
- **Mandatory Policy:** Updated in `PERSONAL.md`
