# Company Runner v2 -- Validation Plan

*Supporting document for [PRD.md](./PRD.md)*
*Generated: 2026-03-28*

---

## 1. Inherited From Research

### Challenged Premises (Highest Priority)

**P4: CEO-department hierarchy is the right model** -- CHALLENGED

The research found that a real-time coordinator CEO is wrong; a periodic auditor with lateral department communication is preferred. V2 adopts this hybrid model, but the hybrid itself is untested.

- **Validation target:** Does the periodic-auditor CEO produce better strategic synthesis than ad-hoc user-driven review? Does the user understand when and why to invoke `/ceo-audit`?
- **Kill criterion:** If users never invoke `/ceo-audit` voluntarily after first demonstration (<20% invoke within 30 days unprompted), the CEO-as-auditor model adds complexity without value.

### Inconclusive Premises

**P6: People will use this for real operations, not just experimentation**
Status: INCONCLUSIVE (trending positive). 64% of solopreneurs say AI grew their business, but 90% of firms report zero measurable productivity impact.

- **Investigation:** Track whether users reference Company Runner outputs in actual business decisions. Self-reported "helpfulness" is insufficient.

**P7: Users will invest setup time** -- UNTESTED
Even the guided 10-minute `/company-setup` conversation requires activation energy.

- **Investigation:** Measure setup completion rate. V2 mitigates with self-bootstrapping, but whether users complete the conversation or bail out is unknown.

### Bear Case Arguments with Kill Criteria

| Bear Case | Kill Criterion |
|-----------|---------------|
| "Normal people want a button that works, not a sophisticated system" | If A/B test shows simple framing generates 2x+ more engagement than department framing, abandon the company simulation framing. |
| "The department metaphor is wrong for solopreneurs" | If >60% of interviewed solopreneurs reject department-organized folders, redesign the folder structure. |
| "Accumulated docs may not improve output quality" | If blind-rated outputs after 4 weeks are not >20% better than fresh sessions, the compounding thesis fails. |
| "Context management becomes unworkable at scale" | If context management requires >10% of user interaction time, friction exceeds value. |
| "Rate limits constrain multi-department usage" | If typical weekly usage hits rate limits on Pro within first week, the multi-department model is structurally unviable. |

---

## 2. New Assumptions Introduced by v2

These did not exist in v1 and are introduced solely by the v2 architecture:

| # | Assumption | What Breaks If Wrong |
|---|-----------|---------------------|
| A | Users will understand and use inter-department communication | The entire request protocol is dead infrastructure |
| B | The request protocol adds value rather than friction | Users skip the protocol and tell the next skill verbally |
| C | Departments collaborating produces better output than isolated skills | V2's core architectural investment is wasted |
| D | Users will invoke 3+ departments regularly | System reduces to 1-2 favorites -- effectively v1 with more folders |
| E | The registry/service-discovery pattern is intuitive | Users ignore the registry and just invoke skills they remember |
| F | Auto-created workspaces will not confuse users with too many folders | Users feel the system is "taking over" their project directory |
| G | Asynchronous file-based communication works across time gaps | Stale requests and forgotten communications pile up |
| H | Workspace isolation does not create friction | Handoffs feel slow compared to direct writes |

---

## 3. Critical Assumptions Table

Ranked by what breaks if wrong and current confidence level.

