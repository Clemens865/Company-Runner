# Architecture Sketch: Company Runner

*Supporting document for [PRD.md](./PRD.md)*

---

## System Overview

```
+------------------------------------------------------------------+
|                        USER (Solopreneur)                        |
|                                                                  |
|   Invokes skills via Claude Code:                                |
|   /weekly-review  /marketing  /sales  /ceo-audit  /hr  etc.     |
+-------------------------------+----------------------------------+
                                |
                    Claude Code Skill Dispatch
                                |
+-------------------------------v----------------------------------+
|                     SKILLS LAYER (SKILL.md files)                |
|                                                                  |
|  +------------+  +----------+  +---------+  +--------+  +------+ |
|  |weekly-review|  |marketing |  |  sales  |  |  ceo   |  | hr   | |
|  |   SKILL.md |  | SKILL.md |  |SKILL.md |  |SKILL.md|  |SKILL | |
|  +-----+------+  +----+-----+  +----+----+  +---+----+  +--+---+ |
|        |               |            |            |           |    |
+--------+---------------+------------+------------+-----------+----+
         |               |            |            |           |
    READ | WRITE    READ | WRITE  READ|WRITE   READ|WRITE  READ|WRITE
         |               |            |            |           |
+--------v---------------v------------v------------v-----------v----+
|                  DOCUMENTATION LAYER (business-brain/)            |
|                                                                  |
|  business-brain/                                                 |
|  +-- context/                                                    |
|  |   +-- business-context.md        (user fills once)            |
|  |   +-- brand-voice.md             (curator: marketing)         |
|  |   +-- customer-profiles.md       (curator: sales)             |
|  +-- reviews/                                                    |
|  |   +-- 2026-03-27.md              (curator: weekly-review)     |
|  |   +-- ...                                                     |
|  +-- marketing/                                                  |
|  |   +-- strategy.md                                             |
|  |   +-- content-calendar.md                                     |
|  |   +-- campaigns/                                              |
|  +-- sales/                                                      |
|  |   +-- pipeline.md                                             |
|  |   +-- prospects/                                              |
|  +-- operations/                                                 |
|  |   +-- processes.md                                            |
|  |   +-- decisions-log.md                                        |
|  +-- strategy/                                                   |
|  |   +-- priorities.md                                           |
|  |   +-- competitive-landscape.md                                |
|  +-- communications/                                             |
|      +-- 2026-03-27-marketing-to-sales.md  (inter-skill comms)   |
|      +-- ...                                                     |
+------------------------------------------------------------------+
                                |
                          git version control
                          (implicit audit trail)
```

**Key architectural property:** There is no runtime, no server, no database. The entire system is files on disk, read and written by Claude Code skills. Git provides versioning, diffing, and rollback for free.

---

## Component Inventory

### C1: Skill Files (SKILL.md)

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Define the behavior, context-loading instructions, and output format for each business function |
| **Responsibilities** | (1) Declare what files to read on invocation. (2) Define the task the AI performs. (3) Specify where to write results. (4) Declare cross-function handoff rules. |
| **Inputs** | User invocation + arguments (e.g., `/marketing "draft Q2 newsletter"`), files from `business-brain/` |
| **Outputs** | New/updated markdown files in `business-brain/`, user-facing responses |
| **Recommendation** | **BUILD.** Core product. Hand-authored, tested skills. |

**Skill rollout by phase:**

| Skill | Phase | Curates | Est. Context Budget |
|-------|-------|---------|:-------------------:|
| `/weekly-review` | 1 | `reviews/`, reads everything | ~30K tokens |
| `/marketing` | 2 | `marketing/`, `context/brand-voice.md` | ~20K tokens |
| `/sales` | 2 | `sales/`, `context/customer-profiles.md` | ~20K tokens |
| `/operations` | 3 | `operations/` | ~20K tokens |
| `/ceo-audit` | 3 | Reads all summaries, writes `strategy/`, `communications/` | ~40K tokens |
| `/hr` | 3 | Recommends new skills, writes `operations/processes.md` | ~15K tokens |

---

### C2: Documentation Layer (business-brain/)

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Persistent, compounding knowledge base -- the actual product |
| **Responsibilities** | Store all business context, decisions, history, and inter-skill communication in human-readable markdown |
| **Inputs** | Writes from skills, manual user edits |
| **Outputs** | Context for every skill invocation; git history as audit trail |
| **Recommendation** | **BUILD.** Design the folder schema, seed with templates, ship with the skill files. |

**Design principles:**

