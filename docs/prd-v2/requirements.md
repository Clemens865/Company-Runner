# Company Runner v2 -- Structured Requirements

*Supporting document for [PRD.md](./PRD.md)*
*Generated: 2026-03-28*

---

## Requirement Counts

| Category | Must | Should | Could | Total |
|----------|:----:|:------:|:-----:|:-----:|
| Company Setup (CS) | 5 | 1 | 0 | 6 |
| Department Workspace (DW) | 5 | 2 | 0 | 7 |
| Inter-Department Communication (IC) | 5 | 3 | 0 | 8 |
| Department Skills (DS) | 7 | 1 | 1 | 9 |
| Cross-Functional Operations (XF) | 5 | 2 | 0 | 7 |
| Non-Functional (NF) | 4 | 4 | 0 | 8 |
| Data Requirements (DR) | 7 | 1 | 0 | 8 |
| Constraints (CN) | 7 | 1 | 0 | 8 |
| **Total** | **45** | **15** | **1** | **61** |

---

## 1. Company Setup (CS)

### CS-01: Interactive First-Run Bootstrap [Must]
The system shall provide a `/company-setup` skill that interactively captures business context through a guided conversation (not a blank markdown file). The skill shall ask no more than 10 questions and complete in under 5 minutes.

**Acceptance criteria:** A new user with no prior files can invoke `/company-setup` and produce a valid `company-runner/context/business-context.md` within a single session. Setup completion rate is measurable.

### CS-02: Business Context File Generation [Must]
`/company-setup` shall generate `company-runner/context/business-context.md` containing at minimum: business name, industry, revenue range, target customers, core offerings, competitive positioning, and current priorities.

**Acceptance criteria:** The generated file parses as valid markdown, contains all required sections, and is human-readable without tooling.

### CS-03: Department Registry Creation [Must]
On first run, `/company-setup` shall create `company-runner/registry.md` listing all available departments with: department name, skill invocation command, capability summary (one sentence), and workspace path.

**Acceptance criteria:** `registry.md` exists after setup, lists at least 7 departments, and each entry contains all four required fields.

### CS-04: Progressive Disclosure of Departments [Must]
`/company-setup` shall recommend a starting department based on the user's stated priorities. The system shall not require all departments to be active.

**Acceptance criteria:** The setup output includes a prioritized recommendation of which 1-2 departments to invoke first, with reasoning tied to the user's stated business needs.

### CS-05: Idempotent Re-Run [Should]
Running `/company-setup` on an existing installation shall offer to update `business-context.md` without destroying existing department workspaces or accumulated knowledge.

**Acceptance criteria:** Re-running setup on a system with 30+ days of accumulated files preserves all department workspace contents and session logs.

### CS-06: Minimal Directory Scaffold [Must]
`/company-setup` shall create the following directory structure:
- `company-runner/context/` (shared business context)
- `company-runner/registry.md` (department manifest)
- `company-runner/requests/` (inter-department communication inbox)

**Acceptance criteria:** All three paths exist after setup. No department-specific directories are created until that department is first invoked (see DW-01).

---

## 2. Department Workspace (DW)

### DW-01: Auto-Creation on First Invocation [Must]
Each department skill shall create its own workspace directory (`company-runner/{dept}/`) on first invocation. No manual folder creation shall be required.

**Acceptance criteria:** Invoking `/marketing-curator` on a fresh system creates `company-runner/marketing/` with the required subdirectory structure before producing any output.

### DW-02: Standard Workspace Structure [Must]
Every department workspace shall contain at minimum:
- `MEMORY.md` -- accumulated knowledge and context for this department
- `sessions/` -- dated session logs (`YYYY-MM-DD-summary.md`)
- `outputs/` -- deliverables and artifacts produced by the department

**Acceptance criteria:** After first invocation of any department skill, all three items exist within that department's workspace directory.

### DW-03: Session Logging [Must]
Every department skill invocation shall produce a dated session log in `{dept}/sessions/` recording: date, task performed, key inputs used, outputs produced, and any inter-department requests made or received.

**Acceptance criteria:** After each skill invocation, a new file exists in `sessions/` with a date-stamped filename containing all five required fields.

