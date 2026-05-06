# Stage 5: Evening Planner — From Reactive Assistant to Proactive System

## Building block

Automation and orchestration.

## What you do

1. "What if Claude did not wait for instructions, but prepared tomorrow for you every evening?"
2. Show `skills/evening-planner.md`
3. Show `daily-plan.md` as the sample output
4. Optionally run: "Run the evening planner for tomorrow"

## What changes from stage 4

- Claude now reviews the whole environment, not just one email
- It checks both calendars, all emails, the brain, and Todoist
- It synthesizes tasks, drafts, prep notes, and flags into one output
- The system becomes proactive instead of purely reactive

## What happens

- Claude reads all email threads
- Claude checks `CEMS-Business` and `CEMS-Private`
- Claude reads notes about Elon and Lisa
- Claude checks Todoist for overdue and upcoming tasks
- It produces `daily-plan.md` with schedule, prep notes, reply drafts, priorities, and flags

## The teaching moment

"This is the same stack, now orchestrated. The magic is not one giant leap. It is that context, tools, skills, and automation compound."

## Vocabulary to land the lecture with

- **Automation:** a workflow that runs without you manually triggering every step
- **Agentic behavior:** the system can review, decide, and act across multiple steps

The core takeaway is that useful AI systems are built from small building blocks: model, context, tools, skills, and automation.
