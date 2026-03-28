# Product Requirements Document: Company Runner v2

*Generated: 2026-03-28*
*Based on: idea-scout research dossier + v1 learnings*

---

## 0. Research Verdict & Premises

### Verdict: BUILD

The infrastructure is ready, demand is proven by paying customers of inferior products, and the approach (pure skill files + folders) has near-zero downside risk.

### Demand Reality

**MODERATE-TO-STRONG.** Sintra generates $12M ARR from 40K customers at independently rated "2/10" quality. Lindy has growing users despite 73% one-star Trustpilot reviews. People are paying real money for bad solutions. Meanwhile, power users (Arvid Kahl, Francesca Tabor, HN practitioners) independently built the exact pattern Company Runner formalizes: file-based, department-organized business knowledge in markdown.

### Key Eureka Moments

1. **"The company simulation is not a product to build -- it is a set of skills to write."** Every competitor builds a platform. Claude Code already has the primitives. The "product" is well-designed SKILL.md files with a shared documentation architecture.

2. **"The CEO skill should be a periodic auditor, not a real-time coordinator."** Real CEOs set strategy and review outcomes. This resolves both the hierarchy bottleneck and Claude Code's single-level delegation constraint.

3. **"Documentation IS the product, not a side effect."** Every successful power user independently built persistent markdown documentation organized by business function. The agents are the means; the accumulated, compounding business knowledge is the end.

4. **"The franchise manual is the real product category."** Franchise operations manuals have a 90% success rate vs. 60% for independent businesses. This is closer to an AI-powered franchise kit than a multi-agent system.

### Premise Scorecard

| Premise | Status |
|---------|--------|
| Solopreneurs need departmentalized AI | PARTIALLY CONFIRMED (reframe to "specialists") |
| Claude Code supports inter-skill communication | CONFIRMED (shared filesystem, subagents) |
| Persistent docs create compounding value | STRONGLY CONFIRMED (multiple independent validations) |
| CEO-department hierarchy is right | CHALLENGED (periodic auditor preferred) |
| HR can generate skills dynamically | DEFERRED (security risk) |
| People will use for real operations | INCONCLUSIVE (trending positive) |
| Users will invest setup time | UNTESTED |

### Biggest Risk

The compounding knowledge thesis is the foundation. If accumulated documentation does not measurably improve AI output quality over a well-prompted fresh session, the entire value proposition collapses. This is the single most important thing to validate.

---

## 1. Executive Summary

### Problem

Solopreneurs wear every hat simultaneously -- marketing, sales, finance, operations, strategy -- and 52% report burnout. The market's response has been AI "employee" platforms that promise autonomous departments but deliver generic chatbots behind subscription paywalls. Sintra charges $52-97/month for "2/10" quality. CrewAI users report $414 in API calls for work they could have done manually. The tools that exist are expensive, unreliable, and disposable -- they accumulate no knowledge between sessions.

### Solution

Company Runner v2 is a system of autonomous, collaborating AI departments deployed as Claude Code skills. Each department maintains its own workspace, builds institutional knowledge over time, and communicates with other departments through a file-based request protocol. It runs entirely inside your existing development environment as markdown files and skill definitions -- zero cost, zero infrastructure, compounding value with every use.

### Target User

The overwhelmed solopreneur running a $50K-$500K business who already uses Claude Code, has tried disposable AI assistants, and craves structured business intelligence they can see and own.

### Key Differentiator

Zero infrastructure (just markdown files), compounding knowledge (the system gets smarter with use), full governance by default (every action is a dated file in a git-trackable directory), and no vendor lock-in (open skill standard adopted by 30+ tools).

### Narrowest Wedge for v2

Four skills (`/company-setup`, `/marketing-curator`, `/sales-tracker`, `/ceo-audit`) with a fully functional inter-department request protocol. Proves the v2 thesis: departments that communicate with each other produce emergent value beyond isolated skills.

---

## 2. Vision & Scope

### The v1-to-v2 Shift

V1 proved that persistent, department-organized business documentation delivers value. Skills like `/weekly-review` and `/marketing-curator` demonstrated the model. But v1 had a fundamental limitation: **departments were isolated silos.** Marketing could not ask Sales for pipeline data. The CEO audit had to manually read every file. There was no mechanism for departments to request work from each other.

V2 redesigns around a microservices metaphor:

| Concept | v1 (Monolith) | v2 (Microservices) |
|---------|---------------|-------------------|
| Data ownership | Shared `business-brain/` folder | Each department owns its workspace |
| Communication | Passive file reading | Active request/response protocol |
| Awareness | Skills unaware of each other | Skills know other departments' capabilities |
| CEO role | Reads all files manually | Requests reports, commissions analysis |
| Workspace creation | Manual folder setup | Auto-created on first invocation |
| Cross-function work | User manually invokes each skill | Departments can request work from each other |

