# railie

Irish rail: stations, timetables and live trains, from Faceabot's rail data. railie is a local forwarding client for the hosted MCP service at faceabot.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`ie_train_connections`** — Direct trains leaving in the next 90 minutes between two stations in Ireland (Irish Rail Intercity, Commuter, DART, Enterprise to Belfast): departure and arrival times, live delay, where the train is now. Required: `from`, `to`.
- **`ie_station_departures`** — Next train departures from one Irish station within the next 90 minutes: time, train, destination, live delay, last reported position. Required: `station`.
- **`ie_find_station`** — Finds Irish Rail stations (Republic of Ireland and Northern Ireland lines served by Irish Rail) matching a word, with their codes. Required: `query`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/railie mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "railie": {
      "command": "npx",
      "args": ["-y", "@reneturcios/railie", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/railie
docker run --rm ghcr.io/cloudcorprecords/railie ie_train_connections '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
railie ie_train_connections '{"from":"test from","to":"test to"}'
railie ie_station_departures '{"station":"test station"}'
railie --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `RAILIE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://faceabot.com/tools-mcp/ie-rail`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so railie sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `railie error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
