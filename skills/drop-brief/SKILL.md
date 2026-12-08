---
name: drop-brief
description: >
  Find .com names about to drop, just released, or caught at drop, filtered to your criteria.
  This skill should be used when the user asks "what's dropping", "show me upcoming drops",
  "daily drop list", "expiring domains worth backordering", "what dropped yesterday",
  "what got caught at drop", or wants a regular brief of .com names leaving or re-entering
  the zone. Uses the Domainomatics connector.
---

# Drop brief

Produce a short, decision-ready brief of .com names that are about to drop, just dropped, or were caught at drop, filtered to the user's criteria.

## Data rules

- A catalog status is true only as of `last_checked_at`. Pending delete lasts about 5 days and redemption about 30, so a status checked longer ago than its phase can last is stale. Show the check date next to every status.
- Call at most two Domainomatics tools at the same time. The server rejects a third.
- In `run_sql`, filter on indexed columns, stay under 200 rows, and never select `raw` or `analysis` for more than one row. Statements time out after 8 seconds.
- `estimated_value` and `wholesale_value` are internal model numbers. Follow the server's instructions on them and never present them as an appraisal, a price or a bid.
- For custom SQL, follow the query-guide skill.

## 1. Settle the criteria

Use what the user gave. Fill the gaps with these defaults and state them in one line at the top of the brief:

- Letters only (no digits, no hyphens)
- Quality score 50 or higher
- Drop window: the next 35 days
- Adult names excluded

Use the user's keywords, niche, length limit or score floor in place of a default whenever they give one.

## 2. Dropping soon

Run this query, adjusting the filters to the criteria. Add `AND words @> ARRAY['keyword']` for a keyword, or `AND char_length(sld) <= N` for a length limit.

```sql
SELECT domain, quality_score, char_length(sld) AS len, category, words,
       drop_estimate->>'phase'    AS phase,
       drop_estimate->>'earliest' AS earliest,
       drop_estimate->>'likely'   AS likely,
       drop_estimate->>'latest'   AS latest,
       last_checked_at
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

The freshness clause is deliberate: it keeps only names whose status was confirmed recently enough to still be true. Never remove it to get more rows. If the result is thin, loosen the score floor or the window instead, and say so.

Then cross-check the top candidates against the zone in one query:

```sql
SELECT domain, zone_date, change, signal
FROM ai.zone_changes
WHERE domain = ANY(ARRAY['first.com','second.com'])
  AND zone_date >= current_date - 30
ORDER BY domain, zone_date DESC
```

Remove a candidate when the zone shows it `added`, `returned` or `renewed` after its `last_checked_at`: the owner probably restored it.

## 3. Just dropped and caught at drop

Use the latest zone date unless the user names one.

- `get_zone_changes` with `signal: "expired_drop"` and `min_quality` set to the floor: names that left the zone when they dropped. They may be open to register by hand. Check for a later `added` row before calling one open, and tell the user to confirm at a registrar.
- `get_zone_changes` with `signal: "caught"`: names re-registered right at drop. Report `provider_after` (the DNS host it landed on, such as dropcatch.com or spaceship.net) as market intel. `gap_days` shows how long the name was out of the zone.

Apply the letters-only filter with the `flags` field (`digits`, `hyphen`). Drop names flagged `random` when the user wants readable or brandable names. These rows carry no adult flag, so leave out obvious adult names by judgment.

## 4. Write the brief

1. One line: the criteria used and the zone date the data is as of.
2. **Dropping soon**: a table with Domain | Score | Phase | Likely drop (in the user's time zone, with the earliest–latest range) | Status checked.
3. **Just dropped**: Domain | Score | Dropped (zone date) | Taken since?
4. **Caught at drop**: Domain | Score | Landed on (DNS).
5. **Worth a look**: 3 to 5 picks, one line each. Explain each with the factors behind its score and your own read of the name. Fetch the factors for all picks in one query: `SELECT domain, bd_length, bd_word_count, bd_lexical, bd_pronounce, bd_short_tier, bd_commercial, bd_brand, bd_syllables, bd_ambiguity, memorability_score FROM ai.domains WHERE domain = ANY(ARRAY[...])`.
6. Caveats, only where they apply: how many stale statuses were left out, and that names outside the catalog are not covered.

Keep the brief under about 40 rows in total. Leave out empty sections. Never say a name will drop: drop dates are estimates, and owners can renew or restore until redemption ends.

## Reading the score

Rows where `bd_lexical` is null still carry a score from the previous scoring model, which weighted length far more heavily (short random strings outscored strong dictionary words). Don't rank scores from the two models against each other, and say when a score comes from the older model. Either way, give your own read of each name next to the score instead of treating the score as the verdict.
