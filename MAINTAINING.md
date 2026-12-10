# Maintaining the plugin

| Folder | Host | Holds |
|---|---|---|
| `anthropic/` | Claude Code and Claude (directory path) | `.claude-plugin/plugin.json`, `.mcp.json` |
| `openai/` | ChatGPT and Codex (portal ZIP) | `plugin.json`, `mcp.json` (Agent Plugins format) |

Both carry the same skill, README, LICENSE and icon. `scripts/sync` copies
them from one source each (the skill's source is
`anthropic/skills/moonheron/SKILL.md`), and `scripts/build` zips each folder
into `dist/`. The skill stays short, with no CLI or guide instructions: the
Claude directory's policy check refused those in 0.1.7, and the server's own
instructions already point Claude to `guide`. It no longer copies the
MoonHeron CLI's skill in mono. Edit the sources, never the copies.

`README.md` is the listing description, so it speaks to users only; notes
for maintainers go here. This file is not synced.

The Claude directory publishes each commit on `main` as a version. CI
(`check`) requires both manifests' `version` to agree and to rise with every
merge, the copies to match their sources, and `claude plugin validate
--strict` to pass.
