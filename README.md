# AI Skills Registry

**Manage and sync AI agent skills across 45+ AI coding agents.**

A cross-agent registry and CLI that allows developers to **discover, install, and synchronize reusable AI agent skills** across modern AI coding tools like Cursor, Claude Code, Windsurf, Copilot, Gemini CLI, and many more.

> ⚠️ The full implementation is currently **private**.
> This repository contains **screenshots and visual documentation** of the project.

---

# Overview

AI development tools currently operate in **isolated ecosystems**.
Skills built for one AI coding agent usually **cannot be reused across others**.

AI Skills Registry introduces a **unified registry + CLI system** that enables:

* Discovering reusable AI skills
* Installing skills from GitHub or registries
* Syncing skills across multiple AI agents
* Managing skills from a single CLI

**Install once. Use everywhere.**

---

# How It Works

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CLI as CLI
    participant Registry as Registry Index
    participant Cache as Local Cache
    participant Agents as AI Agents

    Dev->>CLI: search / browse marketplace
    CLI->>Registry: fetch skill index
    Registry-->>Dev: show available skills

    Dev->>CLI: install &lt;skill&gt;
    CLI->>Registry: resolve skill source
    CLI->>Cache: fetch & store in ~/.ai-skills-registry/
    CLI->>Agents: sync to Cursor, Claude, Windsurf...
    Agents-->>Dev: skill ready to use

    Dev->>CLI: sync / update
    CLI->>Cache: read installed skills
    CLI->>Agents: copy to all configured agents
```

1. **Discover** — Search the registry or browse the marketplace to find skills.
2. **Install** — The CLI fetches the skill (from GitHub, npm, or registry), stores it in a local cache, and syncs it to your chosen AI agents.
3. **Use** — Skills appear in each agent’s skill folder and are available immediately.
4. **Sync** — Run `ai-skills sync` anytime to copy installed skills to new or updated agents.

---

# Architecture

```mermaid
flowchart TB
    subgraph User[" "]
        CLI[CLI]
        Marketplace[Marketplace UI]
    end

    subgraph Infrastructure[" "]
        Registry[Registry Index]
        Sync[Agent Skill Sync Layer]
    end

    subgraph Agents["AI Coding Agents"]
        Cursor[Cursor]
        Claude[Claude Code]
        Windsurf[Windsurf]
        Others[+ 40 more]
    end

    CLI --> Registry
    Marketplace --> Registry
    Registry --> Sync
    Sync --> Cursor
    Sync --> Claude
    Sync --> Windsurf
    Sync --> Others
```

---

# CLI

The CLI allows developers to manage skills directly from the terminal.

### Available Commands

```
ai-skills install <skill>
ai-skills remove <name>
ai-skills list
ai-skills search <query>

ai-skills sync
ai-skills config
```

Skills can be installed from:

* GitHub repositories
* Skill registries
* Local directories

### CLI Architecture

```mermaid
flowchart TB
    subgraph Entry["Entry"]
        Index[index.ts - Commander]
    end

    subgraph Commands["commands/"]
        C1[search, install, add]
        C2[list, check, remove]
        C3[validate, sync, update]
        C4[config, update-registry, publish]
    end

    subgraph Core["Core Modules"]
        Registry[registry/ - fetchIndex, search, getSkill]
        Skills[skills/ - fetch, install, remove, sync]
        Config[config/ - loadConfig, agent definitions]
    end

    subgraph Utils["utils/"]
        U1[file, manifest, parser]
        U2[output, clack, prompts, ssh]
    end

    subgraph Storage["Storage"]
        Cache["~/.ai-skills-registry/"]
        Agents["Cursor / Claude / Windsurf / etc."]
    end

    Index --> Commands
    Commands --> Registry
    Commands --> Skills
    Commands --> Config
    Registry --> Utils
    Skills --> Utils
    Config --> Utils
    Skills --> Cache
    Skills --> Agents
```

---

# Cross-Agent Installation

The CLI automatically detects installed AI coding agents and syncs skills across them.

Supported examples include:

* Cursor
* VS Code
* Claude Code
* Windsurf
* OpenAI Codex
* Gemini CLI
* Cline
* Kilo
* Kiro
* Replit
* and many more.

---

# Marketplace UI

The project also includes a **web marketplace** where developers can browse and discover skills from a large registry.

---

# Screenshots

## CLI Overview

![CLI Overview](./images/adding_skill.png)

---

## Installing a Skill

![Install Skill](./images/adding_skill.png)

---

## Removing a Skill

![Remove Skill](./images/remove_skill.png)

---

## Marketplace Landing

![Marketplace Landing](./images/landing_page.png)

---

## Skill Discovery

![Browse Skills](./images/marketplace.png)

---

## Skill Detail

![Skill Detail](./images/skill_detailpage.png)

---

# Why I Built This

AI coding agents are becoming powerful, but their ecosystems remain **fragmented**.

This project explores the idea of a **shared skill infrastructure** where reusable AI capabilities can be installed and synced across different developer AI tools.

---

# Author

**Avik Mukherjee**

Portfolio: [https://avikmukherjee.me](https://avikmukherjee.me)
