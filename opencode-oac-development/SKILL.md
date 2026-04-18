---
name: oac-project-setup
description: Set up and use OpenAgents Control (OAC) for AI-assisted development with pattern-based coding, approval gates, and team standards. Covers installation, context management, and feature development workflows.
category: software-development
---

# OpenAgents Control (OAC) Project Setup

## Overview

OpenAgents Control (OAC) is an AI coding framework that teaches agents your coding patterns upfront, ensuring code matches your project standards from the start. This skill covers installation, context management, and feature development workflows.

**Official Repository**: https://github.com/darrenhinde/OpenAgentsControl

---

## Architecture Understanding

### Context Layers (MUST UNDERSTAND)

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 1: CORE                                              │
│  Location: .opencode/context/core/ (local) OR               │
│            ~/.config/opencode/context/core/ (global)        │
│  Content: Universal standards, workflows, guides            │
│  Rule: Local always wins over global                        │
└─────────────────────────────────────────────────────────────┘
                              +
┌─────────────────────────────────────────────────────────────┐
│  LAYER 2: PROJECT INTELLIGENCE (ALWAYS LOCAL)               │
│  Location: .opencode/context/project-intelligence/          │
│  Content: Tech stack, naming conventions, business domain   │
│  Rule: NEVER loaded from global - always project-specific  │
│  Action: MUST commit to git                                 │
└─────────────────────────────────────────────────────────────┘
                              +
┌─────────────────────────────────────────────────────────────┐
│  LAYER 3: PROJECT CONTEXT (ALWAYS LOCAL)                    │
│  Location: .opencode/context/project/                       │
│  Content: API docs, feature specs, integration guides       │
│  Action: MUST commit to git                                 │
└─────────────────────────────────────────────────────────────┘
```

### Golden Rules

1. **Local always wins** - If `.opencode/` exists locally, global is never checked
2. **Project intelligence is always local** - Never put tech stack in global
3. **Commit `.opencode/` to git** - Team shares patterns automatically
4. **MVI Principle** - Keep context files under 200 lines each

---

## Installation

### Method 1: Local Installation (RECOMMENDED for team projects)

Install OAC directly in your project directory. This ensures:
- All context is version controlled
- Team members get identical setup on clone
- CI/CD uses same patterns
- Reproducible builds across time

**Step 1: Download the installer**

```bash
# Navigate to project root
cd /path/to/your-project

# Download installer script (verify the URL is from official source)
curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/install.sh -o oac-install.sh

# Review the script before execution (recommended for security)
head -50 oac-install.sh

# Execute with desired profile
bash oac-install.sh developer

# Clean up
rm oac-install.sh
```

**Available profiles:**
- `essential` - Minimal setup (agents + core context)
- `developer` - Full development setup (RECOMMENDED)
- `business` - Business analyst tools
- `full` - Everything included
- `advanced` - Power user features

**Step 2: Verify installation**

```bash
ls -la .opencode/
# Should show: agent/, context/, command/, README.md
```

### Method 2: Global Installation (For personal use only)

Install once, use everywhere on your machine. Use only for:
- Personal experimentation
- Quick prototyping
- Non-team projects

```bash
# Download and review installer
curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/install.sh -o oac-install.sh

# Review before executing
less oac-install.sh

# Install globally with essential profile (recommended for global)
# Use essential instead of developer for global - it's lighter and provides baseline standards only
bash oac-install.sh essential --install-dir ~/.config/opencode

# Verify
cat ~/.config/opencode/README.md
```

**CRITICAL**: Global installation only provides core/ fallback. Project intelligence MUST still be added locally per project.

**Profile Recommendation for Global**: Use `essential` profile instead of `developer` for global installation. The essential profile includes agents, core context, and skills without the full subagent suite. This keeps your global config lightweight since local projects will use their own full installation anyway. The developer profile (with all subagents) is better suited for local project installations.

### Method 3: Template Repository (RECOMMENDED for organizations)

Create a template repo with your baseline standards:

**Step 1: Create template repository**

```bash
mkdir oac-template && cd oac-template

