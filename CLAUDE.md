# CLAUDE.md — AML Migration Wiki

This file provides guidance to Claude Code when working in this repository.
It follows the [Karpathy llm-wiki pattern](https://github.com/karpathy) — a persistent, compounding knowledge base maintained by an LLM.

## What This Is

A wiki about a legacy AML (Anti-Money Laundering) transaction monitoring system being replaced by a new AI-native platform. The wiki is built by reading three raw sources:

- `raw/AMLSim/` — IBM's open-source AML simulator (the legacy codebase reference)
- `raw/docs/` — sparse legacy product documentation
- `raw/meetings/` — architecture meeting transcripts

**You write and maintain the wiki. The human reads it.**

## Wiki Location

All wiki pages live in `wiki/`. This is an Obsidian vault — the human views it in Obsidian with graph view enabled.

## Wiki Conventions

### Page format
Every page must have:
1. YAML frontmatter with `tags`, `source`, `generated` date
2. A clear H1 title
3. `[[wikilinks]]` to related pages — link liberally
4. A `## See Also` section at the bottom

### Wikilinks
Use `[[Page Name]]` to link between pages. These become edges in the Obsidian graph view. Every page should link to at least 3 others.

### Mermaid diagrams
Every page that describes a process, flow, or structure MUST include at least one Mermaid diagram. Use:
- `flowchart LR` or `flowchart TD` for processes and workflows
- `erDiagram` for data models
- `graph LR` for network/relationship diagrams (AML patterns)

Always validate Mermaid syntax mentally before writing — use simple node names without special characters.

### Frontmatter template
```yaml
---
tags: ["tag1", "tag2"]
source: llm-wiki
generated: YYYY-MM-DD
---
```

## Core Pages to Maintain

| Page | Purpose |
|------|---------|
| `index.md` | Catalog of all pages with one-line descriptions |
| `log.md` | Append-only activity log — every ingest, query, lint |
| `AML System Overview.md` | High-level system description |
| `Capability Map.md` | What the system detects and how |
| `AML Patterns.md` | Index of all detection typologies |
| `Pattern - [Name].md` | One page per AML pattern |
| `Architectural Decisions.md` | Key decisions from meeting notes |
| `Gap Analysis.md` | What's missing — detection, docs, operational |
| `Existing Workflows.md` | Alert lifecycle end-to-end |
| `Data Model.md` | Entities, fields, relationships |
| `Integration Map.md` | External system connections |
| `Migration Risks.md` | Risks surfaced from gaps and decisions |
| `Migration Requirements.md` | Requirements for the new AI-native platform |
| `System Comparison.md` | Legacy vs new system side-by-side |

## Operations

### Ingest
When told to ingest a source:
1. Read the source files
2. Discuss key takeaways briefly
3. Write or update the relevant wiki pages
4. Update `index.md`
5. Append an entry to `log.md`
6. Tell the human which pages were created or updated

### Query
When asked a question:
1. Read `index.md` to find relevant pages
2. Read those pages
3. Synthesize an answer with citations (link to the pages)
4. If the answer is valuable, offer to file it as a new wiki page

### Lint
When asked to lint:
- Find contradictions between pages
- Find orphan pages (no inbound links)
- Find concepts mentioned but lacking their own page
- Suggest new questions to investigate

## Diagram Requirements

These specific diagrams must exist in the wiki:

1. **Transaction Flow** (`Capability Map.md`) — how a transaction moves from ingestion to alert
2. **AML Pattern Graphs** (`Pattern - [Name].md`) — each pattern as a node/edge graph showing accounts and transaction flows
3. **Alert Lifecycle** (`Existing Workflows.md`) — end-to-end from transaction to SAR filing
4. **Migration Phases** (`Migration Requirements.md`) — shadow mode → parallel → cutover with decision gates
5. **Data Model** (`Data Model.md`) — ER diagram of Account, Transaction, Alert, Case, SAR
6. **Legacy vs New Architecture** (`System Comparison.md`) — side-by-side comparison diagram

## Source Files to Read

### Codebase (raw/AMLSim/)
Priority files:
- `scripts/transaction_graph_generator.py` — core pattern logic
- `scripts/combine_data.py` — data model
- `paramFiles/README.md` — pattern configuration docs
- `paramFiles/alertPatterns.csv` — pattern definitions
- `CLAUDE.md` — architecture overview (if generated)
- `README.md` — project overview

### Docs (raw/docs/)
- `product-overview.md`
- `alert-rules.md`
- `aml-typologies.md`
- `amlsim-architecture.md`

### Meetings (raw/meetings/)
- `arch-sync-2024-03.md` — layering detection deep dive
- `arch-sync-2024-05.md` — simulator/detector coupling revelation
- `pm-requirements-kickoff-2024-06.md` — new system requirements

## Key Facts Already Known

Surface these in the wiki — they came from the meeting transcripts:

- The simulator (AMLSim) and the production detector **share the same pattern definitions** via schema.json — this was never documented
- Transactions below **$500 skip graph traversal** entirely — performance optimization added in 2021, undocumented
- Layering thresholds (3 intermediaries, 5 hops) were **set in 2019 and never tuned**
- Round-trip rule generates **~40% false positives** from intra-company treasury movements
- False positive rate is **~68%** overall — target for new system is <30%
- The architect is leaving in **90 days**
- **3 years of labeled alert data** exists in the case management system for ML training

## New System Capabilities (to document in Migration Requirements)

- GNN-based transaction scoring (replaces hardcoded rules)
- XAI explainability for investigators (required by regulators)
- Beneficial ownership graph (missing from legacy system)
- SAR narrative generation (LLM-assisted)
- Model versioning and audit trail (legal requirement)
- Real-time scoring (replaces batch overnight runs)
