# Product Requirements Document: Company Runner

*Generated: 2026-03-27*
*Based on: idea-scout research dossier*

---

## 0. Research Verdict & Premises

### idea-scout Verdict: BUILD

The infrastructure is ready, demand is proven by paying customers of inferior products, and the approach (pure skill files + folders) has near-zero downside risk. Ship the narrowest wedge this week, expand progressively.

### Demand Reality: MODERATE-TO-STRONG

People pay $50-100/month for objectively inferior solutions. Sintra generates $12M ARR from 40K customers at independently rated "2/10" quality. Lindy carries 73% one-star Trustpilot reviews. Power users (Arvid Kahl, Francesca Tabor, HN practitioners) independently build manual versions of this exact system. The gap between "people want this" and "people will adopt a structured system" remains real but bridgeable.

### Key Eureka: Documentation IS the Product, Not the Agents

Every successful power user independently built persistent markdown documentation organized by business function. The agents are the mechanism; the accumulated, compounding business knowledge is the asset. After three months of use, the system knows your brand voice, customer patterns, strategic priorities, and operational history. No fresh AI session can replicate this. The switching cost -- and the value -- is the accumulated context itself.

### Premise Scorecard

| # | Premise | Verdict | Confidence |
|---|---------|---------|------------|
| 1 | Solopreneurs need function-organized AI, not general-purpose AI | Partially confirmed -- needs "business functions" framing, not "departments" | Medium |
| 2 | Claude Code's skill system supports inter-skill communication | Confirmed -- via shared filesystem, CLAUDE.md, subagents | High |
| 3 | Persistent folder-based docs create compounding value | Strongly confirmed -- independently validated by multiple power users | High |
| 4 | Hierarchical CEO-department model is the right coordination | Challenged -- hybrid with CEO as periodic auditor is better | High |
| 5 | HR can generate new skills dynamically | Deferred -- technically feasible but quality-unvalidated, security risk | Medium |
| 6 | People will use this for real operations, not just simulation | Inconclusive -- trending positive but 90% of firms report zero AI impact | Low |
| 7 | Users will invest 15 minutes of setup time | Untested -- implicit premise, critical activation barrier | Low |

### Biggest Risk: Setup Abandonment / Department Metaphor Mismatch

Risk R2 (setup abandonment) scores highest at 16/25. If users will not invest 15 minutes filling in `business-context.md`, nothing else works. Risk R5 (department metaphor mismatch) scores 12/25 and threatens the product's entire framing. Both require validation before scaling beyond MVP.

---

## 1. Executive Summary

### Problem

Solopreneurs wear every hat in their business. They cobble together ChatGPT, Canva, Buffer, CRM, QuickBooks, Notion, and Zapier -- losing business context at every boundary. They spend 28% of their workday on email, 30% on document management, and lose 44+ hours per year to tool switching. When they use AI, it is stateless: every session starts from zero, ignorant of brand voice, customer history, and strategic priorities. The knowledge that most needs to compound is the knowledge that evaporates fastest.

### Solution

Company Runner is an AI-powered business operating playbook that compounds institutional knowledge with every use. It is a set of Claude Code skill files you drop into your editor -- zero cost, zero infrastructure -- where each skill reads from and writes to a shared `business-brain/` folder of human-readable markdown files. Every invocation reads accumulated context, produces better output because of that context, and writes new context that improves future invocations. The documentation it produces IS the product, not a side effect.

### Target User

Solo business owner earning $100K-$300K annually, running a service-based or knowledge-based business. Non-technical but sophisticated. Already uses Claude Code or a comparable AI-assisted editor. Their #1 job-to-be-done: "Help me remember and build on everything I've learned about running my business, so each week's work compounds on the last instead of starting from scratch."

### Differentiator

Zero infrastructure. Every competitor requires a server, Python runtime, or standalone subscription. Company Runner is markdown files you copy into your project. Zero cost beyond the existing Claude Code subscription. Zero new tools. The compounding knowledge base becomes a moat: after 3 months of use, no fresh AI session can replicate the accumulated context. Git provides versioning, diffing, rollback, and EU AI Act-ready audit trails for free.

