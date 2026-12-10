# Maintaining the plugin

| Folder | Host | Holds |
|---|---|---|
| `anthropic/` | Claude Code and Claude (directory path) | `.claude-plugin/plugin.json`, `.mcp.json` |
| `openai/` | ChatGPT and Codex (portal ZIP) | `plugin.json`, `mcp.json` (Agent Plugins format) |

`scripts/sync` copies README, LICENSE and icon from the repo root into
`anthropic/`; `scripts/build` zips each folder into `dist/`. Edit the
sources, never the copies. `anthropic/skills/moonheron/SKILL.md` is its own
source: short, with no CLI or guide instructions, because the directory's
policy check refused those in 0.1.7 (the server's own instructions point
Claude to `guide`).

`openai/` is frozen at 0.1.7 while OpenAI reviews it: sync and CI leave it
alone. Its skill came from the MoonHeron CLI in mono
(`crates/moonheron-cli/src/commands/agent/skill.md`). After the review,
decide whether openai/ takes anthropic's skill and README, and add it back to
sync and CI.

`README.md` is the listing description, so it speaks to users only; notes
for maintainers go here. This file is not synced.

The Claude directory publishes each commit on `main` as a version. CI
(`check`) requires anthropic's `version` to rise with every merge, the
copies to match their sources, and `claude plugin validate
--strict` to pass.
