# Yowl

Yowl is a shared inbox for small teams, and this plugin makes Claude a member of it. Claude works from your organisation's own addresses: it lists what's new, searches mail, reads whole conversations and their transcribed attachments, drafts replies for you to review. Yowl allows your agent to manage files, projects and respond in team chat via MCP or the API.

## What's here

- **The Yowl connector** (`.mcp.json`) — the hosted MCP server at `https://yowl.io/mcp`. You sign in to your Yowl account through OAuth the first time your agent connects.
- **The Yowl skill** (`skills/yowl/SKILL.md`) — how Claude should work with Yowl: what to read first, when to offer a draft, when a send needs your yes, and how to reach the REST API for what the tools cannot do.

## Use it

You need a Yowl account at [yowl.io](https://yowl.io) — sign-up is free with no credit card. Install the Yowl MCP plugin, connect Yowl when asked, then ask Claude things like "What came in this week?", "Draft a reply to Jeff" or "Has any supplier changed their bank details?". You decide with a single checkbox if your agent can send email or just draft.

## Data

The plugin sends requests only to Yowl at `yowl.io`: the MCP connector, and the Yowl REST API. MCP allows reading and writing markdown files. You can approve a token for a task the MCP tools cannot do - like writing other file types into your account. What Yowl records and why: [yowl.io/privacy](https://yowl.io/privacy).

## Source

The Yowl server is hosted and closed-source; this repository holds the instructions for MCP and API access — the latest version of the skill is available at [yowl.io/SKILL.md](https://yowl.io/SKILL.md). Docs for your agent: [yowl.io/agents/docs](https://yowl.io/agents/docs). Support: hi@yowl.io.
