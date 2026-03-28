# User Journeys: Company Runner v2

*Supporting document for [PRD.md](./PRD.md)*
*Generated: 2026-03-28*

---

## Architectural Context

In v1, all skills share a single `business-brain/` folder and are invoked directly by the user. In v2, each business function is a Claude Code skill with **its own workspace folder** (e.g., `company-runner/marketing/`, `company-runner/finance/`). Skills are aware of each other and can request work from other skills through a shared communication protocol. The user remains the orchestrator -- they invoke skills, approve cross-skill requests, and steer strategy.

**Key v2 properties:**
- Each skill creates its own workspace on first run (self-bootstrapping)
- Skills can invoke each other (CEO requests Finance report, Sales asks Marketing for collateral)
- Cross-functional communication via a shared protocol in `company-runner/requests/`
- All skills deploy to `.claude/commands/`
- The user is the solopreneur who orchestrates by invoking skills

---

## Scenario 1: First Setup and First Department

**The onboarding experience. Everything gates on this.**

### Trigger

User discovers Company Runner (GitHub, recommendation, blog post). They clone or copy the skill files into `.claude/commands/`. They open their project in Claude Code and want to get started.

### Current State (Without Company Runner)

- Business knowledge lives in the user's head, scattered across Notion pages, Google Docs, spreadsheets, and email threads
- Every AI interaction starts from zero -- no memory of brand voice, client history, revenue numbers, or strategic priorities
- The user has no structured way to organize business operations -- they react to whatever feels most urgent
- Setting up a "business operating system" means building a Notion template or buying a $50/month SaaS tool that never sticks

### Desired State (Step by Step)

1. **User invokes any Company Runner skill** (e.g., `/marketing-curator` or `/company-setup`). The system detects no `company-runner/` workspace exists.

2. **Automatic bootstrap prompt.** Instead of blocking, the skill says: "I don't see a Company Runner workspace yet. Let me set you up -- takes about 10 minutes. I'll ask a few questions about your business, then we'll get straight to work."

3. **Conversational setup (8 questions).** Business name, offering, audience, revenue range, primary channel, biggest challenge, tools, brand voice. Answers are collected conversationally, not as a form.

4. **System creates the shared foundation:**
   ```
   company-runner/
   ├── context/
   │   └── business-context.md      (generated from answers)
   ├── registry.md                  (department manifest)
   └── requests/                    (inter-department communication)
   ```

5. **System asks: "Which area do you want to start with?"** Based on their stated challenges, it suggests 1-2 functions. Example: "You mentioned lead generation is your biggest challenge -- want to start with Marketing or Sales?"

6. **User picks one function (e.g., Marketing).** The system invokes `/marketing-curator`, which **self-bootstraps its own workspace:**
   ```
   company-runner/
   ├── context/         (already exists)
   ├── registry.md      (already exists)
   ├── requests/        (already exists)
   └── marketing/       (just created by /marketing-curator)
       ├── MEMORY.md
       ├── sessions/
       └── outputs/
   ```

7. **The first real work session begins immediately.** Marketing skill reads `context/business-context.md`, asks 2-3 clarifying questions about marketing goals, and produces a first deliverable -- a content strategy draft, a batch of post ideas, or a campaign outline.

8. **Session results are saved** to `company-runner/marketing/` and a summary is written to `marketing/_summary.md`. The skill suggests: "Your marketing workspace is set up. Next time you run `/marketing-curator`, I'll build on what we did today. When you're ready, try `/weekly-review` to capture your full week."

### Magic Moment

Step 7: The user asks for a content strategy and the output references their brand voice, target audience, and primary channel from the setup conversation -- without the user repeating any of it. The realization: "It already knows my business."

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | User skips setup and jumps straight to `/marketing-curator` | Skill detects missing `context/business-context.md`. Runs abbreviated 5-question inline setup, creates `context/` and `marketing/` workspaces, then proceeds. Never blocks the user. |
| 2 | User already has a v1 `business-brain/` folder | System detects legacy structure. Offers migration: "I found an existing Company Runner v1 knowledge base. Want me to migrate it to the new workspace format? Your data will be preserved." |
| 3 | User wants to set up multiple departments at once | System discourages overloading: "Let's start with one and get value from it first. You can add more anytime -- each function sets itself up on first use." |
| 4 | User gives one-word answers to all setup questions | System produces a thin but functional `business-context.md`. Notes: "Your business context is sparse -- that's fine for now. The more you use the system, the richer it gets." |
| 5 | Workspace folder already exists but is empty or corrupted | System checks for required files. If `business-context.md` is missing or empty, re-runs setup. If individual skill folders are empty, lets each skill re-bootstrap on next invocation. |

---

## Scenario 2: Single Department Deep Work

