# systems-inventory

A Claude Code skill that stops your agent from re-discovering your own codebase every session.

## The problem

Every new Claude Code session starts blank. If you've built a bunch of bots, scripts, or automations, the agent has to re-explore your repo (or you have to re-explain) every single time you ask "what do we have running" or "can we reuse the X bot for this."

That's wasted tokens and wasted time, every session, forever.

## The fix

One skill, one file:

- `SKILL.md` triggers whenever you say things like "look at all our systems," "what do we have," or "reuse an existing automation."
- It points the agent at a single `SYSTEMS.md` inventory file instead of letting it re-explore.
- The skill instructs the agent to keep `SYSTEMS.md` updated itself, at the end of any session where something changed. You never touch it by hand.

## Install

1. Copy `.claude/skills/systems-inventory/` into your own project (or `~/.claude/skills/` for a global skill).
2. Create your own `SYSTEMS.md` next to `SKILL.md` (start empty, or ask Claude to build the first version by scanning your repo once).
3. Done. Next session, say "look at all our systems" and it just knows.

## Why this matters

If you're running more than a couple of automations, you already know the tax: explaining your own stack to your own agent, over and over. This skill turns that into a one-time cost.

## License

MIT. Take it, adapt it, ship it.
