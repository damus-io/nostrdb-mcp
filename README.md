
# nostrdb-mcp

A Model Context Protocol (MCP) server that exposes the `ndb` nostrdb CLI so LLM clients can inspect your local nostr database.

## Overview

MCP lets LLMs interact with local tools via stdio. This server wraps `ndb`, meaning any MCP client can query the same database Notedeck uses on your machine without shipping your notes anywhere.

## Prerequisites

- Node.js 18+ (the server uses native ES modules).
- `ndb` on your `PATH`. Build it from [damus-io/nostrdb](https://github.com/damus-io/nostrdb) with `make ndb` and copy the binary somewhere executable.
- A nostrdb directory populated by [Notedeck](https://github.com/damus-io/notedeck) or another nostrdb-aware app.

If `ndb` is missing or cannot see your database, every MCP call will fail.

## Installation

Pick the workflow that fits your environment:

| Goal | Command |
| --- | --- |
| Install globally | `npm install -g nostrdb-mcp` |
| Run once with npx | `npx -y nostrdb-mcp` |
| Develop locally | `git clone https://github.com/damus-io/nostrdb-mcp && cd nostrdb-mcp && npm install` |

## Configuration

The server automatically points to the Notedeck database for the current user:

| Platform | Default path |
| --- | --- |
| macOS | `~/Library/Application Support/notedeck/db` |
| Linux | `~/.local/share/notedeck/db` |

Windows users (or anyone keeping nostrdb elsewhere) must supply `dbDir` when calling the tools. You can also set the path per request from any MCP client that lets you provide arguments.

## Running the server

### Direct stdio session

Any MCP-capable shell or editor can connect over stdio. From the repo root:

```bash
npm start           # or: node index.js
```

Leave the process running; your MCP client should launch it and communicate via stdin/stdout.

### Goose configuration

[Goose](https://github.com/block/goose) can wire up the server automatically:

```bash
$ goose configure
```

When prompted for a provider command, enter `npx -y nostrdb-mcp`.

You can also spawn an ad-hoc session:

```bash
$ goose session --with-extension "$(npm root -g)/nostrdb-mcp"
```

### Other MCP clients

Any client that supports arbitrary stdio tools (e.g., Claude desktop, VS Code MCP extensions) just needs the executable path (`nostrdb-mcp`, `npx -y nostrdb-mcp`, or `node /path/index.js`). Ensure the working directory has access to `ndb` and your database.

## Available tools

| Tool | Description | Arguments |
| --- | --- | --- |
| `ndb_stat` | Returns database statistics from `ndb stat`. | `dbDir` (string, optional; defaults to platform path). |
| `ndb_query` | Runs `ndb query` with filters and returns matching notes in descending order. | `dbDir` (string, optional), `limit` (number, default 100), `kind` (number), `author` (hex pubkey), `search` (text). |

All parameters correspond directly to `ndb` flags; anything not provided falls back to the defaults in `index.js`.

## Example session

1. Launch the server: `npx -y nostrdb-mcp`.
2. From your MCP client, call `ndb_query` with:

```json
{
  "limit": 5,
  "kind": 1,
  "search": "nostrdb"
}
```

3. The server shells out to `ndb -d "<default db>" query --limit 5 --kind 1 --search "nostrdb"` and returns the CLI output as JSON-encoded text:

```json
{
  "content": [
    {
      "type": "text",
      "text": "[{\"id\":\"...\",\"content\":\"...\"}]"
    }
  ]
}
```

You can parse the text payload in your client or display it directly.

## Troubleshooting

- **`ndb: command not found`** – Verify the binary is on your `PATH` and executable.
- **`failed to open db`** – Supply a valid `dbDir` pointing at a nostrdb directory with the `db.json` and shards Notedeck generates.
- **Empty results** – `ndb_query` respects all filters; omit `kind`, `author`, or `search` to broaden the query.
- **Permissions issues** – The server inherits the launching user’s permissions. Run it as the same user that owns the database files.

## Security & data access

The MCP server runs locally and only shells out to `ndb`. No data leaves your machine unless the MCP client sends it elsewhere. Review the client’s sharing settings before exposing private notes.

## Contributing & testing

Pull requests are welcome. Please:

1. Keep documentation in sync with any new MCP tools or arguments.
2. Run `npm start` to ensure the server launches without runtime errors.
3. Describe any new filters or flags so downstream MCP clients can adopt them quickly.

## Example UI

![](https://cdn.jb55.com/s/e2ed680f1de0e5e0.png)