### What Does NOT Change

- **Zero infrastructure.** Still just markdown files and skill definitions.
- **Human in the loop.** Departments propose; humans approve.
- **Compounding knowledge.** Documentation remains the product.
- **Progressive adoption.** Start with one department, add more as needed.
- **Governance by default.** Every interaction is a dated file in a git-trackable folder.

### Anti-Goals

1. **NOT an autonomous agent swarm.** 85% accuracy per step compounds to 20% success at 10 steps. Departments propose; humans decide.
2. **NOT a platform or SaaS.** Skill files and markdown folders. No framework, no hosting, no vendor lock-in.
3. **NOT a real-time coordinator.** CEO is a periodic auditor, not a message broker.
4. **NOT a system that generates its own skills.** 36% of human-authored skills have security flaws. HR recommends; humans create.
5. **NOT a corporate org chart.** "Your AI marketing specialist," not "Marketing Department."
6. **NOT a replacement for domain tools.** Connective tissue between CRM, accounting, email -- not a replacement.
7. **NOT a system requiring extensive setup.** Value within 5 minutes. Depth accumulates over time.

> Full vision and scope: [vision-scope.md (source)](../idea-scout/summary.md)

---

## 3. User Journeys

Five scenarios cover the complete user lifecycle, from first contact to multi-department collaboration. Each scenario identifies a magic moment, 5-6 edge cases, and the current state without Company Runner.

| # | Scenario | Magic Moment | Priority |
|---|----------|-------------|----------|
| 1 | **First Setup + First Department** | First output references business context without repetition | Day one |
| 2 | **Single Department Deep Work** | Skill references prior sessions and decisions automatically | Day one |
| 3 | **Cross-Department Request** | Target skill already knows the request without user repeating it | Week 2 |
| 4 | **CEO Strategic Review** | Cross-function insight user had not seen | Week 4+ |
| 5 | **Multi-Department Collaboration** | Four functions aligned on one page, constraint surfaced automatically | Week 6+ |

**Dependency chain:** Scenario 1 gates everything. Scenario 2 builds the knowledge base. Scenario 3 proves v2's value. Scenario 4 is the strategic payoff. Scenario 5 is the aspirational end-state.

**Total edge cases identified:** 26

> Full journeys: [user-journeys.md](./user-journeys.md)

---

## 4. Requirements Overview

### Counts

| Category | Must | Should | Could | Total |
|----------|:----:|:------:|:-----:|:-----:|
| Company Setup | 5 | 1 | 0 | 6 |
| Department Workspace | 5 | 2 | 0 | 7 |
| Inter-Department Communication | 5 | 3 | 0 | 8 |
| Department Skills | 7 | 1 | 1 | 9 |
| Cross-Functional Operations | 5 | 2 | 0 | 7 |
| Non-Functional | 4 | 4 | 0 | 8 |
| Data Requirements | 7 | 1 | 0 | 8 |
| Constraints | 7 | 1 | 0 | 8 |
| **Total** | **45** | **15** | **1** | **61** |

### MVP Requirements (Must Have)

The MVP ships **4 skills + 1 protocol + 1 foundation:**

- `/company-setup` -- Interactive bootstrap, business-context.md, registry, scaffold
- `/marketing-curator` -- Full v2 department with workspace, MEMORY.md, request protocol
- `/sales-tracker` -- Full v2 department, can receive and respond to Marketing requests
- `/ceo-audit` -- Reads all summaries, commissions reports, cross-functional synthesis
- Inter-department request protocol -- Format, discovery, human approval, collision-free naming
- Shared foundation -- Context loading, workspace auto-creation, session logging

### Non-Functional Highlights

- **Context budget:** No skill file >4,000 tokens. No invocation loads >40K tokens.
- **Single-level delegation:** Skills do not spawn sub-skills. Flat architecture.
- **Full auditability:** Every action produces a dated markdown file. Git-trackable.
- **Graceful degradation:** Missing files trigger recreation, not failure.
- **Zero infrastructure:** No servers, databases, APIs, or background processes.

> Full requirements: [requirements.md](./requirements.md)

---

## 5. Architecture Overview

### System Diagram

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
          +--------------v---------------+
          |    SKILL EXECUTION LAYER     |
          |  1. Load registry            |
          |  2. Load shared context      |
          |  3. Load own workspace       |
          |  4. Check requests/ inbox    |
          |  5. Do work                  |
          |  6. Write to own workspace   |
          |  7. File cross-dept requests |
          +--------------+---------------+
                         |
          +--------------v---------------+
          |   company-runner/ FILESYSTEM |
          |  context/    registry.md     |
          |  requests/   ceo/ marketing/ |
          |  sales/ finance/ service/    |
          |  support/ hr/               |
          +------------------------------+
