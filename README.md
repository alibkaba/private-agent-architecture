# Private Agent Architecture

A modular, text-native AI agent system built on Markdown files, Bash scripts, and JSON knowledge bases. This repository provides the architectural skeleton described in the blog post: [Transitioning From Chatbots To A Modular Private Agent Architecture](https://alibkaba.com).

## The Problem

Every AI conversation starts from zero. No memory, no specialization, no context. The model forgets who you are, what you are working on, and what constraints matter to you. You re-explain yourself every single session.

## The Solution

Structure your AI like a team, not a tool. This repository implements a 5-layer architecture that gives any IDE-based AI agent persistent identity, domain expertise, and deterministic behavior using nothing but local files.

## Architecture Overview





```
private-agent-architecture/
├── _system_directives/       # Layer 1: Core Directives & Persona-specific rules
│   ├── chief_of_staff_directives.md
│   ├── core_directives.md
│   ├── fiduciary_directives.md
│   └── security_reviewer_directives.md
├── _personas/                # Layer 2: Persona Definitions (identity + role)
│   ├── chief_of_staff.md
│   ├── fiduciary.md
│   └── security_reviewer.md
├── _workflows/               # Layer 4: Persona Workflows (execution loops)
│   ├── chief_of_staff_workflows.md
│   ├── fiduciary_workflows.md
│   └── security_reviewer_workflows.md
├── _skills/                  # Modular context/functions (e.g., JSON parsers)
│   ├── cloud_infrastructure_audit.md      # Orchestration Skill
│   ├── data_pipeline_orchestration.md     # Orchestration Skill
│   ├── json_compliance_parsing.md
│   ├── text_summarization.md
│   └── web_data_fetching.md
├── _worker_agents/           # Lightweight agents for repetitive tasks
│   ├── cloud_operator.md                 # Specialist Worker
│   ├── credential_scanner.md             # Specialist Worker
│   ├── data_engineer.md                  # Specialist Worker
│   ├── data_extractor.md                 # Specialist Worker
│   ├── log_parser.md                     # Specialist Worker
│   └── research_agent.md                 # Specialist Worker
├── kb/                       # Layer 5: Knowledge Bases (domain expertise)
│   ├── finance/
│   │   └── portfolio.json
│   ├── personal/
│   │   └── goals.json
│   └── security/
│       └── owasp_top_10.json
├── scripts/
│   ├── deploy.sh             # Tool-agnostic deployment script
│   └── filter_findings.sh    # Pre-processing script to save tokens
├── Dockerfile                # Sandbox container definition
├── docker-compose.yml        # Sandbox volume mount and environment
└── README.md
```

## The 5 Layers

| Layer | Purpose | Scope |
|-------|---------|-------|
| **Core Directives** | Universal rules: tone, formatting, safety guardrails | All agents |
| **Personas** | Identity and communication style ("who") | Per agent |
| **Persona Directives** | Operational boundaries and constraints ("what") | Per agent |
| **Persona Workflows** | Structured execution loops for complex tasks ("how") | Per agent |
| **Knowledge Bases** | Domain-specific data and reference material | Per domain |
| **Skills** | Reusable, modular logic applied dynamically | Cross-persona |
| **Worker Agents** | Token-efficient, dumbed-down extraction tasks | Pipeline specific |

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/alibkaba/private-agent-architecture.git
cd private-agent-architecture
```

### 2. Deploy to Your IDE/Agent

This system is **tool-agnostic**. Use the deploy script to install directives into your chosen environment:

```bash
# Deploy to Cursor
./scripts/deploy.sh --target cursor

# Deploy to Antigravity (Google Gemini CLI)
./scripts/deploy.sh --target antigravity

# Deploy to Claude Code
./scripts/deploy.sh --target claude-code

# Deploy to OpenAI Codex
./scripts/deploy.sh --target codex

# Dry-run (preview what would be copied without making changes)
./scripts/deploy.sh --target cursor --dry-run
```

### 3. Customize

1. Edit `_system_directives/core_directives.md` to match your voice and formatting preferences.
2. Copy a persona file (like `_personas/security_reviewer.md`) and create its corresponding directives/workflows under those respective folders.
3. Add domain-specific JSON or Markdown files to the `kb/` directory.
4. Re-run `./scripts/deploy.sh --target <your-tool>` to sync your changes.

## Supported Tools

| Tool | Deploy Target | Where Directives Land |
|------|---------------|----------------------|
| [Cursor](https://cursor.sh) | `cursor` | `.cursor/rules/` |
| [Antigravity](https://blog.google/technology/google-deepmind/antigravity/) | `antigravity` | `.gemini/rules/` |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `claude-code` | `.claude/rules/` |
| [OpenAI Codex](https://openai.com/index/introducing-codex/) | `codex` | `AGENTS.md` (project root) |

## How It Works

The core insight is that modern IDE-based AI agents (Cursor, Antigravity, Claude Code) all support reading local files as persistent context. Instead of relying on cloud-based "memory" features that create cross-contamination between projects, this system uses structured local files to give each agent a deterministic identity.

When you activate a persona, the agent reads:
1. The **Core Directives** and **Persona Directives** (loaded via IDE rules).
2. The **Persona file** (role definition and initialization instructions).
3. The **Persona Workflows** (repeatable task execution processes).
4. Any **Knowledge Base files** referenced in the persona's Initialization section.

This separation means no routing logic, no middleware, no cloud dependency. You give the model a structured file system to read, and it performs accordingly.

## Sandbox Isolation (The "Second World")

To run your agent workflows in an isolated, self-hosted sandbox (preventing any commands from touching your host machine):

### 1. Build the Sandbox Container
```bash
docker compose build
```

### 2. Launch the Ephemeral Container Session
```bash
docker compose run --rm agent
```

Inside this container, you can test deployment scripts, execute local agents, or spin up MCP servers. Any changes will sync to your host file system via volume mounts, but execution is safely confined within the throwaway sandbox.

## Blog Post

This repository accompanies the article: **Transitioning From Chatbots To A Modular Private Agent Architecture**

Read the full breakdown at [alibkaba.com](https://alibkaba.com).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.