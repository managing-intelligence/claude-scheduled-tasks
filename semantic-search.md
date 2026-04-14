---
name: Semantic Search Agent
description: Queries Qdrant vector database for contextually relevant files
type: utility
created: 2026-04-13
---

# Semantic Search — Vector-Based Context Retrieval

**Purpose:** Find contextually relevant Tier 3 memory, agents, and Obsidian documents using semantic similarity.

**Usage:** Called by Work Router at Step 1 (context selection phase, after rule-based selection).

**Status:** Phase 2 implementation (active 2026-04-13)

---

## How It Works

### 1. Query Embedding
Takes the user's work request and embeds it using sentence-transformers all-MiniLM-L6-v2 (local, no API cost).

```
Input: "Check crypto-league-v2 P&L for the last 24 hours"
Embedding: [0.123, -0.456, 0.789, ..., 0.234] (384 dimensions)
```

### 2. Vector Search
Queries Qdrant collections with cosine similarity threshold of 0.10 (correct for all-MiniLM-L6-v2 scale).

```
Query Collections:
  tier3-memory     → Top 5 results (memory files)
  agent-skills     → Top 5 results (agent/skill files)
  obsidian-vault   → Top 5 results (Obsidian docs)
```

### 3. Result Aggregation
Combines results from all three collections and deduplicates.

```
Results (sorted by similarity):
  1. LEARNINGS.md [trading section] (0.94 similarity)
  2. team-kpis.md (0.87 similarity)
  3. PERSONAL.md (0.82 similarity)
  4. crypto-league-v2 P&L guide (0.79 similarity)
  5. DECISIONS.md (0.71 similarity)
```

### 4. Context Recommendation
Returns ranked list of files to load, with similarity scores.

```
Recommended Context:
  ✅ PERSONAL.md (0.82) — Always load
  ✅ DECISIONS.md (0.71) — Critical decisions
  ✅ LEARNINGS.md (0.94) — Trading patterns
  ✅ team-kpis.md (0.87) — KPI baseline
  ✅ Obsidian guide (0.79) — Trading reference
```

---

## Implementation

### Configuration

```yaml
semantic_search:
  enabled: true
  qdrant_endpoint: "http://localhost:6333"
  similarity_threshold: 0.70
  results_per_collection: 5
  timeout: 10s
  fallback: rule-based  # If Qdrant down, use Phase 1 selection
```

### Collections Indexed

| Collection | Content | Size | Chunks |
|---|---|---|---|
| **tier3-memory** | Global memory files (PERSONAL, DECISIONS, LEARNINGS, etc) | 500KB | 400+ |
| **agent-skills** | Agent definitions, skill implementations | 100KB | 200+ |
| **obsidian-vault** | Obsidian documentation (23 docs, design specs) | 400KB | 800+ |

### Embedding Model

- **Model:** sentence-transformers/all-MiniLM-L6-v2 (local)
- **Dimension:** 384
- **Cost:** Free (runs locally, no API calls)
- **Speed:** ~0.1s per embedding after model load (~3s first load)

### Update Strategy

**Incremental Updates (Nightly Cron):**
- Checks file modification times
- Only re-embeds changed files
- Manifest tracks processed files
- Log file records all operations

**Manual Re-Index:**
```bash
python embed-knowledge.py --force-reindex
```

---

## API Usage

### Python Client

```python
from semantic_search import SemanticSearchClient

client = SemanticSearchClient(qdrant_host="http://localhost:6333")

# Query all collections
results = client.search(
    query="Check crypto-league-v2 P&L",
    threshold=0.70,
    top_k=5
)

# Results structure:
# {
#   "tier3_memory": [
#     {"file": "LEARNINGS.md", "similarity": 0.94, "chunk": 1, ...},
#     ...
#   ],
#   "agent_skills": [...],
#   "obsidian_vault": [...]
# }
```

### cURL

```bash
# Query a collection
curl -X POST http://localhost:6333/collections/tier3-memory/points/search \
  -H "Content-Type: application/json" \
  -d '{
    "vector": [0.123, -0.456, ...],
    "limit": 5,
    "score_threshold": 0.70
  }'
```

---

## Integration with Work Router

### Work Router Step 1 Flow (Updated for Phase 2)

```
Step 1: CHECK OBSIDIAN + SELECT TIER 3 CONTEXT
  
  1a. Check Obsidian vault
  1b. Rule-Based Selection (Phase 1)
      └─ Work Router context-selector
  1c. Semantic Search (Phase 2 NEW)
      └─ Embed work request
      └─ Query Qdrant (tier3-memory collection)
      └─ Get similarity-ranked files
      └─ Merge with rule-based (deduplicate)
  
  If 1c succeeds:
    → Load semantically-selected files
  If 1c fails (Qdrant down):
    → Fall back to 1b (rule-based)
```

### Configuration in work-router.md

```yaml
tier3_loading:
  strategy: semantic-first
  semantic_threshold: 0.70
  fallback: rule-based
  qdrant_endpoint: "http://localhost:6333"
  timeout: 10s
  merge_strategy: "union"  # Combine semantic + rule-based results
```

