# Domainomatics schema (`ai` views)

`run_sql` can see only these four views. System catalogs and `pg_*` functions are blocked.

## ai.domains

One row per catalogued domain (about 5.6 million, mostly .com).

**Identity**: `domain` (lowercase FQDN, primary key), `sld`, `tld`, `is_idn`, `input`.

**Registry facts**: `source` (rdap, whois or api), `registrar_name`, `registrar_iana_id`, `registry_created_at`, `registry_updated_at`, `registry_expires_at`, `statuses` (text[] of EPP tokens such as `active`, `client hold`, `redemption period`, `pending delete`, `client transfer prohibited`), `nameservers` (text[]), `raw` (RDAP body with contact entities removed).

**Staleness** (returned by `get_domain` and `search_domains`, not present in the SQL view): `status_stale` (boolean) and `stale_reason` (for example `drop_window_passed` or `availability_unverified`).

**Lookup bookkeeping**: `last_checked_at`, `last_status` (`ok` means registered; also `available`, `not_registered`, `error`, `rate_limited`, `unsupported_tld`), `error_count`, `last_error`, `row_created_at`, `row_updated_at` (the last time anything about the row changed; not the same as when the status was checked).

**Name analysis**:
- `quality_score` (0–100, the main ranking score), `confidence` (0–1, how cleanly the name splits into words), `memorability_score` (0–100), `syllables`, `words` (text[]), `wordiness`, `language`, `category`, `route`, `tld_tier`, `coherence_hits`.
- `estimated_value`, `wholesale_value`: internal model numbers. Follow the server's instructions on them.
- `use_case_*`: suggested use (`category`, `label`, `description`, `summary`, `era`, `dated`, `crowded`, `confidence`). Only meaningful when `use_case_matched` is true.
- `ambiguity_*`: spelling-from-sound ambiguity (`method`, `bits_per_phoneme`, `collision_count`). A higher collision count means more ways to misspell the name after hearing it.
- `bd_*`: signed contributions of each factor to the quality score: `length`, `word_count`, `wordiness`, `hyphen`, `digits`, `commercial`, `brand`, `names`, `geo`, `adult`, `ambiguity`, `language`, `idn`, `tld_coherence`, `syllables`, `lexical` (real-word content), `pronounce` (pronounceability), `short_tier` (short-name tier). Positive values help, negative values hurt, and 0 means the factor doesn't apply. `lexical`, `pronounce` and `short_tier` exist only on rows scored by the current model; when they are null, `quality_score` comes from the previous model.
- `analysis`: the full analysis as jsonb. Select it for one row at a time only.

**Lifecycle**: `drop_estimate` (jsonb):
- `phase`: `redemption`, `pendingDelete`, `graceInferred` or `active`
- `phaseLabel`: a readable label
- `earliest`, `likely`, `latest`: ISO times the name could drop
- `daysUntilEarliest`, `daysUntilLikely`, `daysUntilLatest`
- `estimatedAt`: when the estimate was made

For `active` names the dates assume the owner never renews. Don't present them as a forecast.

**Web history**: `wayback` (jsonb): the first and last Internet Archive snapshot (`datetime`, `url`) and the flags `spam`, `adult`, `gambling` and `foreign_language`.

**Backlinks** (historical, no longer refreshed): `backlink_count`, `referring_domains`, `backlink_rank`, `backlink_spam_score`.

## ai.domain_history

The registration timeline. Columns: `domain`, `event_type` (`registered`, `expiration`, `transferred`, `status_change`, `zone_change`), `status_from` / `status_to` (product status: `available`, `expiring`, `unavailable`), `last_status_from` / `last_status_to`, `statuses`, `occurred_at`, `observed_at`, `source` (`rdap`, `digest`, `web`, `zone`), `detail` (jsonb). Indexed on `(domain, occurred_at DESC)`. Many domains have no events.

## ai.zone_snapshots

One row per daily .com zone-file diff (the data behind the Trends page). Only a recent window is kept, and `get_zone_summary` lists the retained dates.

Columns: `tld`, `zone_date`, `compared_to`, `domain_count`, `added_count`, `removed_count`, `ns_changed_count`, `stats` (jsonb).

Useful `stats` keys:
- `signals`: the count for each signal (see below)
- `flows.gainers`, `flows.losers`: arrays of `{provider, net, added, removed, movedIn, movedOut, count}`
- `market.total`, `market.lengths`, `market.digits`, `market.hyphen`, `market.idn`
- `market.inventory`: `{L1..L5, N1..N6: {possible, registered}}` for all-letter and all-number lengths
- `market.patterns`: the same for letter patterns (L letter, N number, C consonant, V vowel), for example `CVCV` or `LLNN`
- `market.providers`, `market.categories` (`expired`, `parking`, `suspended`, `marketplace`), `market.categoryProviders`
- `keywords.added`, `keywords.removed`: arrays of `[word, count]`
- `catalog`, `changes`, `composition`, `bursts`

## ai.zone_changes

Per-domain changes for each zone date. It covers every .com that changed, catalogued or not.

Columns: `zone_date`, `tld`, `domain`, `change` (`added`, `removed`, `ns_changed`), `signal`, `provider_before` / `provider_after`, `category_before` / `category_after` (`marketplace`, `parking`, `expired`, `suspended`, ...), `sld_length`, `flags` (`idn`, `homograph`, `random`, `digits`, `hyphen`), `quality_score`, `confidence`, `words`, `in_catalog`, `catalog_status`, `catalog_phase`, `gap_days` (days the name was out of the zone before returning).

Indexed on `(tld, zone_date, signal, quality_score DESC)` and `(domain, zone_date DESC)`.

### Signals

| Signal | Meaning |
|---|---|
| `new` | First-time registration |
| `caught` | Re-registered right at drop |
| `reregistered` | Registered again after being out of the zone for a while |
| `returned` | Came back into the zone (for example, restored by its owner) |
| `left_zone` | Removed from the zone |
| `expired_drop` | Removed from the zone because it dropped after expiring |
| `short_lived` | Removed shortly after being added |
| `listed` / `delisted` | Moved its DNS onto or off a marketplace |
| `parked` / `unparked` | Moved its DNS onto or off a parking service |
| `expired` / `renewed` | Moved its DNS onto or off an expired-name holding page |
| `suspended` / `unsuspended` | Moved its DNS onto or off a suspension host |
| `moved` | Changed DNS provider |
