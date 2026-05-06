# Stage 5: The Evening Planner — The Employee Works While You Sleep

## Building block

Agents / scheduled execution — the employee works proactively, without being asked.

## What you do

1. "What if you didn't have to trigger any of this? What if Claude reviewed everything every evening and had your day planned by morning?"
2. Show the planner skill file
3. Show the sample output — a pre-built `daily-plan.md` that represents what you'd wake up to
4. Optionally run it live to show it pulling from all sources

## What changes from stage 4

- You don't trigger anything — it runs on a schedule (every evening at 8pm)
- It doesn't just handle one email — it reviews EVERYTHING: all emails, full calendar, all todos, your brain
- It makes judgment calls: what's urgent, what can wait, what to reschedule, what to prep for
- It routes smartly: is this personal or work? Which calendar? Which todo list?
- The output is a plan for tomorrow, ready when you wake up

## What happens

- Claude reads ALL emails in `emails/` → what needs replies, what's new, what's urgent
- Reads `calendar/next-week.md` → what's scheduled tomorrow
- Reads `brain/` → context on people you're meeting, projects that are relevant
- Reads `todos/` → what's outstanding, what's due
- Produces `daily-plan.md`:
  - Tomorrow's schedule with prep notes
  - Emails that need replies (with drafted replies)
  - Tasks prioritized by urgency
  - Flags and suggestions ("You have back-to-back meetings 10–3, consider moving the 1:1 with Lisa")

## The teaching moment

"This is the fully onboarded employee. Every building block is in play: data access, calendar, knowledge base, playbook, and now autonomy. They review your world every evening and have a plan ready by morning. And you built it piece by piece — each stage took five minutes."

## What's in the branch

- `README.md`
- `emails/elon-coffee-chat.md`
- `emails/lisa-research-update.md` — a second email thread (more data for the planner)
- `calendar/next-week.md`
- `brain/people/elon.md`
- `brain/people/lisa-chen.md` — notes on Lisa (she appears in the plan)
- `brain/projects/ai-tutoring-platform.md`
- `todos/2025-05-06.md`
- `skills/email-reply.md`
- `skills/evening-planner.md` — the planner skill
- `daily-plan.md` — sample output (what you'd wake up to)

## The planner skill

`skills/evening-planner.md`:

```markdown
# Skill: Evening Planner

Review everything and plan tomorrow. Runs every evening.

## Steps

1. Read all email threads in `emails/` — identify which need replies, which are FYI, which are urgent
2. Read `calendar/` for tomorrow's schedule — note back-to-back meetings, gaps, prep needed
3. Read `brain/people/` for context on anyone you're meeting or emailing tomorrow
4. Read `brain/projects/` for anything related to tomorrow's meetings or active threads
5. Read `todos/` for outstanding tasks — what's due tomorrow, what's overdue
6. Produce `daily-plan.md` with:
   - **Schedule:** Tomorrow's events with prep notes and relevant context
   - **Email drafts:** Replies for threads that need a response
   - **Tasks:** Prioritized list — what to tackle, what can wait
   - **Flags:** Anything that needs attention (conflicts, overdue items, things to reschedule)
   - **Suggestions:** Smart routing (personal vs. work), time optimization, prep reminders
```

## Sample output

`daily-plan.md`:

```markdown
# Daily Plan — Thursday, May 8

Planned by Claude, Wednesday evening.

---

## Your day

| Time | Event | Prep |
|------|-------|------|
| 10:00–11:00 | Team standup | Nothing special — standard sync |
| 14:00–15:30 | ☕ Coffee with Elon Musky | See below |
| (rest of afternoon) | Open — deep work or catch-up | |

### Coffee with Elon — prep notes

- He's working on an AI tutoring platform for underserved communities (see [[ai-tutoring-platform]])
- You mentioned adaptive learning and personalized content generation last time — he was very interested
- **Action you owe him:** intro to Lisa Chen (learning science lead). She's done field work in similar contexts.
- Suggested talking points: Lisa intro, offline/low-bandwidth LLM challenges, open-source model options
- He's sharp and cares about impact — skip the pitch, go straight to substance

---

## Emails to send

### Reply to Elon (coffee confirmation)
> Hey Elon, Thursday at 2pm works perfectly. There's a good spot on Kärntner Straße — I'll send the details.
> I'll bring along some thoughts on the adaptive learning side, and I'll loop in Lisa Chen from our team beforehand — she's done great work in exactly the space you're exploring.
> Looking forward to it!

**Status:** Draft ready. Review and send.

---

## Tasks

- [x] ~~Reply to Elon re: coffee~~ → draft above
- [ ] **Intro Elon to Lisa Chen** — send a short email connecting them before Thursday
- [ ] Prep 2-3 talking points on adaptive learning for the coffee chat
- [ ] Review Lisa's research update email (came in yesterday, not urgent)

---

## Flags

- 🟡 You owe Elon the intro to Lisa — do it tomorrow morning so she has time to respond before Thursday
- 🟢 Thursday afternoon is open after coffee — good time for deep work or to follow up on anything from the meeting
```

## Demo tip

You probably don't want to actually run a scheduled task live. Instead: show the skill file, show the sample output, and say "This is what was waiting for me this morning." Walk through the plan — the audience sees how it pulled from every data source. The pre-built output IS the demo.

## The meta point

"Every piece of this existed in separate places — emails, calendar, notes, tasks. Claude just connected them. That's what 'building a system' means: not one magic tool, but small building blocks that compound. And you could build this in an afternoon."
