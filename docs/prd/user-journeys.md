# User Journeys: Company Runner

*Supporting document for [PRD.md](./PRD.md)*

---

## Day in the Life: Before and After

**Before Company Runner.** Sarah runs a $180K consulting business. Sunday evening, she opens a blank ChatGPT window and tries to remember what happened this week -- which clients she spoke with, what content she posted, which invoices are overdue. She checks Notion for half-finished notes, scrolls through Slack DMs, opens Google Sheets for revenue numbers. Forty minutes later she has a rough plan for next week scribbled on a sticky note. Monday morning, she asks Claude to draft a LinkedIn post. It knows nothing about her brand voice, her audience, or what she posted last week. She pastes in context manually. Again.

**After Company Runner (week 5).** Sarah types `/weekly-review` in Claude Code. The system reads her `business-brain/` folder -- five weeks of accumulated context -- and produces a structured review: revenue trends, client pipeline status, content performance, and three prioritized actions for next week. She edits two items, approves it, and the review is saved as `weekly-reviews/2026-03-27.md`. Later she runs `/marketing-curator` to draft next week's LinkedIn content. It already knows her brand voice, her recent client wins, and which topics resonated last month. The draft lands 80% right on the first pass. Total Sunday planning time: 12 minutes.

---

## Critical Path

Scenario 1 (first-time setup + first weekly review) must work on day one. It is the narrowest wedge, the activation gate for all other scenarios, and the direct test of the untested Premise 7 (users will invest setup time). If this scenario fails, nothing else matters. Every design decision, error message, and default value must optimize for a user completing Scenario 1 in under 20 minutes on their first attempt.

---

## Scenario 1: First-Time Setup + First Weekly Review

**The narrowest wedge. Ship this first.**

### Trigger

User discovers Company Runner (GitHub, recommendation, blog post). Downloads or clones the skill files. Opens their project in Claude Code.

### Current State (Before)

- No `business-brain/` folder exists
- No skill files installed
- User has never run a Company Runner skill
- Business context lives in the user's head, scattered docs, and memory

### Desired State (Step by Step)

1. **User copies skill files** into `.claude/skills/` (or runs a setup script). Files appear in editor.
2. **User invokes `/company-setup`** (or the first skill they try detects missing setup and redirects).
3. **Setup skill asks 8-10 targeted questions:** business name, what you sell, who you sell to, revenue range, primary marketing channel, biggest current challenge, tools you use, brand voice (casual/professional/technical). Questions are conversational, not form-like.
4. **System generates `business-brain/business-context.md`** from answers. User reviews it. File is human-readable markdown they can edit anytime.
5. **System creates folder structure:** `business-brain/`, `weekly-reviews/`, and stub files for 2-3 business functions relevant to their answers (not all 7 functions).
6. **System suggests:** "Ready. Try `/weekly-review` to run your first review. Since this is week one, it will help you capture your current state rather than compare to last week."
7. **User runs `/weekly-review`.** Skill reads `business-context.md`, detects no prior reviews, and runs a "baseline capture" variant: What happened this week? What is your top priority? Any deadlines? Revenue this month?
8. **System produces `weekly-reviews/2026-03-27.md`** with structured sections. User reviews, edits if needed, confirms.
9. **System stores the review** and says: "Your first week is captured. Next Friday, run `/weekly-review` again and I'll compare against this baseline."

### Magic Moment

Step 8: The user reads their first weekly review and sees their own business reflected back in a structured, organized format they did not have to design. The realization: "This already knows more about my week than my Notion page does."

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | User skips setup and jumps straight to `/weekly-review` | Skill detects missing `business-context.md`, runs inline setup (abbreviated 5-question version), then proceeds. Never block the user. |
| 2 | User answers setup questions with one-word responses | System produces a thin but functional `business-context.md` and notes: "The more detail you add here over time, the better your reviews get. You can edit this file anytime." |
| 3 | User has an existing `business-brain/` folder from manual setup | Setup skill detects existing files, reads them, and adapts rather than overwriting. "I found existing business documentation. I'll use this as your starting context." |

### Requirements Traced

CS-01, CS-02, CS-03, CS-04, CS-05, CS-06, WR-01, WR-02, WR-04

---

## Scenario 2: Building the Knowledge Base (Weeks 2-4)

**The compounding thesis -- does context actually accumulate and improve output?**

### Trigger

