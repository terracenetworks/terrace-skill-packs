---
name: terrace-threat-hunting
description: Hunt and research threats with Terrace. Use whenever a question touches Terrace data or attacker activity, such as an IP, an alert, a CVE, a URL path or payload, a user agent, a port, or an internal host talking to something odd; for "is this noise?", "how big is this?", "did it land?", "are we exposed to this CVE and is anyone exploiting it?", "what is hitting our stack or our sector?", "what should we change in our defences?", "what are attackers doing to the product we build?", "is one of our own addresses compromised?" and "Terrace has never seen this IP"; and for a daily or weekly threat brief. Pivots from one indicator to the operation behind it, checks that against this organisation's own telemetry, and reports only what the evidence supports. Never answer a Terrace question from a single lookup.
---

# Threat hunting with Terrace

Terrace runs a deception network. It records what attackers do, so its value is in the
relationships between sources and in how behaviour changes over time, not in a verdict on one
address. A lookup that ends at "malicious" or at `seen=false` has used almost none of it.

**Rule zero: a single lookup is never the answer.** Before you give a verdict, make at least two
pivots inside Terrace and one join back into this organisation's own data, or say exactly why you
could not (a tool is locked, a log source is not reachable, a stop rule fired).

A pivot is one hop from something observed to a related set along a named axis. Keep the evidence
for every hop: the tool, its `query_id`, and why the hop links the two.

## Pick the job

| the ask | read | it ends with |
|---|---|---|
| An indicator or an alert: "is this noise?", "how big?", "did it land?" | [references/axes-and-chains.md](references/axes-and-chains.md) | The operation, whether it touched you, what to do |
| A vulnerability: "are we exposed, and is anyone exploiting it?" | [references/cve-investigation.md](references/cve-investigation.md) | Exposure, who is exploiting it and since when, a hunt window |
| "What is hitting our stack or sector?", "what does Terrace know that would improve our defences?" | [references/exposure-hunt.md](references/exposure-hunt.md) | Changes to specific defences, each from a measured finding: what matches you, then what transfers to you |
| "What are attackers doing to the product we build?" | [references/product-attacks.md](references/product-attacks.md) | New attack behaviours routed to your engineers, with the lead over public reports |
| "Is something of ours compromised, or hurting our reputation?" | [references/own-ranges.md](references/own-ranges.md) | A verdict on each flagged address of yours, and what to fix |
| A daily or weekly brief | [references/daily-brief.md](references/daily-brief.md) | A short list of signals that cleared the bar, or "nothing did" |

Every job uses the same loop and the same evidence rules below. Two neighbouring skills cover the
work that has its own routine: `terrace-alert-triage` for an alert queue, and
`terrace-block-review` when a Terrace feed drives a WAF, firewall or IPS. When a job needs a data
source of yours that is not bound yet, run `terrace-discover`.

## Before you start

Call `capabilities` once per session. It lists each Terrace tool as available or locked, and why.
Plan with the tools you have; do not plan a chain on a tool that will refuse. `pcap_query` needs
the `mcp:pcap` scope, spends the account's capture-query allowance and is rate-limited: always
pass a `limit`, and use it to confirm a conclusion that matters, not to explore.

## The loop

1. **Take any seed.** An IP, an alert, a CVE, a URL path or payload, a user agent, a port, a
   domain, an internal host behaving oddly, or a question about your stack.
2. **Sweep before you dive.** When there is more than one candidate, list them all with one line
   of evidence each and rank them before investigating any. The first interesting item is rarely
   the most important one.
3. **Characterise.** `batch_lookup_ips` for every address, even one (100 per call), then
   `lookup_ip` on the few that matter. **`seen=false` is a result, not a dead end.** Terrace does
   not try to cover every address on the internet. Pivot on what the source *did* in your logs:
   find the matching behaviour with `list_tags` (`q` searches names and descriptions), then
   continue from the tag.
4. **Expand on two or three axes.** Campaign and behavioural similarity are the default first
   pair for an IP Terrace has seen.
5. **Prune.** Keep what clears the thresholds below. Say how many you dropped.
6. **Join back.** Search this organisation's telemetry for every entity you kept, and for the
   behaviour itself. This is the step that finds what no lookup can: sources that touched you and
   never alerted, or proof that nothing did.
7. **Judge intent.** One of `targeted`, `opportunistic_relevant` (broad, but it hits software you
   run) or `background_noise` (broad, and nothing it wants is here). Use the campaign's morphology
   and surge, how widely it sprays, and whether its CVEs and ports match your stack.
8. **Try to break your own conclusion once.** Reach the same set by a second, independent path (a
   tag, a campaign, a payload). Where the paths disagree, that is a finding: report it.
