# MoonHeron plugin

MoonHeron is a workspace your assistant can hand analysis to. Ask a question and
it imports the data it needs, from uploads, public sources such as FRED and the
US Census, or connected services. It runs SQL across those sources and builds a
report with charts, maps and tables. When the report is ready, you get a card
with a link to open it, share it, or rerun it as a recipe on fresh data.

This plugin connects the hosted MoonHeron MCP server
(`https://desk.moonheron.com/mcp`, OAuth sign-in) and adds the `moonheron`
skill, which points the assistant at the server's own guide.

## What the tools can do

Most tools read your workspace or run queries. These are the ones that act,
under each kind of action:

- **Send:** one tool sends a message: feedback to the MoonHeron team.
  MoonHeron sends no email, chat or posts; inviting someone to your
  organization sends no email (they see the offer on MoonHeron's join page).
  Imports, queries and connection checks send requests to services you
  connected, to read data or test the connection (a check sends the stored key
  or token to that service). They never post or write anything there.
- **Publish:** make a saved report viewable by anyone with its link, or
  private again; share a recipe with your whole organization or keep it to
  your team; claim, free or move an organization-wide alias, which changes
  where that link leads. New reports are saved private.
- **Delete:** sessions, saved reports, recipes, uploaded files, session files,
  report sections, provider connections and provider accounts. Some edits
  replace what was there: workspace and session file edits, an import into an
  existing table, and saving a recipe under the alias of the recipe its
  session came from, which deletes that recipe. A running query can be
  cancelled.
- **Pay:** none. No tool makes a payment, buys anything or changes billing.
- **Change access:** offer membership in your organization to an email
  address, grant or revoke organization roles, set which teams can use a
  provider connection, disconnect a provider account, and revoke a provider
  account's access at the provider. A revoke can end more than that account
  (Google's ends every grant the Google account gave MoonHeron), and the
  tool tells the assistant to confirm with you first.

Adding a provider account (for a service you already use, such as Stripe or
PostHog) creates an empty one: you open its MoonHeron page and connect your
account there. The tools never sign up at a service or ask for a key.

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
