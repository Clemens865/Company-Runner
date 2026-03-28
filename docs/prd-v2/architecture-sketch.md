# Company Runner v2 -- Architecture Sketch

*Supporting document for [PRD.md](./PRD.md)*
*Generated: 2026-03-28*

---

## 1. System Overview

```
                         USER (solopreneur)
                              |
                     invokes /department-skill
                              |
                    +---------v----------+
                    |   Claude Code CLI  |
                    |  .claude/commands/ |
                    +---------+----------+
                              |
               reads skill definition (SKILL.md)
                              |
          +-------------------v--------------------+
          |          SKILL EXECUTION LAYER          |
          |                                         |
          |  1. Load registry.md (who exists)       |
          |  2. Load shared context                 |
          |  3. Load own workspace                  |
          |  4. Check requests/ inbox               |
          |  5. Do work                             |
          |  6. Write outputs to own workspace      |
          |  7. File requests to other departments  |
          |  8. Update own _summary.md              |
          +-------------------+--------------------+
                              |
          +-------------------v--------------------+
          |        company-runner/ FILESYSTEM        |
          |                                         |
          |  context/          Shared business brain |
          |  registry.md       Department manifest   |
          |  requests/         Inter-dept queue       |
          |  ceo/              CEO workspace          |
          |  marketing/        Marketing workspace    |
          |  sales/            Sales workspace        |
          |  finance/          Finance workspace      |
          |  service/          Service workspace      |
          |  support/          Support workspace      |
          |  hr/               HR workspace           |
          +--------------------------------------------+
```

### Single Invocation Sequence

```
User runs: /marketing-curator

  1. Skill reads company-runner/registry.md
     -> Learns: sales exists, finance exists, CEO exists, etc.
     -> Learns: what each department can do

  2. Skill reads company-runner/context/business-context.md
     -> Loads shared business identity, brand voice, etc.

  3. Skill reads company-runner/marketing/**
     -> Own workspace: MEMORY.md, _summary.md, recent sessions

  4. Skill reads company-runner/requests/
     -> Filters for: TO=marketing, STATUS=pending
     -> Example: CEO requested Q2 content plan

  5. Skill reads company-runner/*/_summary.md (other depts, summaries only)
     -> Gets cross-functional awareness without loading full files

  6. Skill does its work (conversation with user)

  7. Skill writes outputs:
     -> company-runner/marketing/MEMORY.md (append)
     -> company-runner/marketing/_summary.md (update)
     -> company-runner/marketing/sessions/YYYY-MM-DD-summary.md (create)
     -> company-runner/marketing/outputs/[artifacts].md (create)

  8. If cross-functional need identified:
     -> Asks user: "Should I request pipeline data from Sales?"
     -> If approved: writes company-runner/requests/REQ-20260327-001.md

  9. Skill summarizes session to user
```

---

## 2. Component Inventory

### 2.1 Workspace Root: `company-runner/`

The top-level directory replaces v1's `business-brain/`. The rename signals the architectural shift from "knowledge base" to "operating company."

```
company-runner/
├── context/                    # SHARED -- business identity, read by all
│   ├── business-context.md     # Core business profile (from /company-setup)
│   └── strategy.md             # Current strategic priorities (from /ceo)
├── registry.md                 # SHARED -- department manifest
├── requests/                   # SHARED -- inter-department request queue
│   ├── REQ-20260327-001.md     # Individual request files
│   ├── REQ-20260327-002.md
│   └── archive/                # Completed/rejected requests
├── ceo/                        # CEO workspace
│   ├── _summary.md
│   ├── MEMORY.md
│   ├── sessions/
│   ├── outputs/
│   └── directives/
├── marketing/                  # Marketing workspace
│   ├── _summary.md
│   ├── MEMORY.md
│   ├── sessions/
│   └── outputs/
├── sales/                      # Sales workspace
│   ├── _summary.md
│   ├── MEMORY.md
│   ├── sessions/
│   └── outputs/
├── finance/                    # Finance workspace
│   ├── _summary.md
│   ├── MEMORY.md
│   ├── sessions/
│   └── outputs/
├── service/                    # Service workspace
│   ├── _summary.md
│   ├── MEMORY.md
│   ├── sessions/
│   └── outputs/
├── support/                    # Support workspace
│   ├── _summary.md
│   ├── MEMORY.md
│   ├── sessions/
│   └── outputs/
└── hr/                         # HR workspace
    ├── _summary.md
    ├── MEMORY.md
    ├── sessions/
    └── outputs/
```

