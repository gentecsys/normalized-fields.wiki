# Status

What NF can do on `main` today. NF is under active development and is **not ready for production sites**.

## ✅ Available on `main`

| Feature | Page |
| --- | --- |
| Typed storage for every ACF field type except flexible content | [[Concepts]] |
| Series (repeater) rows with nesting; groups, clones, link and Google Map fields | [[Concepts]] |
| Arrays written into text fields by importers are kept as is | [[Concepts#arrays-in-scalar-fields]] |
| Pivot, dictionary, bitmask slots, row pivot, rollups, rebuild job | [[Concepts]] |
| Revisions and autosaves in `nf_archive` | [[Concepts]] |
| **Bridge mode:** every ACF save is mirrored into NF | [[Migrating from ACF]] |
| Port ACF data: `wp nf port scan`, `run`, `verify` | [[Migrating from ACF]] |
| Port values of terms, users, comments and options pages (`port_objects` job) | [[Migrating from ACF]] |
| Converters for ACF post types, taxonomies and options pages, plus orphaned-meta and raw-SQL counters (library code) | [[Migrating from ACF]] |
| Background jobs on WP-Cron, with a failure cap | [[Background Jobs and Cron]] |
| Manual schema upgrades, with writes blocked while the schema is behind | [[Schema Upgrades]] |
| Repeater row sorting (`nf_sort`, custom sorters) | [[Repeater Sorting]] |
| Cleanup when WordPress deletes a post, term, user or comment | [[Concepts]] |
| Core meta API interception (opt-in filter until standalone mode) | [[PHP API]] |
| Query compiler and planner: pivot tier, typed-table probes, same-row conditions, bitmasks, selectivity ordering, deferred joins | [[Query Builder#how-queries-compile]] |
| `nf_query()` builder: `where`, `whereBetween`, `whereAny/All/None`, `whereRelated`, `whereRow`, `search`, `tax`, sorting, paging, cursors, `chunk()`, `posts()`, `terms()`, `users()`, `values()`, `wp_query()`, `count()`, `toSql()`, `explain()` | [[Query Builder]] |
| Batch field loading per result set, Series row batches, N+1 detector (`nf/debug/n_plus_one`); used by `get_field()` from standalone mode | [[WP_Query and Timber#loading-without-n1]] |
| `WP_Query` on NF fields: full short-circuit and mixed queries through `post__in` (opt-in filter, experimental) | [[WP_Query and Timber]] |

## Known limits today

- `wp nf port verify` compares **posts** only; terms, users, comments and options are ported but not yet verified.
- Arrays stored in scalar fields are kept but are **not queryable**, and the pivot and archive skip them.
- `nf_query()` returns results only for types that have a **pivot set**. Logged-out queries aren't guarded yet: always set a `limit()`. See [[Query Builder#limits-today]].
- There is **no admin UI** yet. Everything runs through WP-CLI and ACF's admin (bridge mode).
- **Flexible content is not supported**, by design. The scan reports such fields, and their collection is not ported.
- `nf_with` loads only `thumbnail` today; field paths wait for standalone mode.
- Series and Group raw meta keys (`rows_0_name`) are not intercepted by the meta API yet.

## Supported environments (tested in CI)

- PHP 8.1, 8.2, 8.3, 8.4
- WordPress 7.0 and later
- MySQL 5.7, 8.0; MariaDB 10.4, 10.11
- ACF PRO and Secure Custom Fields (SCF) as migration sources
