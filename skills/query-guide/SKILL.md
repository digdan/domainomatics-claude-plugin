---
name: query-guide
description: >
  Ask anything of millions of analyzed domains and the daily .com zone, with fast, correct queries.
  This skill should be used before writing custom SQL for Domainomatics `run_sql`, or when the user
  asks a domain-data question the other Domainomatics skills don't cover: "how many domains...",
  "query the domain database", "find every name where...", "pull a list of...", "compare these
  domains". Covers which tool to use, the views, indexed columns, limits, freshness rules and
  tested query patterns.
---

# Domainomatics query guide

## Choose the tool

| Question | Tool |
|---|---|
| "Find names like..." with standard filters | `search_domains` (fast, indexed, same ranking as the website) |
| Everything about one domain | `get_domain`, plus `get_history` for its timeline |
| What changed in the zone on a day | `get_zone_changes` |
| One day's market summary, or the list of retained dates | `get_zone_summary` |
| Counts, joins, custom filters, several days or many names | `run_sql` |
| The account's remaining daily budget | `get_usage` (free) |

`search_domains` and `get_domain` return `last_checked_at`, `status_stale` and `stale_reason`, and `search_domains` hides stale statuses unless `include_stale: true` is set. The SQL views don't have these fields, so in `run_sql` apply the freshness rules below yourself.

## Hard limits

- At most two Domainomatics calls at the same time. The server rejects a third.
- `run_sql` accepts one `SELECT` (or `WITH ... SELECT`), with no semicolons or comments. It returns at most 200 rows and times out after 8 seconds.
- Never select `raw` or `analysis` for more than one row.
- Aggregates over the whole `ai.domains` view (about 5.6 million rows), such as percentiles or `GROUP BY` over everything, time out. Narrow with an indexed predicate first.

## Make queries fast

Indexed in `ai.domains`: `domain` (including trigram for `ILIKE`), `quality_score DESC`, `(last_status, quality_score)`, `(tld, quality_score)`, `confidence`, `memorability_score`, `registry_expires_at`, `(drop_estimate->>'phase')`, `row_updated_at`, GIN on `words` / `statuses` / `nameservers`, and `char_length(sld)`.

- For top-N by score, filter on a range (`WHERE quality_score >= 60 ORDER BY quality_score DESC`). A bare `ORDER BY quality_score DESC` puts NULL scores first and an `IS NOT NULL` filter can time out.
- Match arrays with containment: `statuses @> ARRAY['pending delete']`, `words @> ARRAY['loan']`, `nameservers @> ARRAY['ns1.example.com']`.
- Cast drop dates: `(drop_estimate->>'likely')::timestamptz`.
- Look up a list of names with `domain = ANY(ARRAY['a.com','b.com'])`.
- `ai.zone_changes` is indexed on `(tld, zone_date, signal, quality_score DESC)` and `(domain, zone_date DESC)`. Always filter by `tld` and `zone_date`, or by `domain`.

## Freshness

Every status in `ai.domains` is true as of `last_checked_at`, not as of now. Transient statuses go stale fast:

| Status or phase | Lasts about | Trust it if checked within |
|---|---|---|
| pending delete / `pendingDelete` | 5 days | 2 days |
| redemption period / `redemption` | 30 days | 7 days |
| available | until someone registers it | 7 days to call it "available now" (the server flags it `availability_unverified` after about a month), and only with no zone `added` row since |

Show the check date whenever you report a status. Cross-check against `ai.zone_changes`: an `added` row after `last_checked_at` means the name was registered or restored since the check.

## Reading the numbers

- `quality_score` (0–100) is the main ranking score. Rows where `bd_lexical` is null still carry a score from the previous scoring model, which weighted length far more heavily (short random strings outscored strong dictionary words). Don't rank scores from the two models against each other, and say when a score comes from the older model. Explain a score through its `bd_*` factors and give your own read of the name next to it.
- `confidence` is how cleanly the name splits into words. `memorability_score` is 0–100.
- `estimated_value` and `wholesale_value` are internal model numbers. Follow the server's instructions on them and never present them as an appraisal, a price or a bid.
- Backlink columns are historical and no longer refreshed.

## References

- `references/schema.md`: every view and column, zone signals, drop phases.
- `references/recipes.md`: tested queries for common questions.
