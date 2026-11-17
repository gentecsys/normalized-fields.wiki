# Security Model

Performance and security are NF's top priorities. A field plugin with a public query API can easily become the cheapest way to overload a site, or a way to read private values. These rules prevent both.

## Core rules

| Rule | Status |
| --- | --- |
| **Anonymous reads never write.** A GET or HEAD from a logged-out visitor never writes to any NF table, directly or by queuing a job | ✅ Holds for everything built; enforced by tests in each new area |
| **No anonymous field writes over REST.** No route saves field values for a logged-out request, including `/wp/v2/comments` with `rest_allow_anonymous_comments` on | 🚧 WP 3.9 |
| **Comment fields** save only after WordPress accepted the comment (`comment_post`), so "Allow comments", login-to-comment, flood protection and the disallowed list apply first. Nothing is saved for spam or rejected comments | 🚧 |
| **Guest forms** are refused unless `nf_allow_guest_forms` is on (off by default). When on: only fields the form rendered (signed list), NF validation and nonce, 5 submissions per IP per minute | 🚧 WP 4.7 |
| **Schema upgrades are manual.** Only activation, the admin button (nonce + `activate_plugins`) or `wp nf upgrade` run them | ✅ |
| **Cron is not a trusted context.** `wp-cron.php` is public, so cron never runs upgrades and can't start jobs; it only runs slices of jobs an admin or WP-CLI queued | ✅ |
| **Writes blocked while the schema is behind**, instead of guessing at tables that may not exist | ✅ |
| **Field exposure is opt-in.** `show_in_rest` and `rest_filterable` are off by default, and a field can't be filtered on unless it is filterable, so filters can't leak values | 🚧 WP 3.9 |
| **Visibility matches core.** Anonymous requests see `publish` only; other statuses need core's capabilities; password-protected posts return no field values without the password | 🚧 WP 3.3 / 3.9 |

## Why "anonymous reads never write"

Any table an anonymous GET can write to can be grown by anyone with a loop and varying parameters. So:

- The count cache (`nf_count_cache`) is read by anonymous requests but written only by logged-in requests and background jobs.
- Rate-limit counters live only in an object cache or APCu, never in files or tables.
- The N+1 detector and debug logging write nothing for anonymous requests.
- Cold-query slots use MySQL `GET_LOCK`, which writes no table and is released when the connection ends.

## Limiting load from outside (D-18)

NF doesn't try to tell bots from people. It limits the work **any** anonymous request can cause, so NF is never the cheapest way to hurt a site:

| Control | What it does |
| --- | --- |
| Query profiles (default) | Each collection declares the fields, operators, buckets, sorts and page sizes anonymous queries may use. The URL space is finite and cacheable |
| Early guard | Runs before Composer loads. Refuses `_method`, `_envelope`, `_jsonp`, `rest_route=` and over-long URLs; 308-redirects non-canonical parameter order |
| Cold-query slots | A few site-wide slots for queries that miss every cache (2 counts, 4 lists) under a 250 ms statement timeout |
| Graceful degradation | No count slot: `total: null`. No list slot: `503` with `Retry-After`. Front-end `nf_query()` returns no rows rather than an error |
| Per-prefix budget | With an object cache or APCu only, charged by cold cost, never by cache hits, so shared IPs (offices, mobile carriers) are safe |
| Edge caching | `s-maxage=300, stale-while-revalidate=600, stale-if-error=3600`; saves purge object keys only |

Client IP comes from `REMOTE_ADDR`, or from `NF_TRUSTED_IP_HEADER` only when the request comes from `NF_TRUSTED_PROXIES`. `X-Forwarded-For` is never trusted by default.

### What this can't stop

- Traffic above the server's capacity (a volumetric flood) queues or times out the whole site. That's the job of a CDN or WAF.
- Pantheon skips its cache for a `NO_CACHE` cookie; a plugin can't prevent that.
- Scraping: rendered HTML shows the same data.

With a WAF, keep all of the above and add rate rules for both `/wp-json/nf/` and `?rest_route=/nf/`.

## Data safety

- **NF never modifies ACF's data.** In bridge mode, `wp_postmeta` stays the source of truth; NF's tables are a copy until you switch.
- **Uninstall never drops field data.**
- **Derived tables are rebuildable:** the pivot, row pivot and dictionary can be rebuilt from the typed tables at any time, so a sync bug costs a rebuild, not data.
- **Planned cleanup of ACF rows** writes a restorable JSON backup of every row first, and runs only after verify reports zero mismatches.

## SQL

- All NF SQL goes through one backend adapter (`nf_db()`) with bound parameters; values are never interpolated.
- `IN` lists are capped (`UnsupportedQueryException: List too long.`).
- Field names in queries resolve through the field map to integer IDs and fixed slot names, so user input never reaches an identifier.

## Reporting a vulnerability

Please don't open a public issue. Use GitHub's **Report a vulnerability** (Security tab → Advisories) on the repository.