User returns for their second weekly review (day 7). This is the most critical retention moment: 50% day-7 retention target.

### Current State (Before)

- `business-context.md` exists with initial setup data
- One weekly review saved
- 2-3 stub business function files
- System has shallow context

### Desired State (Step by Step)

1. **Week 2: User runs `/weekly-review`.** System reads last week's review, compares to this week's input. Produces a review with a "vs. last week" section. User sees trends for the first time.
2. **User runs a specialist skill for the first time** (e.g., `/marketing-curator` to plan content). Skill reads `business-context.md` for brand voice and audience, plus any marketing-specific notes. Produces output. Saves session summary to `business-brain/marketing/session-log.md`.
3. **Week 3: Weekly review now references marketing activity.** The review skill reads across business function folders and synthesizes. "You published 3 LinkedIn posts this week. The one about client onboarding got 2x your usual engagement."
4. **User starts invoking skills ad-hoc during the week** -- not just on Sundays. Each invocation adds to the knowledge base. The flywheel begins.
5. **Week 4: User runs `/weekly-review` and the output is noticeably richer.** Trends span 4 weeks. The system references specific client names, content topics, and revenue figures from prior weeks. The 15+ files target is within reach.
6. **System proactively notes:** "Your marketing documentation is growing well. You haven't captured anything about finances yet. Consider running `/finance-tracker` to start tracking revenue patterns."

### Magic Moment

Week 3, step 3: The weekly review references something the user did via a different skill two weeks ago. The user did not manually connect these dots. The system did it by reading across its own documentation. This is the compounding thesis made tangible.

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | User skips week 2 entirely, returns at week 3 | System detects the gap (no review for the missing week), acknowledges it: "No review found for the week of March 20. Let's capture where you are now and I'll compare against your March 13 baseline." No guilt, no friction. |
| 2 | Knowledge files grow large enough to approach context limits | System uses hierarchical summarization: current files are detailed, older files are summarized into `archive/` subdirectories. Skills always load the summary, only load full detail when relevant. |
| 3 | User edits `business-context.md` manually between sessions | System detects changes (file modification date) and acknowledges them: "I see you updated your business context -- you've added a new service offering. I'll incorporate this going forward." |

### Requirements Traced

WR-03, WR-05, WR-06, WR-07, WR-08, KB-01 through KB-08, DS-01, DS-02

---

## Scenario 3: Department-Specific Task -- Marketing Curator Writes Content Strategy

**Ad-hoc specialist invocation. Proves skills are tools in a toolbox, not steps in a pipeline.**

### Trigger

User has a specific need: "I need a content strategy for Q2." They invoke `/marketing-curator` with this request.

### Current State (Before)

- Business context exists (setup complete, weeks of accumulated data)
- Marketing folder may have prior session logs, or may be empty
- User has a rough idea of what they want but no structured plan

### Desired State (Step by Step)

1. **User invokes `/marketing-curator "Create Q2 content strategy"`.** Skill loads `business-context.md` (brand voice, audience, channels) and `business-brain/marketing/` folder contents (prior posts, engagement data, session history).
2. **Skill asks 3-4 clarifying questions:** Primary goal for Q2? Any launches or events planned? Which channels to prioritize? Budget constraints?
3. **Skill produces a draft content strategy** as a structured markdown document: themes by month, posting cadence, content pillars tied to business goals, specific topic ideas drawn from prior successful content.
4. **User reviews, edits, approves.** Final version saved to `business-brain/marketing/q2-content-strategy.md`.
5. **Skill updates `business-brain/marketing/session-log.md`** with a timestamped entry: what was requested, what was produced, key decisions made.
6. **Future marketing invocations reference this strategy.** When the user later asks for a specific LinkedIn post, the skill checks the Q2 strategy for alignment.

### Magic Moment

Step 3: The strategy references a topic from a LinkedIn post the user wrote in week 2 that performed well, and suggests expanding it into a series. The user did not mention this -- the system found it in its own marketing logs. Context compounding in action.

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | User invokes marketing skill with no prior marketing data | Skill works from `business-context.md` alone. Output is generic but functional. Skill notes: "This strategy is based on your business profile. As you create content and log results, future strategies will be more specific." |
| 2 | User wants to override brand voice for a specific campaign | Skill allows ad-hoc overrides without changing `business-context.md`. "For this campaign only, use a more casual tone." Override logged in session, does not pollute base context. |
| 3 | Output conflicts with a prior strategic decision in another function's files | Skill flags: "Note: Your February finance review mentioned budget tightening. You may want to reconcile this strategy with your budget constraints." |

