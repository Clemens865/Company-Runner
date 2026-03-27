# Executive Summary: Company Simulation Skill System

**VERDICT: BUILD**
The infrastructure is ready, demand is proven by paying customers of inferior products, and the approach (pure skill files + folders) has near-zero downside risk -- ship the narrowest wedge this week, expand progressively.

---

## The Idea

Build a system of Claude Code skills that simulates and runs a company. Each business function (CEO, RevOps, HR, Marketing, Sales, Service, Support) is represented by a dedicated skill with its own persistent documentation folder. The CEO skill provides strategic oversight across all departments. HR can identify capability gaps and generate new skills. The entire system runs inside Claude Code with zero additional infrastructure -- just markdown files. **[HIGH]**

---

## Eureka Moments

1. **"The company simulation is not a product to build -- it is a set of skills to write."** Every competitor (MetaGPT, Sintra, Paperclip) builds a platform. Claude Code already has all the primitives. The "product" is a well-designed collection of SKILL.md files with a shared documentation architecture. No framework needed. [Source: state-of-art.md]

2. **"The CEO skill should be a periodic auditor, not a real-time coordinator."** Real CEOs set strategy and review outcomes. They don't route every message. This resolves both the hierarchy bottleneck problem and Claude Code's single-level delegation constraint. [Source: state-of-art.md]

3. **"Documentation IS the product, not a side effect."** Every successful power user (Arvid Kahl, Francesca Tabor, HN practitioners) independently built persistent markdown documentation organized by business function. The agents are the means; the accumulated, compounding business knowledge is the end. [Source: user-sentiment.md, state-of-art.md]

4. **"The franchise manual is the real product category."** Franchise operations manuals have a 90% success rate vs. 60% for independent businesses. This system is structurally closer to an AI-powered franchise kit than to a multi-agent system -- reframe accordingly. [Source: contrarian-timing.md]

---

## Key Findings

- **People are paying $50-100/month for inferior solutions.** Sintra has 40K customers at $52-97/month despite independent quality ratings of "2/10." Lindy has growing users despite 73% one-star Trustpilot reviews. The market is real and underserved. **[HIGH]** [Source: user-sentiment.md]

- **Power users already build this manually.** Arvid Kahl built a `freelance-system/` folder with Goals.md, Dashboard.md, Log.md. Francesca Tabor built hierarchical per-department .code.md architectures. HN users run 6-13 specialized agents coordinated via email. **[HIGH]** [Source: user-sentiment.md]

- **Persistent documentation compounds value measurably.** Customer intelligence research shows 60-70% cost-per-insight reduction over 3 years. HBR (Feb 2026): "When every company can use the same AI models, context becomes a competitive advantage." **[HIGH]** [Source: state-of-art.md, user-sentiment.md]

- **The "department" metaphor needs reframing.** Solopreneurs think in tasks and workflows, not corporate departments. "Your AI marketing specialist" works; "Marketing Department" feels bureaucratic. **[MEDIUM]** [Source: user-sentiment.md, contrarian-timing.md]

- **Auto-generated skills (HR creating skills) should be deferred.** 36% of human-authored skills have security flaws per Snyk. Auto-generation is technically feasible but quality-unvalidated. Ship with human-authored skills; let HR *recommend* new skills, not auto-generate them. **[HIGH]** [Source: contrarian-timing.md]

- **Agent reliability compounds errors in chained workflows.** 85% accuracy per step = 20% success at 10 steps. Never build autonomous cross-department chains. Always require human approval between steps. **[HIGH]** [Source: momentum.md, contrarian-timing.md]

- **The SaaSpocalypse creates a distribution window.** ~$2 trillion in software market cap evaporated Feb 2026. Solopreneurs are actively seeking alternatives to expensive SaaS. A free, file-based alternative arrives at peak receptivity. **[MEDIUM]** [Source: momentum.md]

---

## Premise Scorecard

| # | Premise | Verdict | Confidence |
|---|---------|---------|------------|
| 1 | Solopreneurs need departmentalized AI, not general-purpose AI | **PARTIALLY CONFIRMED** -- needs reframing to "business functions" | **[MEDIUM]** |
| 2 | Claude Code's skill system supports inter-skill communication | **CONFIRMED** -- via shared filesystem, CLAUDE.md, subagents | **[HIGH]** |
| 3 | Persistent folder-based docs create compounding value | **STRONGLY CONFIRMED** -- independently validated by multiple power users | **[HIGH]** |
| 4 | Hierarchical CEO-department model is the right coordination | **CHALLENGED** -- hybrid with CEO as periodic auditor is better | **[HIGH]** |
| 5 | HR can generate new skills dynamically | **DEFER** -- technically feasible but quality-unvalidated, security risk | **[MEDIUM]** |
| 6 | People will use this for real operations, not just simulation | **INCONCLUSIVE** -- trending positive but 90% of firms report zero AI impact | **[LOW]** |

---

## Demand Reality Assessment

