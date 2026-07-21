# Ranking — Today buckets + The Ready 5

All weights/thresholds come from `config.json`. This file explains how to apply them.

## Today (the morning glance)

Read UNREAD threads + Kondo reminders (`view: "EVERYTHING"`) + `data/ledger.json`. Sort each thread into exactly one bucket, top to bottom:

1. **Due / overdue** — any `ledger.json` entry whose `due_date` ≤ today. Overdue first. Show name, stage, the one next action. (This is the reminder feature done right: it surfaces the card, it never archives it.)
2. **Waiting on them** — Offer Out or Marinating threads where the last message was yours and it's been ≥ the stage SLA (`follow_up_slas_days`). Show "waiting N days".
3. **Fresh in** — new Connected threads with no opener sent. Prompt: send the opener.
4. **Gap alerts** — threads whose LinkedIn timestamp advanced but no new message body was captured (a possible dropped message). Flag to go check the real thread.
5. **Pulse line** — one line: count per stage + **qualified conversations this week** vs the target (`weekly_targets.qualified_convos` = 3–5). That number is the scoreboard, not likes or connections.

A thread already surfaced in an earlier bucket is not repeated in a lower one.

## The Ready 5 (who you missed)

Purpose: find threads that are **warm and moveable but have no follow-up watching them**, so they don't silently rot. Today shows what's *due*; the Ready 5 shows what's *ready but unwatched*.

**Eligibility filter (all must hold):**
- Temperature is hot or warm (cold excluded).
- Stage is active (not Call/Closed, not Disqualified).
- Last reply was **2–7 days ago** (`staleness_window_days`). Not today (too soon), not 30+ days (dead → Marinating).
- **No active entry in `ledger.json`** (if a follow-up already watches it, Today has it — don't double-surface).

**Readiness score** = weighted sum from `config.json` `ready5_weights`:
```
score = temperature_weight   × temperature_scale[temp]
      + stage_progress_weight × stage_progress_scale[stage]
      + staleness_weight      × staleness_fit      (1.0 mid-window, tapering to edges)
      + icp_tier_weight       × icp_tier_scale[tier]
```
In Conversation and Problem Found score highest on stage (closest to an offer). Tier 1 outranks Tier 2 outranks Tier 3.

**Output:** the top `ready5_cap` (5) threads, each with:
- name, current stage,
- a plain **why-now** line, e.g. *"replied 4 days ago, gap named, no follow-up set."*

Hard cap at 5 — a doable daily action, not a backlog dump. If more than 5 qualify, say how many were held back (no silent truncation).

One tap on any of the 5 hands the thread to the **DM Helper** to draft the next move.