### Requirements Traced

DS-01 through DS-03, DS-10, DS-11, DS-12

---

## Scenario 4: CEO Audit Across All Functions

**The periodic auditor pattern. Strategic review, not operational routing.**

### Trigger

User wants a big-picture view of their business. Monthly or quarterly cadence. They invoke `/ceo-audit`.

### Current State (Before)

- Multiple business functions have accumulated documentation over weeks/months
- Individual weekly reviews exist but no cross-function strategic synthesis
- User has been heads-down in operational work and has lost the forest for the trees

### Desired State (Step by Step)

1. **User invokes `/ceo-audit`.** Skill scans all `business-brain/` subdirectories and `weekly-reviews/` folder.
2. **Skill checks file modification dates for every business function.** Flags stale areas: "Finance: last updated 21 days ago. Sales: last updated 3 days ago. Marketing: last updated 8 days ago."
3. **Skill produces a structured audit document:**
   - Executive summary (3-5 bullet points: what's working, what's stuck, what needs attention)
   - Per-function health check (active/stale/empty, key metrics, recent activity)
   - Cross-function insights ("Your marketing content is driving leads, but your sales follow-up has gone quiet -- potential pipeline leak")
   - Strategic recommendations (3 prioritized actions with reasoning)
   - Quarter-over-quarter trends (if enough data exists)
4. **User reviews the audit.** Can drill into any section by asking follow-up questions. Can approve recommendations, which get saved as priorities for next period.
5. **Audit saved to `business-brain/ceo/audit-2026-03.md`.** Future audits reference prior ones for trend analysis.
6. **System suggests department-specific follow-ups:** "Based on this audit, consider running `/sales-tracker` to update your pipeline and `/finance-tracker` to close out the month."

### Magic Moment

Step 3, cross-function insight: The system identifies a connection between two business functions that the user had not seen. Marketing is generating interest, but sales follow-up dropped off three weeks ago. This is the CEO-as-auditor pattern delivering real strategic value -- not because the AI is smarter, but because it read all the documentation the user was too busy to cross-reference.

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | Most functions are empty or stale | Audit gracefully degrades: "I can only provide a meaningful audit for areas with recent activity. Currently, only Marketing and Weekly Reviews have data. Here's what I can tell you from those, plus recommendations for which areas to start documenting next." |
| 2 | Context window pressure from reading all functions | Audit skill uses hierarchical loading: reads summaries first, only loads full detail for functions flagged as needing attention. For a mature system, reads `archive/summaries/` rather than raw session logs. |
| 3 | Audit reveals contradictory information across functions | Skill flags the contradiction explicitly: "I found a potential misalignment between your marketing positioning and your actual sales pipeline. You may want to reconcile this." Never silently resolves conflicts. |

### Requirements Traced

CA-01 through CA-08, XD-01, XD-05

---

## Summary Matrix

| Scenario | Trigger | Magic Moment | Edge Cases | Priority |
|----------|---------|-------------|:----------:|----------|
| 1. First setup + review | Download/install | Structured review reflects own business | 3 | **Day one** |
| 2. Knowledge compounding | Day-7 return | Cross-skill reference in weekly review | 3 | Week 2 |
| 3. Marketing content strategy | Ad-hoc need | Strategy references prior successful content | 3 | Week 2-3 |
| 4. CEO audit | Monthly/quarterly | Cross-function insight user missed | 3 | Week 4+ |

**Total edge cases identified: 12**

---

## Dependency Chain

```
Scenario 1 (setup + first review)
    |
    v
Scenario 2 (knowledge compounding, weeks 2-4)
    |
    +--> Scenario 3 (specialist tasks, ad-hoc from week 2+)
    |
    v
Scenario 4 (CEO audit, requires multi-function data)
```

Scenario 1 gates everything. Scenario 2 is the retention mechanism. Scenarios 3 and 4 are the payoff that justifies the investment. The system delivers increasing value at each stage, but only if the user clears the activation barrier of Scenario 1.

---

*All scenario designs respect the anti-goals: no autonomous chains (human approves each output), no rigid pipelines (skills invocable ad-hoc), no infrastructure requirements (markdown files only). Traced to [requirements.md](./requirements.md) and [PRD.md](./PRD.md).*