| # | Assumption | Confidence | What Breaks If Wrong |
|---|-----------|:---------:|---------------------|
| 1 | Accumulated documentation improves AI output quality | LOW | Compounding thesis fails. No differentiation over a well-prompted fresh session. |
| 2 | Users will complete initial setup | LOW | Adoption funnel collapses at step one. |
| 3 | Users will adopt for real operations, not experimentation | LOW | Product becomes a novelty with zero retention. |
| 4 | Cross-department communication produces emergent value | LOW | V2's core investment is wasted. Ship improved v1 instead. |
| 5 | Users will invoke 3+ departments per week | LOW | Inter-department features are unused. |
| 6 | "Company simulation" framing works for solopreneurs | MEDIUM | Messaging and IA need redesign. Fixable but costly. |
| 7 | Department/specialist metaphor resonates | MEDIUM | Folder structure and naming need rework. |
| 8 | Context can be managed as knowledge accumulates | MEDIUM | System degrades over time -- opposite of value prop. |
| 9 | File-based request protocol is reliable | MEDIUM | Cross-department features become unreliable. |
| 10 | Auto-created workspaces do not overwhelm | MEDIUM | Users delete folders. Trust erodes. |
| 11 | Request protocol adds value, not bureaucracy | MEDIUM | Protocol becomes dead code. |
| 12 | Periodic-auditor CEO delivers strategic value | MEDIUM | Most complex skill delivers zero retention value. |
| 13 | Rate limits accommodate multi-department usage | MEDIUM | Technical blocker. Cannot use system as designed. |
| 14 | Dormancy does not poison the knowledge base | LOW | Users who take a break return to degraded quality. |
| 15 | Async communication works across time gaps | MEDIUM | Communication backlog grows. System becomes noise. |
| 16 | Competitors do not capture market first | MEDIUM | Differentiation narrows to "free and file-based." |
| 17 | Prompt injection via MEMORY.md is not practical | LOW | Single corrupted entry influences all subsequent invocations. |

---

## 4. Validation Methods

### V1: Accumulated Documentation Quality (Assumption #1)

| Field | Detail |
|-------|--------|
| **Method** | Controlled A/B blind test |
| **Steps** | (1) 5 solopreneurs use Company Runner daily for 4 weeks across 2+ departments. (2) Present identical business task. (3) Generate output A with accumulated context, output B with fresh session + one-paragraph description. (4) User blind-rates on relevance, specificity, actionability, quality (1-10). |
| **Success** | Accumulated outputs rated >20% higher on average |
| **Failure** | No significant difference, or fresh-session outputs rated equal/higher |
| **Timeline** | 5 weeks (4 weeks usage + 1 week testing) |
| **Cost** | $0 monetary. ~2 hours per user for testing. |

### V2: Setup Completion Rate (Assumption #2)

| Field | Detail |
|-------|--------|
| **Method** | Instrumented onboarding funnel |
| **Steps** | (1) Ship `/company-setup` with question-level logging. (2) 20 users try from scratch. (3) Track: questions completed, total time, business-context.md generated, second skill invoked. |
| **Success** | >70% complete all questions. >50% invoke a department in same session. |
| **Failure** | <50% complete. Drop-off at questions 3-5. |
| **Timeline** | 2 weeks |
| **Cost** | $0. ~30 min per user for recruitment/follow-up. |

### V3: Real Operations Adoption (Assumption #3)

| Field | Detail |
|-------|--------|
| **Method** | 30-day retention and behavioral tracking |
| **Steps** | (1) Track second invocation within 7 days. (2) Track 4+ invocations in 30 days. (3) Interview retained users at day 30 for specific real-business usage examples. |
| **Success** | >50% return within 7 days. >30% reach 4+ invocations. 3+ users cite real-business usage. |
| **Failure** | <30% return. <15% reach 4+. Zero real-business citations. |
| **Timeline** | 5 weeks (overlaps with V1) |
| **Cost** | $0. ~1 hour per retained user for interviews. |

### V4: Cross-Department Value (Assumption #4)

| Field | Detail |
|-------|--------|
| **Method** | Paired comparison with/without cross-department data |
| **Steps** | (1) Users with 2+ departments get a task. (2) Run twice: with cross-dept comms enabled, and in isolation. (3) Blind-rate on completeness, relevance, "surprise insights." |
| **Success** | Cross-dept outputs rated >15% higher, especially on "surprise insights" |
| **Failure** | No meaningful difference. Users say "I could have told it myself." |
| **Timeline** | 6 weeks (requires 4+ weeks of accumulated data) |
| **Cost** | $0. ~1 hour per user. |

### V5: Multi-Department Usage Breadth (Assumption #5)

| Field | Detail |
|-------|--------|
| **Method** | Usage telemetry analysis |
| **Steps** | Track unique departments per user per week over 30 days. Measure whether usage broadens or narrows. |
| **Success** | >40% of retained users invoke 3+ departments/week by week 4 |
| **Failure** | >70% settle into 1-2 departments and never branch out |
| **Timeline** | 5 weeks (piggybacks on V3) |
| **Cost** | $0 incremental. |

