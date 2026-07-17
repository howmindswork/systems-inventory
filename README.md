<p align="center">
  <img src="hero.png" width="100%" alt="systems-inventory: one file, every system">
</p>

<h1 align="center">systems-inventory</h1>

<p align="center">A Claude Code skill that stops your agent from re-discovering your own codebase every single session.</p>

<p align="center">
  <a href="https://x.com/intent/follow?screen_name=REPLACE_ME">Follow on X for more free skills</a>
  ·
  <a href="https://github.com/howmindswork">More skills from this account</a>
</p>

---

Sounds small. It isn't. If you've built more than a couple of bots or automations, you already know the tax: opening a fresh Claude Code session and re-explaining what you have, every time, forever.

## The problem

Every new session starts blank. Ask "what do we have running" and your agent goes exploring your repo from scratch, burning tokens and time it didn't need to burn, to rediscover things it already figured out last week.

## The fix

One skill, one file:

- `SKILL.md` triggers on things like "look at all our systems," "what do we have," or "reuse an existing automation."
- It points the agent at a single `SYSTEMS.md` inventory instead of letting it re-explore.
- The skill tells the agent to keep `SYSTEMS.md` updated itself, at the end of any session where something changed. You never touch it by hand.

## Quickstart

```bash
# copy the skill into your project (or ~/.claude/skills for global use)
cp -r .claude/skills/systems-inventory ~/.claude/skills/

# create your own SYSTEMS.md next to it (empty is fine, or ask Claude
# to build the first version by scanning your repo once)
touch ~/.claude/skills/systems-inventory/SYSTEMS.md
```

Next session, say "look at all our systems." It just knows.

## Why this matters

Every re-explanation is wasted tokens and wasted time. This skill turns a recurring cost into a one-time setup.

## License

MIT. Take it, adapt it, ship it.

---

<p align="center">More free Claude Code skills coming from this account. <a href="https://x.com/intent/follow?screen_name=REPLACE_ME">Follow along on X</a> or <a href="https://github.com/howmindswork">star our other repos</a>.</p>