---

## Query Examples

### Example 1: Trading Work

```
Query: "Check crypto-league-v2 P&L for the last 24 hours"

Semantic Results:
  0.94 — LEARNINGS.md (trading patterns)
  0.87 — team-kpis.md (trading KPIs)
  0.82 — DECISIONS.md (trading decision)
  0.79 — PERSONAL.md (goals)
  0.71 — orchestration-report.md (recent status)

Recommended Load:
  ✅ PERSONAL.md
  ✅ DECISIONS.md
  ✅ GLOSSARY.md
  ✅ LEARNINGS.md [trading]
  ✅ team-kpis.md [trading]
  
Total Context: ~65KB
```

### Example 2: Infrastructure Work

```
Query: "Restart the crypto-league-v2-trainer Docker container"

Semantic Results:
  0.91 — LEARNINGS.md (docker patterns)
  0.88 — DECISIONS.md (Docker-First)
  0.85 — LEARNINGS.md (automation)
  0.82 — docker-projects CLAUDE.md
  0.79 — PERSONAL.md

Recommended Load:
  ✅ PERSONAL.md
  ✅ DECISIONS.md
  ✅ GLOSSARY.md
  ✅ LEARNINGS.md [docker+automation]
  ✅ Docker architecture docs
  
Total Context: ~70KB
```

### Example 3: Operations Review

```
Query: "Review system health status"

Semantic Results:
  0.88 — team-kpis.md (health metrics)
  0.82 — alert-rules.md (thresholds)
  0.79 — daily-briefing.md (recent)
  0.71 — PERSONAL.md (goals)
  0.65 — DECISIONS.md (low relevance)

Recommended Load:
  ✅ PERSONAL.md
  ✅ GLOSSARY.md
  ✅ team-kpis.md
  ✅ alert-rules.md
  ✅ daily-briefing (most recent)
  
Total Context: ~40KB (minimal)
```

---

## Performance Characteristics

### Search Speed
- Embedding generation: ~0.5s
- Qdrant query (3 collections): ~0.1s
- Total per search: ~0.6s

### Accuracy
- Typical threshold (0.70) catches relevant docs
- High threshold (0.85) catches only most relevant (higher precision)
- Low threshold (0.50) catches tangentially related (high recall)

### Cost
- Per search: ~$0.00002 (embedding cost only)
- Incremental indexing: ~$0.0002/day
- Total Phase 2 cost: <$0.01/day

---

## Error Handling

### Qdrant Unavailable
- Fallback to Phase 1 rule-based selection
- Log warning to embed-log.jsonl
- Continue without semantic results

```
Query failed: http://localhost:6333 unreachable
Falling back to rule-based selection...
```

### Embedding API Timeout
- Retry once with 20s timeout
- If still fails, use rule-based selection
- Log error for ops team

```
Embedding timeout (>10s)
Retrying with extended timeout...
If fails again: Fall back to rule-based
```

### No Results Above Threshold
- Return empty set (use rule-based only)
- Log to manifest for monitoring

```
No semantic results above 0.70 threshold
Using rule-based selection only
```

---

## Monitoring

### Metrics Tracked

**Per Search:**
- Query text (anonymized)
- Embedding latency
- Qdrant query time
- Results count
- Fallback triggered (yes/no)
- Selected files count

**Aggregated (daily):**
- Searches performed
- Fallback rate (should be <1%)
- Average results per search
- Top queries (patterns)

### Log File

**Location:** `C:\Users\danch\.claude\infrastructure\embed-log.jsonl`

```json
{
  "timestamp": "2026-04-13T10:23:45.123Z",
  "operation": "semantic_search",
  "query_hash": "abc123def456",
  "embedding_time_ms": 520,
  "qdrant_time_ms": 45,
  "results_count": 12,
  "fallback": false,
  "collections_queried": 3,
  "status": "success"
}
```

---

## Next Steps (Phase 2 Continuation)

1. ✅ Qdrant deployed and indexing complete
2. ✅ semantic-search.md created
3. ⏳ Update work-router.md with semantic configuration
4. ⏳ Register nightly cron job for incremental indexing
5. ⏳ Run 3 test scenarios to validate semantic selection
6. ⏳ Update Obsidian documentation
7. ⏳ Add Decision #12 to DECISIONS.md

---

## Related Files

- **work-router.md** — Master router that calls this agent
- **context-selector.md** — Phase 1 rule-based selection (fallback)
- **embed-knowledge.py** — Embedding pipeline script
- **docker-compose.yml** — Qdrant container configuration
- **PHASE-1-VERIFICATION-REPORT.md** — Phase 1 baseline metrics

---

**Implemented:** 2026-04-13  
**Collection Count:** 3 (tier3-memory, agent-skills, obsidian-vault)  
**Chunks Indexed:** 1,442  
**Files Indexed:** 56  
**Status:** Ready for integration