# Download and run OAC installer
curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/install.sh -o oac-install.sh
bash oac-install.sh developer
rm oac-install.sh

# Customize context for your organization
# Edit .opencode/context/core/standards/ - your universal standards
# Edit .opencode/context/project-intelligence/technical-domain.md - template

# Commit template
git init
git add .
git commit -m "Initial OAC template with team standards"
```

**Step 2: Use template for new projects**

```bash
# Clone template for new project
git clone /path/to/oac-template new-project
cd new-project

# Remove template git history
rm -rf .git

# Customize project-intelligence for this specific project
nano .opencode/context/project-intelligence/technical-domain.md

# Initialize new git repo
git init
git add .
git commit -m "Initialize project from OAC template"
```

---

## Post-Installation Setup

### Step 1: Add Project Intelligence (REQUIRED)

After installation, you MUST add project-specific patterns:

**Using the interactive wizard:**

```bash
# Start OpenCode
opencode

# Run context wizard
> /add-context
```

The wizard will ask:
1. Tech stack (Next.js + TypeScript + PostgreSQL, etc.)
2. API pattern examples
3. Component pattern examples
4. Naming conventions
5. Code standards
6. Security requirements

**Alternative: Quick setup with core patterns**

```bash
opencode
> /add-context --core
```

### Step 2: Review and Customize Context Files

After `/add-context`, review the generated files:

```bash
# Project intelligence (most important)
cat .opencode/context/project-intelligence/technical-domain.md
cat .opencode/context/project-intelligence/business-domain.md

# Core standards (can customize)
cat .opencode/context/core/standards/code-quality.md
```

### Step 3: Commit to Version Control

```bash
# Add all OAC files to git
git add .opencode/
git commit -m "Add OAC with team coding standards

- Initialize OAC with developer profile
- Add project intelligence for [tech stack]
- Configure code quality standards
- Add API and component patterns"

# Push to share with team
git push origin main
```

---

## Updating Context

### When to Update Context

Update context files when:
- Adding new libraries/frameworks to the project
- Changing coding patterns or conventions
- Discovering better approaches during development
- Team decisions on architecture changes

### Method 1: Interactive Update (Recommended)

```bash
# Start OpenCode
opencode

# Update all context
> /add-context --update

# Or update specific sections only
> /add-context --tech-stack
> /add-context --patterns
```

### Method 3: Manual Update

Edit context files directly:

```bash
# Update technical patterns
nano .opencode/context/project-intelligence/technical-domain.md

# Update business rules
nano .opencode/context/project-intelligence/business-domain.md

# Update standards
nano .opencode/context/core/standards/code-quality.md
```

After editing, increment the version in the frontmatter:

```markdown
---
context: project-intelligence/technical-domain
priority: critical
version: 1.1  # Increment version
updated: 2024-01-15
---
```

---

## Global Configuration with Custom Standards

For personal workstations, you can maintain global coding standards that apply to all projects before local context is established.

### When to Use Global Standards

- **Quick prototyping** - Standards available immediately for new projects
- **Personal consistency** - Same baseline across all your work
- **Pre-local setup** - Fallback until local context is configured

### Setting Up Global Standards

**Step 1: Create custom standards file**

After global OAC installation, add your custom standards:

```bash
# Create standards directory
mkdir -p ~/.config/opencode/context/core/standards

# Create your standards file (example: Python standards)
cat > ~/.config/opencode/context/core/standards/python.md << 'EOF'
---
context: core/standards/python
priority: high
version: 1.0
updated: 2024-01-15
---

# Python Development Standards

## Package Management
- Use `uv`/`uvx` exclusively (never pip for project work)
- Always use `uv add <package>` not `pip install`
- Use `uvx` to run tools: `uvx ruff check .`, `uvx mypy .`

## Linting and Formatting
- **Tool**: Ruff (unified linter and formatter)
- **Line length**: 88 characters
- **Target**: Python 3.10+
- **Rules**: Enable ALL, disable ANN101 (self), COM812 (conflicts with ruff format), ISC001

## Type Safety
- **Tool**: mypy in strict mode
- All function parameters must have type hints
- All function returns must have type hints
- No `Any` type allowed
- Enable strict-optional, no-implicit-optional, warn-return-any

