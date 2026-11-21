# Status and Roadmap

NF is built in **work packages (WPs)** grouped into phases. An owner-approved **gate** sits between phases. The live board is [`PLAN.md`](https://github.com/gentecsys/normalized-fields/blob/main/PLAN.md); this page summarises it as of November 2026.

## Where the build is

| Phase | Scope | State |
| --- | --- | --- |
| 0. Foundations | Repo, CI matrix, benchmark dataset generator, ACF API inventory, contracts, differential test harness | ✅ Done |
| 1. Spike | Store (scalar, repeater, relationship), ACF bridge, minimal pivot, translated queries, spike benchmark | ✅ Done; **gate G1 passed** (9–77× faster than ACF PRO on the bench) |
| 2. Storage engine | Full field-type map, dictionary, bitmask slots, row pivot and rollups, rebuild job, revisions archive, meta API interception, background jobs, ACF port (scan, run, verify), repeater sorting, manual schema upgrades | ✅ Done; **gate G2 passed**: zero mismatches on a staging copy of a real client site (7,470 posts, 127,684 values) |
| 3. Query layer, loading, ACF API, Timber | Query compiler and planner, `nf_query()` builder, `WP_Query` integration, counting tier, batched loading, standalone ACF API, Timber, public REST API | 🚧 In progress |
| 4. Admin and release | React admin, collection builder, edit forms, import wizard, schema import/export, ACF Blocks and forms, third-party adapters, Block Bindings and Query Loop, AI abilities for agents (WordPress Abilities API, usable over MCP), AI-assisted field groups, field filling from text or PDF and bulk fill (WordPress AI Client, opt-in), hardening, docs | 🚧 Planned |
| 5. Remote PostgreSQL backend | Optional PostgreSQL storage for NF tables | 🚧 Planned |

## Feature status

### ✅ Available on `main`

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
| Converters for ACF post types, taxonomies and options pages, plus orphaned-meta and raw-SQL counters (library code; wired into the import wizard in WP 4.4) | [[Migrating from ACF]] |
| Background jobs on WP-Cron, with a failure cap | [[Background Jobs and Cron]] |
| Manual schema upgrades, with writes blocked while the schema is behind | [[Schema Upgrades]] |
| Repeater row sorting (`nf_sort`, custom sorters) | [[Repeater Sorting]] |
| Cleanup when WordPress deletes a post, term, user or comment | [[Concepts]] |
| Core meta API interception (opt-in filter until standalone mode) | [[PHP API]] |
| Query compiler and planner: pivot tier, typed-table probes, same-row conditions, bitmasks, selectivity ordering, deferred joins | [[Query Builder#how-queries-compile]] |
| `nf_query()` builder: `where`, `whereBetween`, `whereAny/All/None`, `whereRelated`, `whereRow`, `search`, `tax`, sorting, paging, cursors, `chunk()`, `posts()`, `terms()`, `users()`, `values()`, `wp_query()`, `count()`, `toSql()`, `explain()` | [[Query Builder]] |

### 🚧 Next up

| WP | Feature |
| --- | --- |
| 3.0c–3.0i | Pivot sets and slots set up by NF (`wp nf pivot sync`, triggers on upgrade, port and ACF group save; term and user sets), and a pivot rebuild from the typed tables (3.0c–3.0h merged, 3.0i in review) |
| 3.0j–3.0l | Fixes from a code review of the query and storage layers, done before `WP_Query` integration |
| 3.3a | `WP_Query` args translator (merged; hooked in by 3.3b) |
| 3.3b–d | `posts_pre_query` short-circuit, pagination parity, ACF relationship `LIKE` translation, DB-backed corpus |
| 3.4 | Counting tier (`nf_count`, count cache, capped counts) |
| 3.5 | Batched loading (20-card listing in ≤ 15 queries) |
| 3.6 | Standalone ACF API (`get_field()` etc. with ACF deactivated) |
| 3.7 | Timber integration |
| 3.9 | Public `nf/v1` REST API with anonymous-load controls |
| 4.12 | AI abilities: read-only schema, query, fields and count abilities for logged-in users, with an opt-in write ability; no SQL from agents (planned, Phase 4) |
| 4.13–4.16 | AI features on the WordPress AI Client, off by default: generate a field group from a prompt in the NF admin (refine it with follow-up prompts), fill fields from text or a PDF, bulk fill with dry run, budget and undo (planned, Phase 4) |

### Known limits today

- `wp nf port verify` compares **posts** only; terms, users, comments and options are ported but not yet verified.
- Arrays stored in scalar fields are kept but are **not queryable**, and the pivot and archive skip them.
- `nf_query()` returns results only for types that have a **pivot set**, and there's no public API or admin to set one up yet. Logged-out queries aren't guarded until WP 3.9: always set a `limit()`. See [[Query Builder#limits-today]].
- There is **no admin UI** yet. Everything runs through WP-CLI and ACF's admin (bridge mode).
- **Flexible content is not supported**, by design. The scan reports such fields, and their collection is not ported.
- Series and Group raw meta keys (`rows_0_name`) are not intercepted by the meta API yet.

## Supported environments (tested in CI)

- PHP 8.1, 8.2, 8.3, 8.4
- WordPress 7.0 and later
- MySQL 5.7, 8.0; MariaDB 10.4, 10.11
- ACF PRO and Secure Custom Fields (SCF) as migration sources
