# UserJot

[UserJot](https://userjot.com) is customer support and product feedback software for SaaS teams. It puts in-app live chat, forwarded support email, an AI support agent (Juno), a built-in Help Center, public feedback boards, a public roadmap, and a changelog in one workspace with flat workspace pricing and no per-seat or per-resolution fees.

## What is included

- **Customer support inbox & live chat:** In-app widget chat and forwarded support email in one shared queue, with teammate assignment, internal notes, live presence, snooze, reminders, and real-time translation on Pro.
- **Juno AI support agent:** Answers questions from your published Help Center, crawled docs, and uploaded files, hands off to your team when needed, captures confirmed feature requests straight from chat onto your board, and drafts Help Center updates from resolved conversations.
- **Help Center:** Public knowledge base in Markdown across 15 languages (AI translation on Pro), searchable inside your app widget, with one-click import from Zendesk, Intercom, or crawled URLs.
- **Feedback boards, roadmap, and changelog:** Public and private boards with guest voting, status-driven public roadmap, automatic voter notifications when work ships, Linear integration on Starter and Pro, and release notes linked to completed requests.
- **REST API, signed webhooks, and remote MCP server:** Included on every plan, including Free (signed webhooks on Pro).

## Pricing

Every new workspace starts with a 14-day Pro trial with no card required.

| Plan | Monthly | Yearly | Team & scope | Included conversations |
| --- | --- | --- | --- | --- |
| **Free** | $0 | $0 | 2 admins, 2 boards, 10 Help Center articles, live chat + Juno, API & MCP | 100 / month |
| **Starter** | $39 / mo | $32 / mo | Unlimited teammates, 5 boards, custom domain, forwarded email, Linear, unlimited Help Center articles | 300 / month ($0.10 extra) |
| **Pro** | $119 / mo | $99 / mo | Unlimited teammates & boards, branding removal, JWT SSO, 5 forwarding inboxes, 15-language AI translation, 10 signed webhooks | 1,500 / month ($0.08 extra) |

A conversation counts at most once per calendar month on the first real answer from Juno, a teammate, or your API. Spam, unanswered chats, away replies, and internal notes never count. Full details at [userjot.com/pricing](https://userjot.com/pricing).

## Connect your AI coding agent over MCP

UserJot runs one remote HTTP MCP server at `https://api.userjot.com/v1/mcp` with browser OAuth sign-in (no API key required) on every plan, including Free.

**Claude Code:**

```bash
claude mcp add --transport http --scope user userjot https://api.userjot.com/v1/mcp
```

**Cursor** (`~/.cursor/mcp.json` or one-click install under `Settings -> MCP & API`):

```json
{
  "mcpServers": {
    "userjot": {
      "url": "https://api.userjot.com/v1/mcp"
    }
  }
}
```

**Codex:**

```bash
codex mcp add userjot --url https://api.userjot.com/v1/mcp
```

## Public repositories

- **[UserJot/userjot-plugin](https://github.com/UserJot/userjot-plugin):** MCP server config, skills, and plugin manifests for Claude Code, Cursor, Codex, ChatGPT, and VS Code.
- **[UserJot/userjot-ios](https://github.com/UserJot/userjot-ios):** Native Swift SDK for embedding UserJot feedback boards, roadmaps, and changelogs in iOS and macOS apps.

## Links

- Website: https://userjot.com
- Pricing: https://userjot.com/pricing
- MCP server: https://userjot.com/mcp
- Help Center & docs: https://feedback.userjot.com/help
- Public feedback board: https://feedback.userjot.com
