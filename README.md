# Epoch & Current — Verified Deadlines (hosted MCP server)

A hosted remote MCP server for opportunity deadlines — hackathons, grants,
accelerators, fellowships and competitions — where every record is
re-verified against the organizer's official page before it is served.
Each result carries `title`, `deadline_utc`, `days_left`, `action`,
`source_url`, and `checked_at`, so you can audit the date yourself instead
of trusting an aggregator.

This repository contains client documentation and configuration only. The
server itself is hosted; there is nothing to build or run locally.

## Tools

- **`sample_deadlines()`** — free, no parameters, no API key. Returns the
  3 soonest upcoming opportunities.
- **`search_deadlines(keyword, within_days, limit, offset)`** — paid,
  $0.03/call via x402 (USDC on Base). Keyword search over the full verified
  set; the keyword also matches the returned `category` field. Clients
  without x402 support will receive an HTTP 402 response for this tool —
  the free sample tool works everywhere.

## Connect

Remote endpoint (Streamable HTTP):

```
https://epoch-current-verified-deadlines.mcpize.run
```

Generic MCP client configuration:

```json
{
  "mcpServers": {
    "epoch-current-verified-deadlines": {
      "url": "https://epoch-current-verified-deadlines.mcpize.run"
    }
  }
}
```

Cline users: see [llms-install.md](llms-install.md).

## Links

- Listing / homepage: https://mcpize.com/mcp/epoch-current-verified-deadlines
- Publisher: Epoch & Current — https://x.com/EpochCurrent

## License

MIT for the documentation and configuration in this repository. The hosted
service and its dataset are not part of this repository.
