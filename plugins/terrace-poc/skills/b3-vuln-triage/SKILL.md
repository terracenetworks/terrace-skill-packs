---
name: b3-vuln-triage
description: "Terrace POC playbook B3 (software vendor early warning). The measurement layer over terrace-threat-hunting's product-attacks reference: the in-scope products, and the ledger entries for attackers observed, behaviours routed, actions taken and lead over public reports. Use for B3's daily and weekly POC tasks, or when asked what attackers are doing to the customer's product during the POC."
---

# B3 · Software vendor early warning

The readout answers one question: **how many attackers, campaigns and new behaviours did the
customer's team see that it couldn't see before?**

**How to find, follow and triage the attacks is in the `terrace-threat-hunting` skill**, under
"attacks on products you build" (`references/product-attacks.md`). This skill adds the POC's
scope and the record of what happened. Entry fields: `poc.py kinds --playbook b3`.

Slots used: `vuln_workflow`, `source_code` (optional). In-scope products and versions are in
`profile.scope.products`, and `profile.scope.products[].tags` lists the tags Terrace has already
mapped: start there, not from a search. Terrace boosts those products' priority and delivers the
archive of past attacks in week 1. Confirm before running more `pcap_query` calls than
`settings.pcap_budget`.

## What to record

| when | append | notes |
|---|---|---|
| A source you examine | `attack_observation` | The totals come from Terrace's own counts (`terrace_kpi` for `b3.attackers` and `b3.campaigns`) whenever Terrace reports them |
| An operation you follow from those sources | `pivot` | |
| A behaviour routed into `vuln_workflow` | `behaviour_routed` | `previously_known` as the vulnerability owner judged it. `first_seen_ts` is the earliest `lookup_ip` first seen among the behaviour's sources, never a `pull_feed` entry, which would shrink B3's lead |
| The team acts on a routed behaviour | `action` | `type` is `fix`, `detection` or `priority` |
| A vulnerability found using Terrace data | `vuln` | A stretch KPI, never required |
| A public report or CVE first covers a routed behaviour | `public_report` | Check weekly. The gap from `first_seen_ts` is B3's lead |

## KPIs fed

`b3.attackers`, `b3.campaigns`, `b3.new_behaviours`, `b3.actions`, `b3.vulns`, `b3.lead_public`.
Definitions: `poc.py kpis --playbook b3`.
