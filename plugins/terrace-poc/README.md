# Terrace POC

Skills for an AI agent running a [Terrace Networks](https://www.terracenetworks.com) proof of
concept. The work itself (connecting, triage, hunting, reviewing blocks) is done by the skills in
the `terrace` plugin this one depends on, which also registers the Terrace MCP server
(`https://api.terracenetworks.com/mcp`). This plugin adds the POC around them: your POC's profile,
a short plan for each day, and a local ledger of the KPIs you agreed with Terrace, with a dashboard and weekly
snapshots built from it. Nothing is specific to your company: your POC's details come from Terrace
after you sign in, and everything the skills record stays in `./terrace-poc/` on your side.

Install in Claude Code with `claude plugin marketplace add terracenetworks/terrace-skill-packs`, then
`claude plugin install terrace-poc@terrace-skill-packs` (which also installs `terrace`), and start with the `terrace-connect` skill. Install instructions and the full skill list are in the
[repository README](https://github.com/terracenetworks/terrace-skill-packs#readme). Version 0.2.1, licensed under Apache-2.0.
