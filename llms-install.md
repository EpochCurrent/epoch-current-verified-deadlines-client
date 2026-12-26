# Install: Epoch & Current — Verified Deadlines (hosted remote MCP server)

This is a hosted remote MCP server. There is no local package to build,
no dependencies to install, and no API key required for the free tool.

## Steps for Cline

1. Open Cline's MCP settings (`cline_mcp_settings.json`).
2. Add the following entry under `mcpServers`:

```json
{
  "mcpServers": {
    "epoch-current-verified-deadlines": {
      "url": "https://epoch-current-verified-deadlines.mcpize.run",
      "disabled": false,
      "autoApprove": ["sample_deadlines"]
    }
  }
}
```

3. Save and let Cline reconnect. Tool discovery should list two tools:
   `sample_deadlines` and `search_deadlines`.
4. Verify by calling `sample_deadlines` with no arguments — it returns
   the 3 soonest verified opportunity deadlines, free.

## Notes

- `search_deadlines` is a paid tool ($0.03/call, x402 USDC on Base).
  Cline cannot make x402 payments, so calls to it from Cline will return
  an HTTP 402 response. This is expected; use `sample_deadlines` in Cline,
  or an x402-capable client for paid search.
- Listing: https://mcpize.com/mcp/epoch-current-verified-deadlines
