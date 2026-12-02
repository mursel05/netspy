# Netspy

[![npm](https://img.shields.io/npm/v/netspy)](https://www.npmjs.com/package/netspy)
[![license](https://img.shields.io/npm/l/netspy)](./LICENSE)

**Website:** [netspy-js.vercel.app](https://netspy-js.vercel.app)

![Netspy panel showing live server-side requests](https://raw.githubusercontent.com/mursel05/netspy/main/docs/demo.gif)

Wrap any dev command and watch its server-side requests live, in a
DevTools-style network panel in your browser — even though those requests
never touch the browser's own Network tab.

```bash
netspy npm run dev
#    opens http://127.0.0.1:4000 with a live list of every request
#    your server process makes (SSR data fetching, RSC loaders, etc.)
```

## Features

- **Zero config:** prefix your usual command, no code changes or SDK.
- **Framework-agnostic:** patches global `fetch` and `http`/`https`, so it works with Next.js, Remix, Express or plain Node 18+.
- **DevTools-style panel:** live list with method, URL, status and duration; click a row for headers, request body and timing.
- **Failures stand out:** 4xx/5xx and network errors (DNS, connection refused) are highlighted.
- **AI-ready:** a read-only MCP server lets Claude, Cursor or VS Code answer questions from your real traffic.
- **Local only:** the panel listens on `127.0.0.1`; MCP output redacts auth headers, cookies and tokens.

## Install & use

```bash
npm install -g netspy

netspy npm run dev                # default port 4000
netspy -p 9000 npm run dev        # specify a port
netspy node server.js             # run a custom server script
netspy next dev -p 3001           # flags after the command go to the command
netspy PORT=3001 node server.js   # set env vars for the command (works on Windows too)
netspy "npm run build && npm start"  # one quoted argument runs through your shell
netspy --no-open npm run dev      # don't open a browser
```

| Option | Description |
| --- | --- |
| `-p, --port <n>` | Panel port (default `4000`). If it's taken, the next free port is used. |
| `--no-open` | Don't open the panel in your browser. |
| `-h, --help` | Show help. |
| `-v, --version` | Show the version. |

NetSpy only reads its own options **before** the command; everything after the
command name is passed to the command unchanged. Use `--` if your command
itself starts with a dash.

Open the printed URL (it also tries to auto-open your default browser).
Every server-side request call made by the wrapped process — at boot,
during SSR, in route handlers, anywhere — shows up as a row with method,
URL, status, and duration. Click a row for details. Use the filter box to
narrow by URL. "Clear" wipes the current session's log (in every open tab).

The panel only listens on `127.0.0.1` and rejects requests for other host
names, because captured traffic contains auth headers and cookies. NetSpy's
exit code is the wrapped command's exit code.

## MCP server (let AI agents read your captured requests)

Netspy can expose what it captured to any [MCP](https://modelcontextprotocol.io)-compatible
client (Claude Desktop, Claude Code, Cursor, VS Code, …) so you can ask things like
_"why is my API request failing?"_ and the agent answers from your **real** captured
traffic instead of guessing.

```
 your dev server ──(patched fetch/http/https)──▶ netspy <cmd>  ──▶ panel + GET /__entries
                                                                          ▲  (127.0.0.1 only)
 AI client ◀──stdio / MCP──▶ netspy mcp  ─────────────────────────────────┘
```

### Setup

1. Start your app through Netspy as usual:

   ```bash
   netspy npm run dev
   ```

2. Point your MCP client at `netspy mcp`. It auto-detects the running Netspy
   panel on ports 4000–4019; if you started Netspy with `-p 9000`, add
   `--port 9000`.

**Claude Desktop / Cursor / any client using `mcpServers` JSON**

```json
{
  "mcpServers": {
    "netspy": {
      "command": "npx",
      "args": ["-y", "netspy", "mcp"]
    }
  }
}
```

With a fixed port: `"args": ["-y", "netspy", "mcp", "--port", "9000"]`.

**Claude Code**

```bash
claude mcp add netspy -- npx -y netspy mcp
```

**Running from a local checkout**

```bash
node /path/to/netspy/bin/netspy.js mcp
```

> `netspy mcp` only reads data; it does not start your app. Start
> `netspy <your command>` first. If it isn't running, tools return an error
> that says so.

### Tools

All tools are read-only and return JSON: `get_requests`, `get_failed_requests`,
`get_slow_requests`, `get_request_details` and `analyze_network_activity`.

See [docs/mcp.md](./docs/mcp.md) for tool parameters, example prompts, the
security and redaction model, and the architecture.

## Limitations

- History is in memory (max 1000 entries) and resets when Netspy restarts.
- Only requests made by the wrapped process are captured, and only the request
  side of bodies; response bodies are not captured.
- Binary, stream and `Blob` request bodies are shown as a size summary, and
  text bodies are truncated to 64 KB.
- With several Netspy instances running, auto-detect picks the lowest port;
  use `--port` to choose one.

## Development

```bash
npm install
npm test        # unit, integration and end-to-end tests (node:test, no extra deps)
```