### 2.2 Registry (`registry.md`)

Single source of truth for department discovery. Every skill reads this file first. This is the "service registry" -- the mechanism by which departments know each other exist and what they can do.

### 2.3 Request Queue (`requests/`)

Flat directory of markdown files. Each file is one request from one department to another. Naming convention encodes date and sequence for chronological ordering. No subdirectories for routing -- filtering is by file content (FROM/TO fields), not folder structure.

### 2.4 Shared Context (`context/`)

Read-only for all departments except CEO (who updates `strategy.md`) and `/company-setup` (which updates `business-context.md`). This is the business identity layer that grounds every department's output.

### 2.5 Department Workspaces

Each department owns its workspace exclusively. Other departments read only `_summary.md` from foreign workspaces. This enforces data ownership.

Standard files in every workspace:
- `_summary.md` -- Public-facing summary. The only file other departments read. Updated at end of every session.
- `MEMORY.md` -- Accumulated knowledge. Private to the department. Read at session start, appended at session end.
- `sessions/` -- Dated session logs. Private. Append-only.
- `outputs/` -- Deliverables and artifacts. Private.

---

## 3. Data Flow

### 3.1 Read Paths

```
                    SHARED (read by all)
                    ┌─────────────────┐
                    │ context/        │
                    │   business-     │──── All departments read this
                    │   context.md    │
                    │                 │
                    │ context/        │
                    │   strategy.md   │──── All departments read this
                    │                 │
                    │ registry.md     │──── All departments read this
                    │                 │
                    │ requests/       │──── Each dept filters for TO=self
                    └─────────────────┘

                    CROSS-DEPARTMENT (summary only)
                    ┌─────────────────┐
                    │ */_summary.md   │──── Read other depts' summaries
                    └─────────────────┘    (NEVER full workspace files)

                    OWN WORKSPACE (full access)
                    ┌─────────────────┐
                    │ {dept}/**       │──── Full read/write to own files
                    └─────────────────┘
```

### 3.2 Write Paths

| Writer | Target | Trigger |
|--------|--------|---------|
| Any department | `own-workspace/**` | Every session |
| Any department | `own-workspace/_summary.md` | End of every session |
| Any department | `own-workspace/MEMORY.md` | End of every session (append) |
| Any department | `own-workspace/sessions/` | End of every session (new file) |
| Any department | `requests/REQ-*.md` | When cross-functional need arises (user-approved) |
| CEO | `context/strategy.md` | After audits or strategic sessions |
| `/company-setup` | `context/business-context.md` | During setup or updates |

### 3.3 Information Flow Example: Campaign Launch

```
Step 1: User runs /marketing-curator
        Marketing drafts Q2 campaign plan
        Marketing asks: "Should I request pipeline data from Sales?"
        User approves

Step 2: Marketing writes requests/REQ-20260327-001.md
        FROM: marketing | TO: sales | TYPE: data-request
        "What are the top 3 prospect segments by deal size?"

Step 3: User runs /sales-tracker
        Sales loads requests/, finds REQ-20260327-001.md
        Sales pulls data from its workspace
        Sales writes response into the request file (STATUS: completed)

Step 4: User runs /marketing-curator again
        Marketing reads completed request
        Marketing incorporates pipeline data into campaign targeting

Step 5: User runs /ceo-audit (monthly)
        CEO reads all _summary.md files
        CEO sees marketing campaign aligned with sales pipeline data
        CEO notes positive cross-functional coordination
```

---

## 4. Inter-Department Communication Protocol

### 4.1 Request File Format

Filename: `REQ-{YYYYMMDD}-{NNN}.md`

```markdown
# Request: REQ-20260327-001

| Field    | Value                                              |
|----------|----------------------------------------------------|
| FROM     | marketing                                          |
| TO       | sales                                              |
| DATE     | 2026-03-27                                         |
| TYPE     | data-request                                       |
| PRIORITY | normal                                             |
| STATUS   | pending                                            |

## Request

What are the top 3 prospect segments by deal size? Marketing needs this
to target the Q2 content campaign at the highest-value audience segments.

## Context

Marketing is planning a Q2 content campaign focused on case studies.
Knowing which segments have the largest deals helps us choose which
customer stories to develop.

## Response

<!-- Filled by responding department -->
```

