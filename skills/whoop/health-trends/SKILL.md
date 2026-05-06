---
name: whoop-health-trends
description: Analyze health trends over time from Whoop. Use when the user asks about patterns, averages, trends, or comparisons over multiple days. Trigger on phrases like "how's my sleep been", "recovery trend", "this week vs last week", "am I improving", "health trends", or any request about health patterns over time.
---

# Health Trends from Whoop

Analyze health patterns over a period of days using the Whoop MCP server.

## Tools

Use the `get_health_trends` tool from the Whoop MCP server. Parameters:

| Parameter | Format | Default | Purpose |
|---|---|---|---|
| `days` | integer | 7 | Number of days to look back |
| `metrics` | comma-separated | all | Filter: `sleep`, `hrv`, `recovery`, `strain` |

## Steps

### 1. Determine the period and metrics

- "this week" → `days=7`
- "last month" → `days=30`
- "last 2 weeks" → `days=14`
- "how's my sleep been?" → `days=7, metrics="sleep"`
- "recovery trend" → `days=7, metrics="recovery"`
- No specific metric → omit `metrics` (returns all)

### 2. Call the tool

Call `get_health_trends` with the resolved params. The tool returns averages, ranges, and trend direction.

### 3. Present and interpret

Return the tool output. Add brief interpretation if helpful:
- Recovery trending down + strain trending up → might be overtraining
- Sleep efficiency dropping → worth investigating sleep hygiene
- HRV improving → recovery capacity is growing

Keep interpretation brief and non-prescriptive. This is context, not medical advice.

## Not Authenticated?

If the tool returns an authentication error, tell the user to run the `authenticate` tool from the Whoop MCP server and follow the OAuth flow.
