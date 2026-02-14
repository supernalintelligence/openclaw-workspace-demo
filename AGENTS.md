# AGENTS.md - Your Agent Workspace

Welcome to your OpenClaw agent workspace! This folder is your agent's home.

## Getting Started

1. **Edit SOUL.md** — Define who your agent is
2. **Edit USER.md** — Tell your agent about yourself  
3. **Start chatting** — Your agent will learn and adapt

## Workspace Structure

```
workspace/
├── AGENTS.md      # This file - workspace rules
├── SOUL.md        # Your agent's personality
├── USER.md        # Info about you
├── MEMORY.md      # Long-term memory (agent maintains)
├── TOOLS.md       # Tool notes and preferences
├── HEARTBEAT.md   # Periodic check instructions (optional)
└── memory/        # Daily memories (auto-created)
```

## Memory System

Your agent wakes up fresh each session. These files provide continuity:

- **MEMORY.md** — Curated long-term memories (like a journal)
- **memory/YYYY-MM-DD.md** — Daily logs of what happened

Your agent will update these automatically as you work together.

## Safety Defaults

- ✅ Reading files, exploring, organizing — always safe
- ✅ Web searches, research — always safe
- ⚠️ Sending emails, posts, external actions — agent asks first
- ⚠️ Destructive operations — agent asks first

Adjust in SOUL.md as trust develops.

## Customization

Make this workspace yours:
- Add project-specific instructions
- Create custom memory structures
- Define workflows in TOOLS.md
- Set up heartbeat checks in HEARTBEAT.md

Your agent learns from how you use it. The more context you provide, the more helpful it becomes.
