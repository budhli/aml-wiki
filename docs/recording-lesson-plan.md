# Recording Lesson Plan — llm-wiki AML Demo
**Total recording time:** ~8 minutes  
**Tool:** Claude Code in terminal + Obsidian side by side

---

## Before You Hit Record

Make sure:
- [ ] `~/lessons/aml-wiki/` is open in Claude Code
- [ ] Obsidian is open with `wiki/` as the vault
- [ ] Obsidian graph view is open in one tab
- [ ] Terminal and Obsidian are side by side on screen
- [ ] Font size is large enough to read on video

---

## Lesson 1 — Set the Scene (60 sec)
*Narrate this while showing the folder structure in terminal*

**Say:**
> "This is a legacy AML codebase — IBM's AMLSim. 5 years of hardcoded detection rules. No documentation. The architect who built it is leaving in 90 days."
> "I have three sources: the code, some sparse docs, and meeting transcripts. I'm going to use llm-wiki — Andrej Karpathy's pattern for LLM-maintained knowledge bases — to extract everything the system knows."
> "No API costs. Runs fully local with Ollama."

**Type in terminal:**
```
ls raw/
ls raw/AMLSim/scripts/
ls raw/meetings/
```

---

## Lesson 2 — Ingest the Sources (90 sec)
*This is the core demo moment*

**Say:**
> "I'm going to tell Claude to read everything — the codebase, the docs, and the meeting transcripts — and build a wiki in Obsidian."

**Type in Claude Code:**
```
Read all sources in raw/ — the AMLSim codebase, docs, and meeting transcripts. 
Then build the wiki following the CLAUDE.md schema. Start with the AML System Overview, 
then create individual pages for each AML pattern, the architectural decisions, 
gap analysis, existing workflows, and migration requirements. 
Include Mermaid diagrams on every page that has a process or structure.
```

*Let Claude run — switch attention to Obsidian as pages appear*

**Say:**
> "Watch Obsidian on the right — pages are being written in real time."

---

## Lesson 3 — Show the Graph View (60 sec)
*Switch to Obsidian graph view*

**Say:**
> "This is what the system knows — every page connected to every other page."
> "Patterns link to gaps. Decisions link to risks. Requirements link back to what we learned from the code."
> "This is what 40 meetings couldn't produce in 6 months."

*Click around — show a pattern page, then click through to gap analysis*

---

## Lesson 4 — The Architectural Secrets (90 sec)
*The most compelling part — what the code knew that nobody documented*

**Type in Claude Code:**
```
What architectural decisions were made in this system that were never written down?
```

*Show the answer — highlight these specific findings:*
- The $500 transaction filter added in 2021
- Thresholds set in 2019, never tuned
- Simulator and detector sharing the same pattern definitions

**Say:**
> "These aren't things anyone told me. The LLM read the code and the meeting transcripts and surfaced them."
> "The architect confirmed every single one."

---

## Lesson 5 — Show a Diagram (45 sec)
*Open Migration Requirements or Existing Workflows in Obsidian*

**Say:**
> "Every wiki page that has a process or structure has a diagram — generated automatically."

*Switch to Reading View — show the Mermaid diagram rendering*

**Say:**
> "This is the migration plan: shadow mode, parallel validation, cutover. Built from what we learned about the legacy system — not invented from scratch."

---

## Lesson 6 — The New Requirements (60 sec)
*Open Migration Requirements page in Obsidian*

**Say:**
> "This is what we're building next. Not a patch of the old system — a greenfield AI-native AML platform."
> "GNN-based detection to replace hardcoded rules. Explainable AI so investigators can answer to regulators. Beneficial ownership graph — the gap that was causing 40% false positives."
> "The legacy system taught us what to build. The wiki is the handoff document."

---

## Lesson 7 — The Karpathy Insight (30 sec)
*Stay on Obsidian, show graph view one more time*

**Say:**
> "The difference between this and a regular AI chat is: nothing disappears. Every question filed back as a page. Every source adds to it. The wiki compounds."
> "Andrej Karpathy called this pattern llm-wiki. The LLM is the programmer. Obsidian is the IDE. The wiki is the codebase."

---

## Closing Line
> "I'll put the repo link in the comments. What legacy system would you throw this at?"

---

## Post-Recording Checklist
- [ ] Trim dead air between Claude responses
- [ ] Add captions for the narration
- [ ] Screenshot the Obsidian graph view for the LinkedIn post thumbnail
- [ ] Export one wiki page with a diagram as a static image for Post 2
