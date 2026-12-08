# Tested query recipes

Each of these ran inside the 8-second limit against the live views in December 2026. Adjust the filters, but keep the indexed predicate that makes each one fast.

## Names dropping soon, freshly confirmed

```sql
SELECT domain, quality_score, char_length(sld) AS len,
       drop_estimate->>'phase' AS phase, drop_estimate->>'likely' AS likely, last_checked_at
FROM ai.domains
WHERE drop_estimate->>'phase' IN ('pendingDelete','redemption')
  AND (drop_estimate->>'likely')::timestamptz BETWEEN now() AND now() + interval '35 days'
  AND last_checked_at > now() - CASE WHEN drop_estimate->>'phase' = 'pendingDelete'
                                     THEN interval '2 days' ELSE interval '7 days' END
  AND sld !~ '[0-9-]'
  AND quality_score >= 50
  AND coalesce(bd_adult, 0) = 0
ORDER BY quality_score DESC
LIMIT 40
```

Add `AND words @> ARRAY['loan']` for a keyword.

## Check a list of names

```sql
SELECT domain, last_status, statuses, quality_score, confidence, last_checked_at
FROM ai.domains
WHERE domain = ANY(ARRAY['cargo.com','hexfreight.com'])
```

Names missing from the result are not in the catalog. That does not make them available.

## Zone events for a list of names (catalogued or not)

```sql
SELECT domain, zone_date, change, signal, provider_after
FROM ai.zone_changes
WHERE domain = ANY(ARRAY['actoh.com','dawfreight.com'])
  AND zone_date >= current_date - 30
ORDER BY domain, zone_date DESC
```

## Top names above a score

```sql
SELECT domain, quality_score, last_status
FROM ai.domains
WHERE quality_score >= 70
ORDER BY quality_score DESC
LIMIT 20
```

Always use a range filter. A bare `ORDER BY quality_score DESC` returns NULL scores first.

## Count names in a score band

```sql
SELECT count(*) FILTER (WHERE quality_score >= 55) AS q55,
       count(*) FILTER (WHERE quality_score >= 60) AS q60
FROM ai.domains
WHERE quality_score >= 50
```

## Registry expiry in the next 30 days

```sql
SELECT domain, quality_score, registrar_name, registry_expires_at, statuses, last_checked_at
FROM ai.domains
WHERE registry_expires_at BETWEEN now() AND now() + interval '30 days'
  AND quality_score >= 55 AND sld !~ '[0-9-]'
ORDER BY registry_expires_at
LIMIT 50
```

Most of these names renew. Passing the expiry date only starts the grace period, so use `drop_estimate` for real drop candidates.

## Daily zone totals and signals

```sql
SELECT zone_date, domain_count, added_count, removed_count, ns_changed_count,
       (stats->'signals'->>'new')::int AS new_regs,
       (stats->'signals'->>'expired_drop')::int AS expired_drop,
       (stats->'signals'->>'caught')::int AS caught
FROM ai.zone_snapshots
WHERE tld = 'com'
ORDER BY zone_date DESC
LIMIT 14
```

## DNS provider net gains over 7 days

```sql
SELECT g->>'provider' AS provider, sum((g->>'net')::int) AS net_7d
FROM ai.zone_snapshots s, jsonb_array_elements(s.stats->'flows'->'gainers') g
WHERE s.tld = 'com' AND s.zone_date > current_date - 7
GROUP BY 1 ORDER BY 2 DESC LIMIT 10
```

## Keywords in new registrations over 7 days

```sql
SELECT k->>0 AS keyword, sum((k->>1)::int) AS added_7d
FROM ai.zone_snapshots s, jsonb_array_elements(s.stats->'keywords'->'added') k
WHERE s.tld = 'com' AND s.zone_date > current_date - 7
GROUP BY 1 ORDER BY 2 DESC LIMIT 40
```

## Inventory: how many short .coms are left

```sql
SELECT zone_date,
       stats->'market'->'inventory'->'L4'  AS four_letter,
       stats->'market'->'inventory'->'L5'  AS five_letter,
       stats->'market'->'patterns'->'CVCVC' AS cvcvc
FROM ai.zone_snapshots
WHERE tld = 'com'
ORDER BY zone_date DESC
LIMIT 1
```

Unregistered equals `possible` minus `registered`. Names on hold are not in the zone, so "unregistered" here means "not in the zone".

## Patterns that time out

- `percentile_disc` or `percentile_cont` over all of `ai.domains`
- `ORDER BY quality_score DESC` with only `WHERE quality_score IS NOT NULL`
- `GROUP BY` over `ai.domains` without an indexed filter
