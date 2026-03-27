# Requirements: Company Runner

*Supporting document for [PRD.md](./PRD.md)*

---

## 1. Functional Requirements

### 1.1 Core Setup

| ID | Requirement | Priority | Scenario | Acceptance Criteria |
|----|-------------|----------|----------|---------------------|
| CS-01 | `/company-setup` skill asks 8-10 conversational questions (business name, offering, audience, revenue range, primary channel, biggest challenge, tools used, brand voice) | Must | S1 step 3 | User completes setup in < 15 minutes; questions feel conversational, not form-like; all 8 categories captured |
| CS-02 | Generate `business-brain/business-context.md` from setup answers as human-readable, editable markdown | Must | S1 step 4 | File is valid markdown; all setup answers represented; file opens correctly in any text editor |
| CS-03 | Create folder structure: `business-brain/`, `weekly-reviews/`, and 2-3 function-specific subdirectories based on user answers | Must | S1 step 5 | Only relevant function folders created (not all 7); structure matches architecture spec |
| CS-04 | Detect missing `business-context.md` from any skill and run abbreviated inline setup (5 questions) before proceeding | Must | S1 edge 1 | Any skill invoked without setup triggers inline flow; user reaches intended skill output within 10 minutes |
| CS-05 | Detect existing `business-brain/` folder and adapt rather than overwrite | Should | S1 edge 3 | Existing files preserved; setup reads existing content and incorporates it; no data loss |
| CS-06 | Handle thin/minimal setup answers gracefully; produce functional context and flag that richer input improves output | Should | S1 edge 2 | System produces usable `business-context.md` from single-word answers; no error states; improvement suggestion displayed |
| CS-07 | Detect manual edits to `business-context.md` (file modification date) and acknowledge changes on next invocation | Could | S2 edge 3 | Next skill invocation after manual edit references the change explicitly |

### 1.2 Weekly Review Skill

| ID | Requirement | Priority | Scenario | Acceptance Criteria |
|----|-------------|----------|----------|---------------------|
| WR-01 | `/weekly-review` reads `business-context.md` and all `business-brain/` subdirectories to produce structured weekly review | Must | S1 step 7, S2 | Review output contains structured sections; references data from all populated function folders |
| WR-02 | First-run "baseline capture" variant: captures current state when no prior reviews exist | Must | S1 step 7 | Detects zero prior reviews; asks baseline questions; output labeled as "baseline" |
| WR-03 | Subsequent reviews include "vs. last week" comparison section with trends | Must | S2 step 1 | Comparison section present when 1+ prior reviews exist; specific data points referenced from prior week |
| WR-04 | Save output to `weekly-reviews/YYYY-MM-DD.md` with structured sections | Must | S1 step 8 | File created with correct date-based name; sections follow consistent template; file is valid markdown |
| WR-05 | Cross-reference activity from specialist skill session logs in review | Must | S2 step 3 | Review mentions specific activities logged by other skills (e.g., "3 LinkedIn posts this week") |
| WR-06 | Detect skipped weeks and acknowledge gap without guilt | Should | S2 edge 1 | Gap acknowledged in neutral language; comparison defaults to most recent prior review |
| WR-07 | Proactively suggest under-documented business functions | Should | S2 step 6 | At least one suggestion per review when empty function folders exist; suggestion names a specific skill to run |
| WR-08 | Multi-week trend analysis spanning 4+ weeks with specific references to prior data | Should | S2 step 5 | Trends reference specific names, topics, or figures from 4+ weeks of data |

### 1.3 Knowledge Base (business-brain/)

