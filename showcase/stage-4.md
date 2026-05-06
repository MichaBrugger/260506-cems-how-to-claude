# Stage 4: Skill + Todos — Write the Playbook

## Building block

Skills — the employee now has a standard operating procedure. You stop explaining the task every time.

## What you do

1. "We've been typing the same prompt over and over. Let's turn it into a reusable playbook."
2. Show the skill file — it's just a markdown file that encodes the workflow
3. Run it: "Use the email-reply skill on the latest thread from Elon"
4. Claude follows the skill: reads email, checks calendar, checks brain, checks todos, drafts reply AND creates a follow-up task

## What changes from stage 3

- You don't write the prompt anymore — the skill IS the prompt
- The skill also creates follow-up tasks (e.g., "intro Elon to Lisa")
- Repeatable: works for any email, not just this one
- It's a markdown file — no code, no infrastructure

## What happens

- Claude reads the skill file → knows the steps to follow
- Reads `emails/elon-coffee-chat.md` → the thread
- Reads `calendar/next-week.md` → Thursday 2–4pm is free
- Reads `brain/people/elon.md` → context about Elon, the owed intro
- Drafts a reply with time + personal context
- Creates `todos/2025-05-06.md` → "Intro Elon to Lisa Chen before Thursday coffee"
- One command, full workflow, plus a task so nothing falls through the cracks

## The teaching moment

"You just wrote a playbook. The employee doesn't need you to explain the task anymore — they have a written procedure. And they're not just replying, they're managing follow-ups. This is a skill: a markdown file that turns a prompt into a repeatable process."

## What's in the branch

- `README.md`
- `emails/elon-coffee-chat.md`
- `calendar/next-week.md`
- `brain/people/elon.md`
- `brain/projects/ai-tutoring-platform.md`
- `skills/email-reply.md` — the skill file
- `todos/` — empty folder, Claude creates tasks here

## The skill file

`skills/email-reply.md`:

```markdown
# Skill: Email Reply

Read an email thread and draft a thoughtful reply.

## Steps

1. Read the email thread from `emails/`
2. Check `calendar/` for availability if scheduling is involved
3. Check `brain/people/` for notes on the sender — past interactions, shared interests, anything relevant
4. Check `brain/projects/` for anything related to topics mentioned in the email
5. Check `todos/` for any existing tasks related to this person or thread
6. Draft a reply that:
   - Addresses what they asked
   - References relevant context from your notes (naturally, not forced)
   - Suggests specific times if scheduling is needed
   - Keeps the tone warm but professional
7. If there are follow-up actions (intros to make, docs to send, things to prepare), add them to `todos/` with a date
```

## The todos file (created by Claude)

`todos/2025-05-06.md`:

```markdown
# Todos — May 6, 2025

- [ ] Intro Elon to Lisa Chen (learning science lead) — before Thursday coffee
- [ ] Prep notes on adaptive learning approach for the meeting
```

## Demo tip

Show the skill file first. "It's just a markdown file — these are the steps." Then run it. The audience sees Claude follow the playbook step by step, and the todo creation is a nice surprise. "It didn't just reply — it also made sure you won't forget the intro."
