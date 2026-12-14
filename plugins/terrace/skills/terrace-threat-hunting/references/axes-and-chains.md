# Pivot axes and chains

The axes a pivot can follow, and the chain that fits each common question. Tool names and limits
are the Terrace MCP server's; `capabilities` says which of them this connection has.

## Axes

| axis | Terrace calls | it answers | join into your data |
|---|---|---|---|
| Campaign | `ip_campaigns`, `campaign_detail`, `campaign_members`, `list_campaigns` | Lone scanner or part of an operation? How big, since when, which techniques? | Every member against edge logs (firewall, WAF, VPN, proxy) |
| Behavioural similarity | `related_ips` with `by` = `tags`, `dst_ips` or `dst_ports` | What else is this actor running? | Siblings against edge logs |
| Technique | `tag_detail`, `explore_sources` with `tag`, `tag_ips`, `tag_trends` | Who else does exactly this, and is it surging? | Your WAF and IDS detections for the same behaviour |
| CVE | `lookup_ip` (observed exploits), `explore_sources` with `cve` | Who is exploiting this now, and since when? | Asset inventory and vulnerability scanner: do you run it, which version, is it exposed? |
| Infrastructure | `source_detail` (`kind` `asns` or `actors`), `explore_sources` with `asn`, `search_ips`, `ip_rdns` | What is this network or actor doing as a whole? | Flow and edge logs by network |
| Time | `ip_activity`, `ip_history`, the `campaign_detail` timeline | One-off or sustained? Was it active before your alert? | Your alert times: who saw it first, and by how long? |
| Ground truth | `pcap_query` filtered by `ip`, `tag`, `cve` or content | What exactly was sent? | Write or tune a detection; hunt for the same payload |
| Your account | `list_alerts`, `pull_feed` with `ips` | Is this already in your Terrace alerts or feed? | Your block lists |

Three limits worth knowing: `search_ips` and `explore_sources` cover sources active in the last 24
hours (`explore_sources` takes `window` `7d` or `30d`); `campaign_members` returns up to 500 per
call, so page it; and `explore_sources` returns facet counts for its filter set, which is the
cheap way to ask "how much matches this?" without listing it.

Payload indicators (a dropper URL, a callback host, a user agent) are not yet searchable across
sources. Confirm a shared payload with `pcap_query` on content, when the account has `mcp:pcap`.

## Choosing the chain

| the question | chain | join | what you can then say |
|---|---|---|---|
| "Terrace has never seen this IP" | behaviour from your log → `list_tags` → `explore_sources` with the tag → `ip_campaigns` on a sample | The same behaviour from other sources in your logs | The operation it belongs to by behaviour, or "new to Terrace, worth a person's time" |
| "Is this noise?" | `ip_campaigns` → `campaign_detail` → does it target anything you run? | Related open alerts and tickets | A bulk close with an evidence chain, or a reason not to |
| "One hit. How big is it?" | `ip_campaigns` → `campaign_members` → `related_ips` by tags | Every member against 30 days of edge logs | The whole block set, plus the members that reached you without alerting |
| "Did it land?" | `lookup_ip` → `ip_history` → `pcap_query` for what was sent | DNS, proxy and endpoint network events for anything the payload fetches or calls back to | A confirmed callback, or evidence there was none |
| "A big CVE just dropped" | `explore_sources` with `cve` → first seen from `lookup_ip` on a sample → `ip_campaigns` | Asset inventory, then logs back to Terrace's first-seen date | Your exposure, and a hunt that starts when exploitation started, not when the advisory came out |
| "Is the actor changing?" | `campaign_detail` timeline → `tag_trends` → new tags on the same infrastructure | A search for the new technique specifically | Early warning of a technique before it reaches you |
| "This host is talking to something odd" | the outbound destination → `batch_lookup_ips` → `ip_campaigns` → `source_detail` | The process on the host that made the connection | Whether the destination is known attacker infrastructure, and what it does |