1. Every file has exactly one curator skill responsible for keeping it current
2. Files are optimized for AI consumption (structured headers, consistent formatting)
3. Templates are pre-seeded with instructional comments that guide both user and AI
4. Total knowledge base must stay within context limits (see C5)

---

### C3: Communication Protocol (Inter-Skill Coordination)

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Allow skills to pass information to each other without synchronous coordination |
| **Responsibilities** | (1) Timestamped message files in `communications/`. (2) Standard format: FROM, TO, DATE, SUBJECT, BODY, ACTION-REQUESTED. (3) CEO audit skill reads all communications to detect patterns. |
| **Inputs** | Any skill can write a communication file when its work has cross-function implications |
| **Outputs** | Communication files read by target skill on next invocation |
| **Recommendation** | **BUILD.** Simple file-based protocol -- 1 day of design work. |

**Message format:**

```markdown
<!-- communications/2026-03-27-marketing-to-sales.md -->
# Inter-Function Communication

- **From:** marketing
- **To:** sales
- **Date:** 2026-03-27
- **Subject:** Q2 campaign launching -- expect inbound leads
- **Action Requested:** Update pipeline tracking for "Spring Launch" campaign source
- **Context:** [details]
- **Status:** pending | acknowledged | completed
```

---

### C4: Onboarding / Bootstrap System

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Get a new user from zero to first value in under 15 minutes |
| **Responsibilities** | (1) Copy/clone files into project. (2) Guide user through `business-context.md` setup. (3) Run first `/weekly-review` to demonstrate value immediately. |
| **Inputs** | User's business knowledge (entered conversationally) |
| **Outputs** | Populated `business-context.md`, first weekly review |
| **Recommendation** | **BUILD.** Critical activation path. 60% completion target depends on this. |

---

### C5: Context Management System

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Ensure accumulated knowledge stays within Claude Code's context window limits (~200K tokens per subagent) |
| **Responsibilities** | (1) Each skill defines its own context loading manifest. (2) Hierarchical summarization: detail files + summary files per section. (3) CEO skill reads summaries, not raw files. |
| **Inputs** | All files in `business-brain/` |
| **Outputs** | Summary files (e.g., `marketing/_summary.md`) updated by curator skills |
| **Recommendation** | **BUILD.** Lightweight -- each SKILL.md declares its read list. Summary generation is a curator responsibility, not a separate system. |

**Context budget per skill:**

| Skill | Reads | Est. Tokens | Budget Utilization |
|-------|-------|:-----------:|:------------------:|
| `/weekly-review` | `context/*`, `reviews/` (last 4), all `_summary.md` | ~30K | 15% |
| `/marketing` | `context/*`, `marketing/*` | ~20K | 10% |
| `/ceo-audit` | `context/*`, all `_summary.md`, `communications/*` | ~40K | 20% |

---

### C6: CEO Audit Skill

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Periodic strategic review that synthesizes across all business functions |
| **Responsibilities** | (1) Read all function summaries and communications. (2) Identify cross-function patterns, conflicts, opportunities. (3) Update `strategy/priorities.md`. (4) Flag issues for user attention. |
| **Inputs** | All `_summary.md` files, `communications/`, `reviews/`, `strategy/` |
| **Outputs** | Updated strategy docs, flagged items, one-page business dashboard |
| **Recommendation** | **BUILD.** Phase 3 -- depends on accumulated context from Phases 1-2. |

---

### C7: Git Integration (Audit Trail)

| Attribute | Detail |
|-----------|--------|
| **Purpose** | Version control provides free audit trail, rollback, and change tracking |
| **Responsibilities** | (1) Every skill's file changes trackable via git diff. (2) User can revert bad AI outputs. (3) EU AI Act compliance: full decision audit trail. |
| **Inputs** | Normal git operations on the project |
| **Outputs** | Commit history as business decision log |
| **Recommendation** | **INTEGRATE.** Git is already present in the user's workflow. Document the practice of committing after skill runs. |

---

## Data Flow

