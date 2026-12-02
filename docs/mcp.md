# Netspy MCP server

Reference for `netspy mcp`. Setup is in the [README](../README.md#mcp-server-let-ai-agents-read-your-captured-requests).

## Tools

All tools are read-only and return JSON.

| Tool | What it does |
| --- | --- |
| `get_requests` | List captured requests. Filters: `method`, `status` (`404`, `"5xx"`, `"error"`, `"pending"`), `url_contains`, `since`, `until`. Pagination: `limit` (default 25, max 200), `offset`; `order` = `desc` (newest first, default) or `asc`. |
| `get_failed_requests` | HTTP errors (status ≥ 400) and network errors (DNS, connection refused, …) with error messages and a `failureType`. Same filters and pagination. |
| `get_slow_requests` | Completed requests at or above `threshold_ms` (default 1000), slowest first. Same filters and pagination. |
| `get_request_details` | One request by `id`: timing, status, error, redacted request/response headers, body metadata. |
| `analyze_network_activity` | Raw statistics: totals, pending/failed counts and failure rate, status-code and status-class distribution, method/host distribution, duration avg/min/max/p50/p95, slowest endpoints, most frequent endpoints, endpoints with most failures, identical requests repeated 3+ times. Optional `since`, `until`, `top_n`. |

Times (`since`/`until`) accept ISO-8601 strings or epoch milliseconds. Endpoint
statistics group numeric and UUID path segments as `:id` (`/users/42` →
`/users/:id`) and ignore query strings.

## Example prompts

- "Why is my API request failing?"
- "Show me all requests returning 500 errors."
- "Which endpoints are responding slowly? Anything over 500 ms?"
- "What are the most frequently called endpoints? Do you see duplicate calls I could dedupe?"
- "Summarize the network activity of my app."
- "Are there any suspicious patterns in the captured requests?"
- "What happened in the last 5 minutes?" (the agent can pass `since`)

## Security and privacy model

- **Read-only.** There are no tools that run commands, make HTTP requests, or
  change Netspy state. The MCP process only talks to Netspy's own
  `GET /__entries` endpoint on `127.0.0.1`.
- **Redaction before exposure.** Every value passes through a redactor before
  leaving the MCP process:
  - Headers named `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`,
    `X-Api-Key`, or containing `token`, `secret`, `password`, `api-key`, `auth`,
    `session`, `credential`, `signature` (and similar) are replaced with `[REDACTED]`.
  - URL credentials (`user:pass@`) and sensitive query parameters
    (`?api_key=…`, `?access_token=…`) are redacted in every output, including
    error messages.
  - `url_contains` matches the *redacted* URL, so filters can't be used to
    probe for hidden secrets.
- **Bodies are hidden by default.** Only whether a request body exists and its
  size are reported. Start `netspy mcp --include-bodies` to also expose string
  request bodies (JSON keys / form fields that look like credentials are still
  redacted, and bodies are truncated to 2 KB).
- **Input validation and limits.** All arguments are schema-validated;
  `limit` ≤ 200, `top_n` ≤ 50, response size from Netspy is capped.
- **Local only.** Transport is stdio; nothing listens for MCP connections on the network.
- Redaction is pattern-based and best-effort. A secret placed in an
  unconventionally named header or inside a free-form URL path can still get
  through, so treat captured traffic as sensitive and only connect clients you trust.

## Architecture

The MCP code lives in `src/mcp/` and is loaded lazily only by `netspy mcp`;
the interceptor, panel server and `netspy <command>` flow are unchanged.

- `source.js` fetches entries from the running panel (`GET /__entries`) and discovers its port.
- `queries.js` is pure logic: filtering, pagination, failures, slow requests, analysis.
- `redact.js` is the redaction layer.
- `server.js` registers the tools with the official `@modelcontextprotocol/sdk`.
- `cli.js` wires it to stdio.