## Documentation
- **Style**: Google-style docstrings
- Format: `Args:`, `Returns:`, `Raises:` sections
- Keep comments light and minimal unless absolutely necessary

## Running Tools
```bash
# Add dependencies
uv add fastapi pydantic

# Add dev dependencies
uv add --dev ruff mypy pytest

# Run linting
uvx ruff check .
uvx ruff format .

# Type checking
uvx mypy .

# Run tests
uvx pytest
```
EOF
```

**Step 2: Add standards navigation**

Create a navigation file to link all standards:

```bash
cat > ~/.config/opencode/context/core/standards/navigation.md << 'EOF'
---
context: core/standards/navigation
priority: high
---

# Development Standards

## Available Standards

| Standard | File | Description |
|----------|------|-------------|
| Python | `core/standards/python.md` | Python development with uv/ruff/mypy |

## Quick Reference

**Python Projects**: See `core/standards/python.md` for uv/ruff/mypy configuration
EOF
```

**Step 3: Update main navigation**

Edit the main navigation to link to your standards:

```bash
# Find where to add the standards link
grep -n "navigation" ~/.config/opencode/context/navigation.md

# Add standards entry (adjust line number as needed)
sed -i '/^## Available Guides$/a **Development Standards** | `core/standards/navigation.md`' ~/.config/opencode/context/navigation.md
```

**Step 4: Version control your global config**

Treat global configuration as version-controlled:

```bash
cd ~/.config/opencode

# Initialize git if not already done
git init 2>/dev/null || echo "Git already initialized"

# Configure git (adjust as needed)
git config user.email "you@example.com"
git config user.name "Your Name"

# Add all files
git add -A

# Commit
git commit -m "Add Python development standards to global OAC configuration

- Configure uv/ruff/mypy workflow
- Add Google-style docstring requirements
- Set strict type hinting standards
- Include quick reference commands"
```

### Global vs Local Priority

Remember the priority rules:

```
Local context (.opencode/context/core/) > Global context (~/.config/opencode/context/core/)
```

- If local `.opencode/` exists → Local standards apply
- If no local OAC → Global standards apply
- Project intelligence is ALWAYS local

### Example Workflow

**New Python project (no local OAC yet):**
```bash
cd new-python-project
opencode --agent OpenCoder
> "Create a FastAPI app"
# Agent follows global Python standards (uv, ruff, mypy)
```

**After installing OAC locally:**
```bash
bash oac-install.sh developer  # In project directory
# Now local TypeScript standards take precedence
```

---

## Feature Development Workflow

### CRITICAL: Global Development Workflow Standard

When using OAC for AI-assisted development, **workflow controls must be global standards** — not per-project. This prevents accidentally committing AI-generated code directly to main.

**The Golden Rule:**
```
┌─────────────────────────────────────────────────────────┐
│  NEVER COMMIT AI-GENERATED CODE DIRECTLY TO MAIN        │
│  ALWAYS: Feature Branch → Quality Gates → PR → Approval │
└─────────────────────────────────────────────────────────┘
```

### Why Global Workflow Standard?

1. **AI agents generate code automatically** — needs human review
2. **Consistency across all projects** — same workflow everywhere
3. **Main stays deployable** — no broken states from unreviewed code
4. **Prevents accidents** — agents follow branch/PR discipline automatically

### Setting Up Global Workflow Standard

Create this as a **global standard** so all OAC projects inherit it:

```bash
# Create the global workflow standard
cat > ~/.config/opencode/context/core/standards/development-workflow.md << 'EOF'
---
context: core/standards/development-workflow
priority: critical
version: 1.0
updated: 2025-01-18
---

# OAC Development Workflow (MANDATORY)

**ALL OAC development MUST follow this workflow.**

## The Rule

NEVER commit directly to main. EVER.

## Required Workflow

1. **Create feature branch**: `git checkout -b feature/{description}`
2. **Delegate to OAC agent**: Work happens on feature branch only
3. **Run quality gates**: Tests, linting, type checking
4. **Commit to feature branch**: `git push origin feature/{description}`
5. **Open pull request**: `gh pr create`
6. **WAIT for approval**: Human review required
7. **Merge after approval**: `gh pr merge --squash`

