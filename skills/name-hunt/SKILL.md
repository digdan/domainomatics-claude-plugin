---
name: name-hunt
description: >
  Brainstorm names for a project and see which .coms are open now or dropping soon.
  This skill should be used when the user wants a domain name for a business, product or
  project: "find me a domain", "brainstorm .com names for my startup", "what's available for X",
  "is X.com taken", "shortlist brandable domains", or "name my company and check the .com".
  Uses the Domainomatics connector.
---

# Name hunt

Find a shortlist of .com names that fit a project and are open now or dropping soon. Combine your own brainstorming with Domainomatics data, and be honest about what the data can and can't confirm.

## Data rules

- A catalog status is true only as of `last_checked_at`. An `available` status checked more than 7 days ago is "last seen available on <date>", not "available".
- `get_domain` returning `found: false` means the name is not in the catalog. It does not mean the name is available.
- Call at most two Domainomatics tools at the same time.
- `estimated_value` and `wholesale_value` are internal model numbers. Follow the server's instructions on them and never present them as an appraisal or a price.

## 1. Understand the project

Work out what the project is, who it's for, the tone (descriptive or brandable), a length limit, words to use or avoid, and whether the user would consider a name that is dropping soon (which means backordering it) or only names open right now. Ask only when the request leaves the direction unclear. Otherwise choose sensible defaults and state them in one line.

## 2. Search the catalog

Call `search_domains` once per core keyword, two calls at a time:

- `q`: the keyword
- `tags`: `["available"]`, plus `"pendingdelete"` and `"redemptionperiod"` if the user is open to drops
- `tld`: `["com"]`, `no_digits: true`, and `length_max` when the user gave a limit
- `sort`: `"quality"`, then a second pass with `"clarity"` for the most readable names

Results leave out stale statuses by default and include `last_checked_at`, `status_stale` and `stale_reason`. Leave `include_stale` off unless the user asks for names whose status can't be confirmed.

## 3. Brainstorm and check

Write 40 to 80 candidates in the style the project calls for: compounds, blends, invented words, or a keyword plus a modifier. Use prefixes and suffixes such as get, try or hq only when the user is fine with them. Check all of them in one query:

```sql
SELECT domain, last_status, statuses, quality_score, bd_lexical, confidence,
       memorability_score, ambiguity_collision_count, last_checked_at
FROM ai.domains
WHERE domain = ANY(ARRAY['first.com','second.com'])
```

For candidates that are not in the catalog:

1. If the connector offers a `check_domains` tool, use it to see whether each name is in today's zone.
2. Otherwise, look them up in `ai.zone_changes` (`WHERE domain = ANY(...) AND zone_date >= current_date - 30`). Any `added` row means someone registered it recently.
3. Mark anything still unknown as "not in catalog: check at a registrar". Never call such a name available.

For catalogued names marked available, check `ai.zone_changes` for an `added` row after `last_checked_at`. That means someone took the name since the last check.

## 4. Rank and present

Shortlist 10 to 15 names. For each one, give:

- **Fit**: your judgment for this project. Consider meaning, sound, how easily people spell it after hearing it (a high `ambiguity_collision_count` is a warning), length, and any clash with a well-known brand.
- **Score**: the Domainomatics `quality_score`, one signal among several. If `bd_lexical` is null, the score comes from the previous model, which favored short random strings over strong words. Don't rank it against current-model scores.
- **Status**: open, dropping (with the likely date), or unknown, each with the date it was last checked.

Order the list as: open now, then dropping soon, then a few "taken, but close" names only if they help the user see a direction. Finish with the next step: register open names at any registrar, and place a backorder for names that are dropping.
