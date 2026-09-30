---
name: triage-inbox
description: Review and organize conversations in a connected Swoop inbox. Use when the user asks to prioritize, archive, reopen, save for later, or mark monitored conversations handled.
argument-hint: "[status, topic, or period]"
---

# Triage the Swoop inbox

Use Swoop's shared inbox statuses carefully and make proposed changes easy to review.

1. Use `get_briefing` or `search_conversations` to identify the requested scope. Do not silently broaden it.
2. Present a compact proposal grouped by recommended status: `new` (reopen), `assigned` (save for later), `acted` (handled), or `archived`.
3. Explain each recommendation from the available evidence. `acted` records inbox handling and is not proof that anyone published a reply.
4. Ask for confirmation before applying status changes unless the user already gave an explicit, unambiguous instruction naming the target conversations and statuses.
5. Before each write, call `get_conversation` for the current revision. Then call `update_conversation_status` with that revision. If a revision is stale, re-read it rather than overwriting a teammate's change.
6. Report exactly which items changed and which did not. Never claim that triage publishes, messages, runs a new scan, or changes monitoring settings.