## Agent Instructions

When delegating to OpenCoder, ALWAYS include:

```
You are working on feature branch: feature/{description}

WORKFLOW REQUIREMENTS:
1. Work ONLY on this feature branch - NEVER touch main
2. After implementation, run ALL quality gates
3. Commit all changes to the feature branch
4. Open a pull request using gh pr create
5. Report the PR URL for human review

DO NOT merge to main. Wait for approval.
```

## Quality Gates (Before PR)

- [ ] All tests passing
- [ ] Type checking passes
- [ ] Linting passes with no errors
- [ ] Code follows project patterns
EOF

# Update navigation to include it
cat >> ~/.config/opencode/context/core/standards/navigation.md << 'EOF'

| **development-workflow.md** | **MANDATORY**: Feature branches + PRs for OAC | `core/standards/development-workflow.md` |
EOF
```

### Commit Global Standards

```bash
cd ~/.config/opencode
git add -A
git commit -m "Add mandatory development workflow for OAC

- Feature branches required for all AI-generated code
- PR + approval gates before merging to main
- Quality gates (tests, lint, types) before PR
- Agent instructions for delegation
- Prevents accidental main branch commits"
```

### Impact

Once this global standard is in place, **all OpenCoder agents** automatically:
- Create and work on feature branches
- Run quality gates before finishing
- Open PRs for human review
- Never merge to main directly

This becomes the default behavior for every OAC project.

---

## Updating OAC

```bash
# Download update script
curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/update.sh -o oac-update.sh

# Review before executing
less oac-update.sh

# Run update
bash oac-update.sh

# Clean up
rm oac-update.sh
```

**WARNING**: Global updates don't affect existing local installations.

---

## OpenCode Basics for OAC

Since OpenCode is already configured with your default model, here are the essential commands:

### Starting OpenCode

```bash
# Start OpenCode TUI (interactive mode)
opencode

# Start with specific agent (REQUIRED for OAC subagent delegation)
opencode --agent OpenCoder
opencode --agent OpenAgent

# Start in specific project directory
opencode /path/to/project
```

### CRITICAL: Using the --agent Flag

**When OAC is installed, you MUST use `--agent` to get the full OAC experience with TDD and subagent delegation.**

#### ❌ WRONG - Uses default agent, NO TDD, NO subagent delegation
```bash
opencode run "implement user authentication"
# or
opencode
> "implement user authentication"
```

#### ✅ CORRECT - Uses OAC OpenCoder with TestEngineer subagent
```bash
# Interactive mode with OpenCoder
opencode --agent OpenCoder
> "implement user authentication"

# Non-interactive mode with OpenCoder
opencode run --agent OpenCoder "implement user authentication"
```

**The `--agent OpenCoder` flag is what activates:**
- Subagent delegation (TestEngineer, CodeReviewer, etc.)
- TDD workflow (tests written before implementation)
- Approval gates before file changes
- Pattern matching from your context files

### Available Agents

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| **OpenCoder** | Development specialist | Building features, refactoring, complex tasks |
| **OpenAgent** | General purpose | Questions, simple tasks, learning |
| **SystemBuilder** | Create AI systems | Building custom agent systems |

### OAC Commands (Inside OpenCode)

Once inside OpenCode, use these OAC commands:

```
/add-context              # Interactive wizard to add patterns
/add-context --update     # Update existing context
/add-context --core       # Quick setup with core patterns
/context --list           # Show loaded context files
/context --reload         # Reload context from disk
/commit                   # Smart git commit with conventional format
/test                     # Run tests with OAC context
/analyze-patterns         # Analyze codebase for patterns
/validate-repo            # Validate repository structure
/check-context-deps       # Check context dependencies
/clean                    # Clean up generated files
/optimize                 # Optimize code based on patterns
```

### Basic OpenCode Navigation

```
Ctrl+C                    # Exit OpenCode
/help                     # Show available commands
/agents                   # Switch between agents
/sessions                 # Manage sessions
```

---

## Feature Development Workflow

### Phase 1: Plan with OpenCoder

Start by using OpenCoder to analyze and plan the feature:

```bash
# Start OpenCode with OpenCoder agent
opencode --agent OpenCoder

