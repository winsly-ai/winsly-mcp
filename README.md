# Winsly AI: MCP server

Winsly AI is an AI career coach. Its MCP server lets your AI assistant log your work wins as they happen, read your record, check your promotion case against your manager's bar, practice a hard conversation and ask your Winsly advisor, from GitHub Copilot in VS Code, Claude, ChatGPT, Cursor, Gemini CLI or any app that connects to a remote MCP server.

This repository describes the hosted server, for directories and for people setting it up. The server runs at winsly.ai, and its code isn't published here.

| | |
|---|---|
| Server URL | `https://winsly.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE (dynamic client registration and client metadata documents), or an access key |
| MCP Registry | `ai.winsly/winsly` |
| Account | A Winsly account: 7 days free, then $20 a month ([pricing](https://winsly.ai/pricing)) |

## What it can do

- **Log a win** the day it happens, in a line, from wherever you're working. Logging and reading your record never use credits.
- **Read your record:** your wins, the bar for your next position and which wins prove each part, your review case, your resumes and your interview stories.
- **Fix your record** when you ask (a duplicate, a person listed twice, a number on a win). It shows what it will change first, and every change can be undone.
- **Ask your Winsly advisor**, which has read your record and knows your bar.
- **Practice a conversation** (a promotion ask, an interview, a hard conversation), typed, and get it reviewed.
- **Draft** a self-review, a manager update, interview stories or a resume tailored to a job.

It never emails anyone for you: a verification request it drafts waits in Winsly until you choose Send. You can connect it read-only by unticking "Let it log wins and make changes" when you sign in. Advisor messages, practice and drafts use credits, the same as in Winsly.

## Set it up

Every app signs in the same way: a Winsly page opens, and you choose **Allow**. Full steps for each app are in the [Winsly Guide](https://winsly.ai/guide/assistants).

### VS Code (GitHub Copilot)

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, paste `https://winsly.ai/mcp` and name it `winsly`. Or add it to your `mcp.json`:

```json
{
  "servers": {
    "winsly": { "type": "http", "url": "https://winsly.ai/mcp" }
  }
}
```

When VS Code asks, allow it to sign in, then choose **Allow** on the Winsly page. Ask Copilot about your wins in chat and it picks Winsly's tools.

### Claude Code

```sh
claude mcp add --transport http winsly https://winsly.ai/mcp
```

Then run `/mcp` in Claude Code, choose winsly and sign in.

### Cursor

Add it from **Customize** in the sidebar, or to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "winsly": { "url": "https://winsly.ai/mcp" } } }
```

### Gemini CLI

```sh
gemini mcp add --transport http -s user winsly https://winsly.ai/mcp
```

### Claude and ChatGPT

Add `https://winsly.ai/mcp` as a custom connector: [Claude](https://winsly.ai/guide/assistants#claude), [ChatGPT](https://winsly.ai/guide/assistants#chatgpt).

### Apps that take a key

In Winsly, **Settings → Connected apps → Use an access key instead** makes a key, shown once. Send it as `Authorization: Bearer <key>`.

## Try it

- "Log a win: I moved the quarterly close from 9 days to 6 by automating the accrual checks."
- "What's on my Next Position bar, and which wins prove each part?"
- "Which of my wins show I can lead without authority?"
- "Summarize my review case for my manager, citing the wins."
- "Ask my Winsly advisor whether this is the cycle to ask for the promotion."

## Support

- Help: https://winsly.ai/guide/help
- Email: support@winsly.ai
- [Privacy](https://winsly.ai/privacy) · [Terms](https://winsly.ai/terms)

Winsly AI is made by We Got Company, Inc., doing business as Winsly AI.
