# Stage 2: Calendar Data — Give Them Another Tool

## Building block

Tools stacking — more data sources = more capability, same employee.

## What you do

1. "Elon asked for Tuesday or Wednesday. Let's give Claude access to the calendar so it can actually check."
2. Open Claude in the showcase repo (now has `emails/` + `calendar/`)
3. Say: "Read the latest email thread in the emails folder, check my calendar for next week, and draft a reply suggesting a time that works"

## What changes from stage 1

- Claude now cross-references two data sources in one prompt
- The reply includes a real answer based on actual availability
- Still generic tone — but the content is actually useful now

## What happens

- Claude reads `emails/elon-coffee-chat.md` → sees Elon wants Tuesday or Wednesday afternoon
- Claude reads `calendar/next-week.md` → sees Tuesday afternoon is blocked, Wednesday has a gap
- Drafts a reply: "Wednesday unfortunately doesn't work, but I'm free Thursday between 2–4pm"
- One prompt, two data sources, an actually useful reply

## The teaching moment

"Each data source is a puzzle piece. The employee now has access to two systems and can cross-reference them. You added one folder and the reply went from 'sounds great, let me check' to 'Wednesday is packed, but Thursday 2–4pm works.' In real life, this is a Calendar MCP — same principle."

## What's in the branch

- `README.md`
- `emails/elon-coffee-chat.md` — the email thread
- `calendar/next-week.md` — the week's schedule

## The calendar file

`calendar/next-week.md`:

```markdown
# Calendar — Week of May 11

## Monday
- 09:00–10:00 — Team standup
- 14:00–15:30 — Product review

## Tuesday
- 10:00–11:30 — Board prep meeting
- 13:00–17:00 — Strategy offsite (city center)

## Wednesday
- 09:00–09:30 — 1:1 with Lisa
- 11:00–12:00 — Investor call
- 14:00–16:00 — Workshop: Q3 planning

## Thursday
- 10:00–11:00 — Team standup
- (afternoon free)

## Friday
- 09:00–12:00 — Deep work block (no meetings)
- 15:00–16:00 — Weekly wrap-up
```

## Demo tip

Show the calendar file briefly — "Tuesday afternoon is blocked, Wednesday has a workshop until 4. Let's see if Claude figures that out." The audience should be impressed that it navigates the constraints and suggests Thursday instead of blindly saying yes to Tuesday/Wednesday.
