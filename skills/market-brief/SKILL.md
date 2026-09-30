---
name: market-brief
description: Review recent conversations already monitored by Swoop and produce a daily or weekly evidence-based market brief. Use when the user asks what needs attention, what customers are discussing, which conversations matter, or for themes and opportunities in their Swoop workspace.
argument-hint: "[period or focus]"
---

# Swoop market brief

Use the Swoop MCP tools to brief the user on conversations already collected in their connected workspace.

1. Call `get_briefing` for the requested period. Default to one day when the user gives no period. Use `get_workspace` when audience, product, voice, or monitoring freshness affects the assessment.
2. Use `search_conversations` to investigate a requested topic or to fill gaps in the briefing. Paginate only when the additional results are needed.
3. Call `get_conversation` before relying on details that are absent from the briefing or search result.
4. Distinguish observed source evidence from inference. Cite the source URL for each material claim, state when evidence was observed rather than posted, and flag stale or missing evidence.
5. Rank attention by relevance, urgency, fit with the workspace context, and whether the item remains unhandled. Do not invent buying intent, customer facts, or product claims.
6. End with a short recommended next-action list. Do not save drafts or change inbox status unless the user separately asks for that change.

Swoop searches its cached monitoring data, not the live web. Never describe these results as a fresh scan.
