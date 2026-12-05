# MoonHeron plugin

MoonHeron is a workspace your assistant can hand analysis to. Ask a question and
it imports the data it needs, from uploads, public sources such as FRED and the
US Census, or connected services. It runs SQL across those sources and builds a
report with charts, maps and tables. When the report is ready, you get a card
with a link to open it, share it, or rerun it as a recipe on fresh data.

This plugin connects the hosted MoonHeron MCP server
(`https://desk.moonheron.com/mcp`, OAuth sign-in) and adds the `moonheron`
skill, which points the assistant at the server's own guide.

## What the tools can change

Besides reading your workspace and running queries, MoonHeron's tools can:

- **Delete:** sessions, saved reports, recipes, uploaded files, session
  files, provider connections and stored credentials. They can also cancel a
  running query.
- **Publish and share:** make a saved report viewable by anyone with its
  link, or change who in your organization can see a recipe.
- **Change access:** invite people to your organization by email, grant or
  revoke organization roles, and set which teams can use a provider
  connection.
- **Send:** organization invitation emails, and feedback to the MoonHeron
  team.
- **Connect to outside services:** store credentials for services you connect
  (for example Stripe or PostHog) and fetch data from them.

MoonHeron's tools never make payments.

## Install

Claude Code:

```text
/plugin marketplace add moon-heron/plugin
/plugin install moonheron@moonheron
```

Claude (web and desktop): add the connector `https://desk.moonheron.com/mcp`
under Settings → Connectors. ChatGPT: install MoonHeron from the plugin
directory.

| Folder | Host | Holds |
|---|---|---|
| `anthropic/` | Claude Code and Claude (directory path) | `.claude-plugin/plugin.json`, `.mcp.json` |
| `openai/` | ChatGPT and Codex (portal ZIP) | `plugin.json`, `mcp.json` (Agent Plugins format) |

Both carry the same skill, README, LICENSE and icon. `scripts/sync` copies
them from one source each (the skill comes from the MoonHeron CLI), and
`scripts/build` zips each folder into `dist/`.

- Docs: https://moonheron.com/guide.md
- Support: https://moonheron.com/support.html (support@moonheron.com)
- Privacy: https://moonheron.com/privacy.html
- Terms: https://moonheron.com/terms.html

## License

MIT; see [LICENSE](LICENSE). MoonHeron and the heron logo are trademarks of
MoonHeron, Inc. and are not licensed under MIT.