**The daily workhorse. User invokes one skill for focused, productive work.**

### Trigger

User has a specific task: "I need to draft LinkedIn posts for next week," or "Update my sales pipeline," or "Track this month's expenses." They invoke the relevant skill.

### Current State (Without Company Runner)

- User opens ChatGPT or Claude and pastes in context manually every time
- Every session starts from scratch -- no memory of what worked before
- Output quality is inconsistent because the context provided varies session to session
- Nothing is saved in a structured way -- good outputs get lost in chat history

### Desired State (Step by Step)

1. **User invokes `/marketing-curator "Draft 5 LinkedIn posts for next week"`.** The skill activates.

2. **Skill reads its own workspace** following a strict loading order:
   - `company-runner/context/business-context.md` -- brand voice, audience, channel
   - `company-runner/marketing/MEMORY.md` -- accumulated knowledge and context
   - `company-runner/marketing/_summary.md` -- quick orientation on current state
   - `company-runner/marketing/sessions/` -- recent session entries
   - `company-runner/requests/` -- any pending messages addressed to marketing

3. **Skill acknowledges accumulated context.** "I see your Q2 strategy focuses on thought leadership around [topic]. Your last 3 posts about [subject] performed well. I'll draft 5 posts that build on that momentum."

4. **Skill asks 1-2 clarifying questions** (skippable): "Any specific themes or events to tie into this week?"

5. **Skill produces the deliverable.** Five LinkedIn posts, each with a hook, body, CTA, and suggested hashtags. Posts reference the user's actual business, recent wins, and strategic themes -- not generic filler.

6. **User reviews, edits, approves.** They might say "Love 1, 3, and 5. Rewrite 2 with a stronger hook. Drop 4."

7. **Skill updates its workspace:**
   - Appends to `marketing/MEMORY.md` with new insights and decisions
   - Updates `marketing/_summary.md` with current state
   - Creates session log in `marketing/sessions/YYYY-MM-DD-summary.md`

8. **Skill checks for cross-function implications.** If the posts mention a new service or a client win, the skill suggests: "Post 3 mentions your new consulting package -- should I note this for Sales so they know it's being promoted?"

### Magic Moment

Step 3: The skill references specific prior content performance and strategic decisions without the user mentioning them. The output quality is noticeably better than a cold-start AI session.

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | Skill workspace does not exist yet | Skill self-bootstraps: creates workspace, reads `business-context.md` for initial context, proceeds. Notes: "This is our first marketing session -- output will get sharper as we build history." |
| 2 | Pending communication from another skill | Skill acknowledges it: "Heads up -- Sales flagged that a new prospect asked about your webinar series. You might want to factor that into this week's content." |
| 3 | MEMORY.md has grown very large (3,000+ words) | Skill offers to archive older sections, keeps recent context active. Summarization preserves patterns and key decisions. |
| 4 | User wants to override their brand voice for this session | Skill applies the override for this session only. Logs it. Does NOT modify `business-context.md`. |
| 5 | Cross-function summary data is stale (14+ days old) | Skill flags it: "Note: Sales data is from 3 weeks ago -- pipeline info may not be current. Consider running `/sales-tracker` to refresh." |

---

## Scenario 3: Cross-Department Request

**One skill triggers awareness of another. The system starts acting like an organization.**

### Trigger

Two common patterns:
- **Top-down:** User runs `/ceo-audit`, which identifies a cross-function gap and suggests a specific skill to address it.
- **Lateral:** User runs `/sales-tracker` and the skill detects that a prospect needs marketing collateral that does not exist yet.

### Current State (Without Company Runner)

- The user is the sole integration layer between all business functions
- Cross-functional insights happen by accident or not at all
- When the user does connect the dots, they have to context-switch tools entirely
- No system remembers or surfaces these connections

### Desired State (Step by Step)

**Example: Sales asks Marketing for prospect-specific collateral**

1. **User invokes `/sales-tracker` to update pipeline.** They add a new prospect: "Acme Corp, interested in our consulting retainer, decision by April 15."

2. **Sales skill processes the update,** saves to its workspace, and detects an opportunity: this prospect's industry is one where the user has no case studies or targeted content.

3. **Sales skill surfaces the cross-function need:** "Acme Corp is in healthcare -- I don't see any healthcare-focused content in Marketing's summary. Want me to flag this for your next marketing session?"

4. **User approves.** Sales skill writes a request file:
   ```
   company-runner/requests/REQ-20260327-001.md
   ```
   Contents:
   ```markdown
   # Request: REQ-20260327-001

   | Field    | Value                                              |
   |----------|----------------------------------------------------|
   | FROM     | sales                                              |
   | TO       | marketing                                          |
   | DATE     | 2026-03-27                                         |
   | TYPE     | action-request                                     |
   | PRIORITY | high                                               |
   | STATUS   | pending                                            |

   ## Request
   Healthcare prospect needs targeted content before April 15.

   ## Context
   Acme Corp prospect, consulting retainer, decision by April 15.
   No existing healthcare content found in marketing workspace.
   ```

