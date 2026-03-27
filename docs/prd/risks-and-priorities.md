# Risks & Priorities: Company Runner

*Supporting document for [PRD.md](./PRD.md)*

---

## 1. Risk Matrix

| # | Risk | Category | L (1-5) | I (1-5) | Score | Mitigation | Owner |
|---|------|----------|:-------:|:-------:|:-----:|-----------|-------|
| R1 | Accumulated context does not measurably improve AI output quality -- core thesis invalidated | Technical | 3 | 5 | 15 | Week-4 controlled A/B test (VM1): context-rich skill vs. fresh Claude session; pivot to "structured templates" positioning if delta < 20% | Product |
| R2 | Users abandon before completing 15-minute setup (Premise 7 fails) | Market | 4 | 4 | 16 | Ship guided `/company-setup` skill with conversational flow; abbreviated 5-question inline fallback (CS-04); track activation rate against 60% target (VM2) | Product |
| R3 | Context window overflow as knowledge base grows past 8 weeks | Technical | 3 | 5 | 15 | Hierarchical summarization (KB-03), selective reads per skill (KB-04), week-8 synthetic simulation (VM6); budget 30K-40K tokens per skill | Engineering |
| R4 | Paperclip ships Claude Code-native offering or "lite mode" within 60-day window | Dependency | 3 | 4 | 12 | Ship MVP in 1-2 days; differentiate on compounding knowledge base + governance audit trail; biweekly competitive monitoring | Product |
| R5 | "Department" metaphor alienates solopreneurs who think in tasks, not org charts | Market | 4 | 3 | 12 | Use "business functions" and "specialist" language (NF-08); validate with 10-user interview (VM4); redesign folder taxonomy if > 60% reject framing | Product |
| R6 | Claude Code rate limits constrain multi-skill daily usage on Pro subscription | Dependency | 3 | 4 | 12 | 2-week usage simulation on Pro plan (VM7); design skills to minimize token waste; degrade gracefully (suggest batching reviews) | Engineering |
| R7 | Anthropic deprecates or breaks Claude Code skill system primitives | Dependency | 2 | 5 | 10 | Use only documented, stable primitives (file read/write); maintain Agent Skills open standard compliance (NF-05); no undocumented APIs | Engineering |
| R8 | Knowledge base decay -- stale or incorrect documentation degrades output after dormancy | Technical | 3 | 3 | 9 | Staleness detection via file modification dates (KB-05); dormancy flags (KB-07); CEO audit staleness reporting (CA-03) | Engineering |
| R9 | Notion AI 3.0 / workspace-native agents capture the non-technical solopreneur segment | Market | 3 | 3 | 9 | Differentiate on zero-cost, git-versionable, no-vendor-lock-in; target users already in Claude Code ecosystem; feature comparison analysis | Product |
| R10 | EU AI Act enforcement (August 2026) creates compliance requirements the system cannot meet | Regulatory | 2 | 4 | 8 | Git-based audit trail provides governance-by-default; timestamped session logs (KB-02); human approval at every handoff (XD-02) | Legal/Product |
| R11 | Prompt injection via accumulated knowledge base files corrupts skill outputs | Technical | 2 | 4 | 8 | Red-team exercise with adversarial content at Phase 4; skills instructed to treat knowledge files as data, not instructions; content sanitization guidance in CONVENTIONS.md | Engineering |
| R12 | Single developer bottleneck -- all skills hand-authored, no auto-generation in v1 | Team | 3 | 3 | 9 | Monolithic skill design for independence; community contributions from indie hackers; prioritize ruthlessly (MVP = 1 skill) | Engineering |
| R13 | File-based inter-skill communication fails under realistic cross-department workflows | Technical | 2 | 3 | 6 | 3-scenario manual test via VM5 (lead handoff, feedback loop, pricing cascade); timestamped naming prevents collisions; defer to Phase 3 | Engineering |
| R14 | "Sophisticated system" framing repels users who want "a button that works" | Market | 3 | 4 | 12 | A/B test landing page (VM4): "AI departments" vs. "Smart templates that remember your business"; adopt winning framing before public launch | Product |

### Risks Ranked by Score

