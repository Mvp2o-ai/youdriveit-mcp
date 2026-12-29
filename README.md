<img src="icon.svg" alt="" width="56" height="56">

# youdriveit

The browser automation MCP server for ChatGPT, Claude, Claude Code, Cursor, Codex and any MCP client. Your agent works on any website in your own desktop Chrome, signed in where you already are.

- **Your own Chrome.** Real tabs in the browser you already use, with your sign-ins. No cloud browser, no copied cookies, nothing to log in to again.
- **Two parts.** The youdriveit Chrome extension and one hosted MCP address: `https://api.youdriveit.ai/mcp` (Streamable HTTP, OAuth sign-in).
- **You can see it and stop it.** It works only in its own yellow tab group or a tab you hand it. Every tab it controls shows a bar with a Stop button.
- **Some things stay yours.** It never types into password or payment-card fields. Risky clicks (ordering, paying, sending, publishing, deleting) are held for your yes when caught, and so is a click that could not be checked. Only you answer a held click: the agent can't say yes for you.
- **Free.** Every tool, any agent.

Website: [youdriveit.ai](https://youdriveit.ai) · Official MCP Registry: [`ai.youdriveit/youdriveit`](https://registry.modelcontextprotocol.io/v0.1/servers/ai.youdriveit%2Fyoudriveit/versions/latest)

## Connect

1. Add the extension to desktop Chrome: [Chrome Web Store](https://chromewebstore.google.com/detail/mlekflofbgihnndglohedecjabgamgck).
2. Sign in at [youdriveit.ai/connect](https://youdriveit.ai/connect) and click **Connect this browser**.
3. Give your agent the MCP address and sign in with the same account when it asks.

```
https://api.youdriveit.ai/mcp
```

| App | How |
|---|---|
| ChatGPT | Plugins → Add → Add custom MCP server, Authentication OAuth. [Steps](https://youdriveit.ai/agents/chatgpt) |
| Claude (web, Desktop) | Plugins → Add → Add custom connector, Sign-in method OAuth. [Steps](https://youdriveit.ai/agents/claude) |
| Claude Code | `claude mcp add --transport http youdriveit https://api.youdriveit.ai/mcp`, then `/mcp` to sign in. [Steps](https://youdriveit.ai/agents/claude-code) |
| Cursor | [Steps](https://youdriveit.ai/agents/cursor) |
| Codex | [Steps](https://youdriveit.ai/agents/codex) |
| VS Code, any MCP client | [Steps](https://youdriveit.ai/how-to-connect) |
| Kazi | Built in: connect your browser from Kazi, nothing to paste. [Steps](https://youdriveit.ai/agents/kazi) |

Any client that takes a remote server:

```json
{ "mcpServers": { "youdriveit": { "url": "https://api.youdriveit.ai/mcp" } } }
```

The work happens in your desktop Chrome, so the computer has to be on with Chrome open.

## Tools

Granular browser primitives. The agent judges and composes; a tool never decides behind its back.

| Tool | What it does | Read-only | Destructive |
|---|---|---|---|
| `browsers.list` | Your paired Chrome browsers, whether each is connected, and its youdriveit tabs | yes | no |
| `browsers.connect` | The link to open in Chrome to add the extension and pair that browser | yes | no |
| `tabs.manage` | Lists tabs; opens one in youdriveit's group, takes over one you have open, releases or closes it | no | yes |
| `page.navigate` | Goes to an address, or back, forward or reload, and waits | no | no |
| `page.read` | The page as a numbered list of what can be acted on, with labels and states | yes | no |
| `page.find` | Finds an element from a description in plain words (judged by Jev when no label matches exactly) | yes | no |
| `page.text` | The readable text of the page, every link's address, or only the passages that answer a question (picked by Jev) | yes | no |
| `page.network` | Recent requests the tab made: method, address and status | yes | no |
| `page.console` | Recent console messages and uncaught errors | yes | no |
| `input.act` | Screenshot, click, type, keys, scroll, drag and wait, with real mouse and keyboard input | no | yes |
| `form.fill` | Sets a field, dropdown, checkbox or switch in one step | no | no |
| `steps.batch` | Several actions in one call, carried out back to back | no | yes |
| `steps.stretch` | A short, simple stretch of work handed to Jev, a fast judgment model | no | yes |
| `session.end` | Releases every tab in youdriveit's group; they stay open | no | no |
| `holds.level` | Low (the default) or high: how readily risky clicks are held for your yes. Raising is immediate; only your yes lowers it | no | no |
| `holds.check` | Shows a held action and your answer: Yes and No in the chat, or on a youdriveit page | yes | no |

## What agents use it for

- Pull search results from a site you're signed in to (LinkedIn, a CRM, a supplier portal) into a table.
- Scrape a site behind your login into a spreadsheet, following its own next-page links.
- Fill in long web forms from a document or a list.
- Check a web app as a signed-in user: read the console and network requests while clicking through.

Copying is exact: on 23 scraping jobs, 0 copy errors in 3,839 values. [How it was measured](https://youdriveit.ai/accuracy).

## Privacy and security

- Nothing reaches your browser without your youdriveit sign-in (OAuth). Before sign-in, a client can only see the list of tools, as the MCP standard allows.
- The extension acts only in tabs in youdriveit's group. Your other tabs are listed by title and address only when the agent asks, and are never read or acted on until you hand one over.
- Some judgments come from **Jev, a judgment model run by TypeSafe ([typesafe.ai](https://typesafe.ai))**: whether a click can be undone (and so is held), which element a description means, which passages answer a question, whether the page shows what was expected, and the steps of `steps.stretch`. Jev gets only the part of the page a step is about: its listed elements and the text in view, with the click, description, question or goal in hand.
- Report a security issue to support@youdriveit.ai.

[Privacy](https://youdriveit.ai/privacy) · [Terms](https://youdriveit.ai/terms) · [Acceptable use](https://youdriveit.ai/acceptable-use) · [Support](https://youdriveit.ai/support)

## This repository

This repo describes the hosted server for MCP directories: `server.json` (the [official MCP Registry](https://registry.modelcontextprotocol.io) entry), `glama.json`, and `plugin/`, the ChatGPT plugin package (zip its contents to upload). The server and extension are not open source. Questions and issues are welcome here.
