# dwkim-plugins

Personal Claude Code plugin marketplace for AI-native development workflows.

## Installation

**Add marketplace:**
```bash
claude plugin marketplace add domuk-k/claude-plugins
```

**Update marketplace:**
```bash
claude plugin marketplace update domuk-k/claude-plugins
```

**Install a plugin:**
```bash
claude plugin install <plugin-name>@domuk-k/claude-plugins
```

Or within Claude Code:
```
/plugin marketplace add domuk-k/claude-plugins
```

## Plugins

| Plugin | Type | Description |
|--------|------|-------------|
| **cogni** | Agent + Commands | Personal Knowledge Management (PKM) assistant |

---

## cogni

PKM agent for managing notes with Claude Code. Integrates with Obsidian-style markdown notes.

### Commands

| Command | Description |
|---------|-------------|
| `/cog-note <title>` | Create a new note |
| `/cog-daily` | Open/create today's daily note |
| `/cog-search <keyword>` | Search notes |
| `/cog-sync` | Check Persona API sync status |

### Agent

The `cogni` agent can be invoked with `@cogni` for PKM-related tasks:
- Note creation and organization
- Daily note management
- Knowledge capture and retrieval

### Installation

```bash
claude plugin install cogni@domuk-k/claude-plugins
```

---

## License

MIT
