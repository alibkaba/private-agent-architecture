# Private Agent Architecture

A modular, text-native AI agent system built on Markdown files, Bash scripts, and JSON knowledge bases. This repository provides the architectural skeleton described in the blog post: [Transitioning From Chatbots To A Modular Private Agent Architecture](https://alibkaba.com).

## The Problem

Every AI conversation starts from zero. No memory, no specialization, no context. The model forgets who you are, what you are working on, and what constraints matter to you. You re-explain yourself every single session.

## The Solution

Structure your AI like a team, not a tool. This repository implements a 5-layer architecture that gives any IDE-based AI agent persistent identity, domain expertise, and deterministic behavior using nothing but local files.

## Architecture Overview

```
private-agent-architecture/
├── _system_directives/       # Layer 1: Core Directives (universal rules)
├── _personas/                # Layer 2: Persona Definitions (identity + role)
│   └── security_reviewer/
│       ├── security_reviewer.md
│       ├── security_reviewer_directives.md    # Layer 3: Persona Directives
│       └── security_reviewer_workflows.md     # Layer 4: Persona Workflows
├── _skills/                  # Modular context/functions (e.g., JSON parsers)
├── _worker_agents/           # Lightweight agents for repetitive tasks
├── kb/                       # Layer 5: Knowledge Bases (domain expertise)
│   └── security/
│       └── owasp_top_10.json
├── scripts/
│   ├── deploy.sh             # Tool-agnostic deployment script
│   └── filter_findings.sh    # Pre-processing script to save tokens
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
2. Copy the `_personas/security_reviewer/` folder and rename it to create a new persona.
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
1. The **Core Directives** (universal rules loaded via IDE rules).
2. The **Persona file** (role definition and initialization instructions).
3. Any **Knowledge Base files** referenced in the persona's Initialization section.

This separation means no routing logic, no middleware, no cloud dependency. You give the model a structured file system to read, and it performs accordingly.

## Blog Post

This repository accompanies the article: **Transitioning From Chatbots To A Modular Private Agent Architecture**

Read the full breakdown at [alibkaba.com](https://alibkaba.com).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.