# Request feature implementation
> "Create a user authentication system with JWT tokens, login/logout endpoints, and password hashing"
```

**What the agent does:**
1. Loads context via ContextScout
2. Analyzes your request
3. Discovers relevant patterns from project-intelligence
4. Proposes detailed implementation plan

**Expected agent response:**
```
## Proposed Implementation

**Files to create:**
- src/modules/auth/auth.controller.ts
- src/modules/auth/auth.service.ts
- src/modules/auth/auth.routes.ts
- src/modules/auth/auth.schema.ts

**Dependencies:**
- jsonwebtoken
- bcrypt

**Database changes:**
- Add users table (Drizzle schema)

All code will follow YOUR patterns from context.

Approve? [y/n/details]
```

### Phase 2: Review and Approve

Carefully review the proposed plan:

```bash
# Ask for more details if needed
> details

# Request changes to the plan
> "Add rate limiting to login endpoint"
> "Use argon2 instead of bcrypt"

# Approve when satisfied
> y
```

### Phase 3: Execute (Automated)

Once approved, OpenCoder will:

1. **Discover patterns** - ContextScout finds relevant context files
2. **Implement** - Creates code following your exact patterns
3. **Validate** - Runs type check and lint after each step
4. **Delegate** - Uses subagents when needed:
   - TaskManager for complex breakdowns
   - CoderAgent for focused implementations
   - TestEngineer for test generation
   - CodeReviewer for security review

### Phase 4: Review Output

Agent will report progress:
```
✓ Created src/modules/auth/auth.schema.ts
✓ Created src/modules/auth/auth.service.ts
✓ Created src/modules/auth/auth.controller.ts
✓ Created src/modules/auth/auth.routes.ts
✓ Updated src/app.ts to register routes
✓ TypeScript compilation: PASSED
✓ ESLint: PASSED

Feature complete. Run tests with: npm test
```

### Alternative: Using OAC Commands

You can also use OAC commands directly:

```bash
# Start OpenCode
opencode

# Smart git commit with conventional format
> /commit

# Run tests with context
> /test

# Analyze code patterns
> /analyze-patterns

# Validate repository
> /validate-repo

# Check context dependencies
> /check-context-deps
```

---

## Context File Organization

### Directory Structure

```
.opencode/
├── agent/
│   ├── core/
│   │   ├── openagent.md          # General purpose agent
│   │   └── opencoder.md          # Development specialist
│   └── subagents/
│       ├── code/
│       │   ├── coder-agent.md    # Code implementation
│       │   ├── reviewer.md       # Code review
│       │   └── tester.md         # Test generation
│       └── core/
│           ├── contextscout.md   # Pattern discovery
│           └── task-manager.md   # Task breakdown
├── command/
│   ├── commit.md                 # Git commit command
│   ├── test.md                   # Testing command
│   └── context.md                # Context management
├── context/
│   ├── core/
│   │   ├── standards/
│   │   │   ├── code-quality.md   # Lint rules, TS config
│   │   │   ├── testing.md        # Testing patterns
│   │   │   └── security.md       # Security patterns
│   │   ├── workflows/
│   │   │   └── feature-dev.md    # Development workflow
│   │   └── navigation.md         # Context navigation
│   ├── project-intelligence/
│   │   ├── technical-domain.md   # Tech stack details
│   │   ├── business-domain.md    # Business logic
│   │   ├── decisions-log.md      # Architecture decisions
│   │   └── navigation.md         # Project-specific nav
│   └── project/
│       └── api/
│           └── endpoints.md      # API documentation
└── README.md                     # OAC documentation
```

### File Format

Context files use markdown with YAML frontmatter:

```markdown
---
context: project-intelligence/technical-domain
priority: critical
version: 1.0
updated: 2024-01-15
---

# Technical Domain

## Technology Stack
- **Runtime**: Node.js 20.x
- **Framework**: Fastify 4.x
- **Database**: PostgreSQL 15.x + Drizzle ORM

