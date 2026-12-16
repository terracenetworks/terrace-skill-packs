---
name: terrace-api
description: "Call the Terrace REST API (api.terracenetworks.com) with an API key. Use when the Terrace MCP server is not connected and cannot be, or when the user wants something the MCP tools do not return, such as a plain-text blocklist or EDL for a firewall, an indicator feed, Sigma rules, a STIX/TAXII feed, or a change to their Terrace alert, feed or push configuration. For questions about an IP, an alert, a CVE or attacker activity, use terrace-threat-hunting instead whenever the MCP server is connected."
---

# Terrace REST API

The Terrace MCP server is the first choice: its tools are scoped to what the user approved, and
the other Terrace skills are written against them. Use the REST API in two cases.

- **No MCP.** The agent cannot register an MCP server or complete OAuth. The REST API answers the
  same questions; the table below maps them.
- **A deliverable the MCP tools do not return.** A blocklist as plain text, an indicator feed,
  Sigma rules, STIX objects, or a change to the account's configuration.

## The key

An API key is `{Key ID}.{Key Secret}`, created by the user under API Keys in the Terrace
dashboard. It carries the account's **full** entitlements, on every endpoint. So:

- Read it from the `TERRACE_API_KEY` environment variable. If it is not set, ask the user to set
  it in their shell; do not ask them to paste it into the conversation.
- Never write the key to a file, a command you show the user, a ticket or a ledger, and never
  put it in a URL you record. A few feed endpoints accept `?key=` for firewalls that cannot send a
  header; that URL is for the user to configure in the device, not for you to store.

## Making a call

Send the key as `Authorization: Bearer <key>`. The `Bearer ` prefix is required.

```bash
curl -sS -H "Authorization: Bearer $TERRACE_API_KEY" "https://api.terracenetworks.com/api/v1/today"
```

```powershell
Invoke-RestMethod -Headers @{ Authorization = "Bearer $env:TERRACE_API_KEY" } -Uri "https://api.terracenetworks.com/api/v1/today"
```

For a plain-text endpoint in PowerShell, use `Invoke-WebRequest … -UseBasicParsing` and read
`.Content`. Summarise the JSON for the user; show it raw only when asked.

- **401:** the key is missing, malformed or revoked.
- **403:** the account lacks the feature or plan the endpoint needs. `GET /api/v1/account` lists
  the account's `features`; tell the user which one is missing.

## Question to endpoint

| The user wants | Call |
|---|---|
| A verdict for a list of IPs (up to 100) | `GET /api/v1/ip_summaries/batch?ips=…` |
| The full picture of one IP | `GET /api/v1/ips/{ip}`, then `/activity`, `/related`, `/campaigns`, `/rdns` under it |
| What one IP hit, by day, destination and port | `GET /api/v1/ip_history?ip={ip}` |
| Active IPs in a CIDR, an ASN or from an actor | `GET /api/v1/ip_summaries?cidr=…`, `?asn=…` or `?actor=…` |
| Today's summary; the last hour | `GET /api/v1/today`; `GET /api/v1/now/summary` |
| CVEs Terrace saw exploited before CISA listed them | `GET /api/v1/now/kev` |
| Tags, one tag, trending tags | `GET /api/v1/tags?q=…`, `/api/v1/tags/{tag_id}`, `/api/v1/tags/trends` |
| Campaigns, one campaign, its members | `GET /api/v1/campaigns`, `/{id}`, `/{id}/members` |
| Actors, networks, countries | `GET /api/v1/sources/actors`, `/asns`, `/countries`, each with a detail path |
| Their alerts | `GET /api/v1/alerts` |
| **A blocklist for one tag, as plain text** | `GET /api/v1/tags/{tag_id}/ips?list_format=netlist` |
| **Their configured IP feed, for a firewall or EDL** | `GET /api/v1/ip_list_configs`, then `/{id}/pull?list_format=netlist` |
| **An indicator feed** (domains, URLs, hashes and so on) | `GET /api/v1/ioc_feeds`, then `/{kind}/pull?list_format=netlist` or `defanged` |
| **Sigma rules** | `GET /api/v1/sigma_rules`, `GET /api/v1/sigma_rules/export?format=yaml` or `zip` |
| **STIX 2.1 indicators over TAXII** | `GET /taxii2/collections/`, then `/taxii2/collections/malicious-ips/objects/` |
| A capture query | `POST /api/v1/pcap_queries`, then poll `GET /api/v1/pcap_queries/{id}` |

The rows in bold have no MCP equivalent. For any other path, parameter or response field, read
the live specification at `https://apidocs.terracenetworks.com/specs/swagger.json`. It is the
source of truth; do not guess a path.

## How the API behaves

- **Paging.** List endpoints return an opaque `next_cursor`, take `after=<last item>`, or take
  `page` and `per_page` (tags). Pass it back to fetch more, and respect each endpoint's maximum.
- **`ip_summaries`** puts its rows under `results` and also returns the matched `cidrs`.
- **Streaming endpoints** (paths ending in `/stream`, a handler's `/logs`, and the `pull` feeds)
  send server-sent events or one JSON object per line, and a plain client can hang on them. Prefer
  the non-stream variant with a `limit`, or `list_format=netlist` for a feed.
- **`seen: false`** from the batch lookup means Terrace has no record of the address. That is an
  answer, not an error.

## Rules

- **No verdict from a single lookup.** The REST API returns the same evidence as the MCP tools,
  and the same method applies: follow `terrace-threat-hunting` and its evidence rules, using the
  REST call in place of the MCP tool of the same purpose.
- **Read and pull by default.** Any `POST`, `PUT` or `DELETE` changes the user's account or spends
  their allowance: creating a feed, alert or push configuration, or submitting a capture query.
  Say exactly what the call will change and get a yes first.
- **Leave account administration alone.** Do not call the member, invite, credential, password or
  OAuth endpoints. Those are for a person in the dashboard.
- **Producing a blocklist is not deploying one.** Hand the list or the feed URL to the user. Whether
  Terrace should block, and at what weight, is the `terrace-block-review` skill and a person's
  decision.