### 4.2 Field Specifications

**FROM** -- Department slug of the requester. Must match a department in `registry.md`.

**TO** -- Department slug of the responder. Must match a department in `registry.md`. Use `all` for broadcast requests (CEO directives).

**DATE** -- ISO date of request creation.

**TYPE** -- One of:

| Type | Description | Example |
|------|-------------|---------|
| `data-request` | Request for specific data or metrics | "What's current pipeline value?" |
| `status-request` | Request for department status update | "Where are we on Q2 targets?" |
| `action-request` | Request that the other department do something | "Draft social copy for this launch" |
| `escalation` | Flagging an issue that needs attention | "Recurring customer complaint about X" |
| `fyi` | Informational, no response needed | "New campaign launching next week" |
| `directive` | CEO instruction (FROM: ceo only) | "All departments: Q2 priority is retention" |

**PRIORITY** -- One of: `low`, `normal`, `high`, `urgent`. Skills surface `high` and `urgent` requests prominently.

**STATUS** -- One of:

| Status | Meaning |
|--------|---------|
| `pending` | Awaiting response |
| `in-progress` | Responder acknowledged, working on it |
| `completed` | Response provided |
| `declined` | Responder cannot fulfill (with reason) |
| `archived` | Moved to `requests/archive/` after resolution |

### 4.3 Response Format

The responding department appends to the same file under `## Response`:

```markdown
## Response

**Responded by:** sales
**Response date:** 2026-03-28

Top 3 prospect segments by deal size:
1. Enterprise SaaS ($50K+ ACV) -- 4 active deals
2. E-commerce Mid-Market ($15-30K) -- 7 active deals
3. Agency/Consultancy ($10-20K) -- 12 active deals

Recommend targeting Enterprise for case studies (higher authority)
and E-commerce for tactical content (larger audience).
```

After writing the response, the responder updates STATUS to `completed`.

### 4.4 Request Discovery Protocol

Every department skill, on every invocation:

```
1. Read requests/ directory listing
2. Filter for files where TO matches own department slug (or TO=all)
3. Filter for STATUS=pending or STATUS=in-progress
4. Sort by PRIORITY (urgent > high > normal > low), then DATE (oldest first)
5. Present to user:
   - Urgent/High: "You have a high-priority request from [dept]: [summary]"
   - Normal/Low: "There are [N] pending requests. Want to review them?"
6. User decides whether to address now or defer
```

### 4.5 Request Lifecycle

```
  Created (pending)
       |
       v
  Discovered by target department on next invocation
       |
       +--> User defers: stays pending
       |
       +--> User addresses:
              |
              +--> STATUS: in-progress (if multi-step)
              |         |
              |         v
              |    STATUS: completed (response written)
              |
              +--> STATUS: completed (response written immediately)
              |
              +--> STATUS: declined (with reason)
              |
              v
         Moved to requests/archive/
```

### 4.6 Human-in-the-Loop Guarantee

Two mandatory approval gates:

1. **Creation gate:** A department never writes a request file without asking the user first.
2. **Response gate:** When a department discovers an incoming request, it presents it to the user. The user decides whether to respond now, defer, or decline.

---

## 5. Department Registry Format

File: `company-runner/registry.md`