| ID | Requirement | Priority | Scenario | Acceptance Criteria |
|----|-------------|----------|----------|---------------------|
| KB-01 | Hierarchical folder structure: `business-brain/{function}/` with session logs, strategy docs, and archive subdirectories | Must | S2, S3 | Folders created for: marketing, sales, finance, service, support, hr, ceo; each contains session-log.md |
| KB-02 | Each skill invocation appends timestamped entry to `{function}/session-log.md` | Must | S3 step 5 | Entry includes timestamp, request summary, output summary, and key decisions; no entries lost |
| KB-03 | Hierarchical summarization: current files detailed, older files archived to `archive/` with summaries | Must | S2 edge 2 | Files older than configurable threshold (default: 4 weeks) archived; summary file created in `archive/`; summary preserves key data points |
| KB-04 | Skills load summaries first, full detail only when relevant | Must | S4 edge 2 | Measurable: skill context load < 60% of 200K budget when summaries exist; full detail loaded only for active function |
| KB-05 | Staleness detection: skills check file modification dates and flag stale data | Must | S4 step 2 | Files unmodified for 14+ days flagged as stale in skill output; flag includes last-modified date |
| KB-06 | Timestamp-based file naming for cross-department communications to prevent write collisions | Should | Architecture C3 | Format: `{from}-to-{to}-YYYY-MM-DD-HHMM.md`; no naming collisions in stress test (VM5) |
| KB-07 | Dormancy detection: flag stale context rather than treating old info as current after extended inactivity | Should | S2 edge 3 | System flags context older than 30 days as potentially stale; skill output includes dormancy warning |
| KB-08 | Context accumulation target: 15+ files across 3+ function areas by day 30 of active use | Should | Success criteria | Measurable via file count; tracked in validation metrics |

### 1.4 Department Skills

| ID | Requirement | Priority | Scenario | Acceptance Criteria |
|----|-------------|----------|----------|---------------------|
| DS-01 | `/marketing-curator`: content strategy, post drafting, engagement tracking; reads brand voice and prior content from knowledge base | Must | S3 | Produces actionable content strategy; references brand voice from `business-context.md`; saves session log |
| DS-02 | Marketing skill references prior successful content in new strategy suggestions | Must | S3 magic moment | When prior content data exists, output includes at least one reference to a prior successful item |
| DS-03 | Marketing skill supports ad-hoc voice overrides without changing base context | Should | S3 edge 2 | Override applied to current output only; `business-context.md` unchanged; override logged in session |
| DS-04 | `/sales-tracker`: pipeline tracking, follow-up reminders, lead status | Should | S4 step 6 | Produces structured pipeline view; saves to `sales/pipeline.md`; flags overdue follow-ups |
| DS-05 | `/finance-tracker`: revenue tracking, expense patterns, monthly close-out | Should | S2 step 6 | Produces monthly financial summary; saves to `finance/`; tracks month-over-month trends |
| DS-06 | `/service-curator`: client delivery tracking, service quality documentation | Could | Vision | Produces per-client delivery status; saves to `service/` |
| DS-07 | `/support-tracker`: customer issue tracking, FAQ building, response templates | Could | Vision | Builds FAQ from accumulated support interactions; saves to `support/` |
| DS-08 | `/hr-scout`: capability gap identification, skill recommendations (no auto-generation) | Could | Phase 4 | Recommends new skills based on usage patterns; does not auto-generate; recommendations human-reviewable |
| DS-09 | `/revops-tracker`: cross-function revenue operations, pipeline-to-delivery alignment | Could | Phase 4 | Produces cross-function revenue view; flags pipeline-to-delivery misalignment |
| DS-10 | All department skills work from `business-context.md` alone when no function-specific data exists | Must | S3 edge 1 | Every skill produces functional (if generic) output with only `business-context.md`; no error states |
| DS-11 | All department skills ask 3-4 clarifying questions before producing output | Should | S3 step 2 | Questions are relevant to request; conversational tone; user can skip questions |
| DS-12 | Department skills flag cross-department contradictions rather than silently choosing one interpretation | Should | S3 edge 3 | When contradictory data exists across functions, skill output includes explicit contradiction warning |

### 1.5 CEO Audit Skill

