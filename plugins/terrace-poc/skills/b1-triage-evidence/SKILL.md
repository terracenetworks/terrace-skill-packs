---
name: b1-triage-evidence
description: "Terrace POC playbook B1 (AI SOC evidence). The measurement layer over terrace-alert-triage: which in-scope alerts get Terrace evidence and which are the comparison group, and the ledger entries the B1 KPIs need (evidence, ratings, decisions, blocks, block outcomes, false positives). Use when triaging an in-scope alert during a B1 POC, or for B1's daily and weekly POC tasks."
---

# B1 · AI SOC evidence

The readout answers one question: **does Terrace data unlock the performance goals of the
customer's agentic SOC investment?**

**How to triage is in the `terrace-alert-triage` skill.** This skill adds only what the POC needs
on top: the comparison group, and the record of what happened. Follow that skill for every step
it covers, and record as below.

Slots used: `alert_source`, `decision_log`, `enforcement_point` (read). Field names come from each
slot's `field_map` in the profile. Entry fields: `poc.py kinds --playbook b1`.

## Which arm an alert is in

`settings.control_share` (for example `0.2`) is the share of in-scope alerts handled **without**
Terrace for comparison. The assignment is deterministic, so a re-run puts the same alert in the
same arm: take the first 8 hex digits of `sha256(alert_id)` as an integer; if `int % 100` is below
`control_share × 100`, the alert is in the `control` arm.

If `control_share` is 0, the profile carries `settings.b1_baseline_acceptance_pct` (last 30 days)
instead, and every alert is in the `terrace` arm.

In the control arm, triage exactly as the customer did before the POC. Do not call Terrace tools
for that alert, and do not run `terrace-alert-triage` or `terrace-threat-hunting` on it.

## What to record

| when | append | notes |
|---|---|---|
| Evidence written for an alert (terrace arm) | `evidence` | One per alert, on the primary source, with every `query_id` via `--query-id`. `seen` is false when Terrace had no record |
| The investigation behind it | `pivot` | `--case <alert id>` |
| An analyst rates the evidence | `rating` | After sending the `feedback` call that skill describes: the same `--query-id`s and `--by "<analyst>"`. Terrace counts the feedback; the ledger keeps the customer's copy |
| Daily, from `decision_log`: each in-scope alert decided since the last run, in either arm | `decision` | `outcome` is `accepted` if the analyst approved the proposal as made, `modified` if they changed it, `rejected` if they overrode it |
| Daily: each approved block now live at the `enforcement_point` | `block` | |
| A block is older than `settings.block_effect_window_days` (default 7) | `block_outcome` | From the "After a block" check: did activity from that source stop? |
| A complaint, or analysis showing a block was wrong | `false_positive` | As it arrives |

## KPIs fed

`b1.useful_rate`, `b1.evidence_coverage`, `b1.acceptance_delta`, `b1.block_effect`,
`b1.false_positives`. Definitions: `poc.py kpis --playbook b1`.