| Rank | ID | Risk | Score |
|:----:|:--:|------|:-----:|
| 1 | R2 | Setup abandonment | 16 |
| 2 | R1 | Context thesis unvalidated | 15 |
| 3 | R3 | Context window overflow | 15 |
| 4 | R4 | Paperclip competitive timing | 12 |
| 5 | R5 | Department metaphor mismatch | 12 |
| 6 | R6 | Rate limit constraints | 12 |
| 7 | R14 | "Sophisticated system" framing | 12 |
| 8 | R7 | Platform dependency (Anthropic) | 10 |
| 9 | R8 | Knowledge base decay | 9 |
| 10 | R9 | Notion AI competition | 9 |
| 11 | R12 | Single developer bottleneck | 9 |
| 12 | R10 | EU AI Act compliance | 8 |
| 13 | R11 | Prompt injection | 8 |
| 14 | R13 | File-based comms failure | 6 |

---

## 2. MoSCoW Prioritization

### Must Have (MVP -- 20 requirements)

| ID | Requirement | Rationale |
|----|-------------|-----------|
| CS-01 | `/company-setup` conversational onboarding (8-10 questions) | Cannot produce a review without business context |
| CS-02 | Generate `business-context.md` from setup answers | Single source of truth for all skills |
| CS-03 | Create folder structure (`business-brain/`, `weekly-reviews/`, 2-3 function subdirs) | Minimum viable knowledge base |
| CS-04 | Detect missing `business-context.md` and run abbreviated inline setup | Never block the user |
| WR-01 | `/weekly-review` reads context and produces structured review | Core narrowest-wedge feature |
| WR-02 | First-run baseline capture variant | Different flow when no prior reviews exist |
| WR-03 | Subsequent reviews with "vs. last week" comparison | Compounding value proof |
| WR-04 | Save output to `weekly-reviews/YYYY-MM-DD.md` | Timestamped, persistent record |
| WR-05 | Cross-reference specialist skill session logs | Review must acknowledge other skill activity |
| KB-01 | Hierarchical folder structure for `business-brain/` | Foundation for all future skills |
| KB-02 | Timestamped session log per skill invocation | Audit trail; feeds weekly review |
| KB-03 | Hierarchical summarization (detail + archive) | Prevent context overflow from day one |
| KB-04 | Skills load summaries first, detail only when relevant | Smart context loading |
| KB-05 | Staleness detection via file modification dates | Prevent stale data from degrading output |
| DS-10 | All department skills work from `business-context.md` alone | Graceful degradation |
| XD-01 | File-based async communication protocol | Architectural foundation |
| XD-02 | Human approval at every cross-function handoff | Safety constraint |
| XD-03 | No autonomous cross-department chains | Safety constraint |
| XD-04 | Flat delegation model (main session as orchestrator) | Claude Code single-level constraint |
| CA-05 | CEO audit graceful degradation with sparse data | Must work even when most functions are empty |

### Should Have (V1 -- 18 requirements)

| ID | Requirement | Rationale |
|----|-------------|-----------|
| CS-05 | Detect and adapt to existing `business-brain/` folder | Support power users with manual setups |
| CS-06 | Handle thin/minimal setup answers gracefully | Reduce activation friction |
| WR-06 | Detect skipped weeks and acknowledge gap | Retention-supporting UX |
| WR-07 | Suggest under-documented business functions | Drive knowledge base growth |
| WR-08 | Multi-week trend analysis (4+ weeks) | Compounding value demonstration |
| DS-01 | `/marketing-curator` skill | First specialist skill |
| DS-02 | Marketing skill references prior successful content | Compounding context in action |
| DS-03 | Marketing skill supports ad-hoc voice overrides | Flexibility without breaking base context |
| DS-04 | `/sales-tracker` skill | Second specialist skill |
| DS-05 | `/finance-tracker` skill | Third specialist skill |
| DS-11 | Department skills ask 3-4 clarifying questions | Conversational UX |
| DS-12 | Cross-department contradiction detection | Prevent silent conflicts |
| KB-06 | Timestamp-based naming for cross-department files | Prevent write collisions |
| KB-07 | Dormancy detection for stale context | Graceful handling after inactivity |
| KB-08 | Context accumulation target (15+ files, 3+ areas, day 30) | Measurable compounding thesis |
| XD-05 | Cross-department contradiction flagging | Explicit conflict surfacing |
| CA-06 | CEO audit with cross-referencing to prior audits | Quarter-over-quarter trends |
| CA-07 | Suggest department-specific follow-up skills after audit | Drive deeper engagement |