```

### Component List

| Component | Purpose |
|-----------|---------|
| `context/business-context.md` | Shared business identity (read by all) |
| `context/strategy.md` | Strategic priorities (written by CEO) |
| `registry.md` | Service discovery -- who exists, what they can do |
| `requests/` | Inter-department communication queue |
| `{dept}/_summary.md` | Public-facing summary (read by other departments) |
| `{dept}/MEMORY.md` | Accumulated knowledge (private to department) |
| `{dept}/sessions/` | Session logs (private, append-only) |
| `{dept}/outputs/` | Deliverables and artifacts |

### Inter-Department Protocol Summary

- **Request format:** `REQ-{YYYYMMDD}-{NNN}.md` with FROM, TO, TYPE, PRIORITY, STATUS
- **Request types:** data-request, status-request, action-request, escalation, fyi, directive
- **Response:** Appended to same file under `## Response` section
- **Discovery:** Every skill checks `requests/` on invocation, filters for TO=self
- **Human gates:** Creation requires user approval. Response requires user approval. No autonomous action.

### Department Registry Concept

The registry (`registry.md`) is the service discovery mechanism. Each department entry lists: skill command, role, cadence, what it can provide, what it can receive, and workspace path. Skills self-register on first invocation (DS-10). Users can edit the registry to add, remove, or rename departments.

### Architecture Invariants

1. Zero infrastructure
2. Human approval for all cross-department actions
3. Data ownership by department
4. Summary-only cross-department reads
5. Every session leaves a trace
6. Progressive adoption (works with 1 department)
7. Governance by default
8. Context budget discipline (<40K tokens per invocation)
9. Stateless skills, stateful filesystem
10. "Specialist" framing, never "Department"

> Full architecture: [architecture-sketch.md](./architecture-sketch.md)

---

## 6. Roadmap

### Phase 1: MVP (Weeks 1-2)

**Goal:** Prove inter-department communication works and delivers value beyond v1.

| Deliverable | Complexity |
|-------------|:----------:|
| /company-setup | Medium |
| /marketing-curator v2 | Medium |
| /sales-tracker v2 | Medium |
| /ceo-audit v2 | High |
| Inter-dept protocol | Medium |
| Context budget + graceful degradation | Low |

**Exit criteria:** Setup <5 min, Marketing-Sales round-trip works, CEO references both departments, all files git-trackable, context <40K tokens.

### Phase 2: Feature Complete (Weeks 3-5)

**Goal:** All 7 departments, full cross-functional operations, v1 migration.

- Finance, Service, Support, HR skills
- Contradiction detection in CEO
- Request acknowledgments and communication logs
- `/company-migrate` skill
- Staleness detection, performance measurement, portability check

**Exit criteria:** 7 departments functional, deal handoff and escalation work end-to-end, v1 migration without data loss, 30-day simulation passes.

### Phase 3: Advanced (Weeks 6-8)

**Goal:** Validate core thesis, advanced features, polish.

- RevOps skill
- A/B quality test (accumulated vs. fresh context)
- Prompt injection red-team
- Dormancy decay testing
- Multi-client mode research
- Request expiry and auto-archival

**Exit criteria:** Accumulated context >20% quality improvement, red-team clean, context management <10% of interaction time.

> Full roadmap with requirements mapping: [risks-and-priorities.md](./risks-and-priorities.md)

---

## 7. Risks

### Top 10

| # | Risk | Score | Category |
|---|------|:-----:|----------|
| R1 | Context window overflow with 6+ departments | 20 | Technical |
| R2 | Setup abandonment -- even 5 min is too much friction | 20 | UX |
| R4 | Inter-department communication adds unwanted complexity | 16 | UX |
| R3 | Accumulated docs do not improve output quality | 15 | Market |
| R5 | Paperclip captures mindshare before v2 ships | 15 | Market |
| R6 | Department metaphor alienates solopreneurs | 12 | UX |
| R7 | Claude Code rate limits constrain multi-dept usage | 12 | Dependency |
| R8 | Request queue becomes stale and noisy | 9 | Technical |
| R9 | Skills not invoked in right order for cross-dept flows | 9 | UX |
| R10 | Context management breaks down after months | 9 | Technical |

### Key Mitigations

- **R1 (context overflow):** Two-pass loading, hard token budgets, warn at 80%.
- **R2 (setup abandonment):** Inline 3-question bootstrap from any skill. Track completion.
- **R4 (complexity):** Cross-dept requests optional and invisible until 2+ departments.
- **R3 (compounding thesis):** A/B blind test in Phase 3. Kill criterion: <10% improvement.
- **R5 (competition):** Ship MVP in 2 weeks. Differentiate on compounding + governance + zero infra.

