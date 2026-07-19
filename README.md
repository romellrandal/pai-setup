# PAI Setup

A personal AI infrastructure running 24/7 on a VPS, built to hold full life context and act on it autonomously.

Forked from [danielmiessler/Personal_AI_Infrastructure](https://github.com/danielmiessler/Personal_AI_Infrastructure) and extended with a custom automation layer called PULSE.

---

## What This Is

Most AI tools are chatbots. You open them, ask a question, close them. Context resets every session.

This is different. PAI runs continuously on a Linux VPS. It knows your goals, your priorities, your current state. It sends a voice brief every morning, logs patterns in real time, and runs automated pipelines without you in the loop.

The underlying model is Claude. The infrastructure is the build.

Two alternatives were considered before landing here. Hermes is a multi-agent orchestration layer that solves a coordination problem. The constraint at the start was not coordination, it was memory and action. Building orchestration on top of nothing would have been engineering for a problem that didn't exist yet. Using Claude directly via the API was the other option — faster to start, but no persistent context, no file system access, no always-on daemon. PAI provided the scaffolding that neither alternative had: a structured way to hold life context and act on it continuously.

---

## Architecture

```
                        You (Telegram / SSH)
                               |
                        ┌──────▼──────┐
                        │   Telegram   │  morning brief, check-ins,
                        │   Module     │  todo updates, content delivery
                        └──────┬───────┘
                               |
                        ┌──────▼──────┐
                        │    PULSE     │  always-on daemon
                        │   Daemon     │  cron scheduler + job runner
                        └──────┬───────┘
                               |
              ┌────────────────┼─────────────────┐
              |                |                  |
       ┌──────▼──────┐  ┌──────▼──────┐  ┌───────▼──────┐
       │  Claude SDK  │  │  Bun Runtime │  │  systemd     │
       │  (claude     │  │  (job scripts│  │  (keeps PULSE│
       │   --print)   │  │   in TypeScript)│  alive on VPS)│
       └──────┬───────┘  └─────────────┘  └──────────────┘
              |
       ┌──────▼──────────────────────────────┐
       │              PAI Files               │
       │  TELOS/ TODOS/ JOURNAL/ SNAPSHOT/    │
       │  CONTENT/ CAREER_CAPTURES/ PAI_LOG/  │
       └─────────────────────────────────────┘
```

**Stack:**
- VPS: Linux, always on
- Runtime: Bun (TypeScript job scripts)
- AI: Claude via Claude Code SDK (`claude --print`)
- Delivery: Telegram bot
- Process manager: systemd

---

## PULSE Jobs

PULSE is the automation layer. It runs scheduled jobs defined in `PULSE.toml` and delivers output via Telegram.

| Job | Schedule | What it does |
|-----|----------|--------------|
| `daily-focus` | 6:00 AM PT | Generates 1-3 focused todos for the day from current goals and context. Delivered by voice via Telegram. |
| `daily-checkin` | 9:00 PM PT | 3-question mental state and energy check-in. Responses logged to journal. |
| `telos-reminder` | 9:00 AM + 2:00 PM PT | Sends priority stack and active 12-month goals. Keeps the big picture visible mid-day. |
| `supernote-ingest` | Midnight PT | Pulls new handwritten journal pages from Supernote Cloud, OCRs via Claude Vision, routes todos and mental state entries automatically. |
| `sync-hermes-context` | 1:00 AM PT | Reads current PAI state files and regenerates context for Hermes. The plan is to use Hermes in the future for orchestration for workflows.|
| `content-mine-claude` | Monday 8:00 AM PT | Scout: mines new content ideas from internal logs and external trend data. Appends to content queue. |
| `content-draft-claude` | Tue + Fri 7:00 AM PT | Writer, Editor, Publisher: drafts one queue item per run via three sequential Claude subprocesses. Scored against a voice rubric. Delivers final draft via Telegram for review. |

---

## Lessons Learned

These are the real failure modes from running an always-on autonomous system. I spent more time evaluating and I look it as my cost of learning and improving my taste.

**Silent file failures**
The daemon ran inside its own config directory. Claude Code's protection layer blocked every file write at that path, including Bash. The system held a perfect conversation and couldn't act on any of it. The fix: restructure the directory layout and update settings permissions. Time lost: most of a day, because there was no error surfaced.

**Missing environment variables in daemon context**
Telegram dispatches ran on schedule, printed success output, and delivered nothing. One environment variable was missing from the systemd service definition. The job log looked clean. Nothing arrived. Time to diagnose: 40 minutes for one line.

**Stale state after natural language updates**
Saying "that's done" in Telegram did not update the todo file. The system read truth from a file that wasn't being maintained as truth. Live updates required a write-back mechanism, not just a conversation.

**Input channels that lose data silently**
Live check-in responses and reflections in Telegram were not written anywhere. They existed in the chat and were lost between sessions. The most common input channel was the one with no persistence.

**The pattern across all of them:** automated systems don't fail loudly. They log success and deliver nothing. Build observability in from the start, not after the third silent failure.

---

## What's Next

- Daily handwritten notes nightly pipeline (handwritten journal OCR to TODOS + JOURNAL).
- Content calendar planning (scheduling drafted posts, not just producing them)
- Hermes expansion (WhatsApp-based agent layer for real-time orchestration)

---

Built by [Randal Romell](https://github.com/romellrandal)
