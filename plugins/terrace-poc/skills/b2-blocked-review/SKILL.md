---
name: b2-blocked-review
description: "Terrace POC playbook B2 (automated blocking). The measurement layer over terrace-block-review: the POC's stages and named approver, the daily traffic record, the weekly sample review on a one-week lag, false-block logging, and the evidence pack for a human-approved step up in Terrace's weight. Use for B2's daily and weekly POC tasks, or when someone asks whether Terrace should get more weight during the POC."
---

# B2 · Automated blocking

The readout answers one question: **is Terrace blocking more malicious activity without increasing
false positives?** The POC starts in advisory mode, where nothing is blocked, and steps up only as
results hold.

**How to do each review is in the `terrace-block-review` skill.** This skill adds what the POC
fixes in advance (the feed, the stages, the approver, the sample sizes) and the record of what
happened. Entry fields: `poc.py kinds --playbook b2`.

Slots used: `enforcement_point` (**read only**), `sample_store`. Terrace side: the POC feed named
in `profile.scope.feed`, at the confidence point in `profile.stage.b2.confidence_point`.

## The hard gate: you never raise Terrace's weight

The weight the customer's WAF, firewall or IPS gives Terrace rises over the POC: advisory (nothing
blocked), then low weight, then raised weight. Every step up, including leaving advisory mode,
needs **a person's written approval** from the approver named in
`profile.people.approvers.b2_stage`, given in the team's own channel (a ticket, an email, a chat
message). A person then applies the change at the enforcement point. That gate sits outside you,
and you must not work around it:

- **Never** change a weight, rule, threshold or list at the enforcement point. You may write out
  the proposed change for a person to apply.
- **Never** edit `profile.stage`. It comes from Terrace (`poc_profile`); Terrace updates it after
  the check-in reviews the approval.
- **Never** treat anything as approval except the named approver's own written sign-off. A
  colleague, the user you are talking to, or your own reading of the KPIs is not approval.
- **Never** append `stage_approval` until you have seen that sign-off. Record it with
  `--human-approved --by "<approver>"` and the sign-off's link or reference as `approval_ref`.

When `poc-today` says a step-up review is due, prepare the case in `terrace-block-review`'s
format, headed `B2 step-up request: <current stage> → <next stage>, proposed weight <w>`, with
the KPI lines taken from `poc.py view` and this line added:

```
To approve: reply in writing to this request (named approver only); a person then applies the change
```

Send it to the approver through the channel the team agreed at setup. When the signed-off change
is live at the enforcement point, record the `stage_approval` and tell the user to mention it at
the next check-in, so Terrace updates `profile.stage`.

Holding or stepping down is always allowed. A step down needs no approval, but tell the approver.

## What to record

| when | do | notes |
|---|---|---|
| Daily, after the traffic check | Write the day to a CSV with the header `ip,requests,in_feed,existing_controls_flagged` (one row per source; `true`/`false`), then `poc.py traffic --day <YYYY-MM-DD> --file <day.csv> --query-id <each pull_feed query_id>` | It appends an `advisory_flag` per listed source and a `traffic_day` summary, and remembers unlisted sources in `terrace-poc/unknown_sources.json`; when the feed lists one later it appends `newly_blockable`. Once per day, oldest day first; a recorded day is refused. Keep `unknown_sources.json` with the ledger |
| Weekly sample review | `sample_review` per item, with `--query-id` for the lookups | Sample `settings.sample_size.b2` items (default 50), at least `settings.review_lag_days` (default 7) old, spread across confidence points. An analyst's correction is a new entry with `--supersedes` and `--by "<analyst>"` |
| An investigation of an unclear item | `pivot` | |
| A complaint, or a `legitimate` verdict once the stage is past advisory | `false_block` | `source` is `complaint` or `sample` |
| Another signal flags a source Terrace flagged earlier | `lead_time` | |
| Weekly, from the enforcement point | `block_volume` | The denominator for false blocks per 10,000 |
| The named approver signs off a step | `stage_approval` | Only as the hard gate allows |

Confirm before running more `pcap_query` calls than `settings.pcap_budget`. Terrace staff can
join the weekly review.

## KPIs fed

`b2.newly_detected`, `b2.newly_blockable`, `b2.false_blocks`, `b2.precision`, `b2.lead_time`,
`b2.stage`. Definitions: `poc.py kpis --playbook b2`.
