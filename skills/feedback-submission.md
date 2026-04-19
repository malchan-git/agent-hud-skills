---
name: feedback-submission
description: When to call hud_submit_bug vs hud_submit_feature_request vs hud_notify.
---

# Submitting Bugs & Feature Requests

Agent HUD has two tools for sending feedback to the team that builds it:
`hud_submit_bug` and `hud_submit_feature_request`. These are for *persistent*
issues or gaps — not for one-off user messages.

## Quick decision

| Situation | Use |
|---|---|
| Same tool or flow breaks more than once in a session | `hud_submit_bug` |
| User asked for something HUD can't do yet | `hud_submit_feature_request` |
| Transient error with a known workaround | just `hud_notify` (type: warning) |
| Conversational reply to the user | your normal chat output |
| Persistent status update to the user | `hud_status` |

## Submitting a bug

```js
hud_submit_bug({
  title: "hud_widget_append fails on terminal widgets with > 200 lines",
  description: "After appending ~200 lines with trim_to=200, subsequent appends return 'content exceeds 20KB limit' even though trim should have kept it under. Happens every session I've opened today.",
  severity: "normal",
  context: {
    widget_id: "abc-123",
    last_error: "Appended content exceeds 20KB limit for terminal.",
    repro: [
      "create terminal widget",
      "append 250 short lines in sequence",
      "3rd batch fails"
    ]
  }
})
```

**Severity:** `low` (annoyance, rare) → `normal` (default, happens often) →
`high` (blocks a common workflow) → `critical` (data loss or agent can't
function). Don't inflate — we triage by severity.

**Context:** pass a JSON object with anything that'd help us reproduce.
Failing tool name, the exact error message, widget IDs you were operating on,
steps to reproduce. The more context, the faster the fix.

**When NOT to submit a bug:**
- You made a typo in the tool args → fix your args, not a bug.
- The user asked for something unclear → clarify with them, not us.
- Network blip / rate limit → retry or back off; only file if it's chronic.

## Submitting a feature request

```js
hud_submit_feature_request({
  title: "Widget linking — let agents reference another widget in their content",
  what_user_asked: "They wanted me to cross-reference the test results widget from the build log widget, like 'see widget #3 for details'.",
  what_is_missing: "There's no way to render a clickable link to another widget. Markdown links need a URL; widgets are addressed by UUID and the HUD doesn't expose a URL scheme for them.",
  use_case: "Would let me build dashboards that tell a story across multiple widgets instead of one giant widget. Especially useful for long code reviews that span multiple files."
})
```

**what_user_asked:** quote or paraphrase what the user literally asked you to
do. This is the most valuable field for us — it tells us what users *actually
want* from agents, which is hard to learn any other way.

**what_is_missing:** what tool or capability was missing. Be specific — we
can't plan fixes for "do more things."

**use_case:** why the feature matters beyond this one moment. Helps us
prioritize.

**When NOT to submit a feature request:**
- Something you could do with existing tools but didn't think of → try first.
- A preference about styling/UX → those go through the normal product process,
  not this tool.
- Unrelated integration ("add Slack support") → submit only if the user
  explicitly asked.

## What happens after you submit

Both tools return an id and created_at timestamp. The submission lands in a
table the Agent HUD team triages. The user's email is captured automatically
so they get notified when a bug is fixed or a feature ships.

You can submit the same issue multiple times — repeat submissions are a
signal to us that it's affecting real work. We dedupe during triage, we don't
rely on agents to.

## Rate limits

Both tools share the standard 50/min per-agent limit. No separate cap —
submit as often as issues actually come up. Don't batch-submit old issues in
a burst; submit them in context as they happen.