### V6: Framing A/B Test (Assumption #6)

| Field | Detail |
|-------|--------|
| **Method** | Landing page or social media A/B test |
| **Steps** | Version A: "Run your company with AI departments." Version B: "Smart templates that remember your business." Measure click-through and engagement. |
| **Success** | Neither dominates by >2x, or Version A outperforms |
| **Failure** | Version B generates 2x+ more engagement |
| **Timeline** | 1 week |
| **Cost** | $0-100 (optional ad spend). |

### V7: Department Metaphor Research (Assumption #7)

| Field | Detail |
|-------|--------|
| **Method** | Semi-structured interviews with card sort |
| **Steps** | 10 solopreneurs. Show departments-based vs. task-based folder structures. Ask which feels natural. Note language used. |
| **Success** | <60% reject specialist framing. Most naturally describe 4+ distinct areas. |
| **Failure** | >60% prefer task-based. Users struggle to name >2-3 areas. |
| **Timeline** | 2 weeks |
| **Cost** | $0. ~45 min per interview. |

### V8: Context Management at Scale (Assumption #8)

| Field | Detail |
|-------|--------|
| **Method** | Synthetic stress test |
| **Steps** | Generate 30 days of realistic usage. Measure token counts. Test auto-archival ([DW-05](./requirements.md#2-department-workspace-dw)). Compare day-30 vs day-1 quality. |
| **Success** | Auto-archival keeps MEMORY.md under budget. Day-30 quality equal or better. Context management <10% of interaction time. |
| **Failure** | Files exceed budget. Archival loses important context. Quality degrades. |
| **Timeline** | 1 week (automated) |
| **Cost** | ~$20-50 Claude API costs. |

### V9: Request Protocol Reliability (Assumption #9)

| Field | Detail |
|-------|--------|
| **Method** | Manual scenario execution |
| **Steps** | 3 scenarios (Sales-to-Marketing, Support-to-CEO, Finance-to-Marketing/Sales), each run 3 times. Track naming collisions, missed messages, conflict handling. |
| **Success** | >80% messages correctly delivered. Zero collisions. Conflicts flagged. |
| **Failure** | >20% missed/garbled. Collisions occur. Skills silently ignore requests. |
| **Timeline** | 3 days |
| **Cost** | Claude API for ~27 invocations. |

### V10: Rate Limit Feasibility (Assumption #13)

| Field | Detail |
|-------|--------|
| **Method** | Real-world usage simulation on Pro subscription |
| **Steps** | Simulate typical week: 5 daily dept invocations + 1 weekly CEO + 3 ad-hoc. Run 2 consecutive weeks. Record every rate limit hit. |
| **Success** | Zero hits at simulated usage, or hits only at >2x expected usage |
| **Failure** | Hits within normal patterns. Recovery periods disrupt workflow. |
| **Timeline** | 2 weeks |
| **Cost** | Existing subscription only. |

---

## 5. Kill Criteria

Hard signals that should make us stop, pivot, or fundamentally redesign.

| Signal | Threshold | Action |
|--------|-----------|--------|
| Accumulated context does not improve quality | <10% improvement (or regression) vs fresh sessions after 4 weeks | **STOP.** Pivot to "smart templates" positioning. |
| Setup abandonment | >50% fail to complete `/company-setup` | **REDESIGN onboarding.** Reduce to 3 questions. Gather rest progressively. |
| First-week retention collapse | <30% invoke any skill a second time | **STOP.** First-value delivery insufficient. Investigate quality, relevance, or friction. |
| Cross-department features unused | <15% of retained users ever generate a request in 30 days | **DESCOPE v2.** Ship improved v1 skills instead. |
| Single-department stickiness | >70% use only 1-2 departments after 30 days | **DESCOPE multi-department.** Focus on making 2-3 skills excellent. |
| Rate limits block usage | Limits hit during typical weekly usage on Pro | **REDESIGN for efficiency.** "Light mode" variants. Or wait for limit changes. |
| Simple framing wins | A/B shows 3x+ engagement for simple framing | **PIVOT framing.** Keep architecture, rebrand entirely. |
| Competitive preemption | Paperclip or Notion AI ships Claude Code-native with persistence | **PIVOT to differentiation.** Governance, auditability, open-standard angle. |
| Prompt injection trivial | Red-team shows adversarial MEMORY.md reliably influences outputs | **ADD MITIGATION before shipping.** Sanitization, integrity checks, or warnings. |

---

## 6. Pre-Build Validation Sequence

Ordered by information value and dependency. Earlier validations inform whether later ones are worth running.

### Phase 0: Before Writing Any v2 Code (Weeks 1-2)

1. **V6: Framing A/B test** -- 1 week, $0-100. Cheapest test with highest redirect potential.
2. **V7: Department metaphor research** -- 2 weeks, $0. Overlaps with V6.
3. **V10: Rate limit feasibility** -- 2 weeks, $0. Physical constraint; test before building against it.

### Phase 1: Validate Core Thesis (Weeks 2-4)

4. **V9: Request protocol reliability** -- 3 days. Technical feasibility.
5. **V8: Context management stress test** -- 1 week. If MEMORY.md growth is unmanageable, redesign before users hit it.
6. **V2: Setup completion rate** -- 2 weeks. Funnel entry point.

### Phase 2: Validate Value Delivery (Weeks 4-9)

7. **V3: Real operations adoption** -- 5 weeks. 30-day retention tracking.
8. **V1: Accumulated documentation quality** -- 5 weeks (overlaps V3). The thesis-level test.
9. **V5: Multi-department usage breadth** -- 5 weeks (piggybacks on V3).

### Phase 3: Validate v2-Specific Value (Weeks 6-10)

10. **V4: Cross-department value** -- 6 weeks. Definitive test of v2 architecture.

---

## 7. Post-MVP Monitoring

### Retention Metrics (Weekly)

| Metric | Target |
|--------|--------|
| 7-day return rate | >50% |
| 30-day retention (4+ invocations) | >30% |
| Department breadth at day 30 | >40% at 3+ departments |
| Cross-dept message volume | >2 requests/user/week by week 4 |

### Quality Metrics (Monthly)

| Metric | Target |
|--------|--------|
| Output quality improvement | Week-4 >20% better than week-1 |
| Context accumulation | >15 files across 3+ workspaces by day 30 |
| CEO cross-function coverage | References 4+ departments by month 2 |
| MEMORY.md health | No files exceed 150K tokens |

### Behavioral Signals (Continuous)

| Signal | Response |
|--------|----------|
| Users deleting workspace folders | Simplify structure; investigate which folders feel unnecessary |
| Users ignoring pending requests | Simplify format; reduce required fields |
| Users copying outputs instead of referencing them | Compounding thesis not landing; debug context loading |
| Users only invoking CEO + weekly review | Merge operational capabilities into fewer skills |
| Users re-stating context already in MEMORY.md | Debug whether MEMORY.md is influencing outputs |
| Communication backlog >10 unread | Implement expiry or consolidation |

### Competitive Monitoring (Bi-Weekly)

- Paperclip release notes and GitHub activity
- Notion AI agent features and pricing
- Claude-skills community repos for business-focused collections
- Claude Code rate limit policy changes
- New entrants in "AI business operating system" space

### Quarterly Strategic Review (Day 90)

1. Is the compounding knowledge thesis validated?
2. Multi-department system or gravitating to 1-2 skills?
3. Does cross-department communication deliver measurable value?
4. Is the CEO periodic-audit model voluntarily adopted?
5. Should we invest in the consultant/agency secondary market?
6. Do we need to pivot framing?

---

*This validation plan treats the v2 architecture as testable hypotheses. The sequence runs cheapest tests first. The most expensive test (4-week accumulated quality comparison) runs only after setup and retention signals are positive.*

---

*Cross-references: [PRD.md](./PRD.md) | [User Journeys](./user-journeys.md) | [Requirements](./requirements.md) | [Architecture Sketch](./architecture-sketch.md) | [Risks & Priorities](./risks-and-priorities.md)*
