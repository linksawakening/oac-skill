---
name: opencode-oac-development
description: Use OpenCode CLI with OAC (OpenAgentsControl) agents for pattern-based, approval-gated development. Delegates work to OpenCoder/OpenAgent with full project context.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [opencode, oac, ai-agents, pattern-based-development, approval-gates]
    related_skills: [writing-plans, subagent-driven-development]
---

# OpenCode OAC Development

## Overview

Use OpenCode CLI with OAC (OpenAgentsControl) agents to perform pattern-based development with approval gates and quality standards.

**Core principle:** OAC agents load your context files automatically and generate code following your established patterns.

## When to Use

Use this skill when:
- You have OAC installed with context files defining your patterns
- You want AI-generated code that follows your team's standards
- You need approval-gated development (agent proposes, you approve)
- You want to leverage OpenCode's agent ecosystem

**vs. subagent-driven-development:**
- Uses OpenCode CLI instead of delegate_task
- Agents load OAC context automatically
- Built-in pattern matching and approval gates
- Better for projects with established OAC context

## Prerequisites

1. OpenCode CLI installed (`which opencode`)
2. OAC installed with context files (`.opencode/context/`)
3. Task definition files created

## The Process

### 1. Select Available Model

First, check which models are available:

```bash
opencode models
```

Common options:
- `synthetic/hf:moonshotai/Kimi-K2.5` - Good for coding tasks
- `synthetic/hf:meta-llama/Llama-3.3-70B-Instruct` - Balanced performance
- `synthetic/hf:Qwen/Qwen3-235B-A22B-Instruct-2507` - Strong reasoning

### 2. Create Task Definition File

Create a markdown task file in `tasks/` directory:

```markdown
---
agent: OpenCoder
task: Initialize project structure
description: |
  Create the complete project foundation.
  
  Requirements:
  1. Initialize project (npm/uv/poetry)
  2. Install all dependencies
  3. Create directory structure
  4. Configure linting and formatting
  5. Configure testing
  6. Create .env.example file
  7. Create docker-compose.yml for database
  8. Add scripts for development workflow
  9. Create basic README with setup instructions
  
  Must follow patterns from:
  - .opencode/context/project-intelligence/technical-domain.md
  - .opencode/context/core/standards/code-quality.md
  
  Quality gates:
  - TypeScript/Python strict mode must pass
  - Linter must pass with no errors
  - Directory structure matches specification
acceptance_criteria:
  - Config files exist with all dependencies
  - Install/build runs successfully
  - Linter passes
context_files:
  - .opencode/context/project-intelligence/technical-domain.md
  - .opencode/context/core/standards/code-quality.md
```

### 3. Execute with OpenCode

#### Option A: delegate_task (Recommended for Complex Work)

Use `delegate_task` with `acp_command="opencode"` for reliable execution:

```python
delegate_task(
    goal="Initialize project structure",
    context="""
Project: [Project Name]
Location: /path/to/project
Branch: feature/branch-name

Task: Initialize the complete project structure.

Read these context files first:
1. .opencode/context/project-intelligence/technical-domain.md
2. .opencode/context/core/standards/[language].md

Requirements:
[Detailed requirements...]

Quality gates that MUST pass:
- Build/install completes successfully
- Linter passes with no errors
- Type checker passes

CRITICAL: Work ONLY on feature branch. Never touch main.
    """,
    acp_command="opencode",
    acp_args=["--agent", "OpenCoder"],
    toolsets=["terminal", "file"]
)
```

**Why delegate_task:**
- More reliable output capture and progress monitoring
- Better error visibility with full tool trace
- Can run longer without timeout issues
- Easier to verify intermediate results
- Handles context loading more reliably

#### Option B: opencode run (For Quick Tasks)

Run the task directly:

```bash
cd /path/to/project
opencode run "
@tasks/1.1-initialize-project.md

You are OpenCoder. Your task is to initialize the project structure.

Load the context files specified in the task, then implement the requirements.

Follow the patterns exactly from technical-domain.md and code-quality.md.

All code must pass:
1. Strict compilation
2. Linter with no errors
3. Must follow naming conventions

CRITICAL: Work ONLY on the current feature branch.
" --model synthetic/hf:meta-llama/Llama-3.3-70B-Instruct
```