```markdown
# Department Registry

*Last updated: 2026-03-27*
*Total departments: 7*

This file is the service discovery mechanism for Company Runner.
Every department skill reads this file to learn what other departments
exist and what capabilities they offer.

---

## ceo
- **Skill:** /ceo-audit
- **Role:** Strategic oversight, cross-functional synthesis, directive-setting
- **Cadence:** Monthly (audit), ad-hoc (directives)
- **Can provide:** Strategic priorities, cross-department pattern analysis
- **Can receive:** Status updates, escalations, data from all departments
- **Workspace:** company-runner/ceo/

## marketing
- **Skill:** /marketing-curator
- **Role:** Content strategy, brand voice, campaign planning
- **Cadence:** Weekly or ad-hoc
- **Can provide:** Content plans, campaign briefs, brand guidelines
- **Can receive:** Pipeline data (sales), budget constraints (finance), feedback (support)
- **Workspace:** company-runner/marketing/

## sales
- **Skill:** /sales-tracker
- **Role:** Pipeline management, prospect tracking, deal analysis
- **Cadence:** Weekly or ad-hoc
- **Can provide:** Pipeline data, prospect segments, win/loss analysis
- **Can receive:** Campaign plans (marketing), pricing guidance (finance)
- **Workspace:** company-runner/sales/

## finance
- **Skill:** /finance-tracker
- **Role:** Revenue tracking, expense management, forecasting
- **Cadence:** Monthly or ad-hoc
- **Can provide:** Budget status, financial forecasts, pricing analysis
- **Can receive:** Revenue data (sales), campaign ROI (marketing)
- **Workspace:** company-runner/finance/

## service
- **Skill:** /service-curator
- **Role:** Client delivery, project tracking, satisfaction monitoring
- **Cadence:** Weekly or ad-hoc
- **Can provide:** Client status, delivery timelines, satisfaction scores
- **Can receive:** New deals (sales), budget constraints (finance)
- **Workspace:** company-runner/service/

## support
- **Skill:** /support-tracker
- **Role:** Customer issue tracking, FAQ management, escalation routing
- **Cadence:** As needed
- **Can provide:** Issue trends, FAQ updates, customer sentiment
- **Can receive:** Product updates (service), volume alerts (marketing)
- **Workspace:** company-runner/support/

## hr
- **Skill:** /hr-scout
- **Role:** Capability gap analysis, skill usage patterns
- **Cadence:** Monthly or quarterly
- **Can provide:** Capability gap reports, usage analytics, skill recommendations
- **Can receive:** Staffing needs signals from all departments
- **Workspace:** company-runner/hr/
```

### Registry Rules

1. The registry is human-editable. Users can add, remove, or rename departments.
2. Department slugs must be lowercase, alphanumeric, no spaces.
3. The `Can provide` / `Can receive` fields are the "API contract."
4. `/company-setup` creates the initial registry. DS-10 ensures self-healing.
5. Adding a new department: (a) add entry to registry, (b) create skill file in `.claude/commands/`, (c) workspace auto-creates on first invocation.

---

## 6. Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Root directory name** | `company-runner/` | Signals the shift from "knowledge base" to "operating company." Clean break from v1's `business-brain/`. |
| **Request storage** | Flat directory, one file per request | Simple, scannable, git-friendly. Filtering by content is sufficient at expected volumes (<50 active requests). |
| **Request naming** | `REQ-{YYYYMMDD}-{NNN}.md` | Chronologically sortable. Sequence number handles multiple requests per day. Human-readable. |
| **Cross-department reads** | Summary-only (`_summary.md`) | Enforces data ownership. Prevents context window bloat. Summaries are the "public API." |
| **Request creation** | Always requires user approval | Non-negotiable for trust. "AI drafts, you decide." |
| **Registry format** | Single markdown file | Readable, versionable. At 7 departments, perfectly manageable. |
| **Workspace auto-creation** | Each skill creates on first invocation | Zero setup friction. Progressive adoption. |
| **CEO role** | Periodic auditor, not router | Research-validated. Request queue handles routing. CEO synthesizes. |
| **v1 migration** | `/company-migrate` skill | Non-destructive migration preserving all v1 data. |
| **Archival strategy** | `requests/archive/` and per-dept `archive/` | Keeps active directories lean while preserving audit trail. |

---

## 7. Build vs Integrate Analysis

| Component | Decision | Details |
|-----------|----------|---------|
| **Department skills** | BUILD | Each is a `.claude/commands/*.md` file. Core product. |
| **Request queue** | BUILD | Markdown files in `requests/`. Filesystem IS the queue. |
| **Registry** | BUILD | Single markdown file. |
| **Workspace structure** | BUILD | Directory conventions and auto-creation in each skill. |
| **Context loading** | BUILD | Hierarchical read strategy encoded in skill instructions. |
| **Session logging** | BUILD | Append-only markdown. Proven v1 pattern. |
| **Git integration** | INTEGRATE | Claude Code already runs in git repos. |
| **File operations** | INTEGRATE | Claude Code's built-in Read/Write/Edit tools. |
| **AI reasoning** | INTEGRATE | Claude's native capabilities. Skills are prompt engineering. |
| **Web research** | INTEGRATE | Claude Code's WebSearch/WebFetch tools. |
| **Migration from v1** | BUILD | `/company-migrate` skill. |
| **User interface** | INTEGRATE | Claude Code's terminal. No web UI needed. |