## Code Patterns

### API Endpoint Pattern
```typescript
export async function createHandler(req, reply) {
  const data = await createService(req.body);
  return reply.status(201).send({ success: true, data });
}
```

## Naming Conventions
| Element | Pattern | Example |
|---------|---------|---------|
| Files | kebab-case | `user.controller.ts` |
| Classes | PascalCase | `UserService` |
```

---

## Best Practices

### DO

- ✅ Install OAC locally for team projects
- ✅ **Set up global development workflow** — feature branches + PRs for ALL OAC projects
- ✅ Commit `.opencode/` to version control
- ✅ Use `/add-context` to document patterns
- ✅ Keep context files under 200 lines (MVI principle)
- ✅ Update context when patterns change
- ✅ Use approval gates - review agent plans before execution
- ✅ Leverage subagents (TaskManager, CodeReviewer, etc.)

### DON'T

- ❌ Install globally for team projects
- ❌ Put project intelligence in global config
- ❌ **Skip global workflow standard** — prevents main branch accidents
- ❌ Skip context setup - agents will write generic code
- ❌ Let context files grow too large
- ❌ Auto-approve without reviewing agent plans
- ❌ Edit agent files without understanding implications

---

## Troubleshooting

### Issue: Agent not finding context

```bash
# Check context exists
ls -la .opencode/context/project-intelligence/

# Start OpenCode and verify context loading
opencode --agent OpenCoder
> /context --list

# Reload context if needed
> /context --reload
```

### Issue: Agent not following patterns

1. Check context file priority (should be `critical` or `high`)
2. Verify context file version is recent
3. Ensure file is in correct location
4. Check for YAML frontmatter errors
5. **Verify you started with `--agent OpenCoder`** (not default agent)

### Issue: No tests being generated

**Root cause**: Not using `--agent OpenCoder` flag.

**Fix**: Always start OpenCode with the agent flag:
```bash
# WRONG - No TDD, no subagent delegation
opencode run "implement feature"

# CORRECT - Full OAC with TestEngineer subagent
opencode run --agent OpenCoder "implement feature"
```

### Issue: Team members getting different results

```bash
# Ensure everyone has same context
git status  # Check for uncommitted context changes
git log .opencode/  # Verify everyone is on same commit

# If drift occurred, realign:
git pull origin main
```

---

## Quick Reference

### Installation
```bash
# Download installer
curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/install.sh -o oac-install.sh

# Review (security best practice)
head -50 oac-install.sh

# Execute (local - use developer profile)
bash oac-install.sh developer

# Execute (global - use essential profile for baseline)
bash oac-install.sh essential --install-dir ~/.config/opencode

# Cleanup
rm oac-install.sh
```

### Global Standards Setup
```bash
# Create custom standards directory
mkdir -p ~/.config/opencode/context/core/standards

# Add your standards (Python, TypeScript, etc.)
# See "Global Configuration with Custom Standards" section above

# Version control global config
cd ~/.config/opencode
git init
git add -A
git commit -m "Initial global OAC with custom standards"
```

### Update
```bash
# Local context update
opencode
> /add-context --update

# Global OAC update (if installed globally)
curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/update.sh -o oac-update.sh
bash oac-update.sh
rm oac-update.sh
```

### Feature Development
```bash
# Start with OpenCoder
opencode --agent OpenCoder

# Request feature
> "Implement [feature description]"

# Workflow: Review plan → Approve → Agent executes
```

### Key Commands
```
/add-context          # Add/update project patterns
/context --list       # List loaded context
/context --reload     # Reload context files
/commit               # Smart git commit
/test                 # Run tests with context
/analyze-patterns     # Analyze codebase patterns
/validate-repo        # Validate repository
/check-context-deps   # Check context dependencies
```

### Critical: Always Use --agent OpenCoder

**For full OAC experience with TDD and subagent delegation:**

```bash
# Start OpenCode with OpenCoder (interactive)
opencode --agent OpenCoder

# Run task with OpenCoder (non-interactive)
opencode run --agent OpenCoder "your task"