**When to use opencode run:**
- Quick one-off commands
- Interactive TUI sessions
- Simple tasks that don't need extensive file operations

**When NOT to use opencode run:**
- Complex multi-step tasks (output may not capture properly)
- Tasks requiring many file operations
- Tasks that may run long (timeout issues)

### 4. Verify Results

**Never trust agent "success" messages blindly.** Always verify:

```bash
cd /path/to/project

# Python projects
source .venv/bin/activate
ruff check .
mypy --strict src/
pytest

# Node.js projects
npm run build
npm run lint
npm run test
```

**Common issues agents miss:**
- Deprecated lint rules (e.g., ANN101 in ruff)
- Unused type: ignore comments
- Environment-specific failures

### 5. Iterate if Needed

If quality gates fail:
1. Review the error output
2. Create a follow-up task to fix issues
3. Run OpenCode again with specific fix instructions

## Key Learnings

### Context Loading

OAC agents automatically load context from `.opencode/context/`:
- `technical-domain.md` - Code patterns, naming conventions
- `business-domain.md` - Business rules, requirements
- `code-quality.md` - Standards, linting rules

Agents will read these files when referenced with `@` syntax.

### Model Selection Matters

Different models have different capabilities:
- Some models may not be available (check `opencode models` first)
- Code-specific models work better for implementation tasks
- Use thinking models for architecture decisions

### Self-Correction

OAC agents often fix their own errors:
- Config issues → automatically corrected
- Type errors → iteratively fixed
- Missing files → created in follow-up steps

Always verify the final state rather than trusting "success" messages.

## Common Task Patterns

### Project Initialization Task

Create project structure, configs, and dependencies.

### Feature Implementation Task

Implement a specific feature following established patterns:

```markdown
---
agent: OpenCoder
task: Implement feature
description: |
  Create the feature following patterns from technical-domain.md.
  
  Requirements:
  1. Create schema/models
  2. Create validation schemas
  3. Implement service layer
  4. Create handlers/controllers
  5. Write tests
  6. Add documentation
  
  Must follow established patterns.
  
acceptance_criteria:
  - Feature works as expected
  - Tests pass
  - Type checker passes
  - Linter passes
```

### Refactoring Task

Refactor existing code to match new patterns:

```markdown
---
agent: OpenCoder
task: Refactor to use new pattern
description: |
  Refactor existing code to use new patterns.
  
  Requirements:
  1. Identify all code to refactor
  2. Apply new pattern consistently
  3. Update all tests
  4. Ensure no breaking changes
  
  Follow patterns from code-quality.md.
```

## Troubleshooting

### Model Not Found

```
ProviderModelNotFoundError: Model not found
```

**Fix:** Check available models with `opencode models` and use a valid one.

### Context Not Loading

```
Error: File not found: /path/to/context.md
```

**Fix:** Ensure paths in task file are correct relative to project root. Use absolute paths or verify file exists.

### Linter/Type Errors Persist

**Fix:** Give explicit instructions:

```
CRITICAL: All code MUST pass:
1. npm run build (TypeScript strict)
2. npm run lint (no errors)

Do not mark task complete until both pass.
```

## Integration with Other Skills

### With writing-plans

1. Use `writing-plans` to create detailed DEVELOPMENT_PLAN.md
2. Use `opencode-oac-development` to execute each task
3. Task files reference the plan and context

### With subagent-driven-development

Choose based on context:
- **OAC available** → Use opencode-oac-development (pattern-based)
- **No OAC** → Use subagent-driven-development (generic delegation)

## Example Workflow

```bash
# 1. Set up OAC context
cd ~/projects/my-project
# ... create context files in .opencode/context/

# 2. Create task
cat > tasks/1-setup-project.md << 'EOF'
---
agent: OpenCoder
task: Initialize project
# ... task definition
EOF

# 3. Execute with OpenCode
opencode run "
@tasks/1-setup-project.md
You are OpenCoder. Initialize the project following all patterns.
" --model synthetic/hf:meta-llama/Llama-3.3-70B-Instruct

# 4. Verify results
npm run build
npm run lint
npm run test

# 5. Next task...
```

## Remember

```
Check models first
Create detailed task files
Reference context with @ syntax
Use delegate_task for complex work
Verify all quality gates after
Iterate if needed
```

**Pattern-based development with OAC ensures consistent, high-quality code.**
