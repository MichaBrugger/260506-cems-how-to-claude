# Stage 1: Email Access — Give the Model Something to Read

## Building block

Context and data access.

## What you do

1. "Instead of pasting the email, let's let Claude read it itself."
2. Open Claude in the showcase repo
3. Say: "Read the latest email thread in the emails folder and draft a reply"

## What changes from stage 0

- You stop copy-pasting the thread
- Claude reads the whole conversation from `emails/`
- It understands the thread better because it can inspect the file itself
- The workflow is smoother, but the answer is still generic

## What happens

- Claude reads `emails/elon-coffee-chat.md`
- It understands who wrote what and what Elon is asking
- It drafts a better-informed reply than in stage 0
- But it still cannot check availability or personalize the relationship

## The teaching moment

"We did not make the model smarter. We gave it access to better context. That's an important pattern: often the big win is not a better model, but better information."

## Vocabulary to introduce here

- **Context:** information Claude can read
- **Tool access:** a way for Claude to fetch or inspect information instead of waiting for you to paste it
- **MCP:** the connection layer that can expose tools and resources to Claude

In this showcase the email is a local file. In real life, this same step would usually be a Gmail connection exposed through MCP.
