# HEARTBEAT.md - Periodic Checks

*Optional: Define what your agent should check during heartbeat pulses.*

---

## How Heartbeats Work

When enabled, your agent periodically wakes up and checks this file. Use it for:
- Reminders and recurring tasks
- Inbox monitoring  
- Proactive notifications

## Checklist

*(Uncomment and customize items you want checked)*

```markdown
# - [ ] Check email for urgent messages
# - [ ] Review calendar for upcoming events (next 24h)
# - [ ] Check [specific service] for updates
```

## When to Reach Out

Define conditions for proactive contact:

```markdown
# - Important email from [specific senders]
# - Calendar event in < 2 hours
# - [Service] alert triggered
```

## Quiet Hours

```markdown
# Don't ping between 11pm - 8am unless urgent
```

---

*Remove this file if you don't want heartbeat checks.*
