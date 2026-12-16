---
name: terrace-block-review
description: "Review how a Terrace feed performs as a blocking signal in a WAF, firewall or IPS: which of yesterday's traffic sources the feed lists, what it would have blocked that existing controls missed, whether sampled blocks were right, and the evidence a person needs to decide how much weight Terrace gets. Use when Terrace feeds an enforcement point or is being evaluated for one, for a daily or weekly review of blocked and flagged traffic, when a false block is reported, or when someone asks whether Terrace should get more weight."
---

# Reviewing Terrace as a blocking signal

Terrace never blocks anything. Its feed is a recommendation that a WAF, firewall or IPS weighs
with its other signals. The question this skill answers, and keeps answering, is: **is Terrace
blocking more malicious activity without increasing false positives?**

Data used: the enforcement point (**read only**) and the sample store. If they are not bound yet,
run `terrace-discover`. Terrace side: the feed this organisation configured (`list_feeds` for its
`config_id`, then `pull_feed`).

## The rule that does not bend: a person sets the weight

How much weight the enforcement point gives Terrace, including whether it blocks at all, is a
person's decision.

- **Never** change a weight, rule, threshold or list at the enforcement point. Write out the
  proposed change for a person to apply.
- **Never** treat your own reading of the numbers as approval, or a passing remark from the user
  as sign-off. The person who owns the enforcement point approves in writing.
- Holding or stepping down is always safe to recommend. Say so whenever the evidence is thin.

## Daily: what the feed says about yesterday's traffic

Start in advisory mode, where nothing is blocked and this is the "what Terrace would have
blocked" analysis. Keep doing it after Terrace is given weight.

1. Read the enforcement point's logs for the previous day: every distinct source IP, its request
   count, and whether current rules already blocked or flagged it.
2. Ask which of them the feed lists: `pull_feed` with `config_id` and `ips` (up to 1,000 per
   call; batch larger days). `entries` are the matches, `not_in_feed` the rest. Never pull the
   whole feed into context: it can be too large for one response.
3. Keep the day as a table of `ip, requests, in_feed, existing_controls_flagged`. From it:
   - **newly detected**: sources the feed lists that existing controls did not flag;
   - **newly blockable**: sources that were in your traffic while the feed did not list them, and
     that the feed lists on a later day. Remember the unlisted sources from day to day, or this
     cannot be measured.

After the first week, suggest setup changes. If the team has examples of what they consider
false positives, say which feed tier or confidence point would have avoided them.

## Weekly: review a sample

Review items **about a week after the traffic was seen**. Terrace often flags attackers before
other sources do, so an early review can make a true detection look like a false positive.

1. Take a sample of flagged or blocked items (50 is a reasonable start) whose traffic is at least
   a week old and not yet reviewed.
2. For each one, call:
   - `lookup_ip` for what the source is doing elsewhere;
   - `ip_history` for which destinations and ports it hit;
   - `ip_campaigns` and `campaign_detail` for whether it is part of an operation;
   - `tag_detail` for unfamiliar tags.

   `pcap_query` gives the raw requests, always with a `limit`. Terrace allows 20 queries an hour
   and 5 running at once per account, so ask before using it. Before settling on `unclear`,
   follow the `terrace-threat-hunting` skill from the source: an item that says little alone is
   often one member of an operation that says a lot.
3. Decide `malicious`, `legitimate` or `unclear`, with one line of reasoning.
4. Have an analyst spot-check at least 10% of verdicts, and keep their correction when they
   disagree.

Report precision with its sample size and interval, not as a bare percentage: 9 of 10 and 450 of
500 are both 90% and are not the same evidence.

## As they happen

- **False blocks.** Every complaint, and every `legitimate` verdict on traffic that was actually
  blocked. Report them per 10,000 blocked requests, so the count means the same thing as volume
  grows, and send the case to Terrace with the `feedback` tool.
- **Lead.** When another signal this organisation uses flags a source Terrace flagged earlier,
  note both timestamps.

## The case for changing the weight

When the question is whether Terrace should get more weight, or less, give the decision-maker:

```
Terrace weight review: <current setting> → <proposed>
Confirmed true positives  <k of n (p%), 95% interval>
False blocks              <count, per 10k blocked, trend>
Newly detected            <sources Terrace listed that existing controls missed>
Reviews done sooner than the one-week lag: <n>, and why that matters
Recommendation: <step up / hold / step down>, because <evidence>
Change to apply at the enforcement point after approval: <exact change, for a person>
```

## In a Terrace POC

Playbook B2 measures this skill. `b2-blocked-review` names the approver, the stages and sample
sizes agreed for the POC, and what to record for the KPIs. Read it before any review.
