# Terrace skills

Skills for an AI agent that uses [Terrace Networks](https://www.terracenetworks.com) threat
intelligence. They come in packs, and you install the ones you need:

| pack | for | start with |
|---|---|---|
| `terrace` | Any agent that uses Terrace. Registers the Terrace MCP server and holds every skill for working with Terrace: connecting, finding your own data sources, threat hunting, alert triage, reviewing Terrace as a blocking signal, and the REST API. | `terrace-connect` |
| `terrace-poc` | A Terrace proof of concept (POC). Adds measurement to the skills in `terrace`: a plan for each of the 30 days and a ledger of the KPIs you agreed with Terrace. It holds no capability of its own, so everything you use in a POC is still there afterwards. Includes `terrace`. | `terrace-connect` |

Nothing here is specific to your company. Anything about your account (for a POC: its dates,
playbooks, scope and KPIs) comes from Terrace over its MCP server after you sign in, and what the
skills find or record stays in your own environment.

Version 0.3.0.

## Install

Give your agent one of these prompts:

> Fetch and follow the Terrace setup instructions from https://github.com/terracenetworks/terrace-skill-packs/blob/main/SETUP.md

> Fetch and follow the Terrace POC setup instructions from https://github.com/terracenetworks/terrace-skill-packs/blob/main/SETUP.md

[SETUP.md](SETUP.md) is short and written for the agent; read it before you let the agent run it.
It installs these skills and registers the Terrace MCP server (`https://api.terracenetworks.com/mcp`)
and does nothing else.

### Install by hand

- **Claude Code:** `claude plugin marketplace add terracenetworks/terrace-skill-packs`, then
  `claude plugin install terrace@terrace-skill-packs`, or `claude plugin install terrace-poc@terrace-skill-packs`
  for a POC (it brings `terrace` with it).
- **claude.ai and Cowork, for an organisation:** an Owner syncs this repository from
  **Organization settings > Plugins & skills > Add > Sync from GitHub**.
- **claude.ai, for one person:** download the skill zips you need from the latest
  [release](https://github.com/terracenetworks/terrace-skill-packs/releases/latest) and upload each under **Settings > Capabilities >
  Skills**. Add Terrace as a custom connector at `https://api.terracenetworks.com/mcp`.
- **ChatGPT Business and Enterprise:** a workspace admin imports this repository under
  **Admin > Plugins > Add > Import marketplace**, and adds Terrace as a workspace app with the MCP
  server URL above and OAuth.

On first use, sign in to Terrace and approve `mcp:read`, and `mcp:feeds` if you use Terrace feeds
or alerts or are running a POC.

## What is inside

```
plugins/terrace/skills/
  terrace-connect         connect to Terrace and prove the connection works
  terrace-discover        learn which of your own tools hold the data the skills join against
  terrace-threat-hunting  pivot from an indicator to its operation, investigate a CVE, hunt on your
                          exposure, attacks on products you build, alerts on your own ranges, daily brief
  terrace-alert-triage    triage an alert with Terrace evidence about its source
  terrace-block-review    review a Terrace feed as a blocking signal in a WAF, firewall or IPS
  terrace-api             the REST API with an API key: blocklists, indicator feeds, Sigma rules and
                          STIX/TAXII, or when the MCP server cannot be connected

plugins/terrace-poc/skills/
  poc-connect           fetch the POC profile, check known cases, bind the slots the POC needs
  poc-today             what to do today, from the day plans
  poc-ledger            the ledger and its script, poc.py (Python 3.9+, standard library only)
  poc-ledger-view       the KPI table
  poc-ledger-dashboard  a local HTML dashboard
  poc-snapshot          the weekly snapshot, with Terrace's own KPI numbers
  poc-ledger-sync       optional: copy ledger entries into your ticketing system
  b1-triage-evidence    B1 AI SOC evidence: what to record over terrace-alert-triage
  b2-blocked-review     B2 Automated blocking: stages, approver and records over terrace-block-review
  b3-vuln-triage        B3 Software vendor early warning: records over terrace-threat-hunting
  b4-tier-review        B4A Compromised endpoint detection, B4B IP reputation defense: records over
                        terrace-threat-hunting
```

## Feedback

Every Terrace tool result carries a short `query_id`, and the `feedback` tool sends a rating or
comment on any answer straight to Terrace. The POC skills also record each `query_id` in the
ledger.

This repository is published from Terrace's private source; pull requests here are not merged.
Report problems to your Terrace contact or through the `feedback` tool.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