### Narrowest Wedge

A single `/weekly-review` skill that reads `business-context.md`, produces a structured weekly review, and saves it to `weekly-reviews/YYYY-MM-DD.md`. On subsequent runs, it reads all past reviews to identify patterns and track progress. Ship in 1-2 days. Validate retention before building anything else.

---

## 2. Vision & Scope

### Product Vision

For solopreneurs and small business owners who lose business context across tools, sessions, and weeks, Company Runner is an AI-powered business operating playbook that compounds institutional knowledge with every use. Unlike multi-agent platforms that require infrastructure and subscriptions (Sintra, Lindy, Paperclip), Company Runner is a set of skill files you drop into your existing editor -- zero cost, zero setup -- where the documentation it produces IS the product, not a side effect.

### Anti-Goals

1. **Not a platform or SaaS product.** No server, no subscription, no database, no infrastructure beyond an editor that supports the Agent Skills standard.
2. **Not autonomous agents making decisions.** "AI drafts, you decide, the system remembers." Every cross-function handoff requires human approval.
3. **Not a corporate org chart for one person.** Uses "business functions" and "specialist" language, not "Marketing Department" or "VP of Sales."
4. **Not a real-time coordination system.** CEO is a periodic auditor, not a message router. Skills communicate through timestamped files, not synchronous channels.
5. **Not auto-generated skills.** All skills are human-authored and tested. HR recommends new capabilities; it does not auto-generate them.
6. **Not a replacement for domain expertise.** Structures and compounds the user's own business knowledge; does not substitute for business judgment.
7. **Not a rigid workflow engine.** Users invoke any skill ad-hoc without running a structured pipeline. Skills are tools in a toolbox, not steps in a conveyor belt.

### Success Criteria

**North Star Metric:** Weekly active skill invocations per user after 30 days. Target: 3+ per week for 40% of activated users.

| Metric | Target | Timeframe |
|--------|--------|-----------|
| Day-7 retention of `/weekly-review` | 50% | First 4 weeks |
| Activation rate (setup completion) | 60% of downloaders | Continuous |
| Context accumulation depth | 15+ files across 3+ function areas by day 30 | Day 30 |
| Output quality improvement (context-rich vs. fresh session) | 70% preference for context-rich | Week 6 |
| Context manageability (no overflow with summarization) | 0 overflow incidents | Week 8 |
| Community contributions | 10+ within 90 days | Day 90 |

For full vision and scope detail, see [vision-scope content in this document and supporting files].

---

## 3. User Journeys

Four scenarios define the user experience from first contact through sustained adoption.

| Scenario | Trigger | Magic Moment | Priority |
|----------|---------|-------------|----------|
| 1. First setup + first review | Download/install | Structured review reflects own business back to them | **Day one** |
| 2. Knowledge compounding (weeks 2-4) | Day-7 return | Cross-skill reference appears in weekly review | Week 2 |
| 3. Specialist task (marketing strategy) | Ad-hoc need | Strategy references prior successful content automatically | Week 2-3 |
| 4. CEO audit across all functions | Monthly/quarterly | Cross-function insight the user missed | Week 4+ |

**Critical path:** Scenario 1 gates everything. If first-time setup + first weekly review does not work within 20 minutes on the first attempt, nothing else matters. 12 edge cases identified across all scenarios.

**Dependency chain:**
```
Scenario 1 (setup + first review)
    |
    v
Scenario 2 (knowledge compounding, weeks 2-4)
    |
    +--> Scenario 3 (specialist tasks, ad-hoc from week 2+)
    |
    v
Scenario 4 (CEO audit, requires multi-department data)
```

Full scenario detail: [user-journeys.md](./user-journeys.md)

---

## 4. Requirements Overview

### Counts