| ID | Requirement | Priority | Scenario | Acceptance Criteria |
|----|-------------|----------|----------|---------------------|
| CA-01 | `/ceo-audit` scans all `business-brain/` subdirectories and `weekly-reviews/` to produce strategic audit | Could | S4 | Audit reads from all populated function folders and review history |
| CA-02 | Structured output: executive summary, per-function health check, cross-function insights, strategic recommendations, trends | Could | S4 step 3 | All five sections present in output; executive summary is 3-5 bullet points |
| CA-03 | Per-function staleness reporting with file modification dates | Could | S4 step 2 | Each function listed with status (active/stale/empty) and last-modified date |
| CA-04 | Cross-function insight generation (e.g., marketing driving leads but sales follow-up dropped) | Could | S4 magic moment | At least 1 cross-function insight per audit when 2+ functions have data |
| CA-05 | Graceful degradation when most functions are empty/stale | Must | S4 edge 1 | Audit produces useful output even with only 1 populated function; no error states |
| CA-06 | Save audit to `business-brain/ceo/audit-YYYY-MM.md` with future audits referencing prior ones | Should | S4 step 5 | File created with correct name; when prior audits exist, output references them |
| CA-07 | Suggest department-specific follow-up skills after audit | Should | S4 step 6 | At least one follow-up suggestion per audit; suggestion names a specific skill |
| CA-08 | Hierarchical context loading: summaries first, detail only for flagged departments | Must | S4 edge 2 | Context load < 60% of 200K budget; detail loaded only for departments flagged in summary pass |

### 1.6 Cross-Department Communication

| ID | Requirement | Priority | Scenario | Acceptance Criteria |
|----|-------------|----------|----------|---------------------|
| XD-01 | Skills communicate via shared filesystem with timestamped markdown files, not synchronous channels | Must | Architecture | All inter-skill communication is file-based; zero synchronous dependencies between skills |
| XD-02 | Every cross-function handoff requires human approval | Must | Anti-goal 2 | No skill auto-executes actions in another function's domain without user confirmation |
| XD-03 | No autonomous cross-department chains; each step validated by user | Must | Anti-goal 2 | Multi-step cross-function workflows require user approval at each step; no auto-chaining |
| XD-04 | Flat delegation model: main session as orchestrator, department skills as direct subagents | Must | Constraint | No skill spawns a subagent that spawns another subagent; single level of delegation |
| XD-05 | Cross-department contradiction detection and explicit flagging | Should | S3 edge 3 | Contradictions between function data surfaced with specific file references |

---

## 2. Non-Functional Requirements

| ID | Category | Requirement | Target | Acceptance Criteria |
|----|----------|-------------|--------|---------------------|
| NF-01 | Performance | First-time setup completes in a single session | < 20 minutes | 80%+ of test users complete setup within 20 minutes |
| NF-02 | Performance | Weekly review generation time | < 3 minutes | Review output delivered within 3 minutes on a system with 4 weeks of data |
| NF-03 | Scalability | Context window stays within subagent limits after 8 weeks of daily use | < 200K tokens per subagent | Zero overflow incidents in 8-week synthetic simulation (VM6) |
| NF-04 | Scalability | Zero context overflow incidents with hierarchical summarization active | 0 incidents at week 8 | Confirmed via VM6 synthetic simulation |
| NF-05 | Portability | Skills follow Agent Skills open standard | Compatible with 30+ tools | Skills load and execute correctly in at least 2 Agent Skills-compatible editors |
| NF-06 | Portability | All data stored as human-readable markdown in git-versionable folders | 100% markdown, 0 binary/DB dependencies | Every file in `business-brain/` opens in a plain text editor; `git diff` produces readable output |
| NF-07 | Auditability | Every skill invocation produces a timestamped, human-readable record | 100% of invocations logged | Session log entry created for every skill run; entry includes timestamp and summary |
| NF-08 | Usability | Language uses "business functions" and "specialist," not "departments" or "VP of" | All user-facing text | Zero instances of "department," "VP," or corporate hierarchy language in user-facing output |
| NF-09 | Usability | Any skill invocable ad-hoc without running a pipeline | All skills | Every skill produces useful output when invoked independently; no required execution order |
| NF-10 | Reliability | Skills degrade gracefully with missing or incomplete data | Functional output from business-context.md alone | Every skill produces output (with quality warning) when only `business-context.md` exists |
| NF-11 | Infrastructure | Zero server, database, subscription, or hosted service requirements | 0 infrastructure dependencies | System operates with only local files and Claude Code; no network calls except to Claude API |
| NF-12 | Security | No auto-generated skills shipped; all human-authored and tested | 0 auto-generated skills in v1 | Every shipped skill has a named author and test record |
| NF-13 | Retention | Day-7 retention of weekly review users | 50% | Measured via VM3; 50%+ of first-review users run a second review within 7 days |
| NF-14 | Activation | Downloaders who complete business-context.md setup | 60% | Measured via VM2; 60%+ of downloaders complete setup through first review |
| NF-15 | Engagement | Weekly active skill invocations per user at day 30 | 3+ for 40% of activated users | Measured via post-MVP tracking; north star metric |

