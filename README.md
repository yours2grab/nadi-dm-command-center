# Nadi — DM Command Center (Claude skill)

A Claude Code skill that turns your LinkedIn DM inbox into a daily command center. Open it each morning and it does three things:

1. **Today** — the follow-ups due today (the threads that should "pop up"), plus what you're waiting on and fresh connections.
2. **The Ready 5** — five warm people you may have missed, scored and capped so it's a doable daily action.
3. **A built-in DM coach** — draft the next message on a diagnose-don't-pitch ladder, find people, recall a past thread, or ask how the DM system works.

## How it works

- **Reads only.** It never sends and never archives a thread.
- **Human-in-the-loop.** Nothing is drafted or written without your explicit per-message yes.
- **Visible follow-ups.** Reminders live in a local ledger that keeps the thread in sight, instead of a reminder that hides it.

## Layout

```
SKILL.md            entry point — the 4 modes + guardrails
config.json         all tunables (weights, thresholds, paths)
product.md          plain-language product spec
references/
  dm-flow.md        the Open → Diagnose → Offer → Close stage template + voice rules
  ranking.md        Today buckets + the Ready 5 scoring
data/
  ledger.json       your visible follow-up ledger (starts empty)
```

## Install

Drop the folder into your Claude Code skills directory (e.g. `.claude/skills/nadi/`) and invoke it with `/nadi` (or "dm command center").

It uses the [Kondo](https://trykondo.com) MCP to read your LinkedIn threads. Paths in `config.json` are examples — point them at your own vault.

## The DM method

The coach runs a simple ladder: **how it works → is it working → what's broken → want help → book.** No pitch until the other person names the problem themselves. Full template in `references/dm-flow.md`.

---

Built with [Claude Code](https://claude.com/claude-code).