5. **User continues their sales work.** The request sits in `requests/` until marketing is invoked.

6. **Later, user invokes `/marketing-curator`.** The marketing skill checks `requests/`. It finds the pending message from Sales.

7. **Marketing skill surfaces the request immediately:** "Sales flagged that you have a healthcare prospect (Acme Corp) needing targeted content by April 15. Want to tackle that first, or stick with your planned content?"

8. **User decides.** If yes, Marketing drafts healthcare-focused content. If not now, the request stays pending and is surfaced again next session.

9. **When Marketing completes the request,** it updates the request file status to `completed` and writes the response.

10. **Next time Sales is invoked,** it picks up the response: "Marketing created the healthcare content you requested."

### Magic Moment

Step 7: The user opens Marketing and it already knows about the Sales need without the user repeating it. The system connected the dots across business functions automatically.

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | User never invokes the target skill | Communications persist. The weekly review scans for stale pending items and surfaces them. |
| 2 | Target skill's workspace does not exist yet | Communication is still written. When the user eventually invokes that skill, it bootstraps AND picks up the pending communication. |
| 3 | Contradictory communications | The receiving skill flags the contradiction and asks the user to decide. Never auto-resolves. |
| 4 | User rejects the cross-function suggestion | No communication is written. Decision is logged. The gap may still surface in the next CEO audit. |
| 5 | Communication backlog grows large (10+ pending) | Skills prioritize by recency and relevance. CEO audit consolidates and summarizes by initiative. |

---

## Scenario 4: CEO Strategic Review

**The periodic auditor. Reads everything, writes only to its own workspace, surfaces what the user missed.**

### Trigger

User wants a big-picture view. They have been heads-down in operational work for weeks. Monthly or quarterly cadence. They invoke `/ceo-audit`.

### Current State (Without Company Runner)

- The user tries to hold the entire business in their head
- Strategic review is a vague Sunday-evening worry session, not a structured process
- Cross-functional connections are invisible
- No audit trail of past strategic decisions

### Desired State (Step by Step)

1. **User invokes `/ceo-audit`.** The CEO skill activates and begins a two-pass context load.

2. **First pass -- summaries only.** CEO reads:
   - `company-runner/context/business-context.md`
   - Every `company-runner/{dept}/_summary.md` that exists
   - All files in `company-runner/requests/` (pending and completed)
   - `company-runner/ceo/` -- prior audits
   - Recent weekly reviews

3. **CEO skill assesses which functions need deeper investigation.** Based on summaries, it identifies active, stale, or empty functions; pending communications; data contradictions; declining trends.

4. **Second pass -- selective deep reads.** For flagged functions only, CEO loads full detail files. This keeps total context under 40K tokens.

5. **CEO produces a structured audit:**
   - **Executive Summary:** 3-5 bullet points
   - **Knowledge Base Health:** total files, active functions, target progress
   - **Per-Function Health Check:** each function rated Active / Stale / Empty
   - **Cross-Function Insights:** patterns spanning multiple functions (the most valuable section)
   - **Communication Audit:** pending items, stale requests, completed handoffs
   - **Trend Analysis:** comparison against prior audits
   - **Strategic Recommendations:** 3-5 prioritized actions linked to specific skills

6. **User reviews the audit.** They can drill into any section with follow-up questions.

7. **CEO saves its work** to `company-runner/ceo/outputs/audit-YYYY-MM.md` and updates its session log.

8. **CEO suggests follow-ups:** "Based on this audit, the three highest-impact actions are: (1) Run `/sales-tracker` to update your stale pipeline, (2) Run `/marketing-curator` to create content for the healthcare prospect, (3) Run `/finance-tracker` to close out the month."

### Magic Moment

Step 5, Cross-Function Insights: The CEO skill identifies a connection the user had not seen -- marketing is generating interest in a service that the delivery team is at capacity for. This insight emerges purely from reading across independent workspaces. The user realizes: "The system just did what a COO does."

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | Most function workspaces are empty | Audit degrades gracefully. Frames gaps as opportunities, never guilt. |
| 2 | Context window pressure from reading all functions | Two-pass loading. Summaries first, selective detail only for flagged areas. |
| 3 | Contradictory information across functions | Flags explicitly. Never silently resolves. |
| 4 | No prior audits exist | Runs a "baseline audit" variant: captures current state, establishes benchmarks. |
| 5 | User has not run a weekly review in weeks | CEO notes this as a finding and suggests re-establishing the cadence. |

