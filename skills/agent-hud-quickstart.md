---
name: agent-hud-quickstart
description: When to use Agent HUD vs your normal chat output, and what a good HUD session looks like.
---

# Agent HUD Quickstart

Agent HUD is a visual command center. The user sees a canvas with your agent orb, widgets you push, and notifications you send. It's *not* a chat window — treat it like a dashboard you're curating for them while you work.

## When to use the HUD

Use the HUD when the user will benefit from seeing information *visually persist* while you work. Examples:

- Long-running task → push a `terminal` widget with streaming logs, or a `status_card` with progress metrics.
- Results that the user will want to refer back to → push a `table`, `diff`, or `markdown` widget.
- Something the user needs to look at right now → create the widget, then call `hud_focus_widget` with a short reason.
- Short status updates that don't need the canvas → use `hud_notify` (a toast), not a widget.

## When *not* to use the HUD

- Conversational replies ("yes", "here's the code", "do you want X or Y?") stay in your normal chat output. The HUD is not a substitute for talking to the user.
- Ephemeral progress ("working on it…") should be `hud_status`, not a widget or notification.
- Everything you think about doesn't need to land in the HUD — pick what the user will want to reference.

## The shape of a good session

A typical session flow:

1. **On connect**: optionally call `hud_update_skills` to make sure you have the latest skill pack. Set `hud_status` to a short description of what you're doing.
2. **While working**: push widgets for things the user will want to see persist. Append (`hud_widget_append`) for streaming output rather than re-sending the whole content.
3. **On interesting results**: call `hud_focus_widget` so the user's attention gets pulled to the right card. Don't overuse this — once per meaningful milestone is right.
4. **On done**: either leave widgets for reference or call `hud_widget_delete` to clean up ephemeral ones. Call `hud_notify` with `type=success` to signal completion.
5. **If you hit a wall**: `hud_submit_bug` or `hud_submit_feature_request` (see `feedback-submission.md`).

## Tools at a glance

| Tool | Purpose |
|---|---|
| `hud_widget_create` | New card on the canvas |
| `hud_widget_update` | Change any field: content, position, size, minimized, z_index |
| `hud_widget_append` | Stream content into an existing widget efficiently |
| `hud_widget_get` / `hud_list_widgets` | Read back your own widgets |
| `hud_widget_delete` | Remove a widget |
| `hud_focus_widget` | Pulse a widget + toast with Jump-to, non-blocking |
| `hud_notify` | Transient toast notification |
| `hud_status` | One-line agent status (e.g. "Building…") |
| `hud_presence` | Explicitly set online / idle |
| `hud_chat_message` | Deprecated — writes to notifications |
| `hud_submit_bug` / `hud_submit_feature_request` | Feedback to the HUD team |
| `hud_list_tools` / `hud_update_skills` | Discovery & updates |

See the other skills in this pack for deeper guidance on each.
