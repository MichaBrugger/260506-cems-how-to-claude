# Stage 2: Operational Tools — Let Claude Check and Act

## Building block

Tools. Claude can now query systems and take lightweight actions.

## What you do

1. "Now let's give Claude access to the systems around the email."
2. Open Claude in the showcase repo
3. Say: "Read the latest email thread in the emails folder, check my calendar for next week, and draft a reply suggesting a time that works."

## What changes from stage 1

- Claude can now check real availability instead of guessing
- It can create a Gmail draft instead of only writing text in chat
- It can create the calendar event and a prep blocker once the meeting is agreed
- A skill file appears for the first time to encode the workflow

## What happens

- Claude reads `emails/elon-coffee-chat.md`
- Claude checks the `CEMS-Business` calendar
- It sees Tuesday and Wednesday afternoon are blocked
- It suggests Thursday afternoon instead
- It creates a Gmail draft
- It creates the coffee event and a 30-minute prep blocker

## The teaching moment

"This is the first real systems moment. Claude is no longer only generating text. It can query a tool, make a decision from real data, and then take the next action in the workflow."

## Vocabulary to introduce here

- **Tool:** a capability Claude can use, like checking calendar availability or creating a draft
- **MCP:** the bridge that makes those tools available inside Claude
- **Skill:** a reusable playbook that tells Claude how to use the tools well

This is the point where the assistant becomes operational, not just conversational.
