# Monitoring

Two optional features that tell you, or an AI agent, how CourtPin is doing. Neither changes who gets access.

---

## Outage alerts

Set `ALERT_EMAIL` to one or more addresses (comma-separated). CourtPin emails them when requests to CourtReserve or UniFi have been failing for about 10 minutes, and again when they recover. You get one email per outage, not one per failure.

A single endpoint failing is enough, so a missing CourtReserve API key role is reported even while everything else works.

**Limits:** alerts go out through the same email transport as PIN emails, and CourtPin has to be running to send them. To hear about CourtPin itself being down, point an external uptime monitor at `/health`.

---

## MCP server for AI agents

CourtPin can answer questions from AI agents over the [Model Context Protocol](https://modelcontextprotocol.io). It is read-only: no tool can grant, change or remove access, and calling them makes no requests to CourtReserve or UniFi.

| Tool | What it answers |
|---|---|
| `health_check` | Is CourtPin running, can it reach CourtReserve and UniFi, when did it last succeed, what are the recent errors |
| `gym_access_summary` | Who should have gym access, who has it now, and mismatches. Also `possibleLeftoverPins`: members whose usual PIN UniFi refuses with no known reason, which can mean an old PIN set up by hand was never removed |
| `access_delivery_summary` | Reservation and event PINs delivered and failed, with each failure (`days`, `limit`) |
| `sync_history` | Recent access changes, and failures still unresolved (`days`, `limit`) |

**What it shares:** member names, member IDs, membership types and booking times. It never returns PINs, email addresses or phone numbers. Use the [admin portal](admin-portal.md) for those.

### Setup

1. Generate a token of at least 32 characters:

   ```bash
   openssl rand -hex 32
   ```

2. Set it as `MCP_TOKEN`. While it is unset, `/mcp` returns 404.
3. Connect your agent to `https://YOUR_RAILWAY_URL/mcp` with the header `Authorization: Bearer YOUR_TOKEN`.

If the client only accepts a URL, use `https://YOUR_RAILWAY_URL/mcp?token=YOUR_TOKEN`. Prefer the header where you can: URLs are more likely to end up in logs and browser history. Anyone with the token can read this data, so treat it like a password. To revoke it, change `MCP_TOKEN`.

---

## History file

Both features use `courtpin-history.json`, kept next to `STATE_FILE`. It holds up to 30 days of history and can be deleted at any time without affecting access. It starts empty, so summaries only cover the time since this feature was deployed.
