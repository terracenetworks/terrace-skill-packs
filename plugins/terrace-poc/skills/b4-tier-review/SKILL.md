---
name: b4-tier-review
description: "Terrace POC playbooks B4A (compromised endpoint detection) and B4B (IP reputation defense). The measurement layer over terrace-threat-hunting's own-ranges reference: record every Terrace alert on the customer's ranges, the per-tier sample review, and timeliness against other detections (B4A) or lead over public feeds and listings avoided (B4B). Use for B4A/B4B daily and weekly POC tasks."
---

# B4A / B4B · Traffic leaving the customer's network

- **B4A asks:** which severity tier gives the team the accuracy it needs, and how much earlier does
  it see compromised devices?
- **B4B asks:** does Terrace warn the team before their network lands on other blocklists?

**What the alerts mean and how to review one is in the `terrace-threat-hunting` skill**, under
"attack traffic leaving your own network" (`references/own-ranges.md`). This skill adds the
POC's scope and the record of what happened. Entry fields: `poc.py kinds --playbook b4a` (or
`b4b`).

Slots used: `alert_destination`, `comparison_detections`. The ranges are `profile.scope.ip_ranges`
and `profile.scope.asns`. Run the tasks marked for the playbook in the profile; most are shared.

## Record every flag

Before the run Terrace checks recent history on the ranges; those alerts arrive first and carry
`from_history: true`. After that, for each new network alert from `list_alerts`:

- Append one `flag`, and a new one when an alert is `escalated` to a higher tier. Copy `ip`,
  `tier`, `from_history`, `sightings`, `days`, `sensors`, `network` and `asn` from the alert;
  `alert_ts` is its `first_seen`; `campaign_id` is the first of its `campaign_ids`, if any;
  `tier_sighting` is one line from its `tier_sighting` (time, `tag` and whether the connection
  was verified). Pass the `list_alerts` `query_id` with `--query-id`.
- The frequency counts are a snapshot when you copy them; the alert's own counts move on.
- An IP keeps the highest tier it reaches during the POC.
- Without `mcp:feeds`, read `alert_destination` instead (each delivery is `{"alerts": [...]}`,
  one `{event, alert_id, alert}` per alert) and say in a `note` that tiers outside the team's
  filters are not recorded.

## Keep the filters in the profile

Copy the team's webhook filters into `settings.b4_filters` whenever they change, so the KPIs
report each one:

```json
"b4_filters": [{"name": "High, any frequency", "tiers": ["high"]},
               {"name": "Medium on 3 or more days", "tiers": ["medium"], "min_days": 3}]
```

`tiers` lists the tiers included; `min_sightings`, `min_days` and `min_sensors` are optional
minimums. `poc.py validate` checks them, and `poc.py flags --filter "<name>"` (or `--tier`,
`--min-days` and so on) lists the IPs a filter selects. `b4.flagged` and `b4.tier_precision`
report each filter alongside each tier.

## What to record

| when | append | notes |
|---|---|---|
| Weekly review of a sampled flag | `tier_verdict` | Sample `settings.sample_size.b4_per_tier` flags (default 20) from each tier, spread across the week and across frequency. `--by "<reviewer>"` when a person decided. Terrace supplies ground truth on request; note it in the reasoning when used |
| An investigation of a `high` or unsettled flag | `pivot` | |
| The customer's tools show an in-scope IP compromised or listed that Terrace never flagged | `miss` | The miss rate counts only misses the customer can see |
| B4A: a confirmed device, checked against other tools | `timeliness` | `other_ts: null` when no other tool alerted |
| B4A: the team scanned for the same malware family | `scope` | |
| B4B: weekly, each flagged IP against the public feeds in `comparison_detections` | `listing` | `listed_ts: null` while not listed; when it later appears, a new entry with `--supersedes` |
| B4B: the team acts on a flagged IP | `fix` | |

## KPIs fed

Both: `b4.flagged`, `b4.campaigns`, `b4.tier_precision`, `b4.miss_rate`. B4A: `b4a.timeliness`,
`b4a.scope`. B4B: `b4b.lead_public`, `b4b.listings_avoided`, `b4b.time_to_action`. Definitions:
`poc.py kpis --playbook b4a` (or `b4b`).
