---
name: market-trends
description: >
  Daily .com zone trends: registrations, drops, catches, DNS and marketplace flows, hot keywords.
  This skill should be used when the user asks about the .com market as a whole: "domain market
  trends", "what's happening in the .com zone", "how many .coms were registered this week",
  "which DNS providers or marketplaces are gaining", "trending keywords in new registrations",
  "how many 4-letter .coms are left", or wants a weekly market report. Uses the Domainomatics connector.
---

# Market trends

Report how the .com zone is moving, using the daily zone-file snapshots behind the Domainomatics Trends page.

## Data rules

- Call at most two Domainomatics tools at the same time.
- `get_zone_summary` returns a very large payload that can be cut off. For anything spanning more than one day, pull the specific `stats` keys with `run_sql` instead. Use `get_zone_summary` with no date only to list the retained zone dates, or for a single day's detail.
- Only a limited window of days is kept. Check the retained dates before promising a longer comparison.

## 1. Pick the window

Default to the last 7 zone dates compared with the 7 before them. Compare full weeks or matching weekdays, because weekend registrations run noticeably lower.

## 2. Pull the numbers

Daily totals and drop activity:

```sql
SELECT zone_date, domain_count, added_count, removed_count, ns_changed_count,
       (stats->'signals'->>'new')::int          AS new_regs,
       (stats->'signals'->>'expired_drop')::int AS expired_drop,
       (stats->'signals'->>'caught')::int       AS caught,
       (stats->'signals'->>'listed')::int       AS listed
FROM ai.zone_snapshots
WHERE tld = 'com'
ORDER BY zone_date DESC
LIMIT 14
```

DNS provider gainers over the window (use `'losers'` for the other side):

```sql
SELECT g->>'provider' AS provider, sum((g->>'net')::int) AS net
FROM ai.zone_snapshots s, jsonb_array_elements(s.stats->'flows'->'gainers') g
WHERE s.tld = 'com' AND s.zone_date > current_date - 7
GROUP BY 1 ORDER BY 2 DESC LIMIT 10
```

Keywords in new registrations (use `'removed'` for keywords in names leaving the zone):

```sql
SELECT k->>0 AS keyword, sum((k->>1)::int) AS n
FROM ai.zone_snapshots s, jsonb_array_elements(s.stats->'keywords'->'added') k
WHERE s.tld = 'com' AND s.zone_date > current_date - 7
GROUP BY 1 ORDER BY 2 DESC LIMIT 40
```

Inventory, patterns and categories for the latest day:

```sql
SELECT zone_date, stats->'market'->'inventory' AS inventory,
       stats->'market'->'categories' AS categories
FROM ai.zone_snapshots WHERE tld = 'com' ORDER BY zone_date DESC LIMIT 1
```

`inventory` holds `possible` and `registered` counts for all-letter lengths (`L1`–`L5`) and all-number lengths (`N1`–`N6`). `stats->'market'->'patterns'` holds the same counts for letter patterns, where L is a letter, N a number, C a consonant and V a vowel (for example `CVCV`, `LLNN`).

## 3. Read it carefully

- Net growth is `added_count` minus `removed_count`.
- A nameserver change is not an ownership change. Many moves are re-parking or a switch of DNS host.
- Marketplace and parking figures come from nameserver categories. A name listed for sale without moving its DNS isn't counted.
- Keyword counts come from word splits, so short fragments ("as", "er", "co", "re") are artifacts. Ignore them, but keep real short words such as "ai". Group the rest into themes (AI, local services, legal, gambling, and so on).
- Don't forecast prices or values.

## 4. Present

1. A headline: three numbers that matter most for the window (for example net growth, new registrations, names caught at drop), each compared with the prior period.
2. A small table or chart of daily added, removed and net.
3. The top five DNS gainers and losers, with a short note on what each provider is: a registrar, a host, a parking service, a marketplace or a drop-catcher.
4. Keyword themes.
5. Drop activity: expired drops and catches per day.
6. One paragraph giving your read of what changed and why it might matter to a domainer, with uncertain points labeled as uncertain.
