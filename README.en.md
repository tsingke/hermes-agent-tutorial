# Hermes Agent — How It Works

> **Dual-Engine AI Agent Architecture — Hermes Agent (DeepSeek) + Claude Code (Anthropic)**
>
> A systematic technical guide for researchers

<p align="center">
  <img src="https://raw.githubusercontent.com/tsingke/hermes-agent-tutorial/main/assets/architecture-overview.svg?v=2" alt="Architecture Overview" width="85%">
</p>

<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/Version-v0.15-22d3ee" alt="Version">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Linux%20%7C%20Windows-34d399" alt="Platform">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/Models-DeepSeek%20%7C%20Claude%20%7C%2020%2B-a78bfa" alt="Models">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/License-MIT-fbbf24" alt="License">
  </a>
  <a href="README.md">
    <img src="https://img.shields.io/badge/中文-首页-64748b" alt="中文">
  </a>
</p>

---

## 📖 Overview

This tutorial systematically explains how **Hermes Agent** works and how it can be applied in academic research. Topics include core architecture, tool system, skills & memory, MCP integration, and dual-engine collaboration.

**Target audience:** University researchers (professors, graduate students) with a technical background who want to leverage AI agents for research productivity.

### Dual-Engine Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/tsingke/hermes-agent-tutorial/main/assets/dual-engine.svg?v=2" alt="Dual Engine Architecture" width="80%">
</p>

The practical configuration powering this tutorial uses **Hermes Agent + DeepSeek V4** as the primary reasoning engine and **Claude Code + Anthropic** as the auxiliary coding engine. They share the filesystem and MCP service layer, working in parallel without blocking each other.

---

## 📚 Table of Contents

```
📁 hermes-agent-tutorial/
├── 📄 README.md              ← Chinese (default)
├── 📄 README.en.md           ← English
├── 📁 assets/
│   ├── architecture-overview.svg
│   ├── dual-engine.svg
│   └── conversation-loop.svg
├── 📁 docs/
│   ├── 01-core-loop.md            ← Core Conversation Loop
│   ├── 02-tool-system.md          ← Tool System Deep Dive
│   ├── 03-skills-and-memory.md    ← Skills & Memory System
│   ├── 04-mcp-integration.md      ← MCP Service Integration
│   ├── 05-dual-engine.md          ← Dual-Engine Collaboration
│   └── 06-workflows.md            ← Research Workflows
├── 📁 examples/
│   ├── zotero-literature-search.md
│   ├── code-refactoring.md
│   └── paper-writing-workflow.md
└── 📄 CHANGELOG.md
```

---

## 🚀 Core Features

### 1. Conversation Loop

<p align="center">
  <img src="https://raw.githubusercontent.com/tsingke/hermes-agent-tutorial/main/assets/conversation-loop.svg?v=2" alt="Conversation Loop" width="75%">
</p>

The core mechanism:

- **Iterative Reasoning:** Each user message triggers LLM reasoning → tool calls → result processing → re-reasoning
- **Max 150 Turns:** Safety ceiling to prevent infinite loops
- **Context Compression:** Automatic compression when nearing token limits
- **Security Review:** All tool calls are vetted by the Tirith security engine

### 2. Tool System (25+ Native Tools)

| Category | Tools | Purpose |
|----------|-------|---------|
| File Ops | `read_file`, `write_file`, `patch`, `search_files` | File I/O |
| Terminal | `terminal` | Shell commands, process mgmt |
| Code Exec | `execute_code` | Python sandbox with tool access |
| Browser | `browser_navigate`, `browser_click` etc. | Web automation |
| Search | `web_search`, `session_search` | Web & history search |
| Sub-agent | `delegate_task` | Parallel task delegation |
| Cron | `cronjob` | Scheduled tasks |
| Skills | `skill_view`, `skill_manage` | Skill system management |
| Memory | `memory` | Cross-session persistence |
| Media | `image_generate`, `text_to_speech` | Media generation |

### 3. Skill System (80+ Reusable Knowledge Units)

Skills are the core innovation of Hermes Agent — they enable the AI to learn from experience:

```
User: "Review this paper"
  → I auto-load the "revision" skill
  → Follow the predefined review workflow (6-dimension analysis)
  → Generate bilingual review report
  → Update Excel tracker
```

**Existing skills cover:** Academic review, optimization algorithm analysis, paper writing, literature management, PPT generation, subtitle conversion — 80+ domains.

### 4. MCP Services

External capabilities via [Model Context Protocol](https://modelcontextprotocol.io):

| Service | Tools | Function |
|---------|-------|----------|
| Zotero MCP | 55 | Literature search, annotations, tags |
| Database Server | 10 | SQL queries, table management |
| Playwright | 23 | Browser automation |
| Desktop Commander | 26 | File & process management |
| Codegraph | 7 | Code graph analysis |

### 5. Dual-Engine Collaboration

> **Hermes (DeepSeek)** = The Brain (planning, analysis, orchestration)
> **Claude Code (Claude)** = The Hands (coding, refactoring, implementation)

When complex code changes are needed, Hermes invokes Claude Code as a subprocess:

- **Separate billing:** DeepSeek and Anthropic are billed independently
- **Parallel execution:** One engine analyzes literature while the other refactors code
- **Shared context:** Same filesystem, seamless handoff

---

## 🎯 Research Scenarios

### 📝 Paper Writing & Publication

```
Your request → I analyze Zotero literature → Outline structure
             → Claude Code writes experiment code
             → I draft sections → Export to workspace
```

### 🔬 Literature Management

```
Your request → I search Zotero (55+ tools)
             → Extract key information
             → Categorize and summarize
             → Export to specified directory
```

### 💻 Algorithm Research & Implementation

```
Your request → I load algoptim skill
             → Analyze algorithm papers/code
             → Plan improvements
             → Claude Code implements → Test & verify
```

### 👨‍🏫 Teaching Support

```
Your request → I search latest resources
             → Create PPT outline
             → Generate example code
             → Design exercises
```

---

## ⚙ Quick Start

```bash
# Install Hermes Agent
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# Start interactive chat
hermes

# Health check
hermes doctor

# Switch models
hermes model

# List skills
hermes skills list

# List MCP services
hermes mcp list
```

---

## 📊 Environment

| Tool | Version | Purpose |
|------|---------|---------|
| Hermes Agent | v0.15.1 | Core AI Agent framework |
| DeepSeek V4 Flash | — | Primary reasoning engine |
| Claude Code | v2.1.156 | Auxiliary coding engine |
| Zotero | — | Reference manager, 55 MCP tools |
| macOS | Sonoma | OS (Apple Silicon) |

Detailed config at `~/.hermes/config.yaml` and `~/.hermes/.env`.

---

## 📖 Further Reading

- [Hermes Agent Official Docs](https://hermes-agent.nousresearch.com/docs/)
- [Model Context Protocol](https://modelcontextprotocol.io)
- [Claude Code CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Zotero MCP Server](https://github.com/chenglou/zotero-mcp-server)

---

## 📄 License

MIT License. Hermes Agent core framework is developed and maintained by [Nous Research](https://nousresearch.com).

<p align="center">
  <sub>Last updated: June 2026 · Auto-generated by Hermes Agent</sub>
</p>
