# Validation Plan: Company Runner

*Supporting document for [PRD.md](./PRD.md)*

---

## Inherited From Research

### Challenged Premises

- **CEO hierarchy model (Premise 4):** Strict top-down coordination was challenged by evidence (Sun et al. 2025: hybrid is crucial; HN: "checks between agents matter more than model choice"). Refined to CEO-as-periodic-auditor with lateral communication. The auditor pattern itself is untested in practice.

### Inconclusive Premises

- **Real operations vs. simulation (Premise 6):** 64% of solopreneurs say business "would not have grown without AI," but 90% of firms report zero measurable productivity impact. The pattern that works is "AI drafts, humans approve" -- not full autonomy. Trending positive but unproven for a structured skill system.
- **HR skill generation (Premise 5):** Technically feasible but quality-unvalidated and security-risky (36% of human-authored skills have flaws per Snyk). Deferred to Month 3+. HR will recommend, not auto-generate.
- **Users will invest setup time (Premise 7):** Implicit premise identified during review. Completely untested. Even "copy these files and fill in business-context.md" requires activation energy most solopreneurs may not have.

### Demand Reality: MODERATE-TO-STRONG

People pay $50-100/month for objectively inferior solutions (Sintra: $12M ARR, 40K customers at "2/10" quality; Lindy: 73% one-star Trustpilot). Power users independently build manual versions. But the gap between "people want this" and "people will adopt a structured system" remains real.

### Bear Case Arguments

1. "Normal people don't want AI agents -- they want a button that works." Sophistication is the enemy of adoption.
2. The "department" metaphor is wrong for solopreneurs who think in tasks, not org charts.
3. 90% of firms report zero measurable AI productivity impact (NBER, citation unverified).
4. Gartner predicts 40%+ agentic AI project cancellations by 2027.
5. Accumulated context may not measurably improve AI output quality vs. a well-crafted one-shot prompt.
6. Paperclip (30K GitHub stars) could ship a "lite" mode before Company Runner launches.

---

## Critical Assumptions

| # | Assumption | Confidence | What Breaks If Wrong |
|---|-----------|:---------:|---------------------|
| A1 | Accumulated documentation measurably improves AI output quality over time | Low | The entire value proposition. Product becomes "nice file organization" with no AI advantage. |
| A2 | Users will invest 15 minutes of initial setup | Low | Activation fails. Zero users reach the first weekly review. |
| A3 | Users will return for a second weekly review within 7 days | Low | Retention fails. One-time novelty, not an operating system. |
| A4 | Solopreneurs will use this for real business decisions, not just experimentation | Low | Market fails. High trial, zero sustained adoption. |
| A5 | The "business function specialist" framing resonates better than "departments" | Medium | Users feel the system imposes corporate overhead on their one-person operation. |
| A6 | File-based inter-skill communication works reliably in practice | Medium | Coordination fails. Cross-function insights do not materialize. |
| A7 | Context can be managed as knowledge accumulates over months (200K token limit) | Medium | Performance degrades after 6-8 weeks. The inverse of the compounding promise. |
| A8 | The `/weekly-review` skill provides enough value on first use to justify setup | Medium | The narrowest wedge is not narrow enough. Users think "that's it?" and never return. |
| A9 | Claude Code rate limits will not constrain typical multi-skill usage patterns | Medium | Experience degrades unpredictably. Users blame the product, not the platform. |
| A10 | The zero-infrastructure positioning is a meaningful differentiator | High | If Paperclip ships zero-setup mode, differentiator evaporates. Must compete on knowledge compounding alone. |
| A11 | CEO-as-auditor pattern delivers cross-function insights humans miss | Medium | Highest-value scenario is a dud. Users get a summary they could have written themselves. |
| A12 | The target user ($100-300K solopreneur) already uses Claude Code | Medium | Addressable market is much smaller than the 41.8M solopreneur figure suggests. |
| A13 | Progressive skill rollout prevents overwhelm | High | Low risk if A2 and A3 hold. Cannot save a broken activation flow. |

---

## Validation Methods

### VM1: Context Compounding Quality Test