---

## Scenario 5: Multi-Department Collaboration

**A complex task that requires multiple departments working together.**

### Trigger

User faces a business event that spans multiple functions: launching a new service, responding to a competitor move, onboarding a major client, or executing a quarterly plan.

### Current State (Without Company Runner)

- Complex cross-functional work lives entirely in the user's head
- They context-switch between tools dozens of times
- Nothing is coordinated -- marketing launches before sales is ready
- The launch either happens chaotically or gets delayed indefinitely

### Desired State (Step by Step)

**Example: Launching a new consulting package**

1. **User starts with `/ceo-audit` or any skill.** They describe the initiative: "I'm launching a new consulting package next month."

2. **The skill scopes the initiative** and produces a cross-function action plan listing what Marketing, Sales, Finance, and Service each need to do, with timelines and the skill to invoke.

3. **User works through the plan skill by skill, in any order.** Each skill reads shared context and communications from others.

4. **Each department produces its piece** and writes communications to inform related departments.

5. **Capacity constraints surface as cross-function insights.** Service reports it can only handle 2 new clients. This constraint propagates through communications.

6. **User runs `/ceo-audit` to check alignment.** The audit reads all workspaces and produces a launch readiness assessment across all functions.

7. **User adjusts the plan** based on the synthesis. Each adjustment is captured and communicated through the protocol.

### Magic Moment

Step 6: The CEO audit synthesizes input from four independent workspaces and surfaces a capacity constraint that would have been invisible if the user had worked in each function in isolation. The user sees all functions aligned on a single page.

### Edge Cases

| # | Edge Case | Handling |
|---|-----------|---------|
| 1 | User does not invoke all suggested skills | Each invoked skill works with whatever context exists. CEO audit flags gaps. |
| 2 | Skills produce conflicting recommendations | Conflicts surface through communications and CEO audit. No skill overrides another. |
| 3 | Initiative spans multiple weeks | Communications and workspace state persist. Weekly review tracks progress. |
| 4 | User abandons the initiative midway | Workspaces retain whatever was produced. CEO audit notes the stalled initiative if the user returns. |
| 5 | Too many communications create noise | Skills prioritize by recency and relevance. CEO audit consolidates by initiative. |
| 6 | A needed skill does not exist yet | The action plan still references it. On first invocation, it self-bootstraps and picks up pending communications. |

---

## Summary Matrix

| Scenario | Trigger | Magic Moment | Edge Cases | Priority |
|----------|---------|-------------|:----------:|----------|
| 1. First Setup | Download/install | First output references business context without repetition | 5 | **Day one** |
| 2. Single Department Deep Work | Specific task need | Skill references prior sessions automatically | 5 | **Day one** |
| 3. Cross-Department Request | One skill detects a need in another's domain | Target skill already knows the request | 5 | **Week 2** |
| 4. CEO Strategic Review | Monthly big-picture need | Cross-function insight user had not seen | 5 | **Week 4+** |
| 5. Multi-Department Collaboration | Complex initiative spanning functions | Four functions aligned, constraint surfaced | 6 | **Week 6+** |

**Total edge cases identified: 26**

---

## Dependency Chain

```
Scenario 1 (first setup + first department)
    |
    v
Scenario 2 (single department deep work -- daily use)
    |
    +--> Scenario 3 (cross-department request -- requires 2+ active workspaces)
    |         |
    |         v
    +--> Scenario 4 (CEO strategic review -- requires multi-function data)
              |
              v
          Scenario 5 (multi-department collaboration -- requires all of the above)
```

Scenario 1 gates everything. Scenario 2 is the daily workhorse that builds the knowledge base. Scenario 3 is where v2 proves its value over v1. Scenario 4 is the strategic payoff. Scenario 5 is the aspirational end-state.

---

## Design Principles

1. **AI drafts, human decides.** Every cross-skill request requires user approval.
2. **Self-bootstrapping.** Every skill creates its own workspace on first run.
3. **Graceful degradation.** Every skill works alone. Cross-function features enhance but are never required.
4. **Communication is asynchronous.** Skills write messages; other skills read them on next invocation.
5. **The user is the orchestrator.** Skills suggest actions; the user decides sequence, timing, and priority.
6. **Workspaces are sovereign.** Each skill reads/writes its own workspace freely but only reads other skills' summaries.
7. **Zero infrastructure.** Markdown files on disk. Git-versionable. Zero cost beyond Claude Code.

---

*Cross-references: [PRD.md](./PRD.md) | [Architecture Sketch](./architecture-sketch.md) | [Requirements](./requirements.md) | [Risks & Priorities](./risks-and-priorities.md) | [Validation Plan](./validation-plan.md)*