| Category | Must | Should | Could | Total |
|----------|:----:|:------:|:-----:|:-----:|
| Core Setup (CS) | 4 | 2 | 1 | 7 |
| Weekly Review (WR) | 5 | 3 | 0 | 8 |
| Knowledge Base (KB) | 5 | 3 | 0 | 8 |
| Department Skills (DS) | 2 | 6 | 4 | 12 |
| CEO Audit (CA) | 2 | 2 | 6 | 10 |
| Cross-Department (XD) | 4 | 1 | 0 | 5 |
| **Total Functional** | **22** | **17** | **11** | **50** |
| Non-Functional (NF) | -- | -- | -- | 15 |

### MVP Requirements (7 total)

The MVP is exactly two skills (`/company-setup` and `/weekly-review`) plus the minimal `business-brain/` folder structure. Requirements: CS-01, CS-02, CS-03, CS-04, WR-01, WR-02, WR-04. Expected build time: 1-2 days.

### Non-Functional Highlights

| Requirement | Target |
|-------------|--------|
| First-time setup duration | < 20 minutes |
| Weekly review generation | < 3 minutes |
| Context window per subagent | < 200K tokens |
| Infrastructure dependencies | 0 (no server, DB, or subscription) |
| Auto-generated skills in v1 | 0 |
| All data format | 100% human-readable markdown |

Full requirements with IDs, priorities, and traceability: [requirements.md](./requirements.md)

---

## 5. Architecture Overview

### High-Level Diagram

```
USER (Solopreneur)
    |
    | Invokes: /weekly-review  /marketing  /sales  /ceo-audit
    |
    v
SKILLS LAYER (SKILL.md files)
    |
    | Each skill declares reads and writes
    |
    v
DOCUMENTATION LAYER (business-brain/)
    |-- context/business-context.md
    |-- reviews/YYYY-MM-DD.md
    |-- marketing/, sales/, operations/, strategy/
    |-- communications/ (inter-skill coordination)
    |
    v
GIT (implicit audit trail, versioning, rollback)
```

**Key property:** No runtime, no server, no database. The entire system is files on disk, read and written by Claude Code skills. Git provides versioning, diffing, and rollback for free.

### Component Inventory

| Component | Purpose | Recommendation |
|-----------|---------|---------------|
| C1: Skill Files (SKILL.md) | Define behavior, context loading, and output format per function | BUILD |
| C2: Documentation Layer (business-brain/) | Persistent, compounding knowledge base | BUILD |
| C3: Communication Protocol | Async inter-skill coordination via timestamped files | BUILD |
| C4: Onboarding / Bootstrap | Zero-to-value in under 15 minutes | BUILD |
| C5: Context Management | Keep knowledge within 200K token limits | BUILD |
| C6: CEO Audit Skill | Cross-function strategic synthesis | BUILD (Phase 3) |
| C7: Git Integration | Free audit trail, rollback, change tracking | INTEGRATE |

### Build vs Buy vs Integrate