**MODERATE-TO-STRONG.** People are paying real money for inferior solutions ($12M ARR at Sintra), building elaborate workarounds, and getting genuinely angry when tools fail. But 90% of solopreneurs still tolerate ChatGPT + manual processes. The switching cost is convincing them that 15 minutes of setup pays off. The proposed system's zero-cost, zero-infrastructure approach is its strongest adoption lever. **[MEDIUM]**

---

## Recommended Direction

**Build the Compounding Knowledge Base (Direction 4) first, entered through the Narrowest Wedge, with department skills layered on as curators.** This is the progressive build path:

1. **This week:** Ship `/weekly-review` -- one skill, one context file, instant value
2. **Weeks 2-3:** Expand into structured `business-brain/` knowledge base with 2-3 curator skills
3. **Weeks 4-6:** Layer department-style skills as knowledge base curators
4. **Weeks 7-8:** Add CEO audit skill and simulation capabilities
5. **Month 3+:** Introduce diagnostic engine for new user onboarding

**Rationale:** Three independent lines of evidence converge on documentation-as-product (Kahl, HBR, Interloom's $16.5M raise). The knowledge base approach works even if multi-agent coordination proves unreliable. Each stage validates before investing in the next. **[HIGH]**

---

## The Narrowest Wedge

A single `/weekly-review` skill that reads `business-context.md`, produces a structured weekly review (what worked, what didn't, priorities, risks, one strategic question), and appends it to `reviews/YYYY-MM-DD.md`. On subsequent runs, it reads all past reviews to identify patterns and track progress. This is an "AI Chief of Staff" delivering what a $150/hour executive coach provides. Ship in 1-2 days. **[HIGH]**

---

## Top 3 Risks

1. **The "department" metaphor fights the user.** Solopreneurs don't think in org charts. If the folder structure, naming conventions, and CEO oversight feel like corporate overhead, adoption dies. Must reframe to "business functions" or "specialist teams." **[HIGH]** [Source: user-sentiment.md, contrarian-timing.md]

2. **Context window pressure kills compounding value.** After months of use, MEMORY.md files will exceed loadable context (200K tokens). Context rot degrades performance. Requires hierarchical summarization and periodic archival from day one. **[MEDIUM]** [Source: technical-foundations.md, contrarian-timing.md]

3. **Paperclip captures mindshare first.** 30K+ GitHub stars in 3 weeks with org charts, budgets, and governance. If they ship a "lite" mode or Claude Code plugin, the file-based approach loses its differentiation. Ship within 60 days or the window narrows. **[MEDIUM]** [Source: key-players.md, contrarian-timing.md]

---

## Top 3 Opportunities

1. **Zero-infrastructure distribution.** Every competitor requires a server, Python runtime, or standalone subscription. This is just markdown files you copy into your project. Zero cost beyond existing Claude Code subscription. Zero new tools. Zero setup complexity. This eliminates the #1 adoption barrier. **[HIGH]** [Source: state-of-art.md]

2. **Context compounding as moat.** After 3 months of use, the system knows your brand voice, customer history, strategic priorities, and operational patterns. No fresh ChatGPT session can replicate this. Switching cost is enormous. This is the "context flywheel" HBR identified as the next competitive advantage. **[HIGH]** [Source: state-of-art.md, gap-analysis.md]

3. **Governance-by-default for SMBs.** Every department decision is a dated markdown file in a git-trackable folder. Every CEO review is recorded. No other SMB-targeted solution offers AI governance for free. With EU AI Act enforcement hitting August 2026, this becomes increasingly valuable. **[MEDIUM]** [Source: contrarian-timing.md, key-players.md]

---

## Timing Assessment

**GO -- the window is open but narrowing.** **[HIGH]**

The infrastructure layer (Claude Code skills, MCP with 10,000+ servers, Agent Skills standard across 30+ tools) matured in late 2025. Buyer psychology is favorable (SaaSpocalypse, SaaS fatigue). Power users are already building manual versions. The specific gap (organized, persistent AI business operations inside an existing tool) is documented and unfilled.

But: ship a minimal version within 60 days. Paperclip's marketplace (Clipmart) will offer pre-built company templates. Enterprise platforms will build "small business" tiers. The lightweight approach is a timing advantage, not a permanent moat.

---

## What to Validate Before Building

1. **Do 5 solopreneurs use `/weekly-review` for 2 weeks and return voluntarily?** If not, the compounding value thesis fails. Validation method: ship the narrowest wedge, track retention.

2. **Does accumulated documentation measurably improve AI output quality?** Compare output quality from a skill with 4 weeks of context vs. a fresh Claude session. Validation method: blind A/B test with solopreneurs rating outputs.

3. **Will users invest 15 minutes of initial setup (filling in business-context.md)?** If the activation barrier is too high, even "just copy these files" won't work. Validation method: track completion rate of first-run setup.

4. **Does the "business function" framing resonate better than "department"?** Test language ("your AI marketing specialist" vs. "Marketing Department") with target users. Validation method: landing page A/B test or user interviews.

5. **Can context be managed as knowledge accumulates?** After 4 weeks of daily use, do MEMORY.md files stay within loadable context limits? Does hierarchical summarization preserve quality? Validation method: synthetic usage simulation over 30 days.
