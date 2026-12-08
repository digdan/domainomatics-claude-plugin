---
name: domain-report
description: >
  A one-page report on any domain: status, drop window, history, score breakdown and a clear take.
  This skill should be used when the user asks about one specific domain: "tell me about
  example.com", "research this domain", "what's the history of X.com", "when does X.com expire
  or drop", "is X.com a good name", "should I buy, backorder or renew X.com", or pastes a
  single domain and asks what Claude makes of it. Uses the Domainomatics connector.
---

# Domain report

Produce a one-page, plain-English report on a single domain, built from Domainomatics data plus your own judgment of the name.

## Data rules

- A catalog status is true only as of `last_checked_at`. Show that date with the status, and say when it is old enough that the status may have changed.
- Call at most two Domainomatics tools at the same time.
- `estimated_value` and `wholesale_value` are internal model numbers. Follow the server's instructions on them and never present them as an appraisal, a price or a bid.
- `get_domain` returning `found: false` means the name is not in the catalog. It does not mean the name is available.
- `get_domain` returns `status_stale` and `stale_reason`. When `status_stale` is true, the stored status is no longer reliable.

## 1. Gather

1. Normalize the input: lowercase it, strip any scheme, path and `www.`, and add `.com` only when the user clearly means .com.
2. Call `get_domain` and `get_history` (limit 50) together.
3. Then run this query. It works for any .com that changed during the retained window, whether or not it is in the catalog.

```sql
SELECT zone_date, change, signal, provider_before, provider_after,
       category_before, category_after, gap_days
FROM ai.zone_changes
WHERE domain = 'example.com'
ORDER BY zone_date DESC
LIMIT 30
```

If the connector offers a `check_domains` tool, call it as well to confirm whether the name is in today's zone.

## 2. When the name is not in the catalog

Say so plainly, and report whatever the zone query or `check_domains` found. Without either, say you can't confirm whether it is registered and suggest checking at a registrar. Offer to find similar catalogued names with `search_domains`, using the main word as `q`.

## 3. Write the report

Start with the domain and a one-line verdict, for example: "Registered since 1996 and renewed through 2028; not a drop candidate."

**Status** (as of the `last_checked_at` date): whether it is registered, the registrar, the created and expiry dates, and the EPP statuses in plain English (glossary below). Name the nameservers and what they suggest: a marketplace (afternic.com, dan.com, atom.com, brandbucket.com), parking (dns-parking.com, sedoparking.com, bodis.com), an expired-name holding page (renewyourname.net, dns-expired.com, pendingrenewaldeletion.com), or a working site.

If `status_stale` is true, say so and explain `stale_reason` in plain words. For example, `drop_window_passed` means the expected drop date has passed, so the name has most likely dropped or been re-registered since; `availability_unverified` means it was last confirmed available too long ago to rely on.

**Lifecycle**: use `drop_estimate`. For `redemption`, `pendingDelete` or `graceInferred`, give the phase label and the earliest, likely and latest drop dates in the user's time zone. For `active`, give the expiry date and say the name only drops if the owner fails to renew. Don't present `daysUntilLikely` as a forecast for an active name.

**History**: merge `get_history` and the zone events into one dated timeline, newest first, at most about 10 lines. Point out patterns such as repeated drops and catches, short-lived registrations, or moves onto a marketplace.

**The name**: give the quality score, memorability, syllables, the word split with its confidence, the category, and the suggested use case when `use_case_matched` is true. Name the two or three factors that help it most and hurt it most from the `bd_*` fields, in plain words ("length costs it points"; "reads as a commercial term"). If `ambiguity_collision_count` is high, warn that people may misspell it after hearing it.

Rows where `bd_lexical` is null still carry a score from the previous scoring model, which weighted length far more heavily (short random strings outscored strong dictionary words). Don't rank scores from the two models against each other, and say when a score comes from the older model. Either way, give your own read of the name next to the score instead of treating the score as the verdict.

**Web footprint**: from `wayback`, give the first and last snapshot dates and any `spam`, `adult`, `gambling` or `foreign_language` flags. A spam or adult past is a real risk for a buyer. Label backlink figures as historical, because they are no longer refreshed.

**Take**: your judgment. Say who would want this name, the risks, and the sensible next step: backorder it, contact the owner, register it by hand, or pass. If the name contains a well-known brand or trademark, say so and suggest checking a trademark database before buying. Give no prices or valuations.

## EPP status glossary

| Status | Plain English |
|---|---|
| client / server transfer prohibited | Transfer lock. Normal for most registered names. |
| client / server update or delete prohibited | Change and delete locks. Normal. |
| client / server hold | Removed from DNS. Often expired, unpaid or in dispute. |
| auto renew period, renew period | Recently renewed. |
| redemption period | Expired and deleted by the registrar. The owner can still restore it for about 30 days. |
| pending delete | The final few days. It can no longer be restored and will be released. |
| pending transfer | Moving to another registrar. |
| active, ok | Registered with no special conditions. |
