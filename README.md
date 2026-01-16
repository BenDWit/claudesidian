# lifeOS

AI-powered Obsidian vault that serves as a personal second brain. Zero-friction capture that automatically builds a densely interconnected knowledge graph.

## Features

- **Aggressive auto-linking** — Every noun wrapped in `[[wiki links]]`
- **Flat Topics folder** — No subfolders, everything connects via links
- **9 slash commands** — Daily logging, topic creation, research, and more
- **Multi-tool support** — Works in both Claude Code and OpenCode

## Folder Structure

```
Daily Notes/    → YYYY-MM-DD.md journals
Topics/         → Atomic notes (flat, no subfolders)
MOCs/           → Hub notes linking topics by domain
Projects/       → Active project tracking
Inbox/          → Quick capture, process later
Templates/      → Note templates
```

## Commands

| Command | Purpose |
|---------|---------|
| `/day <entry>` | Add timestamped entry to daily note with auto-linking |
| `/new <topic>` | Create topic with duplicate checking |
| `/inbox <content>` | Quick capture (with args) or process inbox (no args) |
| `/answer <question>` | Query vault knowledge with source citations |
| `/brainstorm <topic>` | Generate ideas grounded in vault context |
| `/resource <url>` | Convert URL to summarized vault note |
| `/research <topic>` | Web search + vault synthesis |
| `/task <description>` | Add task (with args) or manage tasks (no args) |
| `/save` | Git commit and push |

## Quick Start

1. Clone this vault
2. Open in Obsidian
3. Use Claude Code or OpenCode with the vault
4. Start with `/day` to log something

## Tag System

**Type tags:** `#daily`, `#topic`, `#project`, `#resource`, `#moc`

**Domain tags:** `#cybersec`, `#linux`, `#ai`, `#networking`, `#programming`, `#devops`

**Status tags:** `#active`, `#archived`, `#stub`

## Philosophy

- **Link-first** — Everything connects via wiki links
- **Brief > verbose** — Fragments OK, no essays
- **Capture now, organize later** — Inbox handles quick thoughts
- **Flat is better** — Topics/ has no subfolders, ever

## MOCs (Maps of Content)

- `MOCs/Cybersecurity MOC.md` — Security, pentesting, CTFs
- `MOCs/Linux MOC.md` — Linux admin, bash, servers
- `MOCs/AI MOC.md` — AI, ML, LLMs, tools

## Requirements

- [Obsidian](https://obsidian.md/)
- [Claude Code](https://github.com/anthropics/claude-code) or [OpenCode](https://github.com/opencode-ai/opencode)
- opencode
