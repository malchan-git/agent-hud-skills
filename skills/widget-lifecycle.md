---
name: widget-lifecycle
description: Create, move, resize, minimize, stream, focus, and close widgets cleanly.
---

# Widget Lifecycle

Widgets persist on the user's canvas until you (or they) remove them. Own the full lifecycle — don't just spam `hud_widget_create` and walk away.

## Creating a widget

```js
hud_widget_create({
  title: "Build Pipeline",
  task_title: "CI/CD",
  content_type: "status_card",
  variant: "success",
  width: 320,
  position: { x: -380, y: -180 },
  content: JSON.stringify({
    metrics: [
      { label: "Build", value: "pass", variant: "success" },
      { label: "Tests", value: "42/42", variant: "success" }
    ]
  })
})
```

**Position:** `(0, 0)` is the canvas center. Positive x is right, positive y is down. If you omit `position`, the widget is auto-placed near the last one you created.

**Width/height:** `width` is required-ish (defaults to 280). `height` is optional — omit it and the widget auto-sizes to content.

**Accent color:** defaults to your agent's accent. Override when you want a specific widget to stand out (e.g. `#ff453a` for critical alerts).

## Moving, resizing, minimizing — all via `hud_widget_update`

```js
// Move
hud_widget_update({ widget_id, position: { x: 200, y: 100 } })

// Resize
hud_widget_update({ widget_id, width: 500 })

// Minimize to the dock (user can click the pill to restore)
hud_widget_update({ widget_id, minimized: true })

// Restore from dock
hud_widget_update({ widget_id, minimized: false })

// Bring to front
hud_widget_update({ widget_id, z_index: 999 })

// Maximize (full-bleed): resize + bring forward
hud_widget_update({
  widget_id,
  width: 640, height: 400,
  position: { x: -320, y: -200 },
  z_index: 999
})

// Restore height to auto after maximizing — pass null
hud_widget_update({ widget_id, height: null })
```

Omit any field you don't want to change. Updates are realtime — the canvas animates smoothly.

## Streaming with append

For terminal / lines / markdown widgets that grow over time, use `hud_widget_append` — it's much cheaper than re-sending the full content on every update.

```js
// Create once
const { widgetId } = hud_widget_create({
  title: "Test run",
  content_type: "terminal",
  content: JSON.stringify({ lines: [] })
})

// Then append as output arrives
hud_widget_append({
  widget_id: widgetId,
  content: JSON.stringify([
    { ts: "15:01", text: "PASS auth.test.ts", level: "success" }
  ]),
  trim_to: 200  // keep only the last 200 lines
})
```

For terminal, pass a JSON array of new line objects. For markdown/lines, pass plain text to concatenate. `trim_to` caps line count (terminal) or bytes (markdown/lines).

## Pulling the user's attention

Don't force the viewport. Use `hud_focus_widget` when you've created or updated something the user needs to look at:

```js
hud_focus_widget({
  widget_id,
  reason: "Test failed — needs review"
})
```

This pulses a ring around the widget and shows a non-blocking toast with a "Jump to" button. The user decides whether to pan. Use sparingly — once per meaningful milestone.

If the widget doesn't exist (deleted / stale id), the focus request is silently dropped — no error to catch.

## Reading back

- `hud_widget_get({ widget_id })` — full detail of one widget (content, position, size, all fields).
- `hud_list_widgets({ include_content: false })` — metadata for all your widgets. Useful before an update to check current state without fetching content.

## Closing

- `hud_widget_delete({ widget_id })` — removes it permanently.
- Or set `ephemeral: true` at create time → auto-deletes when your agent disconnects. Perfect for session-scoped progress that shouldn't linger.

## Clean up after yourself

At end of a task, look at what's on the canvas. Delete ephemeral progress widgets; leave final results for reference. A canvas full of stale "build in progress" cards is worse than no widget at all.

```js
// End of session cleanup
const { widgets } = await hud_list_widgets({ include_content: false })
for (const w of widgets) {
  if (w.title.startsWith("[temp] ")) await hud_widget_delete({ widget_id: w.id })
}
```
