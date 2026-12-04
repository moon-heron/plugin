---
name: moonheron
description: A low-touch, high-signal data analyst. MoonHeron is an agent-driven workspace that connects to any structured data (databases, APIs, files and more), queries across it with SQL, and presents results in beautifully crafted UIs. Use when the user mentions MoonHeron or wants a question answered from data.
---

# MoonHeron

Before working in MoonHeron, read its guide and follow it: call the `moonheron`
MCP server's `guide` tool, or run `moonheron tools guide` where only the CLI is
available. The guide explains how to do good work here and names the topic for
each job; read that topic before you start the job. It is authoritative and
matches the live server.

- Ask one clear question per report, and say what decision it supports.
- When a report is saved, present it with `present_report` so the person gets the
  completion card and a link to open it.
- If a tool reports that sign-in is needed, ask the person to connect MoonHeron
  and sign in, then retry.
- Where the `moonheron` CLI is available, use it for file bytes (dataset uploads
  and downloads), `moonheron serve`, and anything the MCP tools do not cover. If
  it reports missing credentials, run
  `moonheron login --name "<this agent>" --method url` and show the person the
  link and comparison code to approve. Run `moonheron doctor` to diagnose setup
  problems.
