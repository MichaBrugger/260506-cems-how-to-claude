---
name: whoop-health-context
description: Get today's health snapshot from Whoop. Use when the user asks about their health, sleep, recovery, strain, HRV, or workout data. Trigger on phrases like "how did I sleep", "what's my recovery", "health check", "how's my body doing", "whoop data", "strain today", or any request about current physical state.
---

# Health Context from Whoop

Retrieve a health snapshot for today (or a specific date/range) using the Whoop MCP server.

## Tools

Use the `get_health_context` tool from the Whoop MCP server. Parameters:

| Parameter | Format | Default | Purpose |
|---|---|---|---|
| `date` | `YYYY-MM-DD` | today | Single day snapshot |
| `start` | `YYYY-MM-DD` | — | Range start (overrides date) |
| `end` | `YYYY-MM-DD` | today | Range end |

## Steps

### 1. Determine the date

- No date mentioned → use today (omit all params, defaults to today)
- "yesterday", "last Tuesday" → convert to YYYY-MM-DD and pass as `date`
- "this week", "last 3 days" → calculate `start` and `end`

### 2. Call the tool

Call `get_health_context` with the resolved params. The tool returns a pre-formatted summary.

### 3. Present the data

Return the tool output directly — it's already formatted as a readable health summary with sleep, recovery, strain, and workout sections.

If the user asks follow-up questions about the data (e.g., "is that good?", "how does that compare?"), use `get_health_trends` to provide context.

## Not Authenticated?

If the tool returns an authentication error, tell the user to run the `authenticate` tool from the Whoop MCP server and follow the OAuth flow.