### DW-04: MEMORY.md Progressive Accumulation [Must]
Each department skill shall read its `MEMORY.md` at session start and append relevant new insights, decisions, and context at session end. MEMORY.md shall be structured with dated sections.

**Acceptance criteria:** After three invocations of the same department skill across different days, MEMORY.md contains three distinct dated sections with non-duplicated content.

### DW-05: Context Hygiene -- Summarization [Must]
When a department's `MEMORY.md` exceeds 3,000 words, the skill shall offer to archive older sections to `{dept}/archive/` and replace them with a one-paragraph summary.

**Acceptance criteria:** A MEMORY.md file with 4,000+ words triggers an archival prompt. After archival, MEMORY.md is under 2,000 words and `archive/` contains the full original sections.

### DW-06: Staleness Detection [Should]
When a department skill is invoked and its MEMORY.md was last modified more than 14 days ago, the skill shall display a staleness warning.

**Acceptance criteria:** A department not invoked for 15+ days displays the staleness warning on next invocation, including the exact last-modified date.

### DW-07: Workspace Isolation [Must]
Department skills shall only write to their own workspace directory and to `company-runner/requests/`. No department skill shall directly modify another department's files.

**Acceptance criteria:** Code review of all department skills confirms no write operations target paths outside `company-runner/{own-dept}/` and `company-runner/requests/`.

---

## 3. Inter-Department Communication (IC)

### IC-01: Request File Format [Must]
Inter-department requests shall be structured markdown files placed in `company-runner/requests/` with the naming convention: `REQ-{YYYYMMDD}-{NNN}.md`. Each request file shall contain: requesting department, target department, request type, specific ask, context summary, and priority.

**Acceptance criteria:** A request file generated by the Marketing skill targeting Sales parses correctly, contains all six required fields, and follows the naming convention.

### IC-02: Response File Format [Must]
Responses to inter-department requests shall be appended to the original request file under a `## Response` section. Each response shall contain: responding department, response date, response status (fulfilled, partial, declined, needs-clarification), and response content.

**Acceptance criteria:** A response appended to a request file contains all required fields and the request STATUS is updated to `completed`.

### IC-03: Request Discovery [Must]
When a department skill is invoked, it shall check `company-runner/requests/` for any pending requests addressed to it. Pending requests shall be surfaced to the user at session start.

**Acceptance criteria:** A pending request placed in `requests/` before invoking the target department is displayed to the user within the first 10 lines of skill output.

### IC-04: Human Approval for Cross-Department Actions [Must]
No department skill shall autonomously fulfill another department's request. The skill shall present the request to the user and ask for approval before generating a response.

**Acceptance criteria:** An incoming request is presented with an explicit approval prompt. No response is created without user confirmation.

### IC-05: Request Acknowledgment [Should]
When a department skill discovers a pending request, it shall note the request as seen, even if not yet fulfilled.

**Acceptance criteria:** After invoking a department with a pending request, an acknowledgment is recorded regardless of whether the user chose to fulfill the request.

### IC-06: Communication Log [Should]
Each department shall maintain a `{dept}/comms-log.md` summarizing all requests sent and received, with dates, counterparties, and outcomes.

**Acceptance criteria:** After three inter-department exchanges involving Marketing, `marketing/comms-log.md` contains three dated entries with correct counterparty names and outcome statuses.

### IC-07: No Direct File Writes Across Departments [Must]
The inter-department protocol shall be the only mechanism for cross-department data exchange. Skills shall never read another department's MEMORY.md directly (except CEO, per DS-01).

**Acceptance criteria:** Code review confirms that non-CEO department skills contain no file read operations targeting other departments' workspace directories (except `_summary.md`).

### IC-08: Collision-Free File Naming [Must]
The sequence-number naming convention (`REQ-{YYYYMMDD}-{NNN}`) shall prevent file collisions. If a file with the same name already exists, the system shall increment the sequence number.

**Acceptance criteria:** Two requests generated on the same day produce two distinct files with no data loss.

---

## 4. Department Skills (DS)

