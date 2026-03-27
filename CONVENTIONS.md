# Company Runner — Conventions

All skills in this system follow these conventions. Reference this file when building or modifying skills.

---

## Language

- Use **"business functions"** and **"specialist"** — NEVER "departments," "VP of," or corporate hierarchy language
- Tone: trusted advisor, warm, non-corporate, honest
- NEVER guilt the user about gaps, missed priorities, or inactivity
- When acknowledging gaps, use neutral language: "It's been a few weeks — let's pick up where we left off"

## File Naming

| Type | Pattern | Example |
|------|---------|---------|
| Weekly reviews | `reviews/YYYY-MM-DD.md` | `reviews/2026-03-27.md` |
| Monthly summaries | `{function}/monthly-YYYY-MM.md` | `finance/monthly-2026-03.md` |
| CEO audits | `ceo/audit-YYYY-MM.md` | `ceo/audit-2026-03.md` |
| Communications | `communications/{from}-to-{to}-YYYY-MM-DD-HHMM.md` | `communications/marketing-to-sales-2026-03-27-1430.md` |
| Session logs | `{function}/session-log.md` | `marketing/session-log.md` |
| Function summaries | `{function}/_summary.md` | `sales/_summary.md` |
| Archive summaries | `{function}/archive/summary-YYYY-MM.md` | `marketing/archive/summary-2026-02.md` |

## Session Log Format

Every skill appends to its function's `session-log.md` after each invocation:

```markdown
## YYYY-MM-DD HH:MM — [Action Summary]

**Request:** [What the user asked for]
**Output:** [What was produced]
**Key Decisions:** [Any decisions made during this session]
**Files Changed:** [List of files created or modified]
```

## Communication Protocol

Inter-skill communication uses timestamped files in `business-brain/communications/`:

```markdown
# Inter-Function Communication

- **From:** [source function]
- **To:** [target function]
- **Date:** [YYYY-MM-DD]
- **Subject:** [one-line summary]
- **Action Requested:** [what the target function should do]
- **Context:** [relevant details]
- **Status:** pending | acknowledged | completed
```

Skills check for pending communications addressed to them on each invocation.

## Context Loading Order

Every skill loads context in this order:

1. `business-brain/context/business-context.md` — always loaded first
2. `business-brain/{own-function}/*` — the skill's own function files
3. `business-brain/{own-function}/session-log.md` — recent session history
4. `business-brain/communications/*` — any pending communications addressed to this function
5. `business-brain/*/_summary.md` — other functions' summaries (for cross-function awareness)

**Budget rule:** Keep total context load under 60% of 200K tokens (~120K). Load summaries, not full files, for other functions.

## Inline Setup Fallback

If `business-brain/context/business-context.md` doesn't exist when ANY skill is invoked:

1. Inform the user: "I don't see your business context yet. Let me ask 5 quick questions."
2. Ask abbreviated setup questions (business name, offering, customers, challenge, priority functions)
3. Create `business-brain/context/business-context.md` and basic folder structure
4. Proceed to the originally invoked skill

## Cross-Function Handoffs

- Every cross-function action requires **human approval**
- No skill auto-executes in another function's domain
- Skills suggest cross-function actions but frame them as: "You might want to run `/sales-tracker` to update the pipeline based on this"
- Never chain skills autonomously

## Staleness Detection

Skills check file modification dates:
- **< 14 days:** Current — use normally
- **14-30 days:** Stale — mention in output: "Note: this data is from [X] weeks ago"
- **> 30 days:** Dormant — warn prominently: "This hasn't been updated in over a month — treat with caution"

## Summary Files (_summary.md)

Each function skill maintains a `_summary.md` that condenses the function's current state for cross-function consumption. Format:

```markdown
# [Function] Summary

*Last updated: [date]*
*Sessions this month: [count]*

## Current State
[3-5 bullet points on what's happening in this function]

## Key Metrics
[Any tracked numbers or KPIs]

## Open Items
[Things pending action or attention]

## Recent Activity
[Last 3-5 session summaries, one line each]
```

## Archival

Files older than 4 weeks move to `{function}/archive/` with a summary:
- Original file preserved in archive
- `archive/summary-YYYY-MM.md` created with condensed version
- Active files reference archive when historical context is needed

---

*This file is referenced by all Company Runner skills. Edit it to change system-wide behavior.*
