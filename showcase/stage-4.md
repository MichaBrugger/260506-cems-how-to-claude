# Stage 4: Skills and Follow-Ups — Turn It into a Playbook

## Building block

Skills and workflow standardization.

## What you do

1. "We've been describing the task each time. Let's turn that into a reusable playbook."
2. Show `skills/email-reply.md`
3. Run: "Use the email-reply skill on the latest thread from Elon"

## What changes from stage 3

- You no longer have to describe each step in the prompt
- The skill tells Claude which sources to check and in what order
- Todoist is now part of the workflow
- Claude can create follow-up tasks so nothing gets dropped

## What happens

- Claude reads the skill file
- It reads the email, calendar, and brain context
- It checks the Todoist project `CEMS Showcase`
- It drafts the reply
- It creates the meeting and prep blocker
- It creates follow-up tasks like the Lisa intro

## The teaching moment

"A skill is not a new model. It is a repeatable operating procedure. You are packaging your way of working so Claude can apply it consistently."

## Vocabulary to reinforce here

- **Skill:** a reusable playbook, often just written in Markdown
- **Workflow:** the ordered sequence of checks and actions Claude should perform

This is where the system becomes transferable: once the playbook exists, Claude can reuse it on the next similar task.
