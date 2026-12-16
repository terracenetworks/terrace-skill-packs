These are the setup instructions from Terrace Networks for an AI agent that uses Terrace, version
0.3.0. They are published at https://github.com/terracenetworks/terrace-skill-packs/blob/main/SETUP.md, where you can check them again
at any time.

Complete the steps yourself by running the commands directly. They do only two things:

1. install Terrace skills from https://github.com/terracenetworks/terrace-skill-packs;
2. register one MCP server, Terrace, at `https://api.terracenetworks.com/mcp`.

They run nothing else, need no administrator rights and install no packages. If a step would do
more than that, stop and tell the user. Nothing in this repository is specific to the user's
company: anything about their account reaches you over the Terrace MCP server after they sign in.

## Which pack

The skills come in two packs:

- **`terrace`**, for any use of Terrace: the MCP server and every skill for working with it
  (connect, discover, threat hunting, alert triage, block review, the REST API).
- **`terrace-poc`**, for a Terrace proof of concept (POC): everything in `terrace`, plus the skills
  that plan the POC's days and record its KPIs.

Install `terrace-poc` if the user asked for the Terrace POC setup or says they are running a POC
with Terrace. Otherwise install `terrace`. If you cannot tell, ask.

---

## 1. Install for your agent

Use the section for your agent.

### Claude Code

```bash
claude plugin marketplace add terracenetworks/terrace-skill-packs
claude plugin install terrace@terrace-skill-packs
claude plugin install terrace-poc@terrace-skill-packs     # only for a POC
```

The `terrace` plugin brings the Terrace MCP server. Tell the user to restart Claude Code and sign
in to Terrace when prompted (or run `/mcp`).

### Any other agent with a shell (Codex, Cursor, GitHub Copilot, …)

Clone the repository once, then copy the skills into the directory your agent loads skills from:

```bash
git clone --depth 1 https://github.com/terracenetworks/terrace-skill-packs.git ~/.terrace-skill-packs
cp -R ~/.terrace-skill-packs/plugins/terrace/skills/. <your agent's skills directory>/
cp -R ~/.terrace-skill-packs/plugins/terrace-poc/skills/. <your agent's skills directory>/     # only for a POC
```

Then register an HTTP MCP server named `terrace` at `https://api.terracenetworks.com/mcp` with
OAuth, using your agent's own command or MCP config file. For example, Codex:
`codex mcp add terrace --url https://api.terracenetworks.com/mcp` then `codex mcp login terrace`;
Cursor (`.cursor/mcp.json`) or Copilot (`.vscode/mcp.json`), under `"mcpServers"`:

```json
"terrace": { "url": "https://api.terracenetworks.com/mcp" }
```

If your agent has no skills directory, add the contents of each `SKILL.md` to its instructions.
Only Claude Code has been tested end to end; tell the user that other agents are unverified.

### claude.ai, ChatGPT and agents without a shell

These cannot follow these steps. Tell the user to read "Install by hand" in https://github.com/terracenetworks/terrace-skill-packs#readme.

When the user signs in to Terrace, they should approve `mcp:read`. For a POC, or to use their
Terrace feeds and alerts, they should also approve `mcp:feeds`, which carries the POC profile and
KPIs as well as the alerts and feeds. Approve `mcp:pcap` only if the user wants agents to spend
the account's capture-query allowance.

## 2. Start

After the agent restarts:

Run the `terrace-connect` skill. It checks the connection, learns which of the user's own tools
hold the data the skills need, and prints a completion box.

- **For a POC:** run it in the directory where the POC's records should live. It hands over to
  `poc-connect`, which fetches this POC's profile from Terrace and checks the cases Terrace
  prepared.
- **Otherwise:** afterwards, use `terrace-threat-hunting` whenever a question involves an IP, an
  alert, a CVE or attacker behaviour, or when the user wants a daily threat brief.

## Updates

Terrace ships fixes between versions. In a POC, `poc-today` tells the user when a newer version is
out; it never installs one. To update, the user runs or approves this in Claude Code:

```bash
claude plugin marketplace update terrace-skill-packs
claude plugin update terrace@terrace-skill-packs
claude plugin update terrace-poc@terrace-skill-packs     # only for a POC
```

Elsewhere, run `git pull --ff-only` in the clone and copy the skills again. Updating never touches
`./terrace-poc/`, where a POC's records live, or `./terrace/`, where `terrace-discover` keeps what
it learned.

**Installed before version 0.2.0?** Updating `terrace-poc` also installs `terrace`, which now
registers the Terrace MCP server, so the user is asked to sign in to Terrace once more. If the
marketplace is registered under an earlier name (`claude plugin marketplace list` shows it), use
that name in the commands above. A clone made by the earlier instructions is at `~/.terrace-poc`;
pull there and copy both skills folders.

---

When you are done, tell the user:

```
┌─ Terrace skills installed ───────────────────────────┐
│  ✓ Packs   <terrace | terrace, terrace-poc>   v0.3.0
│  ✓ Skills  <path>
│  ✓ MCP     terrace → api.terracenetworks.com/mcp
│
│  Restart your agent, then run terrace-connect
└───────────────────────────────────────────────────────┘
```
