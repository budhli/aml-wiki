# aml-wiki — LLM-Maintained Knowledge Base

> **The Karpathy llm-wiki pattern applied to a legacy AML system.**  
> A local LLM reads raw sources — code, docs, meeting transcripts — and maintains a persistent, interlinked Obsidian wiki. Zero API costs. Nothing leaves your machine.

**[→ Interactive Lesson](https://aml-wiki.vercel.app)** | Built by [Varsha Shah](https://linkedin.com/in/varshashah)

---

## The Problem

A decade-old AML transaction monitoring system. The architect who built it is leaving in 90 days. His documentation: one Visio diagram. Every "how does this work?" question is a 2-hour meeting.

This repo is the solution.

## What This Does

Uses the [Karpathy llm-wiki pattern](https://github.com/karpathy) to extract 5 years of undocumented system knowledge from three sources:

| Source | What it contains |
|--------|-----------------|
| `raw/AMLSim/` | IBM's open-source AML simulator — the legacy codebase |
| `raw/docs/` | Sparse product documentation |
| `raw/meetings/` | Architecture meeting transcripts |

Output: a persistent Obsidian wiki with capability maps, gap analysis, architectural decisions, and migration requirements — all cross-linked and diagram-ready.

## Repo Structure

```
aml-wiki/
├── CLAUDE.md              # Wiki schema — tells Claude how to maintain the wiki
├── vercel.json            # Static hosting config
├── raw/
│   ├── AMLSim/            # IBM/AMLSim legacy codebase (git submodule)
│   ├── docs/              # Legacy product documentation
│   └── meetings/          # Architecture meeting transcripts
├── wiki/                  # Obsidian vault — LLM writes here
└── docs/
    ├── lesson.html        # Interactive step-by-step tutorial
    └── recording-lesson-plan.md
```

## How to Run

**Prerequisites:** Claude Code CLI, Obsidian

```bash
# 1. Clone this repo
git clone https://github.com/varshashah/aml-wiki
cd aml-wiki

# 2. Open wiki/ as an Obsidian vault
# Obsidian → Open folder as vault → select wiki/

# 3. Open Claude Code and ingest
claude
```

**Ingest prompt:**
```
Read all sources in raw/ — the AMLSim codebase, docs, and meeting transcripts.
Build the wiki following CLAUDE.md. Create: AML System Overview, a page per AML
pattern, Architectural Decisions, Gap Analysis, Existing Workflows, Data Model,
and Migration Requirements. Include Mermaid diagrams on every page that has a
process or structure. Cross-link with [[wikilinks]].
```

## What Claude Extracts

Running this on IBM/AMLSim surfaces:

- **8 AML detection patterns** — only 2 were in the docs
- **$500 transaction filter** — added 2021, never documented
- **Thresholds set in 2019** — 3 intermediaries, 5 hops, never tuned
- **Simulator/detector coupling** — undocumented architectural dependency
- **Root cause of 68% false positive rate** — missing beneficial ownership layer

## The CLAUDE.md Schema

The `CLAUDE.md` file is the key innovation. It tells Claude:
- What pages to create and maintain
- Which Mermaid diagrams are required on which pages
- How to cross-link pages with `[[wikilinks]]`
- What operations to perform: Ingest, Query, Lint

Every Claude Code session picks up exactly where the last one left off. The wiki compounds.

## Stack

| Tool | Purpose |
|------|---------|
| Claude Code | LLM that reads sources and writes wiki pages |
| Obsidian | Wiki viewer with graph view and Mermaid rendering |
| IBM/AMLSim | Reference legacy codebase |
| Mermaid | Diagrams rendered natively in Obsidian |

## Related

- [`llm-wiki`](https://github.com/varshashah/llm-wiki) — the Ollama/RAG version of this pipeline (Python, fully local)
- [Karpathy llm-wiki pattern](https://github.com/karpathy)
- [IBM/AMLSim](https://github.com/IBM/AMLSim)
