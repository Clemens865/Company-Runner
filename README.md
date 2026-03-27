# Company Runner

An AI-powered business operating playbook that compounds institutional knowledge with every use. Built as a set of Claude Code skill files — zero cost, zero infrastructure — where each skill reads from and writes to a shared `business-brain/` folder of human-readable markdown files.

## The Idea

Solopreneurs lose business context across tools, sessions, and weeks. Company Runner fixes this by making **documentation the product, not a side effect**. Every skill invocation reads accumulated context, produces better output because of that context, and writes new context that improves future invocations.

After three months of use, the system knows your brand voice, customer patterns, strategic priorities, and operational history. No fresh AI session can replicate this.

## How It Works

```
USER (Solopreneur)
    |
    | Invokes: /company-setup  /weekly-review  /marketing-curator  /ceo-audit ...
    |
    v
SKILLS LAYER (.claude/commands/)
    |
    | Each skill reads and writes to shared knowledge base
    |
    v
DOCUMENTATION LAYER (business-brain/)
    |-- context/business-context.md
    |-- reviews/YYYY-MM-DD.md
    |-- marketing/, sales/, finance/, service/, support/
    |-- communications/ (inter-skill coordination)
    |-- ceo/ (audits, revops reports)
    |
    v
GIT (implicit audit trail, versioning, rollback)
```

## Skills

### Getting Started
| Skill | Description |
|-------|-------------|
| `/company-setup` | Conversational onboarding — asks 8 questions, creates your `business-brain/` folder and business context |

### Core Operations
| Skill | Description |
|-------|-------------|
| `/weekly-review` | Structured weekly business review with trend analysis, pattern detection, and compounding insights |
| `/marketing-curator` | Content strategy, brand voice management, campaign planning, engagement tracking |
| `/sales-tracker` | Pipeline management, prospect tracking, follow-up alerts, win/loss analysis |
| `/finance-tracker` | Revenue tracking, expense categorization, monthly summaries, trend analysis |
| `/service-curator` | Client delivery tracking, milestone management, at-risk detection |
| `/support-tracker` | Customer issue tracking, FAQ building, response templates, pattern analysis |

### Strategic
| Skill | Description |
|-------|-------------|
| `/ceo-audit` | Cross-function strategic audit — health check, insights, and recommendations across all business functions |
| `/revops-tracker` | Revenue operations — pipeline-to-delivery alignment, revenue leak detection, cross-function analysis |
| `/hr-scout` | Capability gap analysis — identifies underused functions and recommends skills to fill gaps |

## Quick Start

1. **Install:** Copy this repo into your Claude Code project
2. **Set up:** Run `/company-setup` — takes ~10-15 minutes
3. **First review:** Run `/weekly-review` — your AI chief of staff delivers a structured business review
4. **Build knowledge:** Use specialist skills as needed — each one reads and writes to the shared knowledge base
5. **Audit:** Run `/ceo-audit` monthly for cross-function strategic insights

Any skill can be run independently, in any order. If you skip setup, any skill will run a quick 5-question inline setup first.

## Key Differentiators

- **Zero infrastructure** — No server, no database, no subscription beyond Claude Code
- **Compounding knowledge** — Every use makes future outputs better
- **Human-readable** — All data is markdown files you own and can read
- **Git-native governance** — Free audit trail, versioning, rollback, EU AI Act-ready
- **Independent skills** — Use any skill ad-hoc, no required pipeline or execution order

## Project Structure

```
.claude/commands/     # Company Runner skills (the product)
business-brain/       # Your business knowledge base (created by /company-setup)
CONVENTIONS.md        # Shared conventions all skills follow
docs/
  idea-scout/         # Market research dossier
  prd/                # Product Requirements Document
```

## Documentation

- [Product Requirements Document](docs/prd/PRD.md)
- [Market Research Summary](docs/idea-scout/summary.md)
- [Architecture Sketch](docs/prd/architecture-sketch.md)
- [Conventions](CONVENTIONS.md)

## License

MIT