# In Hermes delegation
acp_args=["--acp", "--stdio", "--agent", "OpenCoder"]
```

**Without `--agent OpenCoder`:**
- ❌ No TDD workflow
- ❌ No automatic test generation
- ❌ No subagent delegation (TestEngineer, CodeReviewer, etc.)
- ❌ Code written without tests

---

## Security Notes

1. **Always review scripts before execution** - Download first, review, then run
2. **Verify the source** - Ensure URLs point to official repository
3. **Never commit secrets** - `.opencode/` is safe to commit (no secrets stored)
4. **Keep OAC updated** - Check for updates periodically

---

## Hermes Agent Integration: Delegating to OpenCoder

When using Hermes Agent to delegate work to OpenCoder, you MUST use the `--agent` flag to activate OAC's TDD workflow and subagent delegation.

### Correct Invocation

```python
delegate_task(
    acp_command="opencode",
    acp_args=["--acp", "--stdio", "--agent", "OpenCoder"],
    goal="Implement user authentication with JWT tokens",
    context="""
    Project: /path/to/project
    
    Follow the development-workflow standard:
    1. Create feature branch: feature/user-auth
    2. Write tests FIRST (TestEngineer will handle this)
    3. Implement code to pass tests
    4. Run quality gates: ruff, mypy, pytest
    5. Commit to feature branch
    6. Open PR for review
    
    Do NOT merge to main. Wait for approval.
    """,
    toolsets=['terminal', 'file']
)
```

### Critical: The --agent Flag

**Without `--agent OpenCoder`:**
- ❌ No TDD workflow
- ❌ No TestEngineer subagent delegation
- ❌ No automatic test generation
- ❌ Code written without tests

**With `--agent OpenCoder`:**
- ✅ TestEngineer writes tests FIRST
- ✅ CoderAgent implements to pass tests
- ✅ CodeReviewer validates code
- ✅ TDD workflow enforced
- ✅ Approval gates before changes

### What Happens With Correct Invocation

When you use `--agent OpenCoder`, OAC automatically:

1. **Analyzes** your request via ContextScout
2. **Plans** the implementation with TaskManager
3. **Delegates to TestEngineer** - Writes failing tests FIRST
4. **Delegates to CoderAgent** - Implements minimal code to pass
5. **Delegates to CodeReviewer** - Reviews code against patterns
6. **Validates** - Runs quality gates
7. **Reports** - Shows RED→GREEN→REFACTOR progress

### Example: RED-GREEN-REFACTOR Output

```
[TestEngineer] Writing tests for user authentication...
✓ test_user_can_register_with_valid_credentials (FAILED - expected)
✓ test_user_can_login_with_valid_credentials (FAILED - expected)
✓ test_login_fails_with_invalid_password (FAILED - expected)

[CoderAgent] Implementing authentication service...
✓ Created src/auth/service.py
✓ Created src/auth/routes.py

[TestEngineer] Re-running tests...
✓ test_user_can_register_with_valid_credentials (PASSED)
✓ test_user_can_login_with_valid_credentials (PASSED)
✓ test_login_fails_with_invalid_password (PASSED)

[CodeReviewer] Reviewing implementation...
✓ Follows project patterns
✓ Security requirements met
✓ Type hints correct

[BuildAgent] Running quality gates...
✓ ruff check . - PASSED
✓ mypy --strict - PASSED
✓ pytest - PASSED

Feature complete on branch: feature/user-auth
```

### Summary

| Invocation | TDD | Tests | Subagents |
|-----------|-----|-------|-----------|
| `opencode run "task"` | ❌ | ❌ | ❌ |
| `opencode run --agent OpenCoder "task"` | ✅ | ✅ | ✅ |
| `delegate_task(..., acp_args=["--agent", "OpenCoder"])` | ✅ | ✅ | ✅ |

**Always use `--agent OpenCoder` for OAC development.**

- `writing-plans` - Creating implementation plans
- `test-driven-development` - Testing workflows
- `requesting-code-review` - Code review processes

---

## Resources

- **Official Repository**: https://github.com/darrenhinde/OpenAgentsControl
- **Documentation**: See `.opencode/README.md` after installation
- **Community**: https://nextsystems.ai