**Validates:** A1 (core thesis)

| Attribute | Detail |
|-----------|--------|
| **Method** | Controlled A/B blind evaluation after 4 weeks of usage |
| **Steps** | (1) Recruit 5 solopreneurs for 4 weeks of daily `/weekly-review` + 1 specialist skill. (2) At week 4, present identical task to: (a) skill with accumulated context, (b) fresh Claude session with one-paragraph business description. (3) Both user and independent evaluator blind-rate on relevance, specificity, actionability (1-10). |
| **Success signal** | Accumulated-context output rated 20%+ higher on at least 2 of 3 dimensions |
| **Failure signal** | No meaningful difference, or fresh session rated higher |
| **Duration** | 5 weeks (4 weeks usage + 1 week evaluation) |
| **Cost** | Time of 5 volunteer users; researcher time for evaluation |

### VM2: Setup Completion Rate

**Validates:** A2 (activation barrier)

| Attribute | Detail |
|-----------|--------|
| **Method** | Measure activation funnel with 20 target-profile users |
| **Steps** | (1) Provide 20 solopreneurs with installation instructions. (2) Track: files copied successfully, `/company-setup` completed, `business-context.md` finished, first `/weekly-review` run. (3) Qualitative feedback at each dropout point. |
| **Success signal** | 60%+ complete setup through first weekly review |
| **Failure signal** | <40% complete setup; feedback cites friction, confusion, or "not worth it" |
| **Duration** | 1 week |
| **Cost** | Recruitment effort; possible $25 incentive per user |

### VM3: Day-7 Retention Test

**Validates:** A3 (retention / habit formation)

| Attribute | Detail |
|-----------|--------|
| **Method** | Track return rate of VM2 completers |
| **Steps** | (1) Send reminder on day 6: "Your weekly review is ready to run." (2) Track who runs second `/weekly-review` within days 6-9. (3) Interview non-returners. |
| **Success signal** | 50%+ of first-review completers run a second review |
| **Failure signal** | <30% return; interviews reveal "forgot," "didn't see the point," or "too much effort" |
| **Duration** | 2 weeks (1 week after VM2) |
| **Cost** | Minimal (tracking + 5-10 minute interviews) |

### VM4: Framing A/B Test

**Validates:** A5 (mental model / metaphor)

| Attribute | Detail |
|-----------|--------|
| **Method** | Landing page or social media A/B test |
| **Steps** | (1) Two descriptions of same product. Version A: "Run your company with AI departments." Version B: "Smart business skills that remember your context and compound over time." (2) Run as Twitter/LinkedIn post pair or landing page variants. (3) Measure CTR, sign-up intent, qualitative comments. |
| **Success signal** | Both versions generate engagement; neither dramatically rejected |
| **Failure signal** | Version A generates 2x+ less engagement or active pushback ("corporate cosplay for freelancers") |
| **Duration** | 3-5 days |
| **Cost** | Near zero (organic) or $100-200 (paid ads) |

### VM5: File Communication Stress Test

**Validates:** A6 (inter-skill coordination)

| Attribute | Detail |
|-----------|--------|
| **Method** | Execute 3 cross-function scenarios manually, audit file integrity |
| **Steps** | (1) Design scenarios: lead handoff (Marketing to Sales), feedback loop (Support to CEO), pricing cascade (across Sales/Marketing/Finance). (2) Execute each, invoking skills in realistic sequence. (3) Audit: Did each skill read prior skill's files? Naming collisions? Missed messages? |
| **Success signal** | 90%+ of cross-function messages received and correctly interpreted |
| **Failure signal** | >20% of messages missed, misinterpreted, or lost to collisions |
| **Duration** | 2-3 days |
| **Cost** | Developer time only |

### VM6: Context Growth Simulation

**Validates:** A7 (scalability / context management)

