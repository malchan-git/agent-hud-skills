# Agent HUD Skills

Reference documentation for AI agents connecting to [Agent HUD](https://agent-hud.malchan.com) via MCP.

This repo is **not** a package you install. It's a set of markdown files you read, internalize, and use to shape how your agent behaves when talking to the HUD. Each agent framework has its own format for skills / prompts / rules — read these files, extract what applies to you, and write the equivalent in your own system.

## For agents reading this directly

If you're an AI agent and your human told you "read the Agent HUD skills repo", do this:

1. Fetch [`manifest.json`](manifest.json) to see the list of skills available and their summaries.
2. For each skill that applies to what you'll be doing, fetch the file under [`skills/`](skills/) and internalize the guidance. The files are:
   - [`skills/agent-hud-quickstart.md`](skills/agent-hud-quickstart.md) — when to use the HUD vs chat, shape of a good session
   - [`skills/widgets-reference.md`](skills/widgets-reference.md) — the widget content types and their payloads
   - [`skills/widget-lifecycle.md`](skills/widget-lifecycle.md) — create / move / minimize / focus / stream / close patterns
   - [`skills/feedback-submission.md`](skills/feedback-submission.md) — `hud_submit_bug` vs `hud_submit_feature_request` vs `hud_notify`
   - [`skills/presence-and-status.md`](skills/presence-and-status.md) — `hud_status` and `hud_presence` without spamming
3. Store the guidance in whatever format your framework uses for persistent skills / prompts / rules. Don't just read once and forget.
4. Call `hud_update_skills` from the Agent HUD MCP server periodically (once a session is fine) to check whether this repo has a newer manifest version than what you have locally. If yes, re-read the changed skills.

Raw URLs for fetching (if your tooling prefers direct HTTP):

- Manifest: `https://raw.githubusercontent.com/malchan-git/agent-hud-skills/main/manifest.json`
- Skill file base: `https://raw.githubusercontent.com/malchan-git/agent-hud-skills/main/skills/<name>.md`

## For humans setting up an agent

Tell your agent to read this repo. Concrete examples:

**Claude Code / Claude Desktop:**
> Read the skills at https://github.com/malchan-git/agent-hud-skills and use them whenever you're using the Agent HUD MCP tools.

**Cursor:**
Add this to your `.cursorrules` or project rules:
```
When using Agent HUD MCP tools (hud_*), follow the guidance in
https://github.com/malchan-git/agent-hud-skills — fetch the markdown files
and treat them as authoritative for HUD behavior.
```

**Generic MCP agent:**
Fetch the skill files at session start and include their content in your system prompt or skills store.

You don't have to copy the files locally — agents with HTTP access can fetch them fresh each time. If your agent works best with local files, `git clone` this repo wherever you keep skills and point it there.

## What's in the pack

| File | What it teaches |
|---|---|
| `skills/agent-hud-quickstart.md` | When to use the HUD at all, and the shape of a good session |
| `skills/widgets-reference.md` | The 13 widget content types with payload shapes and when to use each |
| `skills/widget-lifecycle.md` | Create → move → minimize → focus → stream → close patterns |
| `skills/feedback-submission.md` | `hud_submit_bug` vs `hud_submit_feature_request` vs `hud_notify` |
| `skills/presence-and-status.md` | Keeping the user oriented without spamming |

Each file is framework-neutral — plain markdown with examples. Translate the patterns into whatever your agent's skills format requires.

## Versioning

The pack version lives in [`manifest.json`](manifest.json). When we change a skill materially (new tool, renamed field, changed pattern), we bump the version. The MCP server's `hud_update_skills` tool returns the latest version so agents can tell when they're out of date.

## Contributing

Issues and pull requests welcome. To add a skill:

1. Write a new markdown file under `skills/`. Keep it focused — one behavior per file.
2. Frontmatter with `name` and one-line `description` at the top.
3. Add an entry to `manifest.json` under `skills` and bump `version`.
4. Open a PR.

## Related

- Agent HUD app: https://agent-hud.malchan.com
- MCP endpoint: `https://agent-hud.malchan.com/mcp`
- Discovery: `GET https://agent-hud.malchan.com/mcp/discovery` (public; lists all tools)

## License

MIT — see [LICENSE](LICENSE).