> Full risk matrix with all 14 risks: [risks-and-priorities.md](./risks-and-priorities.md)

---

## 8. Validation Plan

### Core Approach

The validation plan treats v2 as testable hypotheses, not a predetermined outcome. Cheapest tests run first. The most expensive test (4-week quality comparison) runs only after setup and retention signals are positive.

### Key Assumptions to Validate

| # | Assumption | Confidence | Validation Method |
|---|-----------|:---------:|-------------------|
| 1 | Accumulated docs improve output quality | LOW | A/B blind test (V1) |
| 2 | Users complete setup | LOW | Instrumented funnel (V2) |
| 3 | Users adopt for real operations | LOW | 30-day behavioral tracking (V3) |
| 4 | Cross-dept communication adds value | LOW | Paired comparison (V4) |
| 5 | Users invoke 3+ departments regularly | LOW | Usage telemetry (V5) |
| 6 | "Company simulation" framing works | MEDIUM | Landing page A/B (V6) |

### Validation Sequence

**Phase 0 (before code):** Framing A/B, department metaphor research, rate limit feasibility
**Phase 1 (weeks 2-4):** Protocol reliability, context stress test, setup completion
**Phase 2 (weeks 4-9):** Retention, accumulated quality, usage breadth
**Phase 3 (weeks 6-10):** Cross-department value (definitive v2 test)

### Kill Criteria

| Signal | Threshold | Action |
|--------|-----------|--------|
| Context does not improve quality | <10% vs fresh | **STOP.** Pivot to "smart templates." |
| Setup abandonment | >50% | **REDESIGN** to 3 questions. |
| First-week retention | <30% return | **STOP.** Investigate quality/friction. |
| Cross-dept unused | <15% ever file a request | **DESCOPE v2.** Ship improved v1. |
| Single-dept stickiness | >70% use 1-2 only | **DESCOPE** multi-department. |
| Simple framing wins 3x | A/B decisive | **PIVOT** framing. Keep architecture. |

> Full validation plan with 10 methods: [validation-plan.md](./validation-plan.md)

---

## 9. Open Questions

These remain unresolved and require explicit investigation:

1. **Will the "specialist" reframing be sufficient, or does the entire folder structure need to be task-based?** (V7 will answer)
2. **What is the real-world sustainable invocation cadence on Claude Code Pro?** (V10 will answer)
3. **Does the asynchronous file-based protocol work across multi-day gaps, or do requests become noise?** (V9 + behavioral monitoring)
4. **Can context archival preserve quality while staying within token budgets at 60+ day scale?** (V8 will answer)
5. **Is there a secondary market in solo consultants managing multiple clients?** (Phase 3 research)
6. **Should the CEO skill be opt-in or part of the default setup?** (Monitor CEO invocation frequency)
7. **How should the system handle a user who only wants 1-2 departments?** (Is the cross-dept protocol overhead for them?)
8. **What is the right balance between structured request fields and conversational flexibility?** (Monitor request decline rate)

---

## Appendix: Supporting Documents

| Document | Contents |
|----------|----------|
| [user-journeys.md](./user-journeys.md) | 5 detailed scenarios with edge cases, magic moments, and dependency chain |
| [requirements.md](./requirements.md) | 61 structured requirements across 8 categories with acceptance criteria |
| [architecture-sketch.md](./architecture-sketch.md) | System diagram, component inventory, data flow, protocol specification, invariants |
| [risks-and-priorities.md](./risks-and-priorities.md) | 14-risk matrix, MoSCoW prioritization, MVP definition, phased roadmap, metrics framework |
| [validation-plan.md](./validation-plan.md) | 17 critical assumptions, 10 validation methods, kill criteria, pre-build sequence |
| [idea-scout research dossier](../idea-scout/summary.md) | Original research: verdict, demand assessment, eureka moments, competitive landscape |

---

## Success Criteria

### North Star Metric

**Weekly active skill invocations per user after 30 days.** Target: 3+ different department skills per week. If users reach this, the system has become part of their operational rhythm.

### Supporting Metrics

| Metric | Target | Rationale |
|--------|--------|-----------|
| First-week retention | >50% invoke a second skill within 7 days | Initial value sufficient |
| Cross-dept communication | >2 inter-dept messages/week by week 4 | V2 thesis validated |
| Context accumulation | >15 files across 3+ workspaces by day 30 | Compounding flywheel turning |
| Setup completion | >70% complete in first session | First-hour problem solved |
| Output quality improvement | Week-4 rated >20% higher than week-1 | Compounding thesis confirmed |
| CEO cross-function coverage | References 4+ departments by month 2 | Cross-department awareness works |
