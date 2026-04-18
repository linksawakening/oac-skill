# OpenAgents Control (OAC) Skill for Hermes Agent

A skill enabling Hermes Agent to work with OpenAgents Control (OAC) - the pattern-based AI development framework.

## What is OAC?

[OpenAgents Control](https://github.com/darrenhinde/OpenAgentsControl) provides:
- **Context-based development** - Project intelligence in structured markdown
- **Agent delegation** - OpenCoder agents for code generation
- **Approval gates** - Review checkpoints before execution
- **Pattern libraries** - Reusable workflows and standards

## Installation

### 1. Install OpenCode CLI
```bash
# Install OpenCode (includes OAC)
curl -fsSL https://get.opencode.ai/install.sh | bash
```

### 2. Install OAC
```bash
opencode install
# Or manually from the OpenAgentsControl repo
```

## Usage

### Start OpenCoder with Project Context
```bash
cd your-project
opencode --agent OpenCoder
```

### Add Context
```bash
opencode context add https://docs.example.com/api
```

## Project Intelligence System

OAC uses a structured 6-file documentation system in `.opencode/context/project-intelligence/`:

| File | Purpose |
|------|---------|
| `navigation.md` | Quick routes and file index |
| `business-domain.md` | Goals, users, value proposition |
| `technical-domain.md` | Stack, architecture, patterns |
| `business-tech-bridge.md` | Business → technical mappings |
| `decisions-log.md` | Architecture decisions (ADRs) |
| `living-notes.md` | Current state, sprint notes |

### Frontmatter Standard
All context files include frontmatter:
```markdown
<!-- Context: type/name | Priority: critical | Version: 1.0 | Updated: 2025-01-18 -->
```

## Repository Structure

```
.opencode/
├── agent/              # AI agents
│   ├── core/
│   │   ├── openagent.md
│   │   └── opencoder.md
│   └── subagents/
│       ├── task-manager.md
│       ├── coder-agent.md
│       └── ...
├── command/
│   ├── context.md
│   ├── add-context.md
│   └── ...
├── context/
│   ├── core/           # Universal patterns
│   │   ├── standards/
│   │   └── workflows/
│   ├── project-intelligence/  # Project specs (your files here)
│   └── project/
├── skills/
└── tool/
```

## Integration with Hermes

Hermes can prepare OAC-compatible project intelligence:

1. **Create project structure**
2. **Write 6 PI files** with full specifications
3. **Commit to git** with OAC installed
4. **Delegate to OpenCoder** for implementation

Example:
```bash
# Hermes has prepared the project intelligence
# Now use OpenCoder for implementation
opencode --agent OpenCoder
> "Create the database schema per technical-domain.md"
```

## License

MIT License
