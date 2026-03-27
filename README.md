# Company Runner

An AI-powered business operating playbook that compounds institutional knowledge with every use. Built as a set of Claude Code skill files — zero cost, zero infrastructure — where each skill reads from and writes to a shared `business-brain/` folder of human-readable markdown files.

## The Idea

Solopreneurs lose business context across tools, sessions, and weeks. Company Runner fixes this by making **documentation the product, not a side effect**. Every skill invocation reads accumulated context, produces better output because of that context, and writes new context that improves future invocations.

After three months of use, the system knows your brand voice, customer patterns, strategic priorities, and operational history. No fresh AI session can replicate this.

## How It Works

```
USER (Solopreneur)
    |
    | Invokes: /weekly-review  /marketing  /sales  /ceo-audit
    |
    v
SKILLS LAYER (Skill files in .claude/)
    |
    | Each skill reads and writes to shared knowledge base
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

## Key Differentiators

- **Zero infrastructure** — No server, no database, no subscription beyond Claude Code
- **Compounding knowledge** — Every use makes future outputs better
- **Human-readable** — All data is markdown files you own and can read
- **Git-native governance** — Free audit trail, versioning, rollback, EU AI Act-ready

## Roadmap

| Phase | What | Timeline |
|-------|------|----------|
| **Phase 1: MVP** | `/company-setup` + `/weekly-review` | Week 1 |
| **Phase 2: V1** | Knowledge base + first specialist skills (`/marketing-curator`) | Weeks 2-4 |
| **Phase 3: V2** | Full function skills + `/ceo-audit` | Weeks 5-8 |
| **Phase 4: V3** | Diagnostic engine + simulation | Month 3+ |

## Project Structure

```
.claude/commands/     # Lazy-fetch workflow commands
blueprints/           # YAML workflow definitions
docs/
  idea-scout/         # Market research dossier
  prd/                # Product Requirements Document
hooks/                # Claude Code event hooks
```

## Documentation

- [Product Requirements Document](docs/prd/PRD.md)
- [Market Research Summary](docs/idea-scout/summary.md)
- [Architecture Sketch](docs/prd/architecture-sketch.md)
- [User Journeys](docs/prd/user-journeys.md)
- [Risk Matrix](docs/prd/risks-and-priorities.md)

## Status

**Phase: Pre-implementation.** Research and PRD complete. Ready to build the MVP — `/company-setup` and `/weekly-review` skills.

## License

MIT
