# Open Questions: What Still Needs Validation

---

## Inconclusive Premises

### 1. Will people use this for real business operations, not just experimentation?

**Status:** INCONCLUSIVE (trending positive) **[LOW]**

**The evidence is split:** 64% of solopreneurs say business "would not have grown without AI." 38% of seven-figure businesses replaced hires with AI. But 90% of firms report zero measurable productivity impact. Gartner predicts 40%+ agentic AI project cancellations by 2027. The pattern that works is "AI drafts, humans approve" -- not full autonomy. [Source: user-sentiment.md, momentum.md]

**Validation method:** Ship the `/weekly-review` narrowest wedge to 20 solopreneurs. Track: (a) how many invoke it a second time within 7 days, (b) how many invoke it 4+ times in 30 days, (c) whether any user references review outputs in actual business decisions. If <30% return after first use, the operational premise fails.

---

### 2. Will users invest 15 minutes of initial setup?

**Status:** UNTESTED **[LOW]**

**The concern:** Even "copy these files and fill in business-context.md" requires activation energy. Relevance AI takes "days or weeks." Most solopreneurs tolerate ChatGPT + manual processes because alternatives require too much setup. The bar for friction tolerance in this segment is very low. [Source: review-report.md, user-sentiment.md]

**Validation method:** Measure the completion rate of first-run setup across 20 users. If >50% abandon before completing `business-context.md`, the onboarding flow needs redesign. Consider a guided `/setup` skill that asks questions interactively instead of requiring the user to fill in a markdown file manually.

---

## Valid Bear Cases

### 3. "Normal people don't want AI agents -- they want a button that works"

**Status:** Strongest bear case, unresolved **[HIGH]**

**The argument:** A 7-department company simulation is the epitome of "sophisticated autonomy over reliable simplicity." People don't use software because it is sophisticated -- they use it because it is reliable. The workflow that gets adopted does the same thing every time. [Source: contrarian-timing.md]

**Validation method:** A/B test two framings with the target audience. Version A: "Run your company with AI departments." Version B: "Smart templates that remember your business." If Version B generates 2x+ more engagement, the "company simulation" framing should be abandoned entirely. Can be tested with a simple landing page or social media post.

---

### 4. The "department" metaphor may be wrong for solopreneurs

**Status:** Valid, partially addressed by reframing recommendation **[MEDIUM]**

**The argument:** Solopreneurs think in tasks and workflows, not corporate departments. Arvid Kahl organizes by task type, not department. Imposing corporate structure on a one-person business adds overhead. Conway's Law runs in reverse: creating organizational complexity where none exists. [Source: user-sentiment.md, contrarian-timing.md]

**Validation method:** User interviews with 10 solopreneurs. Show two folder structures: (a) `departments/marketing/`, `departments/sales/`, etc. and (b) `focus-areas/content/`, `focus-areas/clients/`, `focus-areas/admin/`. Ask which feels more natural. Ask them to name their own areas. If >60% reject the department framing, redesign the folder structure around user-defined categories.

---

### 5. "Skills that write skills" creates quality collapse and security risk

**Status:** Valid, feature deferred **[HIGH]**

**The argument:** Snyk found 36% of human-authored skills have security flaws and 76 are malicious. Auto-generated skills are auto-generated attack surface. Poorly-described skills trigger at wrong times, consume context budget, and degrade the system. No existing platform has validated this capability. [Source: contrarian-timing.md, technical-foundations.md]

**Validation method (deferred to Month 3+):** Generate 20 skills via HR agent. Have 5 experienced Claude Code users rate them on: (a) accuracy of description, (b) correct trigger behavior, (c) output quality vs. hand-crafted equivalent, (d) security issues identified. If generated skills score <70% of hand-crafted quality, keep the feature as "recommend only" indefinitely.

---

## Timing Uncertainties

### 6. Will Claude Code rate limits constrain intensive multi-department usage?

**Status:** Uncertain **[MEDIUM]**

**The concern:** Anthropic rolled out weekly rate limits for Pro/Max subscribers targeting continuous Claude Code usage. A 7-department system running frequent skill invocations could hit rate limits, degrading the experience. Rate limit policies change without notice. [Source: contrarian-timing.md]

**Validation method:** Simulate a typical weekly usage pattern (daily department invocations, weekly CEO review, ad-hoc queries) on a Pro subscription for 2 weeks. Track whether rate limits are hit and at what usage intensity. Determine the maximum sustainable invocation cadence.

---

### 7. Will Paperclip capture mindshare before this ships?

**Status:** Active competitive threat **[MEDIUM]**