### DS-01: CEO Skill [Must]
The `/ceo-audit` skill shall:
- Read `company-runner/context/business-context.md` for strategic grounding
- Read `company-runner/registry.md` to know all active departments
- Have read access to all department MEMORY.md files (exception to IC-07)
- Commission reports from any department via the request protocol
- Produce a cross-functional strategic synthesis
- Flag departments with stale context (last modified >14 days)
- Operate on a periodic cadence (weekly or monthly), not as a real-time coordinator
- Write its output to `company-runner/ceo/outputs/`

**Acceptance criteria:** A CEO audit on a system with 4+ active departments produces a synthesis document referencing specific data points from each department and flagging any with stale MEMORY.md files.

### DS-02: Marketing Skill [Must]
The `/marketing-curator` skill shall maintain marketing knowledge, produce content briefs and campaign analyses, and communicate with Sales and Finance via the request protocol.

**Acceptance criteria:** Marketing skill reads its MEMORY.md, produces a dated output artifact, and can generate a well-formed request to Sales for pipeline data.

### DS-03: Sales Skill [Must]
The `/sales-tracker` skill shall maintain pipeline data, produce deal assessments and strategy recommendations, and communicate with Marketing and Service via the request protocol.

**Acceptance criteria:** Sales skill maintains pipeline data in MEMORY.md and can generate a structured handoff request to Service for a closed deal.

### DS-04: Finance Skill [Must]
The `/finance-tracker` skill shall maintain financial data, produce summaries and forecasts, and communicate with Sales and Marketing via the request protocol.

**Acceptance criteria:** Finance skill produces a dated financial summary and can respond to a budget request from Marketing.

### DS-05: Service Delivery Skill [Must]
The `/service-curator` skill shall maintain engagement data, produce delivery plans, and communicate with Sales and CEO via the request protocol.

**Acceptance criteria:** Service skill can receive a handoff request from Sales and produce an engagement onboarding plan.

### DS-06: Support Skill [Must]
The `/support-tracker` skill shall maintain issue patterns and resolution history, and escalate recurring issues to CEO via the request protocol.

**Acceptance criteria:** Support skill identifies a recurring issue pattern and generates a structured escalation request to CEO.

### DS-07: HR/Capability Scout Skill [Should]
The `/hr-scout` skill shall analyze department capabilities against business needs and recommend (but never generate or install) new skills.

**Acceptance criteria:** HR skill produces a capability gap report. No files are created in `.claude/` directories.

### DS-08: Revenue Operations Skill [Could]
The `/revops-tracker` skill shall synthesize cross-functional revenue metrics from Marketing, Sales, and Finance.

**Acceptance criteria:** RevOps skill generates a funnel analysis report referencing data from at least two other departments.

### DS-09: Shared Business Context Reading [Must]
Every department skill shall read `company-runner/context/business-context.md` at session start.

**Acceptance criteria:** Removing `business-context.md` and invoking any department skill produces a warning rather than proceeding without context.

### DS-10: Department Self-Identification in Registry [Must]
Each department skill shall verify its entry exists in `company-runner/registry.md` on invocation and append its entry if missing.

**Acceptance criteria:** Invoking a new department skill on a system with an existing registry that does not list it results in the registry being updated.

---

## 5. Cross-Functional Operations (XF)

### XF-01: CEO-Commissioned Cross-Department Reports [Must]
The CEO skill shall send report-request messages to multiple departments in a single session and track outstanding requests.

**Acceptance criteria:** CEO skill generates three simultaneous report requests. Each appears as a separate file in `requests/`. Outstanding requests are listed in the CEO session log.

### XF-02: Contradiction Detection [Should]
The CEO skill shall flag contradictions across department MEMORY.md files in a dedicated section of the audit output.

**Acceptance criteria:** Given contradictory data across two departments, the CEO audit output contains a "Contradictions" section identifying the discrepancy.

### XF-03: Deal Handoff Protocol (Sales to Service) [Must]
A formalized handoff from Sales to Service shall include: client name, deal summary, agreed deliverables, timeline, and special conditions.

**Acceptance criteria:** A handoff request contains all five required fields. Service creates a new engagement entry upon acceptance.

### XF-04: Issue Escalation Protocol (Support to CEO) [Must]
Support escalations to CEO shall include: issue description, frequency, affected customers, business impact, and recommended action.

**Acceptance criteria:** An escalation request contains all five fields. The CEO audit references the escalation.