---

## 3. Data Requirements

| Data Entity | Source | Format | Volume | Privacy | Storage |
|-------------|--------|--------|--------|---------|---------|
| Business context | User input via setup skill | Markdown (`business-context.md`) | 1 file, 1-5 KB | Contains business-sensitive info (revenue, clients) | Local filesystem; user-controlled |
| Weekly reviews | Generated by weekly review skill + user edits | Markdown (`weekly-reviews/YYYY-MM-DD.md`) | ~52 files/year, 2-5 KB each | Business performance data | Local filesystem; git-versionable |
| Session logs | Auto-generated per skill invocation | Markdown (`{function}/session-log.md`) | 1 per function, appended per session | Interaction history, decisions | Local filesystem |
| Strategy documents | Generated by specialist skills + user edits | Markdown (e.g., `marketing/q2-content-strategy.md`) | Variable; 5-20 files per function per year | Business strategy, plans | Local filesystem |
| CEO audits | Generated by CEO audit skill | Markdown (`ceo/audit-YYYY-MM.md`) | ~12 files/year, 3-8 KB each | Cross-function strategic data | Local filesystem |
| Archive summaries | Auto-generated via hierarchical summarization | Markdown (`{function}/archive/summary-YYYY-MM.md`) | 1 summary per function per month | Condensed historical data | Local filesystem |
| Cross-department memos | Generated by skills during handoffs | Markdown (timestamped files in `communications/`) | Variable; low volume | Inter-function decisions | Local filesystem |

---

## 4. Integration Requirements

| System | Direction | Protocol | Auth | Data Exchanged | Frequency |
|--------|-----------|----------|------|----------------|-----------|
| Claude Code skill system | Bidirectional | SKILL.md files via Agent Skills standard | User's existing Claude Code auth | Skill definitions, invocation context, tool calls | Every skill invocation |
| Local filesystem | Read/Write | File I/O (markdown read/write) | OS-level file permissions | All `business-brain/` content | Every skill invocation |
| Git (optional) | Write | Git CLI (user-initiated) | User's existing git config | Version history of all documentation | User-initiated; recommended weekly |
| Editor (Claude Code, Cursor, VS Code, etc.) | Bidirectional | Agent Skills open standard | Editor-specific auth | Skill registration, invocation UI | Session-level |

---

## 5. Constraints

| Constraint | Type | Impact | Mitigation |
|------------|------|--------|------------|
| Single-level delegation: subagents cannot spawn subagents | Technical (Claude Code) | Forces flat org; CEO cannot delegate through hierarchies | Use main session as orchestrator with direct subagent calls |
| 200K token context window per subagent | Technical (Claude Code) | Requires hierarchical summarization from day one | Selective reads per skill; summary files; 30-40K budget per skill |
| 2% context budget for skill definitions | Technical (Claude Code) | Skill files must be concise | Detailed instructions in referenced docs, not in SKILL.md |
| No server, database, or hosted infrastructure | Architectural (self-imposed) | All state is markdown files; no real-time sync | File-based communication; git for versioning |
| Human approval at every cross-function handoff | Architectural (self-imposed) | No autonomous multi-step chains | Limits automation speed; ensures accuracy above 85% |
| No auto-generated skills in v1 | Policy (self-imposed) | HR recommends but does not generate | Limits self-evolution; addresses 36% security flaw rate |
| Ship within 60 days | Timeline (competitive) | Paperclip could close the gap | MVP in 1-2 days; progressive expansion |
| EU AI Act enforcement August 2026 | Regulatory | Audit trail features must be maintained | Git-based governance-by-default |
| 15-minute setup activation barrier | UX (untested) | If users will not complete setup, system fails | Abbreviated 5-question inline fallback (CS-04) |

---

*All requirements traced to user journeys ([user-journeys.md](./user-journeys.md)), architecture ([architecture-sketch.md](./architecture-sketch.md)), and risk matrix ([risks-and-priorities.md](./risks-and-priorities.md)). Requirement IDs referenced throughout all PRD documents.*