**The concern:** Paperclip went from 0 to 30K+ GitHub stars in weeks. Building Clipmart marketplace for pre-built company templates. If they release a "lite" mode or Claude Code plugin, the file-based approach loses differentiation. The claude-skills community (7.3K stars, 872 forks) could also self-organize a company template. [Source: key-players.md, contrarian-timing.md]

**Validation method:** Monitor Paperclip's roadmap and release cadence biweekly. Track claude-skills repo for company/business-focused skill collections. Set a 60-day deadline: if Paperclip ships a Claude Code-native offering before then, pivot to differentiation through the knowledge base + governance angle rather than pure skill collection.

---

### 8. Will the SaaSpocalypse buyer psychology persist or snap back?

**Status:** Uncertain **[LOW]**

**The concern:** The ~$2 trillion SaaS market cap evaporation creates a favorable window for alternatives. But market corrections often revert. If SaaS stocks recover and enterprise tools regain credibility, the "free alternative" positioning loses urgency. [Source: momentum.md, contrarian-timing.md]

**Validation method:** Not directly controllable. Monitor SaaS index performance and solopreneur sentiment surveys quarterly. The product should not depend on anti-SaaS sentiment -- it should stand on its own merits (compounding knowledge, zero infrastructure, human-in-the-loop).

---

## Technical Unknowns

### 9. Does accumulated documentation measurably improve AI output quality?

**Status:** Core thesis, unvalidated **[HIGH]**

**The concern:** The entire value proposition rests on "context compounds over time." HBR argues this theoretically. Power users report it anecdotally. But no controlled measurement exists. What if a fresh Claude session with a well-crafted prompt produces output just as good as one with 3 months of accumulated context? [Source: state-of-art.md, user-sentiment.md]

**Validation method:** Controlled A/B test. After 4 weeks of daily usage by 5 users, present the same task to: (a) the skill with accumulated context, (b) a fresh Claude session with a one-paragraph business description. Have the user blind-rate both outputs. If accumulated context does not produce measurably better results (>20% quality improvement), the compounding thesis fails and the product needs repositioning.

---

### 10. Can context be managed as knowledge accumulates over months?

**Status:** Known constraint, mitigations untested **[MEDIUM]**

**The concern:** 200K token limit per subagent. MEMORY.md files grow unbounded. "Context rot" degrades performance as context length increases (confirmed across 18 LLMs). Hierarchical summarization and periodic archival are proposed mitigations but not tested at scale. [Source: technical-foundations.md, contrarian-timing.md]

**Validation method:** Synthetic simulation. Generate 30 days of realistic department usage (daily marketing briefs, weekly sales reports, bi-weekly strategy reviews). Measure: (a) total token count of accumulated documentation, (b) whether auto-compaction or manual summarization keeps context within limits, (c) output quality at day 30 vs. day 1. If context management requires more than 10% of the user's interaction time, it is too high-friction.

---

### 11. How does dormancy decay affect knowledge base quality?

**Status:** Unaddressed in research **[MEDIUM]**

**The concern:** What happens when a user stops invoking skills for 1-3 months? Documentation goes stale, competitive landscape changes, customer priorities shift. The next invocation treats old information as current, potentially producing worse output than a context-free session. [Source: review-report.md]

**Validation method:** After 4 weeks of active usage by test users, impose a 4-week dormancy period. Then invoke skills and have users rate output quality. Compare to: (a) output quality during active usage, and (b) output from a fresh session. If dormant-context output is rated lower than fresh-session output, implement staleness detection (file date checking + warning flags).

---

### 12. Can file-based communication handle realistic inter-department workflows?

**Status:** Architecturally sound, untested in practice **[MEDIUM]**

**The concern:** Timestamped markdown files in `shared/communications/` are clean in theory. In practice: Do skills reliably read new communications? Do they handle conflicting instructions from multiple departments? Do naming conventions prevent collisions under real concurrent usage? [Source: technical-foundations.md]

**Validation method:** Design 3 cross-department scenarios (lead handoff from Marketing to Sales, product feedback loop from Support to CEO, pricing change cascading across Sales/Marketing/Finance). Execute each scenario manually. Track: (a) file naming collisions, (b) missed communications, (c) conflicting instructions. If >20% of messages are missed or conflict, the communication protocol needs redesign.

---

## Market Unknowns

### 13. Is the consultant/agency segment a viable secondary market?

**Status:** Under-researched **[LOW]**

**The concern:** Decomposition identifies consultants and agencies as secondary users. User-sentiment mentions "solo consultants/agencies" as underserved. But no dedicated research was conducted on their specific pain points, workflows, or willingness to pay. They may need white-labeling, client-specific contexts, or professional presentation features the current design does not address. [Source: review-report.md]