5 components to BUILD now, 4 to INTEGRATE with existing tools, 2 to BUILD later. Nothing to BUY. Zero infrastructure cost. Zero marginal API cost (parasitic on user's existing Claude Code subscription).

Full architecture detail: [architecture-sketch.md](./architecture-sketch.md)

---

## 6. Roadmap

### Phase 1: MVP -- `/weekly-review` (Week 1)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Ship the narrowest wedge. Prove users will set up, use, and return. |
| **Requirements** | CS-01, CS-02, CS-03, CS-04, WR-01, WR-02, WR-04 (7 total) |
| **Deliverables** | `/company-setup` skill, `/weekly-review` skill, `business-context.md` template, folder structure, README |
| **Validation** | 60%+ setup completion, 50%+ day-7 return, "useful" rating from 70%+ |
| **Complexity** | Small -- 2 SKILL.md files, 1 template, 1 folder |

### Phase 2: V1 -- Knowledge Base + First Specialist Skills (Weeks 2-4)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Build the compounding knowledge base. Prove specialist skills produce better output with accumulated context. |
| **Requirements** | WR-03, WR-05, WR-06, WR-07, KB-01 through KB-06, DS-01 through DS-03, DS-10, DS-11, XD-01 through XD-04 (19 total) |
| **Deliverables** | `/marketing-curator`, enhanced `/weekly-review`, full folder schema, communication protocol, CONVENTIONS.md |
| **Validation** | 15+ files by day 30, marketing output > 20% better with context, zero context overflow |
| **Complexity** | Medium |

### Phase 3: V2 -- Full Function Skills + CEO Audit (Weeks 5-8)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Deliver cross-function intelligence. Prove CEO-as-auditor produces strategic insights. |
| **Requirements** | WR-08, DS-04 through DS-07, DS-12, KB-07, KB-08, XD-05, CA-01 through CA-08, CS-05, CS-06 (19 total) |
| **Deliverables** | `/sales-tracker`, `/finance-tracker`, `/service-curator`, `/support-tracker`, `/ceo-audit`, dormancy detection, cross-function contradiction flagging |
| **Validation** | 3+ weekly invocations at day 30 for 40% of users (north star), 2+ cross-function insights per CEO audit, 0 context overflow at week 8 |
| **Complexity** | Large |

### Phase 4: V3 -- Diagnostic Engine + Simulation (Month 3+)

| Attribute | Detail |
|-----------|--------|
| **Goal** | Enable system self-improvement and strategic exploration. |
| **Requirements** | DS-08, DS-09, CS-07 |
| **Deliverables** | `/hr-scout`, `/revops-tracker`, diagnostic engine prototype, scenario simulation prototype |
| **Validation** | 70%+ find HR recommendations useful, 10+ community contributions in 90 days |
| **Complexity** | Large |

Full roadmap with metrics framework: [risks-and-priorities.md](./risks-and-priorities.md)

---

## 7. Risks

### Top 10 Risks by Score

| Rank | ID | Risk | L | I | Score | Mitigation |
|:----:|:--:|------|:-:|:-:|:-----:|-----------|
| 1 | R2 | Users abandon before completing 15-minute setup | 4 | 4 | 16 | Guided `/company-setup` with conversational flow; 5-question inline fallback; track activation rate against 60% target |
| 2 | R1 | Accumulated context does not measurably improve output -- core thesis invalidated | 3 | 5 | 15 | Week-4 A/B test: context-rich vs. fresh session; pivot to "structured templates" if delta < 20% |
| 3 | R3 | Context window overflow as knowledge base grows past 8 weeks | 3 | 5 | 15 | Hierarchical summarization, selective reads, week-8 synthetic simulation; budget 30-40K tokens per skill |
| 4 | R4 | Paperclip ships Claude Code-native offering within 60-day window | 3 | 4 | 12 | Ship MVP in 1-2 days; differentiate on compounding knowledge + governance audit trail |
| 5 | R5 | "Department" metaphor alienates solopreneurs | 4 | 3 | 12 | Use "business functions" language; validate with 10-user interview; redesign if > 60% reject |
| 6 | R6 | Claude Code rate limits constrain multi-skill daily usage | 3 | 4 | 12 | 2-week usage simulation on Pro plan; design skills to minimize token waste |
| 7 | R14 | "Sophisticated system" framing repels users wanting simplicity | 3 | 4 | 12 | A/B test landing page framing before public launch |
| 8 | R7 | Anthropic deprecates Claude Code skill system primitives | 2 | 5 | 10 | Use only documented primitives; maintain Agent Skills open standard compliance |
| 9 | R8 | Knowledge base decay after dormancy | 3 | 3 | 9 | Staleness detection via file dates; dormancy flags; CEO audit staleness reporting |
| 10 | R9 | Notion AI captures non-technical solopreneur segment | 3 | 3 | 9 | Differentiate on zero-cost, git-versionable, no-vendor-lock-in |

Full risk matrix with all 14 risks: [risks-and-priorities.md](./risks-and-priorities.md)

---

## 8. Validation Plan

### Pre-Build Validation Sequence

| Order | Test | Validates | Duration | Kill Criterion |
|:-----:|------|-----------|----------|---------------|
| 1 | VM9: Target user ecosystem check | Users exist in Claude Code | 1 week | <10% use or would try Claude Code |
| 2 | VM4: Framing A/B test | "Business functions" vs. "departments" | 3-5 days | Active negative reaction from >50% |
| 3 | VM2+VM8: Setup completion + first review value | Users will set up; first review is useful | 1 week | <30% complete first review |
| 4 | VM3: Day-7 retention | Users return for second review | 2 weeks | <20% return |
| 5 | VM5: File communication stress test | Inter-skill coordination works | 2-3 days | >20% messages missed |
| 6 | VM6: Context growth simulation | Knowledge stays within token limits | 3-5 days | Exceeds limits by day 21 |
| 7 | VM7: Rate limit assessment | Pro subscription supports typical usage | 2 weeks | Limits hit during normal cadence |
| 8 | VM1: Context compounding quality | Accumulated context improves output | 5 weeks | No measurable difference vs. fresh session |

### Kill Criteria Summary

| Signal | Threshold | Action |
|--------|-----------|--------|
| Setup completion < 30% | Hard stop | Redesign onboarding from scratch |
| Day-7 retention < 20% | Hard stop | Weekly review does not provide enough value |
| Context quality equal to fresh session | Pivot | Reposition as documentation starter kit |
| Target user ecosystem < 10% | Pause | Wait for Claude Code adoption or build GUI |
| 30-day active rate < 15% | Stop Phase 2 | Product is a novelty, not an operating system |

Full validation plan with methods and decision points: [validation-plan.md](./validation-plan.md)

---

## 9. Open Questions

1. **Will non-technical solopreneurs ($100-300K segment) actually use Claude Code?** The primary user persona may not yet be in the Claude Code ecosystem. VM9 tests this first.

2. **Is 15 minutes of setup too much activation energy?** Even "copy files and answer 8 questions" requires motivation. The 5-question inline fallback (CS-04) is the mitigation, but the fundamental question is untested.

3. **Does accumulated context measurably improve output, or is a well-crafted one-shot prompt equivalent?** The entire value proposition depends on this. VM1 is designed to answer it, but requires 5 weeks of real usage data.

4. **How fast does knowledge base quality degrade after extended user inactivity?** A user who is active for 6 weeks, then dormant for 4 weeks, then returns -- does the accumulated context still help or has it become stale enough to mislead?

5. **What is the right mental model for solopreneurs?** "AI business functions," "smart templates that remember," "AI chief of staff," or "business journal that thinks"? VM4 tests two framings but the space of possible metaphors is large.

6. **Will Anthropic's rate limit policies remain stable enough for multi-skill weekly usage?** Policies change without notice. VM7 tests current state but cannot predict future changes.

7. **Can the consultant/agency segment ($250-1,000/month tool budget) use this with client-specific knowledge separation?** Under-researched. Requires Phase 4 interviews.

8. **Should the project be open-sourced from day one or after validation?** Open-source maximizes distribution (7,300 stars on claude-skills repo) but exposes the approach to competitors before it is proven.

---

## Appendix: Supporting Documents

| Document | Description | Path |
|----------|-------------|------|
| User Journeys | Detailed scenarios with edge cases and magic moments | [user-journeys.md](./user-journeys.md) |
| Requirements | Full functional, non-functional, data, and integration requirements | [requirements.md](./requirements.md) |
| Architecture Sketch | System diagram, component inventory, data flow, technical decisions | [architecture-sketch.md](./architecture-sketch.md) |
| Risks & Priorities | Risk matrix, MoSCoW prioritization, phased roadmap, metrics framework | [risks-and-priorities.md](./risks-and-priorities.md) |
| Validation Plan | Assumptions, validation methods, kill criteria, pre-build sequence | [validation-plan.md](./validation-plan.md) |
| idea-scout Research Summary | Original research dossier executive summary | [../idea-scout/summary.md](../idea-scout/summary.md) |