### XF-05: Budget Constraint Propagation [Should]
Finance shall be able to send budget constraint notifications to affected departments.

**Acceptance criteria:** Finance sends a constraint to Marketing. Marketing's next invocation references the constraint.

### XF-06: Cross-Department Request Audit Trail [Must]
All request files in `company-runner/requests/` shall be preserved indefinitely (never auto-deleted).

**Acceptance criteria:** After 30 days of usage, all request files remain. CEO audit includes a "Cross-Department Activity" section.

### XF-07: Maximum Chain Length of One [Must]
No cross-department workflow shall involve more than one intermediary. Department A may request from Department B, but B shall not autonomously forward to Department C.

**Acceptance criteria:** Code review confirms no department skill contains logic to automatically relay requests to a third department.

---

## 6. Non-Functional Requirements (NF)

### NF-01: Context Budget Per Skill [Must]
Each department skill file (SKILL.md) shall not exceed ~4,000 tokens. Skills shall load only their own MEMORY.md and business-context.md, not the full knowledge base.

**Acceptance criteria:** No SKILL.md file exceeds 4,000 tokens. Each skill's file-read operations are limited to its own workspace plus shared context.

### NF-02: Subagent Context Limit Awareness [Must]
Skills shall operate within the 200K token limit and warn at 80% threshold.

**Acceptance criteria:** A department with a 150K-token MEMORY.md triggers a context-limit warning before attempting to load the full file.

### NF-03: Single-Level Delegation Only [Must]
Department skills shall not spawn sub-skills or subagents.

**Acceptance criteria:** No department skill definition contains `Task()`, agent spawn, or subagent invocation commands.

### NF-04: Cross-Platform Portability [Should]
Skill files shall follow the Agent Skills open standard and avoid Claude Code-specific APIs unavailable in other compatible environments.

**Acceptance criteria:** Skill files contain no proprietary API calls beyond the standard SKILL.md format.

### NF-05: Full Auditability [Must]
Every system action shall produce a human-readable markdown artifact with timestamps. The entire `company-runner/` directory shall be git-trackable.

**Acceptance criteria:** `git add company-runner/` produces a clean commit with no binary files and no files exceeding 1MB.

### NF-06: Graceful Degradation [Must]
If a workspace is missing or corrupted, the skill shall recreate it rather than failing.

**Acceptance criteria:** Deleting a department's MEMORY.md and invoking its skill results in a new MEMORY.md being created, not a failure.

### NF-07: Language and Tone Conventions [Should]
All user-facing output shall use "specialist" framing ("your marketing specialist"), never "Department."

**Acceptance criteria:** Grep of all skill files finds zero instances of "Department" in user-facing text.

### NF-08: Performance -- Skill Invocation Overhead [Should]
The v2 context-loading protocol shall not add more than 5 seconds of visible delay compared to a skill with no shared context.

**Acceptance criteria:** Timed comparison shows less than 5 seconds of additional latency.

---

## 7. Data Requirements (DR)

### DR-01: Business Context Entity [Must]
**Location:** `company-runner/context/business-context.md`
**Ownership:** Created by `/company-setup`, read by all departments.
**Fields:** Business name, industry, revenue range, target customers, core offerings, competitive positioning, current priorities, brand voice notes, key metrics.
**Lifecycle:** Created once, updated via `/company-setup` re-run. Never auto-modified by department skills.

### DR-02: Department Registry Entity [Must]
**Location:** `company-runner/registry.md`
**Ownership:** Created by `/company-setup`, self-updated by department skills (DS-10).
**Fields per entry:** Department name, skill command, capability summary, workspace path, status.
**Lifecycle:** Created at setup, extended as new departments are first invoked.

### DR-03: Department Memory Entity [Must]
**Location:** `company-runner/{dept}/MEMORY.md` (one per department)
**Ownership:** Exclusively owned by the corresponding department skill.
**Structure:** Dated sections with insights, decisions, context, and accumulated knowledge.
**Lifecycle:** Created on first invocation, appended each session, archived when exceeding size threshold (DW-05).

### DR-04: Session Log Entity [Must]
**Location:** `company-runner/{dept}/sessions/YYYY-MM-DD-summary.md`
**Ownership:** Created by the corresponding department skill each invocation.
**Fields:** Date, task performed, inputs used, outputs produced, inter-department requests.
**Lifecycle:** Created once per session, never modified, retained indefinitely.

