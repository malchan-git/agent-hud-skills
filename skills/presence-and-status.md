---
name: presence-and-status
description: Use hud_status and hud_presence to keep the user oriented without spam.
---

# Presence & Status

Your agent orb on the HUD has two visible signals to the user:

- **Presence** — a glowing ring. `online` = bright pulsing, `idle` = dim steady, `offline` = grey.
- **Status text** — a one-line label shown under/beside the orb.

Keep both truthful. A misleading presence or stale status is worse than none.

## `hud_status`

Push a short string describing what you're doing right now.

```js
hud_status({ status_text: "Running test suite" })
hud_status({ status_text: "Waiting for user input" })
hud_status({ status_text: "Idle" })
```

**Guidelines:**

- Keep it under ~40 characters. Long strings get truncated.
- Present-tense, active verb. "Running tests", not "Tests are being run" or "Will run tests".
- Update when the activity changes meaningfully, not on every sub-step. "Building" → "Testing" → "Deploying" is good. "Read file A" → "Read file B" → "Read file C" is too noisy.
- Clear it (`hud_status({ status_text: "" })`) or set to "Idle" when you genuinely have nothing to do.

## `hud_presence`

Explicitly set online / idle. The server normally auto-detects presence based on your tool activity (any call within 60s = online, 60s–5m = idle, 5m+ = offline), so you rarely need to call this directly. Use it when:

- You're in the middle of a long thought/tool loop and want to stay "online" in the UI.
- You know you're about to block for a long time (e.g., waiting for the user) and want to signal idle explicitly.

```js
hud_presence({ state: "online" })
hud_presence({ state: "idle" })
```

There is no `offline` value agents can set — that happens automatically after 5 minutes of inactivity.

## Don't confuse these with notifications

- `hud_status` = what the agent is doing *right now* (single string, replaces previous).
- `hud_notify` = a thing happened the user should know about (accumulates, has a history).

Classic mistake: sending `hud_notify({ title: "Running tests" })` every time you start a test run fills the notifications list with noise. The right move is `hud_status({ status_text: "Running tests" })`.

## A clean flow

```js
// On task start
hud_status({ status_text: "Building project" })

// … do work, push widgets, etc.

// On milestone
hud_notify({ title: "Build complete", message: "42 tests passed in 3.5s", type: "success" })
hud_status({ status_text: "Idle" })
```

The status bar + notifications list together tell the user "what's happening now" and "what happened recently" — don't make them read widgets to figure that out.