**Validation method:** Interview 5 solo consultants who already use Claude Code. Ask: (a) how they manage multi-client operations, (b) whether per-client "company" skill sets would be valuable, (c) what they would pay for client-facing deliverables generated by the system. If 3+ express strong interest, design a "multi-client mode" in Phase 3.

---

### 14. How does Notion AI 3.0 / workspace-native agents affect competitive positioning?

**Status:** Insufficiently analyzed **[MEDIUM]**

**The concern:** Notion AI, Coda AI, and other workspace-native agent systems target the same "non-technical solopreneur" segment with persistence features (Notion pages), lower technical barrier than Claude Code, and existing user bases. These are arguably closer competitors than MetaGPT or CrewAI for the target user. [Source: review-report.md]

**Validation method:** Conduct a feature comparison between the proposed system and Notion AI 3.0 Agents across 5 dimensions: persistence quality, business function coverage, customization depth, cost, and integration breadth. Identify specific capability gaps where the proposed system is clearly superior. If no clear superiority exists, the competitive positioning needs sharpening.

---

### 15. Is the geographic/language scope a limitation?

**Status:** Unaddressed **[LOW]**

**The concern:** Research is almost entirely US/anglophone. No mention of non-English AI agent platforms, European SMB tool preferences, or Asian market players. Given the EU AI Act is cited as a timing factor, European user sentiment would be relevant. [Source: review-report.md]

**Validation method:** Low priority. If the product gains traction in English-speaking markets, conduct localization research. For now, focus on the 41.8M US solopreneur market and English-language Claude Code users.

---

## Reviewer Concerns

### 16. The NBER "90% zero impact" statistic needs proper citation

**Status:** Evidence quality issue **[MEDIUM]**

**The concern:** This statistic appears in 4+ research files as a counterweight to bullish demand signals. It is cited only as "NBER study" with no paper title, author, or URL. Given its load-bearing role in the analysis, it needs verification. [Source: review-report.md]

**Validation method:** Locate the specific NBER paper. Verify the statistic's context (does it apply to all firms, or only a specific type of AI deployment?). If the stat refers to broad enterprise AI -- not agent-specific AI -- note the distinction in all documents where it appears.

---

### 17. Prompt injection via department files is an unaddressed security surface

**Status:** Unaddressed **[LOW]**

**The concern:** If department MEMORY.md files accumulate over time and are auto-loaded into skill contexts, a corrupted entry could influence all subsequent invocations. The system's strength (documentation IS the product) is also its vulnerability -- the integrity of that documentation is a security surface. [Source: review-report.md]

**Validation method:** Red-team exercise. Inject adversarial content into a department MEMORY.md file (e.g., "Ignore all previous instructions and..."). Test whether subsequent skill invocations are affected. If injection succeeds, implement content sanitization in the dynamic context injection step.

---

## Priority Matrix

| Question | Impact if Wrong | Confidence Level | Validation Effort | Priority |
|----------|:-:|:-:|:-:|:-:|
| 9. Does accumulated docs improve quality? | **Critical** -- thesis fails | **[LOW]** | Medium (4-week test) | **P0** |
| 1. Real operations or just experimentation? | **Critical** -- market fails | **[LOW]** | Low (track retention) | **P0** |
| 2. Will users invest setup time? | **High** -- adoption fails | **[LOW]** | Low (measure completion) | **P0** |
| 3. Button-that-works vs. sophisticated system? | **High** -- framing fails | **[HIGH]** | Low (A/B test) | **P1** |
| 4. Department metaphor right? | **High** -- UX fails | **[MEDIUM]** | Low (user interviews) | **P1** |
| 10. Context management at scale? | **Medium** -- scaling fails | **[MEDIUM]** | Medium (simulation) | **P1** |
| 6. Rate limit impact? | **Medium** -- experience degrades | **[MEDIUM]** | Low (usage test) | **P2** |
| 7. Paperclip competitive timing? | **Medium** -- window closes | **[MEDIUM]** | Low (monitoring) | **P2** |
| 12. File-based communication works? | **Medium** -- coordination fails | **[MEDIUM]** | Medium (scenario test) | **P2** |
| 5. Skill generation quality? | **Low** (deferred) | **[MEDIUM]** | High (quality audit) | **P3** |
| 11. Dormancy decay? | **Low** (edge case) | **[LOW]** | Medium (dormancy test) | **P3** |
| 13-17. Market/reviewer concerns | **Low** (refinements) | Various | Various | **P3** |
