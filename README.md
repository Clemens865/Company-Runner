# Company Runner

AI-powered company management and automation platform.

## Project Structure

```
.claude/          # Claude Code configuration and commands
.lazy/            # Lazy-fetch context, persistence, and process tracking
blueprints/       # YAML workflow definitions
docs/             # Documentation (PRDs, research)
hooks/            # Hook scripts for Claude Code events
```

## Getting Started

```bash
# Initialize lazy-fetch context
lazy init --scan

# View project state
lazy read

# Create a development plan
lazy plan "your goal here"
```

## Development

This project uses [lazy-fetch](https://github.com/Clemens865/Lazy-Fetch) for context management, persistence, and process tracking across development sessions.

## License

MIT