9. **Act and record.** Propose the block set, detection, hunt query or suppression, each with its
   evidence chain. Propose only: applying a block or closing tickets goes through this
   organisation's own approval.

## Evidence rules

These come from Terrace's own research practice. Each exists because skipping it once produced a
claim that did not survive review.

**What a number means**

- **A ratio, not an impression.** "Up 9x against its 7-day average", never "surging". State the
  baseline and the window.
- **Every number carries its population, window and date.** A figure measured on one population
  (your ranges, one product's tags, one campaign) says nothing about another.
- **A running total and a one-day snapshot never sit side by side unlabelled.**
- **A new tag is not new traffic.** Terrace ships new detections constantly, so a jump under a
  recently added tag may be old traffic with a new label. Check when the tag first appeared
  (`tag_trends`, `tag_detail`). Say "newly recognised" unless you can show the traffic itself is
  new.

**What the traffic was**

- **Words follow the payload.** Scan, probe, vulnerability check, attempted exploit, weaponised
  attempt, confirmed compromise. Never use a stronger word than the bytes support, and never
  "successful" without proof from your own environment.
- **Count checkers and exploiters separately.** Much of the traffic around a new vulnerability
  is scanners sending a fixed probe with no exploit in it.
- **Define a set by what the behaviour must do, not by a label.** A tag or a tool name is a
  hypothesis about the traffic. The bytes an exploit has to send in order to work are the test.

**What you may claim**

- **A finding is for a defence, not for a list.** Say which control it changes (a detection, a
  filter, a patch order, a triage rule, an exposure review). A trend that changes none is not
  worth the reader's time, however large.
- **Start from a hypothesis and the measurement that would kill it.** Write both down before you
  query. Expect some hypotheses to die, and report the ones that did.
- **"Already known" is a point-in-time claim.** A lifetime verdict plus a first-seen date does
  not show a source was flagged before it reached you. Compare timestamps, and show both.
- **No "first" and no "only"** unless the timestamps prove it. "No public reporting found as of
  <time>" is the honest form of "nobody has seen this".
- **State the limits.** Results are capped and paged, captured payloads can be truncated, and
  some windows are 24 hours. Say what you could not check.
- **"Nothing cleared the bar" is a result.** Never stretch a weak finding to fill a report.

**What leaves the investigation**

- **Bound every join in time.** Cloud addresses change hands: a hit outside the dates Terrace saw
  the address active is probably a different tenant.
- **Shared infrastructure is weak evidence.** Never link two sources on a CDN, a proxy network or
  an ASN alone, and never on generic protocol tags.
- **Keep Terrace sensor addresses out of what you write.** Capture results include the
  destination that received the traffic; it is not an indicator.
- **De-duplicate before you count.** One address can sit in several campaigns, and one operation
  can be clustered as several campaigns that share CVEs, hosting mix and shape.

## Thresholds and stop rules

Starting values. Tighten them when a hop returns more than you can check.

- Keep `related_ips` candidates scoring 0.6 or higher.
- Keep campaigns whose confidence is medium or high.
- Prefer entities active in the last 7 days.
- At most about 50 entities carried forward per hop, and at most 4 hops from the seed.

Stop when a hop adds nothing new, when the best score on a hop is under the threshold, at 4 hops,
or as soon as the finding is decisive. A confirmed callback from inside the network is decisive:
escalate it, do not keep hunting.

## Output

Lead with the operation, not the indicator: who, how large, since when, what it wants, whether it
touched you, and what to do. Then the chain.

```
Operation: <what it is, in one line>
Size and age: <members or sources>, active since <date>, <rising / steady / fading, as a ratio>
What it wants: <CVEs, products, ports>; applies to us: <yes / no, and why>
In our data: <n> entities checked over <window>; <n> hits, <n> of them never alerted
Verdict: <targeted | opportunistic_relevant | background_noise>
Confidence: <high | medium | low>, because <one sentence>
Recommend: <block set / detection / hunt / suppression>
Chain: <seed> → <axis: tool, found → kept, why> → … (<query_ids>)
Not checked: <what you could not reach, and why>
```

A good answer reads like: "This address is one of several hundred hosts at one provider running a
path-traversal toolkit since mid-October. Three other members reached our WAF in the last 30 days
without alerting. We do not expose the framework its newest technique targets. Recommend blocking
the member set at the edge and closing the 41 related tickets as one operation."

## Recording and feedback

- **In a Terrace POC** (`./terrace-poc/profile.json` exists): append one `pivot` entry per seed
  with the `poc-ledger` skill, passing every `query_id` behind it. That skill lists the fields.
  Record counts you measured; leave a field out when you did not measure it.
- **Anywhere:** when a hunt paid off, or led nowhere, send the `query_ids` to the Terrace
  `feedback` tool with a rating and a line saying which axis it was. That is how the data and
  these thresholds improve.
