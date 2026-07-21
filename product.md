# Nadi DM Command Center — Product

*What the `/nadi` skill is, what it shows first, and what it does after. This is the product spec the SKILL.md implements. Plain-language, Virgil-facing.*

---

## What it is

The daily driver over Virgil's LinkedIn DMs. Claude opens it each morning and it does three jobs, in this order: shows today's reminders, surfaces five people he may have missed, and then acts as a built-in DM coach. It reads only. It never sends and never archives a thread. Every draft waits for Virgil's explicit yes.

---

## The first screen (what Claude shows the moment it opens)

**Beat 1 — Reminders of the day.**
The threads due for a follow-up today — the ones that should "pop up in your inbox." Pulled from Nadi's own visible ledger plus any Kondo reminders. Each shows the person, their stage, and the one next action. (These surface the thread; they never hide or archive it.)

**Beat 2 — The Ready 5.**
Five warm people Virgil may have missed — moving conversations with no follow-up watching them, so they don't quietly rot. Each has a one-line "why now" (e.g. "replied 4 days ago, gap named, no follow-up set"). Capped at 5, always a doable list, never a dump.

**Beat 3 — The coach offer.**
Claude then asks, in Virgil's words:
> "Want me to help you with anything, or ask me anything about your inbox?"

That line is the standard close of every first run. From there Virgil can hand it a thread to draft, ask it to find someone, recall a past conversation, or ask how the DM system works.

---

## What the coach can do (after Beat 3)

- **Draft the next move** on any thread — the Open → Diagnose → Offer → Close ladder, in Virgil's voice, never skipping a step, never pitching before the gap is named. Drafts to the Kondo compose on Virgil's yes; Virgil sends.
- **Find people** — "who's at the offer stage?", "which warm threads are Tier 1?", "find that sales coach."
- **Recall a conversation** — "what did I discuss with that sales coach?" — reads the thread + notes and summarizes where it stands.
- **Coach the system** — "when do I ask for the call?", "what do I say at diagnose?" — answers from the DM method.

---

## The rules that never bend

- **Reminders never hide a thread.** Follow-ups live in Nadi's visible ledger, not in Kondo's archiving reminders (which drain the pipeline). A Kondo reminder is set only if Virgil explicitly asks for one on a specific thread.
- **Human-in-the-loop.** Nothing is drafted, noted, or written without Virgil's explicit per-message yes. "go / next / all" means "show me the next thing," not approval.
- **Never sends.** Claude drafts into the compose box; Virgil is always the one who hits send on the real thread.
- **Nothing disappears.** A quiet thread moves to a visible "waiting N days" state, never out of sight.

---

## The three jobs, checked

| # | What Virgil wants | Where it lives |
|---|---|---|
| 1 | See today's reminders (they pop up in the inbox) | Beat 1 — Today / Due-overdue |
| 2 | Five people I might have missed | Beat 2 — The Ready 5 |
| 3 | A DM coach that offers help + answers inbox questions | Beat 3 — the coach offer → Chat/Ask + DM Helper |

---

## Not in this version (on purpose)

- The full Nadi Chrome-extension app (the local-first board). This skill is phase 1 — the working command center and the proof that the daily flow holds. The app is phase 2.
- Voice calibration is still light: the draft wording is tuned off Virgil's content voice plus one real thread. It sharpens as more real threads are read.

---

*Design source of truth: `Nadi — Product.md`, `Nadi — Command Center.md`, `Nadi — DM Training.md` in `Projects/Virgil Agency/Project ideas/Nadi/`.*