### What We Explicitly Do NOT Build

- **No message broker / event bus.** The filesystem is the bus.
- **No database.** Markdown files. Queryable by reading.
- **No API layer.** Skills communicate through files.
- **No authentication.** Single-user system.
- **No real-time notifications.** Async by design.

---

## 8. Architecture Invariants

These rules must hold true across every skill and every future extension.

| # | Invariant | Description |
|---|-----------|-------------|
| I1 | Zero Infrastructure | No servers, databases, background processes, or subscriptions. Just markdown + skill files. |
| I2 | Human Approval | No cross-department action without explicit user approval during the active session. |
| I3 | Data Ownership | Each department writes only to its own workspace and shared `requests/`. |
| I4 | Summary-Only Cross-Reads | Foreign workspace access is limited to `_summary.md`. Never full files (except CEO). |
| I5 | Every Session Leaves a Trace | Every invocation appends to MEMORY.md, creates a session log, and updates `_summary.md`. |
| I6 | Progressive Adoption | The system must function with a single department. More departments are additive, not required. |
| I7 | Governance by Default | Every action is a dated markdown file in a git-trackable directory. |
| I8 | Context Budget Discipline | No single invocation loads more than 40K tokens. Two-pass strategy for deep investigations. |
| I9 | Stateless Skills, Stateful Filesystem | Skills carry no state between invocations. All state lives in files. |
| I10 | "Specialist" Not "Department" | User-facing language uses specialist framing, never corporate org-chart language. |

---

## Appendix A: Workspace Auto-Creation Template

When a department skill is invoked and its workspace does not exist:

```
company-runner/{dept}/
├── _summary.md          # Public summary (other depts read this)
├── MEMORY.md            # Accumulated knowledge (private)
├── sessions/            # Session logs (private)
└── outputs/             # Deliverables (private)
```

Initial `_summary.md`:
```markdown
# {Department Name} -- Summary

*Last updated: {date}*
*Status: New -- no sessions yet*

## Current State
No activity recorded yet. Run /{skill-name} to get started.

## Key Metrics
<!-- Updated after each session -->

## Recent Activity
<!-- Populated by session log entries -->
```

---

## Appendix B: Migration Path from v1

The `/company-migrate` skill handles the transition from `business-brain/` to `company-runner/`:

| v1 Location | v2 Location | Action |
|-------------|-------------|--------|
| `business-brain/context/business-context.md` | `company-runner/context/business-context.md` | Copy |
| `business-brain/marketing/*` | `company-runner/marketing/*` | Copy, generate `_summary.md` and `MEMORY.md` |
| `business-brain/sales/*` | `company-runner/sales/*` | Copy, generate `_summary.md` and `MEMORY.md` |
| `business-brain/finance/*` | `company-runner/finance/*` | Copy, generate `_summary.md` and `MEMORY.md` |
| `business-brain/service/*` | `company-runner/service/*` | Copy, generate `_summary.md` and `MEMORY.md` |
| `business-brain/support/*` | `company-runner/support/*` | Copy, generate `_summary.md` and `MEMORY.md` |
| `business-brain/communications/*` | `company-runner/requests/archive/` | Convert to request format, mark archived |
| `business-brain/reviews/*` | `company-runner/ceo/outputs/` | Copy into CEO workspace |
| (new) | `company-runner/registry.md` | Generate from detected departments |

Migration is non-destructive: `business-brain/` is preserved. User can delete it when satisfied.

---

## Appendix C: CEO Orchestration Patterns

The CEO skill has elevated capabilities:

1. **Broadcast directives:** Can create requests with `TO: all`.
2. **Commission reports:** Can request status updates from specific departments.
3. **Strategy updates:** Only department authorized to write `context/strategy.md`.
4. **Full summary access:** Reads all `_summary.md` files as standard practice.
5. **Two-pass deep reads:** Can selectively load full workspace files from departments flagged during summary pass.

The CEO does NOT:
- Route messages between departments (they use the request queue directly)
- Auto-approve or auto-reject requests
- Operate on a background schedule (invoked by user)
- Modify other departments' workspaces

---

*Cross-references: [PRD.md](./PRD.md) | [User Journeys](./user-journeys.md) | [Requirements](./requirements.md) | [Risks & Priorities](./risks-and-priorities.md) | [Validation Plan](./validation-plan.md)*
