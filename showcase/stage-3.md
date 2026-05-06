# Stage 3: Personal Brain — Add Relationship Memory

## Building block

Knowledge context.

## What you do

1. "Claude can now check systems. But it still doesn't know the people behind the messages."
2. Open Claude in the showcase repo
3. Say: "Read the latest email from Elon, check my calendar for next week, and check my notes about him. Draft a reply that suggests a time and references anything relevant from my notes."

## What changes from stage 2

- Claude now has access to Andrew's notes in `brain/`
- The reply becomes personal, not just operational
- It can pick up open loops like the promised intro to Lisa
- The same tool setup now produces a more human answer because the context is richer

## What happens

- Claude reads the email thread
- Claude checks the calendar
- Claude reads `brain/people/elon.md` and `brain/projects/ai-tutoring-platform.md`
- It suggests Thursday afternoon
- It references adaptive learning and the promised intro to Lisa Chen naturally

## The teaching moment

"The model did not suddenly become emotionally intelligent. It became informed. This is what your notes, Obsidian vault, Notion docs, and CRM-style relationship context can do for AI."

## Vocabulary to reinforce here

- **Context beats clever prompting:** richer background often matters more than fancier wording
- **Knowledge base / brain:** a body of notes Claude can consult before acting
