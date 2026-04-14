---
name: Agent Orchestration Framework
description: System for coordinating multiple agents across projects with shared memory
type: agent-system
created: 2026-04-12
---

# Agent Orchestration Framework

**Purpose:** Unified orchestration system enabling multiple agents to work together with shared context.

## Agents in System

### 1. Completion-Auditor
**File:** `completion-auditor.md`  
**Purpose:** Verify deliverables meet quality standards  
**Trigger:** Manual, scheduled, or after task completion  
**Inputs:** Deliverable description, acceptance criteria  
**Outputs:** Audit report with pass/fail status

**Memory Access:**
- Tier 3: Reads DECISIONS.md for quality standards
- Tier 3: Reads GLOSSARY.md for terminology
- Tier 2: Reads project CLAUDE.md for project-specific criteria
- Updates: Can write findings to project memory

---

### 2. Truth-Checker
**File:** `truth-checker.md`  
**Purpose:** Validate facts and claims against sources  
**Trigger:** Manual, from Completion-Auditor chain, or verification gates  
**Inputs:** Claims to verify, reference materials  
**Outputs:** Verification report with evidence

**Memory Access:**
- Tier 3: Reads GLOSSARY.md for domain terminology
- Tier 3: Reads LEARNINGS.md for known patterns
- Tier 2: Reads project context for domain-specific knowledge
- Updates: Can contribute to LEARNINGS.md when patterns emerge

---

### 3. Verification-Checker
**File:** `verification-checker.md`  
**Purpose:** Multi-pass verification with syntax, content, reference, and compliance checks  
**Trigger:** Quality gates, before deployment, scheduled audits  
**Inputs:** Work product to verify, check criteria  
**Outputs:** Detailed verification report with pass/fail on each criterion

**Memory Access:**
- Tier 3: Reads DECISIONS.md for compliance standards
- Tier 3: Reads GLOSSARY.md for format standards
- Tier 3: Reads LEARNINGS.md for common issues
- Tier 2: Reads project CLAUDE.md for project standards
- Updates: Writes verification logs to project memory

---

## Agent Chains & Workflows

### Chain 1: Quality Assurance Pipeline
```
Input: Deliverable
  ↓
Completion-Auditor (checks completeness & format)
  ├─ PASS → Continue
  └─ FAIL → Return for revision
  ↓
Truth-Checker (validates facts & claims)
  ├─ PASS → Continue
  └─ FAIL → Flag issues
  ↓
Verification-Checker (comprehensive multi-pass check)
  ├─ PASS → Approved
  └─ FAIL → Return for review
  ↓
Output: QA Report + Approval Status
```

**Use Cases:**
- Before deploying code changes
- Validating trading system outputs
- Auditing documentation
- Checking experiment results

### Chain 2: Deployment Verification
```
Input: Deployment request
  ↓
Verification-Checker (syntax & format)
  ├─ Pre-deployment checks
  └─ Environment validation
  ↓
Completion-Auditor (deployment completeness)
  ├─ All services ready?
  └─ Configuration valid?
  ↓
Truth-Checker (verify success)
  ├─ Services running?
  └─ Health checks pass?
  ↓
Output: Deployment Status
```

**Use Cases:**
- Docker service deployment
- Configuration changes
- System updates

### Chain 3: System Health Audit
```
Input: System audit request
  ↓
Verification-Checker (service health checks)
  ├─ All services running?
  └─ No error states?
  ↓
Completion-Auditor (feature completeness)
  ├─ All features available?
  └─ No degradation?
  ↓
Truth-Checker (real-time verification)
  ├─ Metrics validate claims?
  └─ No hidden issues?
  ↓
Output: System Health Report
```

**Use Cases:**
- Periodic system audits
- After recovery from failure
- Before critical operations

---

## Memory Integration

### How Agents Access Tier 3 Memory

Each agent automatically loads:
```python
# On initialization
tier3_memory = {
    'personal': load('C:\\.claude\\memory\\PERSONAL.md'),
    'glossary': load('C:\\.claude\\memory\\GLOSSARY.md'),
    'decisions': load('C:\\.claude\\memory\\DECISIONS.md'),
    'learnings': load('C:\\.claude\\memory\\LEARNINGS.md'),
}

# Agents use this context for decision-making
quality_standards = tier3_memory['decisions'].quality_criteria
terminology = tier3_memory['glossary'].terms
```

### How Agents Update Memory

Agents can update Tier 3 memory when discovering patterns:
```
1. Discovery: Agent finds new pattern or issue
2. Extraction: Patterns formatted for LEARNINGS.md
3. Contribution: Add entry to LEARNINGS.md under appropriate category
4. Sync: Next session picks up new learnings
```

Example contribution:
```markdown
### Pattern: Docker Cache Breaking Changes
When code changes but Docker image doesn't:
- Always use --no-cache on build
- Verify changed code in logs after restart
- This appears in multiple projects
```

---

