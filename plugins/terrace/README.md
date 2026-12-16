# Terrace

Skills for an AI agent that uses [Terrace Networks](https://www.terracenetworks.com) threat
intelligence. This plugin registers the Terrace MCP server (`https://api.terracenetworks.com/mcp`)
and adds six skills: `terrace-connect` and `terrace-discover` to set up, `terrace-alert-triage` for
an alert queue, `terrace-block-review` when a Terrace feed drives a WAF, firewall or IPS,
`terrace-api` for blocklists, feeds and rules over the REST API, and `terrace-threat-hunting`. With the last, instead of answering from one IP lookup, the agent follows an
indicator to its campaign, its behavioural siblings, its CVEs and its infrastructure, checks that
set against your own logs, and tells you what the operation is and whether it touched you. The
same skill investigates a vulnerability (are you exposed, who is exploiting it, since when),
measures what is hitting the products and ranges you run, looks across everything else Terrace
sees for techniques, operations and source shifts that should change one of your defences, and
writes a daily brief. It carries the
evidence rules Terrace's own researchers work to, so it reports ratios against a baseline, keeps
scanners apart from exploiters, and says so when nothing cleared the bar. Nothing is specific to
your company, and what the agent finds in your telemetry stays on your side.

Install in Claude Code with `claude plugin marketplace add terracenetworks/terrace-skill-packs`, then
`claude plugin install terrace@terrace-skill-packs`. Install instructions and the full skill list are in
the [repository README](https://github.com/terracenetworks/terrace-skill-packs#readme). Version 0.3.0, licensed under Apache-2.0.
