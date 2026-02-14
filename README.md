# OpenClaw Agent Workspace

Your personal AI agent workspace. Fork this repo to get started with OpenClaw.

## Quick Start

1. **Fork this repository** to your GitHub account
2. **Edit the files** to personalize your agent:
   - `SOUL.md` — Your agent's personality
   - `USER.md` — Information about you
3. **Connect to OpenClaw** — Use your repo URL when spawning agents

## Files

| File | Purpose |
|------|---------|
| `SOUL.md` | Agent personality, values, communication style |
| `USER.md` | Info about you (timezone, preferences, context) |
| `MEMORY.md` | Long-term memory (agent-maintained) |
| `TOOLS.md` | Notes about external tools and workflows |
| `AGENTS.md` | Workspace rules and conventions |
| `HEARTBEAT.md` | Periodic check instructions (optional) |

## How It Works

Your agent uses this workspace as its "home base":

- **Reads** these files at session start for context
- **Updates** MEMORY.md with important learnings
- **Creates** daily logs in `memory/YYYY-MM-DD.md`
- **Commits** changes back to your repo (if configured)

## Customization

Make it yours:

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/openclaw-workspace

# Edit the files
# ... customize SOUL.md, USER.md, etc ...

# Commit your changes  
git add -A && git commit -m "Personalize my agent"
git push
```

## Learn More

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [ClawHub Skills](https://clawhub.com) — Add capabilities
- [Discord Community](https://discord.com/invite/clawd)

---

Built with [OpenClaw](https://openclaw.ai) ✧
