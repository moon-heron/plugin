# MoonHeron plugin

MoonHeron is an agent-driven workspace that connects to any structured data (databases, APIs, files and more), queries across it with SQL, and presents results in beautifully crafted reports with charts, maps and tables. Hand it a question; when the report is ready you get a card with a link to open, share, or rerun it on fresh data.

This plugin connects the hosted MoonHeron MCP server
(`https://desk.moonheron.com/mcp`, OAuth sign-in) and adds the `moonheron`
skill, which points the assistant at the server's own guide.

## What the tools can change

Read-only outside MoonHeron. MoonHeron only reads from the databases, APIs and services you connect. It never writes, posts or deletes anything there; the only other thing it can do at a service is remove its own access when you disconnect. Everything the tools change lives inside your MoonHeron workspace.

Inside your workspace, the tools can:
- Delete or overwrite your work: sessions, reports, recipes, files and saved connections.
- Share: publish a report by link (or make it private again), share a recipe with your organization, and change where a named link points.
- Manage access: invite people to your organization, change their roles, and disconnect a service.
- Send: only feedback to the MoonHeron team. Invites don't send email.

You connect a service like Stripe or PostHog by signing in on MoonHeron's own site, never in chat. MoonHeron never makes payments.

## Install

Claude Code:

```text
/plugin marketplace add moon-heron/plugin
/plugin install moonheron@moonheron
```

Claude (web and desktop): add the connector `https://desk.moonheron.com/mcp`
under Settings → Connectors. ChatGPT: install MoonHeron from the plugin
directory.

- Docs: https://moonheron.com/guide.md
- Support: https://moonheron.com/support.html (support@moonheron.com)
- Privacy: https://moonheron.com/privacy.html
- Terms: https://moonheron.com/terms.html

## License

MIT; see [LICENSE](LICENSE). MoonHeron and the heron logo are trademarks of
MoonHeron, Inc. and are not licensed under MIT.