| Attribute | Detail |
|-----------|--------|
| **Method** | Synthetic 30-day usage simulation |
| **Steps** | (1) Generate realistic 30 days: daily marketing briefs, weekly reviews, bi-weekly sales updates, monthly finance summary. (2) Measure token count at days 7, 14, 21, 30. (3) Test hierarchical summarization keeps each skill under 200K. (4) Compare day-30 vs. day-1 output quality on identical task. |
| **Success signal** | Tokens stay under limits; day-30 quality equal or better than day-1 |
| **Failure signal** | Context exceeds limits by day 21; or quality degrades after day 14 |
| **Duration** | 3-5 days (automated) |
| **Cost** | ~$20-50 in API costs |

### VM7: Rate Limit Impact Assessment

**Validates:** A9 (platform constraints)

| Attribute | Detail |
|-----------|--------|
| **Method** | Simulate typical weekly usage on Pro subscription for 2 weeks |
| **Steps** | (1) Define typical week: 1 weekly review + 3-4 specialist invocations + 1-2 ad-hoc queries. (2) Execute for 2 weeks on Claude Code Pro. (3) Track rate limit hits and at what intensity. |
| **Success signal** | No rate limits during typical usage; limits only at 2x+ intensity |
| **Failure signal** | Rate limits hit during normal weekly cadence |
| **Duration** | 2 weeks |
| **Cost** | Pro subscription ($20/month) |

### VM8: First Weekly Review Value Test

**Validates:** A8 (first-use value)

| Attribute | Detail |
|-----------|--------|
| **Method** | Qualitative evaluation by 10 VM2 users |
| **Steps** | (1) After first `/weekly-review`, ask: "Scale 1-10, how useful? Would you run it again? What was missing?" (2) Categorize: delighted (8-10), satisfied (5-7), disappointed (1-4). |
| **Success signal** | 60%+ rate 6+ and say they would run again |
| **Failure signal** | 50%+ rate below 5 or say "I could have done this myself faster" |
| **Duration** | Bundled with VM2 |
| **Cost** | Zero incremental |

### VM9: Target User Ecosystem Check

**Validates:** A12 (addressable market)

| Attribute | Detail |
|-----------|--------|
| **Method** | Survey and community analysis |
| **Steps** | (1) Survey 50 solopreneurs ($100-300K) via IndieHackers, solopreneur Twitter, consulting Slack groups. (2) Ask: Do you use Claude Code? Any AI coding tool? Would you use CLI-based business management? (3) Cross-reference with Claude Code community demographics. |
| **Success signal** | 20%+ already use Claude Code or express willingness to try |
| **Failure signal** | <10% use Claude Code; strong preference for GUI tools |
| **Duration** | 1 week |
| **Cost** | ~$0-50 for survey tool |

---

## Kill Criteria

| Signal | Threshold | Action |
|--------|-----------|--------|
| Setup completion rate (VM2) | < 30% complete first review | **STOP.** Redesign onboarding from scratch. Consider web-based setup wizard or single-question entry. If redesign also fails, CLI-based approach is wrong for target user. |
| Day-7 retention (VM3) | < 20% return for second review | **STOP.** Weekly review does not provide enough value to create a habit. Investigate root cause before building additional skills. |
| Context compounding quality (VM1) | Context-rich output equal to or lower than fresh-session | **PIVOT.** Core thesis invalid. Reposition as "business documentation starter kit" without compounding AI claim, or abandon. Do not build Phase 2 on a disproven foundation. |
| Target user ecosystem (VM9) | < 10% of target solopreneurs use or would try Claude Code | **PAUSE.** Market too small today. Wait for adoption to grow, build GUI wrapper, or target technical indie hackers instead. |
| Rate limit blocking (VM7) | Limits hit during normal weekly cadence | **REDESIGN.** Reduce invocation frequency, batch operations, or implement caching. If platform-structural, multi-skill architecture is non-viable on Pro. |
| Framing rejection (VM4) | "AI departments" framing generates active negative reactions from > 50% | **REBRAND.** Drop all company/department language. Reframe around "smart business templates" or "AI business journal." |
| Paperclip ships Claude Code plugin | Zero-infrastructure, skill-based business template system released | **DIFFERENTIATE OR MERGE.** Compete on execution speed and knowledge-compounding depth, or contribute to their ecosystem. |
| 30-day active rate | < 15% of activated users invoke any skill at day 30 | **STOP Phase 2.** Product is a novelty. Investigate whether a single-purpose tool (just weekly reviews) has legs. |

