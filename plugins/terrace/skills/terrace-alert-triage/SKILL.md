---
name: terrace-alert-triage
description: "Triage a security alert with first-hand Terrace evidence about its source: what the address does elsewhere, the operation it belongs to, and whether that operation reached this organisation, written as a short evidence summary beside a proposed action. Use when triaging an alert or an alert queue that carries external source IPs, when an analyst asks \"what does Terrace know about this alert?\", and when recording an analyst's rating of Terrace evidence."
---

# Alert triage with Terrace evidence

An alert usually arrives as an address and a rule match, with no record of what that source did
anywhere else. Terrace supplies that record. Your job is to put it in front of the analyst in a
form they can decide on in seconds, and to say plainly when Terrace has nothing.

Data used: the alert source and, when checking outcomes, the enforcement point (read only). If
they are not bound yet, run `terrace-discover`.

## Triage an alert

1. **Source IPs.** Read them from the alert, using the alert source's field map.
2. **`batch_lookup_ips`** on all of them, even a single one. `seen=false` is an answer: Terrace has
   never observed this source. Say that plainly. It is not evidence of innocence.
3. For each source that was seen, call:
   - `lookup_ip` for classification, tags, first and last seen, CVEs and targeted ports;
   - `ip_campaigns` to tell a lone scanner from part of an operation;
   - `campaign_detail` on any campaign returned, for its morphology, confidence, TTPs and
     timeline;
   - `tag_detail` for any tag whose meaning you do not already know (the ID alone carries no
     severity);
   - `related_ips` with `by: "tags"` when the proposal might be "block the infrastructure", not
     just this IP.
4. **Pivot before you propose.** Steps 2 and 3 are the first hops of the `terrace-threat-hunting`
   skill. Follow it from here: expand to the campaign's members or the behavioural siblings, then
   search the alert source for that set and for the same behaviour, over the dates Terrace saw
   them active. For a source with `seen=false`, follow its "Terrace has never seen this IP" chain:
   the behaviour in the alert is the seed. The verdict it ends with (`targeted`,
   `opportunistic_relevant` or `background_noise`) is the basis of the proposal. If the alert
   source cannot be searched, say so in the summary and carry on.
5. **Write the evidence summary** in this order:

   ```
   Terrace: <one-line verdict, e.g. "Known VPN credential-stuffing source, part of campaign C-…">
   Seen by Terrace: first <date>, last <date>, <n> events; classification <…>
   Behaviour: <tags in plain words>; CVEs: <…>
   Campaign: <name/id, size, active since, what it targets>
   In our data: <n> related sources checked over <window>; <n> hits, <n> never alerted
   What this means for this alert: <one or two sentences>
   Proposed action: <block / escalate / close>, because <evidence>
   Terrace query IDs: <ids>
   Was this Terrace evidence useful?  [useful] [not useful]
   ```

Never apply a block yourself. Proposals go through this organisation's approval flow.

For a queue, look up every alert's sources in one `batch_lookup_ips` call per 100, then group
alerts whose sources share a campaign: one operation gets one summary and one proposal, not one
per ticket.

## Ratings

The usefulness rating is one click for the analyst. When an analyst answers, call the Terrace
`feedback` tool with the evidence's `query_ids`, `rating` `useful` or `not_useful` (or `wrong` if
the analyst says the evidence was incorrect, not just unhelpful), the alert id as `case_ref`, and
the analyst's words, if any, as `comment`.

Do not rate your own evidence. If the analyst says more than a rating (a missing fact, a wrong
ASN), send that too: it is what Terrace tunes on.

## After a block

A block is a claim that the activity will stop. Check it. About a week after an approved block
went live at the enforcement point, look in the alert source for further activity from that
source, and from the rest of its operation. Report whether it stopped, and report any complaint
or analysis showing a block was wrong as soon as it arrives.

## In a Terrace POC

Playbook B1 measures this skill. `b1-triage-evidence` says which alerts get Terrace evidence and
which are the comparison group, and what to record for the KPIs. Read it before triaging.