### Could Have (V2 -- 10 requirements)

| ID | Requirement | Rationale |
|----|-------------|-----------|
| CS-07 | Detect manual edits to `business-context.md` and acknowledge | Nice UX touch, not critical |
| DS-06 | `/service-curator` skill | Third-wave function skill |
| DS-07 | `/support-tracker` skill | Third-wave function skill |
| DS-08 | `/hr-scout` capability gap identification | Third-wave function skill |
| DS-09 | `/revops-tracker` cross-function revenue operations | Third-wave function skill |
| CA-01 | `/ceo-audit` full strategic audit | Depends on accumulated Phase 1-2 context |
| CA-02 | Structured CEO audit output (all five sections) | Full audit format |
| CA-03 | Per-function staleness reporting with file dates | Advanced diagnostic |
| CA-04 | Cross-function insight generation | Core value of CEO-as-auditor |
| CA-08 | Hierarchical context loading for CEO audit | Scalability for mature systems |

---

## 3. MVP Definition -- The Narrowest Wedge

### What the MVP IS

Two skills: `/company-setup` and `/weekly-review`, plus the minimal `business-brain/` folder structure.

### MVP Requirements (7 total)

| ID | What It Does | Why MVP Needs It |
|----|-------------|-----------------|
| CS-01 | Conversational setup (8-10 questions) | Cannot generate a review without knowing the business |
| CS-02 | Generate `business-context.md` | Source of truth for the review skill |
| CS-03 | Create `business-brain/` + `weekly-reviews/` folders | Minimum file structure |
| CS-04 | Detect missing context and run inline setup | User might skip setup and go straight to `/weekly-review` |
| WR-01 | `/weekly-review` reads context and produces review | The product |
| WR-02 | First-run baseline capture | Different flow for the first-ever review |
| WR-04 | Save to `weekly-reviews/YYYY-MM-DD.md` | Persistence -- the compounding flywheel starts here |

### Simplest Architecture

```
company-runner/
  SKILL.md                      (registers /company-setup and /weekly-review)
  business-brain/
    context/
      business-context.md       (generated by setup, read by review)
    reviews/
      2026-03-30.md             (first weekly review output)
```

### Expected Build Time: 1-2 Days

### What It Validates

| Premise | How MVP Tests It |
|---------|-----------------|
| P7: Users will invest 15 min of setup time | Track completion rate across first 20 users |
| P1: Real operations, not just experimentation | Track day-7 return rate for second review |
| P9: Accumulated context improves quality | Compare first review (baseline) to fourth review |
| P3: "Button that works" vs. sophisticated system | Does a single, simple skill get adopted? |

### What It Does NOT Validate

- Whether multiple function skills create compounding cross-function value (needs Phase 2)
- Whether context management works at scale over 8+ weeks (needs Phase 3 simulation)
- Whether the CEO-as-auditor model produces strategic insights (needs Phase 3)
- Whether file-based inter-skill communication works (needs Phase 2-3)
- Whether the consultant/agency segment is viable (needs Phase 4 research)

---

## 4. Phased Roadmap

### Phase 1: MVP -- `/weekly-review` (Week 1)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Ship the narrowest wedge. Prove users will set up, use, and return to a single compounding skill. |
| **Requirements** | CS-01, CS-02, CS-03, CS-04, WR-01, WR-02, WR-04 |
| **Deliverables** | `/company-setup` skill, `/weekly-review` skill, `business-context.md` template, `business-brain/` folder structure, README |
| **Validation** | (1) 60%+ setup completion. (2) 50%+ day-7 return. (3) "Useful" rating from 70%+. |
| **Complexity** | Small -- 2 SKILL.md files, 1 template, 1 folder |
| **Risks Addressed** | R2 (setup abandonment), R14 (framing) |

### Phase 2: V1 -- Knowledge Base + First Specialist Skills (Weeks 2-4)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Build the compounding knowledge base and prove specialist skills produce better output with accumulated context. |
| **Requirements** | WR-03, WR-05, WR-06, WR-07, KB-01 through KB-06, DS-01, DS-02, DS-03, DS-10, DS-11, XD-01 through XD-04 |
| **Deliverables** | `/marketing-curator` skill, enhanced `/weekly-review`, full folder schema, communication protocol, CONVENTIONS.md |
| **Validation** | (1) 15+ files by day 30. (2) Marketing output > 20% better with context. (3) Cross-skill references in weekly review. (4) Zero context overflow. |
| **Complexity** | Medium |
| **Risks Addressed** | R1 (context thesis), R3 (context overflow), R5 (metaphor), R8 (knowledge decay) |