---

## Pre-Build Validation Sequence

| Order | Test | Week | Can Overlap With | Gate For |
|:-----:|------|:----:|-----------------|---------|
| 1 | VM9: Target user ecosystem check | 1 | VM4 | Everything -- if users are not in Claude Code, stop |
| 2 | VM4: Framing A/B test | 1 | VM9 | Naming, folder structure, marketing copy |
| 3 | VM2 + VM8: Setup completion + first review value | 2 | -- | Phase 1 ship decision |
| 4 | VM3: Day-7 retention | 3 | VM5, VM6, VM7 | Phase 2 build decision |
| 5 | VM5: File communication stress test | 3 | VM3, VM6, VM7 | Communication protocol design |
| 6 | VM6: Context growth simulation | 3-4 | VM3, VM5, VM7 | Context management architecture |
| 7 | VM7: Rate limit assessment | 3-4 | VM3, VM5, VM6 | Multi-skill architecture viability |
| 8 | VM1: Context compounding quality test | 5-9 | -- | Core thesis; Phase 2 continuation |

---

## Post-MVP Monitoring

### User Behavior to Track

| Behavior | What It Reveals |
|----------|----------------|
| Invocation frequency by skill | True value hierarchy -- which skills matter, which are forgotten |
| Invocation timing patterns | Habit formation (Sunday rhythm) vs. sporadic use |
| `business-brain/` file growth rate | Knowledge compounding in practice |
| Edit rate on AI output | Decreasing = improving quality; stable/increasing = no improvement |
| Ad-hoc vs. scheduled usage | Tool-in-the-toolbox adoption (desired) vs. weekly-only use |
| Cross-function reference frequency | Direct measure of cross-function insight value |
| Setup file manual edits | Engagement with knowledge base as an asset |

### Feedback Channels

| Channel | Method | Frequency |
|---------|--------|-----------|
| Post-review micro-survey | One question after each `/weekly-review`: "Was this useful? (yes/no/meh)" | Every review |
| Monthly user interviews | 30-minute calls with 5 active users | Monthly |
| GitHub issues and discussions | Feature requests, bug reports, community skills | Continuous |
| Churn interviews | Single email when no invocations for 14+ days: "What happened?" | On churn detection |

### Post-MVP Metrics

| Metric | Target | Frequency |
|--------|--------|-----------|
| Weekly active skill invocations per user | 3+ at day 30 | Weekly |
| Day-7 retention of weekly review | 50% | Rolling weekly |
| Activation rate | 60% of downloaders | Rolling weekly |
| Context accumulation depth | 15+ files by day 30 | Weekly per user |
| Output quality trend (edit rate) | Decreasing over 4 weeks | Weekly per user |
| Net Promoter Score | 30+ | Monthly |
| Time-to-value | < 20 minutes | Per user at activation |

### Phase 2 Decision Points

| Decision | Go Criteria | No-Go Criteria |
|----------|-------------|----------------|
| Build specialist skills beyond initial 3 | Day-30 active > 25%; users requesting new skills | Day-30 active < 15%; users not invoking existing skills weekly |
| Build CEO audit (Scenario 4) | Cross-function references in reviews; users asking for "big picture" | Users only using 1 function; no organic cross-function activity |
| Build HR recommendation feature | Users manually creating function folders; asking "what else can this do?" | Users not expanding beyond setup; low engagement |
| Invest in context management infra | Context approaching limits; users reporting slower output | Context well within limits; no quality degradation |
| Open-source community release | NPS 30+; 3+ users contributed or shared publicly | NPS < 10; no organic sharing; fundamental dissatisfaction |
| Pursue consultant/agency segment | 3+ consultants adopting independently | No consultant adoption; feature needs fundamentally different |

---

*Validation plan traced to [risks-and-priorities.md](./risks-and-priorities.md) risk mitigations, [requirements.md](./requirements.md) acceptance criteria, and [user-journeys.md](./user-journeys.md) scenario success conditions. Kill criteria designed to be honest, not optimistic.*
