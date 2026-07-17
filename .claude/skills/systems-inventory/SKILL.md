---
name: systems-inventory
description: Use whenever Luke says "look at all our systems", "our systems", "everything we've built", "what do we have running", or asks to reuse/combine existing automations. Loads the master inventory of every bot, poster, and pipeline so nothing gets re-discovered from scratch.
---

# Systems Inventory

Read `/home/luke/.claude/skills/systems-inventory/SYSTEMS.md` — the single source of truth for every system Luke has built.

Rules:
- Do NOT re-explore the codebase to figure out what exists. The file is the answer for "what do we have" questions.
- SYSTEMS.md is a summary, not documentation. If a task requires actually working ON a specific system (debugging it, extending it, integrating with it), go read that system's real files — don't rely on the one-line summary for that.
- Self-updating: at the end of ANY session where a system was built, renamed, deployed, paused, or killed, update its line in SYSTEMS.md before ending. Don't wait to be asked. New systems get a new line under the right category (create a category if none fits).
- Keep entries short: Name, what it does, where it lives, status (LIVE/PAUSED/BUILT-NOT-DEPLOYED), and money relevance.