```
USER INPUT                    SKILL INVOCATION                 KNOWLEDGE BASE
-----------                   ----------------                 --------------

User types                    Claude Code loads
/weekly-review  ----------->  SKILL.md instructions
                                     |
                              Skill declares reads:
                              - business-brain/context/*
                              - business-brain/reviews/ (last 4)
                              - business-brain/*/_summary.md
                                     |
                              Claude reads files  <-----------  business-brain/
                                     |                          (existing knowledge)
                              AI processes:
                              - Analyzes context
                              - Compares to past reviews
                              - Identifies patterns
                              - Generates structured output
                                     |
                              Skill declares writes:
                              - business-brain/reviews/2026-03-27.md  (new review)
                              - business-brain/context/priorities.md   (updated)
                                     |
                              Claude writes files  ----------->  business-brain/
                                     |                          (knowledge COMPOUNDS)
                              Returns summary to user
                                     |
USER SEES RESULT  <-----------  "Here's your weekly review..."
                                     |
                              Optional: skill writes
                              communication file  ----------->  communications/
                              for other skills                  (cross-function signal)
```

**Compounding loop:** Each invocation reads accumulated context, produces better output because of that context, and writes new context that improves future invocations. This is the core flywheel.

---

## Key Technical Decisions

| # | Decision | Recommendation | Rationale |
|---|----------|----------------|-----------|
| 1 | **Folder structure** | Nested by business function (`marketing/`, `sales/`, etc.) | Each skill loads only its own domain (~20K tokens) instead of everything. Maps naturally to curator ownership. |
| 2 | **Inter-skill communication** | Shared files in `communications/` with timestamps | Zero-cost, auditable, asynchronous. Matches CEO-as-periodic-auditor model. No infrastructure required. |
| 3 | **Context management** | Selective reads + hierarchical summarization | Context overflow is the #1 technical risk. Selective reads keep skills fast. Summaries let CEO skill synthesize without loading everything. |
| 4 | **Skill architecture** | Monolithic with shared conventions | Claude Code does not support file includes or inheritance. Monolithic skills are copy-paste deployable. Shared behavior documented in `CONVENTIONS.md`. |
| 5 | **Knowledge base schema** | Structured templates with flexible sections | Templates provide AI-readable structure with human-editable flexibility. Serve as onboarding guides. |

---

## Build vs Buy vs Integrate

| Capability | Decision | Rationale |
|------------|----------|-----------|
| Skill files (SKILL.md) | BUILD | Core product. No equivalent exists. |
| Knowledge base schema | BUILD | `business-brain/` structure is unique to this product. |
| Communication protocol | BUILD | Simple file convention. 1 day of design. |
| Onboarding `/setup` skill | BUILD | Critical activation path. Must be tailored. |
| Context summarization | BUILD | Embedded in curator skill instructions. |
| AI processing engine | INTEGRATE | Claude Code IS the engine. |
| Version control / audit trail | INTEGRATE | Git. Already in user's workflow. |
| File system / persistence | INTEGRATE | Local filesystem. The OS provides this. |
| Distribution / packaging | INTEGRATE | GitHub repo or npm package. |
| Skill generation (Phase 5) | BUILD (later) | High risk, defer to Month 3+. |
| Simulation / war gaming | BUILD (later) | Depends on accumulated knowledge. Phase 4+. |

**Summary:** 5 BUILD now, 4 INTEGRATE, 2 BUILD later. Nothing to BUY. Zero infrastructure cost. Zero marginal API cost.

---

## Architecture Invariants (Non-Negotiable)

1. **Zero infrastructure.** No server, no database, no API, no build step. If it requires `npm install`, it has failed.
2. **Human-readable everything.** Every file readable and editable in any text editor.
3. **Git-versionable.** All state in files. All changes diffable. Rollback is `git checkout`.
4. **Independent skills.** Any skill works in isolation. `/weekly-review` never requires `/marketing`.
5. **AI drafts, human decides.** No skill auto-executes cross-function actions.

---

## Cost Estimation

### Infrastructure Cost: $0

No hosting, no database, no distribution cost. This is the entire point.

### API / Token Costs: $0 Marginal

Company Runner is parasitic on the user's existing Claude Code subscription. No additional API costs. Estimated weekly usage: ~5-7 invocations at ~20-40K tokens each, well within Pro subscription limits.

### Build Effort

| Component | Effort | Phase |
|-----------|--------|-------|
| Skill design and prompt engineering | 2-3 days per skill | 1-3 |
| Knowledge base schema design | 1-2 days | 1 |
| Template authoring | 1 day per function area | 2-3 |
| Communication protocol design | 1 day | 2 |
| Testing and iteration | 1 week | Ongoing |
| Documentation and README | 2-3 days | 1 |
| **Total to Phase 3 (6 skills + knowledge base)** | **~4-6 weeks** | |

---

*Architecture traced to [requirements.md](./requirements.md) constraints and [risks-and-priorities.md](./risks-and-priorities.md) risk mitigations. All structural decisions informed by idea-scout research dossier.*
