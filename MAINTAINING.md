# Maintaining the plugin

| Folder | Host | Holds |
|---|---|---|
| `anthropic/` | Claude Code and Claude (directory path) | `.claude-plugin/plugin.json`, `.mcp.json` |
| `openai/` | ChatGPT and Codex (portal ZIP) | `plugin.json`, `mcp.json` (Agent Plugins format) |

Both carry the same skill, README, LICENSE and icon. `scripts/sync` copies
them from one source each (the skill comes from the MoonHeron CLI in mono,
`crates/moonheron-cli/src/commands/agent/skill.md`), and `scripts/build` zips
each folder into `dist/`. Edit the sources, never the copies.

`README.md` is the listing description, so it speaks to users only; notes
for maintainers go here. This file is not synced.

The Claude directory publishes each commit on `main` as a version. CI
(`check`) requires both manifests' `version` to agree and to rise with every
merge, the copies to match their sources, and `claude plugin validate
--strict` to pass.
