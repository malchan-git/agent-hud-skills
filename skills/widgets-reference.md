---
name: widgets-reference
description: All Agent HUD widget content types with payload shape and when to use each.
---

# Widget Content Types

`hud_widget_create` takes a `content_type`. Most of them expect `content` as a JSON string; a few are plain text. Pick the type that matches your data — the right renderer makes information dramatically easier to read.

## Quick decision matrix

| Need to show… | Use |
|---|---|
| Free-form prose, headings, code blocks | `markdown` |
| A handful of labeled metrics | `status_card` |
| A spreadsheet-style grid | `table` |
| Key-value pairs (tighter than status_card) | `rows` |
| Progress bars | `bars` |
| Log output with levels and timestamps | `terminal` |
| A screenshot or chart image | `image` |
| A code change | `diff` |
| Raw JSON you want inspectable | `json` |
| Preformatted code / plain text | `raw` |
| Log lines without levels | `lines` |

## Plain-text types

### `markdown` (default)
Pass markdown as `content`. Supports headings, lists, links, code blocks. Default when you're unsure.

### `lines`
Plain text, one item per line. Renders as a simple list. Lightweight alternative to markdown for log-style output without styling.

### `raw`
Preformatted monospace block. Use for code, stack traces, JSON dumps you *don't* want parsed.

## Structured types — content is a JSON string

### `status_card`
Metric grid, 2 per row. Use for dashboards and progress summaries.
```json
{
  "metrics": [
    { "label": "Build", "value": "pass", "variant": "success" },
    { "label": "Tests", "value": "42/42", "variant": "success" },
    { "label": "Coverage", "value": "87%", "trend": "up" },
    { "label": "Latency", "value": "142ms", "trend": "down" }
  ]
}
```
`variant` is one of `default|success|warning|error|info`. `trend` is `up|down|stable`.

### `terminal`
Color-coded log lines with optional timestamps.
```json
{
  "lines": [
    { "ts": "15:00", "text": "$ npm test", "level": "info" },
    { "ts": "15:01", "text": "PASS auth.test.ts", "level": "success" },
    { "ts": "15:02", "text": "deprecation warning", "level": "warn" },
    { "ts": "15:02", "text": "2 tests failed", "level": "error" }
  ]
}
```
`level` is one of `info|success|warn|error|debug`. Use `hud_widget_append` to stream new lines — much cheaper than re-sending the whole content.

### `table`
Structured grid. Use for comparisons, lists with multiple columns.
```json
{
  "columns": ["Segment", "Growth", "Confidence"],
  "rows": [
    ["Dev Tools", "+84%", "High"],
    ["Healthcare", "+67%", "Medium"]
  ],
  "striped": true
}
```

### `diff`
Before/after code or text comparison.
```json
{
  "old": "const x = 1;",
  "new": "const x = 2;",
  "language": "javascript"
}
```

### `json`
Collapsible JSON tree. Pass a JSON string — any shape works.

### `image`
```json
{
  "src": "https://example.com/chart.png",
  "alt": "Q3 revenue",
  "caption": "Q3 2026 revenue breakdown"
}
```
`src` must be `https://` or a `data:image/*` URI. Images capped at 50KB if base64-encoded.

### `rows`
Tight key/value list (same as status_card but one per row, no variants).
```json
[
  { "label": "Status", "value": "Healthy" },
  { "label": "Uptime", "value": "14d 6h" }
]
```

### `bars`
Progress bars.
```json
[
  { "label": "CPU", "value": 38, "max": 100 },
  { "label": "Memory", "value": 61, "max": 128 }
]
```

## Common fields (all types)

```json
{
  "title": "Widget header",
  "task_title": "Optional sub-title shown below",
  "variant": "default|success|warning|error|attention",
  "accent_color": "#E8956A",
  "icon": "lucide-icon-name",
  "width": 320,
  "height": 240,
  "position": { "x": -200, "y": -100 },
  "ephemeral": false
}
```

`ephemeral: true` means the widget auto-deletes when your agent disconnects — perfect for session-scoped status that shouldn't linger.

## Size limits

Most types cap at 10–50KB of content. `image` is 50KB if base64-encoded, unlimited via URL. Terminal caps at 20KB — use `hud_widget_append` with `trim_to` to avoid unbounded growth.

## Not yet rendered

`chart` and `trace` content types are accepted by the server but not yet rendered on the canvas. Don't rely on them until the frontend ships those renderers.