### Phase 3: V2 -- Full Function Skills + CEO Audit (Weeks 5-8)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Deliver cross-function intelligence. Prove the CEO-as-auditor model produces strategic insights. |
| **Requirements** | WR-08, DS-04, DS-05, DS-06, DS-07, DS-12, KB-07, KB-08, XD-05, CA-01 through CA-08, CS-05, CS-06 |
| **Deliverables** | `/sales-tracker`, `/finance-tracker`, `/service-curator`, `/support-tracker`, `/ceo-audit`, dormancy detection, contradiction flagging |
| **Validation** | (1) 3+ weekly invocations at day 30 for 40% of users (north star). (2) 2+ cross-function insights per CEO audit. (3) 0 context overflow at week 8. (4) Users rate CEO audit as "most valuable" skill. |
| **Complexity** | Large |
| **Risks Addressed** | R3 (context overflow at scale), R6 (rate limits), R13 (file-based comms), R12 (dev bottleneck) |

### Phase 4: V3 -- Diagnostic Engine + Simulation (Month 3+)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Enable system self-improvement and strategic exploration. |
| **Requirements** | DS-08, DS-09, CS-07 |
| **Deliverables** | `/hr-scout`, `/revops-tracker`, diagnostic engine prototype, scenario simulation prototype, multi-client mode research |
| **Validation** | (1) 70%+ find HR recommendations useful. (2) 10+ community contributions in 90 days. (3) 3+ consultants express strong interest. |
| **Complexity** | Large |
| **Risks Addressed** | R11 (prompt injection), R9 (Notion AI differentiation), R7 (platform dependency) |

---

## 5. Metrics Framework

### Phase 1 Metrics (Week 1)

| Metric | Target | Signal |
|--------|--------|--------|
| Setup completion rate | 60%+ | Premise 7 (setup investment) holds |
| Day-7 return rate | 50%+ | Wedge is sticky |
| Time to first value | < 20 minutes | Onboarding is fast enough |
| Qualitative usefulness rating | "Useful" or better from 70%+ | Output is worth the setup |

### Phase 2 Metrics (Weeks 2-4)

| Metric | Target | Signal |
|--------|--------|--------|
| Context accumulation depth | 15+ files across 3+ areas by day 30 | Compounding thesis manifests |
| Output quality delta (context-rich vs. fresh) | > 20% preference | Accumulated documentation improves quality |
| Weekly skill invocations | 2+ per week at day 14 | Users adopt specialist skills |
| Context window utilization | < 60% of 200K budget | Summarization keeps overhead manageable |
| Session log completeness | 100% of invocations logged | Audit trail is reliable |

### Phase 3 Metrics (Weeks 5-8)

| Metric | Target | Signal |
|--------|--------|--------|
| North star: weekly active invocations at day 30 | 3+ for 40% of activated users | Product-market fit |
| Cross-function insight rate | 2+ per CEO audit | Auditor model adds unique value |
| Context overflow incidents | 0 at week 8 | Hierarchical summarization works |
| Contradiction detection accuracy | 80%+ of injected contradictions caught | Cross-function flagging is reliable |
| Skill breadth adoption | 3+ different skills per user per month | System used as operating system |

### Phase 4 Metrics (Month 3+)

| Metric | Target | Signal |
|--------|--------|--------|
| Community contribution rate | 10+ in 90 days | PMF in technical segment |
| HR recommendation quality | 70%+ rated useful | Diagnostic engine adds value |
| Consultant segment interest | 3+ of 5 interviewees interested | Multi-client mode worth building |
| 3-month output quality vs. fresh session | 70%+ preference | Long-term compounding validated |
| Governance value perception | 50%+ cite audit trail | EU AI Act positioning resonates |

---

*Risk matrix and roadmap traced to [requirements.md](./requirements.md) requirement IDs, [architecture-sketch.md](./architecture-sketch.md) constraints, and [validation-plan.md](./validation-plan.md) test methods. All risk scores reflect competitive timeline (60-day window) and validation-first sequencing.*