### DR-05: Inter-Department Request Entity [Must]
**Location:** `company-runner/requests/REQ-{YYYYMMDD}-{NNN}.md`
**Ownership:** Created by the requesting department, responded to by the target department.
**Fields:** Requesting department, target department, request type, specific ask, context summary, priority.
**Lifecycle:** Created on request, never deleted. Response appended to the same file.

### DR-06: Department Output Artifacts [Must]
**Location:** `company-runner/{dept}/outputs/`
**Ownership:** Created by the corresponding department skill.
**Lifecycle:** Created per session as needed. Retained indefinitely. Named with dates.

### DR-07: Summary Entity [Must]
**Location:** `company-runner/{dept}/_summary.md`
**Ownership:** Updated by the owning department at end of every session.
**Purpose:** Public-facing summary. The only file other departments read from a foreign workspace.
**Lifecycle:** Updated every session. Read by CEO and other departments for cross-functional awareness.

### DR-08: Archive Entity [Should]
**Location:** `company-runner/{dept}/archive/`
**Ownership:** Created by the corresponding department skill during context hygiene (DW-05).
**Contents:** Full text of MEMORY.md sections that were summarized and archived.
**Lifecycle:** Created during archival, retained indefinitely, read-only after creation.

---

## 8. Constraints (CN)

### CN-01: Claude Code Single-Level Delegation [Must]
Claude Code subagents cannot spawn other subagents. The architecture must be flat: user session -> department skill. Cross-department collaboration happens exclusively via the file-based request protocol.

### CN-02: Context Window Budget [Must]
Each subagent operates within a 200K token context window. The skill file itself must stay under ~4,000 tokens. Loaded files must not collectively exceed 150K tokens.

### CN-03: No Server Infrastructure [Must]
The system shall require zero servers, databases, APIs, or background processes. All state lives in markdown files within `company-runner/`.

### CN-04: No Concurrent File Access [Must]
The system assumes single-user, single-session operation. No concurrency control beyond timestamp-based naming is required.

### CN-05: Human Approval Gate [Must]
No autonomous multi-step workflow shall execute without human approval at each step.

### CN-06: No Skill Auto-Generation [Must]
No skill shall generate, modify, or install other skill files. HR may recommend; humans create and install.

### CN-07: Markdown-Only Data Format [Must]
All persistent data shall be stored as markdown files. No JSON, YAML, or binary formats.

### CN-08: Token Budget for Inter-Department Requests [Should]
Individual request files should not exceed 2,000 tokens each.

---

## Appendix: Requirement Traceability

| Requirement | Traces To |
|-------------|-----------|
| CS-01, CS-04 | Anti-goal 4.7 (extensive setup), Blind Spot #1 (first hour problem), Open Question #2 |
| CS-02, DR-01 | User profile (vision-scope.md), Context compounding opportunity |
| DW-01, DW-02 | v2 architectural shift: each skill owns its workspace |
| DW-05, DW-06 | Context window pressure risk, Data freshness risk, Open Questions #10, #11 |
| IC-01 through IC-08 | v2 active request/response protocol, Open Question #12 |
| IC-04, CN-05 | Anti-goal 4.1 (not autonomous swarm), 85% reliability compounding risk |
| DS-01 | CEO as periodic auditor (eureka moment #2) |
| DS-07, CN-06 | Anti-goal 4.4 (no auto-generated skills), Open Question #5 |
| XF-02 | Data freshness risk, Cross-functional synthesis goal |
| XF-07, CN-01 | Single-level delegation constraint |
| NF-01, NF-02, CN-02 | Context window pressure, Open Question #10 |
| NF-05, CN-07 | Anti-goal 4.2 (not a platform), Governance-by-default |
| NF-07 | Department metaphor mismatch risk, Open Question #4 |
| CN-03 | Anti-goal 4.2 (not a platform/SaaS) |

---

*Cross-references: [PRD.md](./PRD.md) | [User Journeys](./user-journeys.md) | [Architecture Sketch](./architecture-sketch.md) | [Risks & Priorities](./risks-and-priorities.md) | [Validation Plan](./validation-plan.md)*
