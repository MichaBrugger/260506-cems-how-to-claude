# Stage 3: Obsidian Brain — Give the Employee a Memory

## Building block

Context / knowledge base — the employee doesn't just have access to systems, they have background knowledge about the people and topics you work with.

## What you do

1. "Claude can read emails and check the calendar. But it doesn't know anything about Elon, his project, or what we've discussed before. Let's fix that."
2. Open Claude in the showcase repo (now has `emails/` + `calendar/` + `brain/`)
3. Say: "Read the latest email thread from Elon, check my calendar for next week, and check my notes about him. Draft a reply that suggests a time and references anything relevant from my notes."

## What changes from stage 2

- Claude now knows background context about the person emailing
- The reply isn't just scheduling — it's personal and adds value
- It picks up on shared interests, past conversations, things worth bringing up
- This is what a real assistant would do: check your files before replying

## What happens

- Claude reads the email → Elon wants coffee, Tuesday or Wednesday
- Claude reads the calendar → suggests Thursday 2–4pm
- Claude reads `brain/people/elon.md` → sees notes about his ed-tech project, that he's exploring AI tutoring, and that Andrew offered to intro him to someone
- Drafts a reply: suggests Thursday, mentions "I'll bring along those thoughts on the adaptive learning approach I mentioned — and I still owe you that intro to Lisa from the learning science team"
- One prompt, three data sources, a reply that actually sounds like it came from someone who knows this person

## The teaching moment

"Same employee, same tools — but now they've read the briefing file before the meeting. This is what your Obsidian vault, your Notion, your notes app becomes: a brain the AI can access. The reply went from scheduling to relationship-building."

## What's in the branch

- `README.md`
- `emails/elon-coffee-chat.md` — the email thread
- `calendar/next-week.md` — the week's schedule
- `brain/people/elon.md` — notes about Elon
- `brain/projects/ai-tutoring-platform.md` — notes on the ed-tech project he mentioned

## The brain files

`brain/people/elon.md`:

```markdown
# Elon Musky

**Met:** CEMS AI summit, April 2025
**Company:** Musky Ventures
**Role:** Founder — exploring ed-tech space

## Notes

- Working on an AI-powered tutoring platform for underserved communities
- Very interested in adaptive learning — asked me about personalized content generation
- Background in fintech, pivoting into education
- I mentioned our work on AI-assisted curriculum design — he was keen to hear more
- Offered to intro him to Lisa Chen (our learning science lead) — haven't done it yet
- Good energy, sharp questions, not a typical tech bro — actually cares about the impact side

## Last interaction

April 15 — quick chat after my talk. Exchanged emails. He said he'd reach out about coffee.
```

`brain/projects/ai-tutoring-platform.md`:

```markdown
# AI Tutoring Platform (Elon's project)

**Status:** Early stage — exploring, not building yet
**Related person:** [[elon]]

## What I know

- Adaptive tutoring for students in low-resource settings
- Exploring using LLMs to generate personalized lesson content
- Key challenge: making it work offline or low-bandwidth
- He's looking at open-source models for cost reasons
- Mentioned partnerships with NGOs in Southeast Asia

## Why this is interesting to us

- Overlaps with our curriculum generation research
- Potential collaboration if he moves forward
- Lisa Chen would be the right person to connect him with — she's done field work in similar contexts
```

## Demo tip

Show the brain files briefly before running the prompt. Let the audience read the notes. Then run it — they'll see Claude weave in the intro to Lisa and the adaptive learning discussion naturally. The "wow" is that Claude sounds like it actually knows this person, because it does.

## The meta point

"You probably already have notes like this somewhere — in Notion, Obsidian, Google Docs, even just a folder of text files. The building block here isn't the tool, it's connecting your existing knowledge to the AI. Your notes become the AI's memory."
