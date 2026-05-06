# Stage 0: Raw Claude — No Tools, No Context

## Building block

None. This is the baseline.

## What you do

1. Open Claude in the showcase repo (empty — just a README)
2. Copy the sample email thread below and paste it into Claude
3. Say: "Draft a reply to this email"
4. Copy the reply, go to Gmail, send it manually

## Sample email thread

```
From: elon@musky.com
To: andrew@anthropic.com
Subject: Re: Coffee chat next week?

---

On May 1, andrew@anthropic.com wrote:
> Hey Elon, good to hear from you! Saw your keynote at the AI summit —
> impressive stuff. Would be great to catch up. Let me know what works
> on your end.

On May 1, elon@musky.com wrote:
> Hi Andrew,
>
> I enjoyed your talk at the Claude event last month. I'm working on
> an ed-tech project and would love to pick your brain over coffee
> sometime next week. Are you free Tuesday or Wednesday afternoon?
>
> Best,
> Elon

---

Latest message:

Hey Andrew,

Great — thanks for getting back to me! Tuesday or Wednesday afternoon
would be ideal for me. Shall we say somewhere in the city center?
Let me know what time works best and I'll book a spot.

Cheers,
Elon
```

## What happens

- Claude writes a polite but generic reply
- Doesn't know Andrew's tone, schedule, or preferences
- You had to manually copy-paste the whole thread
- You have to manually go to Gmail and send it
- You'd probably rewrite half of it before sending

## The teaching moment

"This is how most of you use Claude today. Copy, paste, rewrite, send. It works, but you're doing all the heavy lifting. The employee showed up on day one with zero onboarding."

## What's in the branch

- `README.md` — that's it. The emptiness is the point.
