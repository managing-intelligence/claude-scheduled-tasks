# Claude Agents System

## Overview

Three core agents coordinate to maintain system quality and consistency:

1. **Completion-Auditor** — Validates work meets requirements
2. **Truth-Checker** — Verifies facts and claims
3. **Verification-Checker** — Multi-pass comprehensive validation

All agents access **Tier 3 unified memory** for consistent context.

## Quick Start

### Run a Single Agent
```bash
claude run --skill completion-auditor --input "description of work to audit"
```

### Run a Chain
```bash
claude run --skill qa-pipeline --input "product to validate"
```

### Scheduled Execution
Agents run automatically via Windows Task Scheduler.

See `agent-orchestration.md` for complete system documentation.

## Agent Files

- `completion-auditor.md` — Agent definition and logic
- `truth-checker.md` — Agent definition and logic
- `verification-checker.md` — Agent definition and logic
- `agent-orchestration.md` — Full orchestration framework
- `config.yaml` — Agent configuration (create as needed)

## Memory Integration

All agents automatically access and can update:
- `C:\Users\danch\.claude\memory\PERSONAL.md` — Your preferences
- `C:\Users\danch\.claude\memory\GLOSSARY.md` — Terminology
- `C:\Users\danch\.claude\memory\DECISIONS.md` — System decisions
- `C:\Users\danch\.claude\memory\LEARNINGS.md` — Cross-project patterns

## Logging

Agent execution logs stored in: `~/.claude/agents/logs/`

## Related Documentation

- See `agent-orchestration.md` for chains, workflows, and detailed configuration
- See `../memory/` for Tier 3 memory system
- See `../CLAUDE.md` for global autonomy policy
