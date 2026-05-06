# Stage 1: Local Emails — Give the Employee Access to Email

## Building block

Tools / data access — the employee can now read information themselves.

## What you do

1. "Instead of copy-pasting, let's give Claude access to the emails directly"
2. Open Claude in the showcase repo (now has an `emails/` folder with the thread)
3. Say: "Read the latest email thread in the emails folder and draft a reply"

## What changes from stage 0

- You don't copy-paste anything — Claude reads the email files itself
- It picks up the full thread context (who said what, the history)
- The reply is still generic (no preferences yet), but the workflow is smoother
- In real life, this would be a Gmail MCP — same idea, the model reads the data itself

## What happens

- Claude reads `emails/elon-coffee-chat.md`
- It sees the full thread: Elon's first email, Andrew's reply, Elon's follow-up
- It drafts a reply to the latest message
- Still generic tone, but it understands the conversation

## The teaching moment

"You just gave the employee access to a system. They can now pull information themselves instead of you handing it to them. In real life, this is a Gmail MCP — one config line. Here we're using local files, but the principle is the same."

## What's in the branch

- `README.md`
- `emails/elon-coffee-chat.md` — the full email thread as a file

## The email file

`emails/elon-coffee-chat.md`:

```markdown
# Email Thread: Coffee chat next week?

**From:** elon@musky.com
**To:** andrew@anthropic.com
**Subject:** Re: Coffee chat next week?

---

### Message 1 — May 1, from Elon

Hi Andrew,

I enjoyed your talk at the Claude event last month. I'm working on
an ed-tech project and would love to pick your brain over coffee
sometime next week. Are you free Tuesday or Wednesday afternoon?

Best,
Elon

---

### Message 2 — May 1, from Andrew

Hey Elon, good to hear from you! Saw your keynote at the AI summit —
impressive stuff. Would be great to catch up. Let me know what works
on your end.

---

### Message 3 — May 2, from Elon

Hey Andrew,

Great — thanks for getting back to me! Tuesday or Wednesday afternoon
would be ideal for me. Shall we say somewhere in the city center?
Let me know what time works best and I'll book a spot.

Cheers,
Elon
```

## Demo tip

Show the email file briefly — "This is what a Gmail MCP would return. We're simulating it with a local file." Then run the prompt and let them see Claude pick up the full thread context.