## Orchestration Modes

### Mode 1: Manual Triggers
```bash
# Run single agent
claude run --skill completion-auditor --input "deliverable here"

# Run agent chain
claude run --skill qa-pipeline --input "product for review"
```

### Mode 2: Scheduled Execution
```
Windows Task Scheduler running:
- Daily system health audits at 06:00 UTC
- Post-deployment verification (triggered by docker-compose)
- Weekly memory synchronization audits
```

Agents read from: `C:\Users\danch\.claude\scheduled-tasks\`

### Mode 3: Event-Triggered
```
On file change → Verification-Checker runs
On service restart → Truth-Checker validates
On code commit → Completion-Auditor reviews quality
```

---

## Agent Configuration

### Global Agent Settings
**File:** `C:\Users\danch\.claude\agents\config.yaml`

```yaml
agents:
  completion-auditor:
    model: opus-4.6
    timeout: 300s
    retry_on_failure: true
    log_location: "~/.claude/agents/logs/completion-auditor.log"
    
  truth-checker:
    model: opus-4.6
    timeout: 180s
    cache_references: true
    log_location: "~/.claude/agents/logs/truth-checker.log"
    
  verification-checker:
    model: opus-4.6
    timeout: 300s
    parallel_checks: true
    log_location: "~/.claude/agents/logs/verification-checker.log"

memory:
  tier3_location: "C:\\Users\\danch\\.claude\\memory"
  auto_load: true
  cache_ttl: 3600s
  
logging:
  level: "INFO"
  format: "json"
  output: "~/.claude/agents/logs/orchestration.log"
```

### Project-Specific Agent Settings
Each project can override:
```yaml
# In project/.claude/agents/config.yaml
overrides:
  completion-auditor:
    quality_standards: "local-standards.md"
    timeout: 600s  # Longer timeout for complex checks
```

---

## Monitoring & Observability

### Agent Execution Logs
```
~/.claude/agents/logs/
├── completion-auditor.log
├── truth-checker.log
├── verification-checker.log
└── orchestration.log (master log)
```

Each log entry:
```json
{
  "timestamp": "2026-04-12T14:30:45Z",
  "agent": "completion-auditor",
  "status": "PASS|FAIL|ERROR",
  "input_summary": "...",
  "output_summary": "...",
  "execution_time_ms": 1234,
  "memory_accessed": ["DECISIONS", "GLOSSARY"],
  "memory_updated": []
}
```

### Dashboard Access
Real-time agent status available at:
- Mission Control dashboard (if configured)
- CLI: `claude agents status`
- Web: `http://localhost:8000/agents/status`

### Alerting
Alerts on:
- Agent timeout (>5 min)
- Repeated failures (>3 in a row)
- Memory sync issues
- Uncaught exceptions

---

## Agent Development

### Creating New Agent
1. Create `my-new-agent.md` in `.claude/agents/`
2. Define:
   - Purpose (what it validates/checks)
   - Inputs (what it accepts)
   - Outputs (what it returns)
   - Memory access (what tiers it reads/writes)
3. Implement logic
4. Add to orchestration chains if applicable
5. Document in this file

### Testing Agents
```bash
# Test locally
claude run --skill my-new-agent --input "test data"

# Test with memory access
CLAUDE_MEMORY_PATH=C:\Users\danch\.claude\memory \
  claude run --skill my-new-agent --input "test data"

# Test in chain
claude run --skill qa-pipeline --input "test product"
```

---

## Best Practices

1. **Memory Hygiene:**
   - Agents should read before writing
   - Avoid duplicating data already in memory
   - Update LEARNINGS.md when patterns emerge

2. **Error Handling:**
   - Agents should fail gracefully
   - Always log errors with context
   - Return clear error messages

3. **Performance:**
   - Cache expensive operations
   - Parallel checks where possible
   - Set reasonable timeouts

4. **Documentation:**
   - Each agent has clear purpose statement
   - Input/output formats documented
   - Memory access requirements explicit

5. **Security:**
   - Agents respect .env file protection
   - Never expose credentials
   - Validate all inputs

---

## Related Documentation

- **Agent Definitions:**
  - `completion-auditor.md`
  - `truth-checker.md`
  - `verification-checker.md`

- **Tier 3 Memory:**
  - `C:\Users\danch\.claude\memory\PERSONAL.md`
  - `C:\Users\danch\.claude\memory\GLOSSARY.md`
  - `C:\Users\danch\.claude\memory\DECISIONS.md`
  - `C:\Users\danch\.claude\memory\LEARNINGS.md`

- **Project Configuration:**
  - Each project: `.claude/CLAUDE.md`
  - Each project: `.claude/agents/` (if project-specific)
  - Each project: `.claude/memory/` (project-level findings)

- **Scheduled Tasks:**
  - `C:\Users\danch\.claude\scheduled-tasks\`

---

**This framework enables coordinated, context-aware agent operations across all projects.**
