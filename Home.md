# Normalized Fields (NF)

**Normalized Fields** is a GPL WordPress plugin that replaces Advanced Custom Fields (ACF). Themes keep calling `get_field()`, `have_rows()` and `acf_add_local_field_group()` as before. The difference is storage: NF keeps field values in a fixed set of **typed, pivot and lookup tables** instead of `wp_postmeta`, so filtering, sorting, repeater queries and reverse relationships become index seeks instead of full scans.

> [!WARNING]
> **Work in progress.** NF is under active development and is **not ready for production sites**. Pages in this wiki mark each feature as **✅ Available** (merged on `main` and tested) or **🚧 Planned** (designed, with the work package that will build it). Code examples for planned features show the intended API, which may still change.

## Why NF

ACF writes every value, every repeater sub-field and every field-key reference as its own row in `wp_postmeta`. Any query by field value then means self-joins on an unindexed `LONGTEXT` column, and relationship lookups use `LIKE '%"123"%'` on serialized arrays.

Measured at 100,000 posts against ACF with performance indexes:

| Query | ACF (tuned) | NF | Faster |
| --- | --- | --- | --- |
| Archive: featured, upcoming, page 1 + total | 54 ms | 13.9 ms | 4× |
| Multi-filter: price, capacity, category, dates | 575 ms | 24.4 ms | 24× |
| Reverse relationship: events featuring an artist | 417 ms | 0.8 ms | 520× |
| Repeater sub-field: a session on a date after 18:00 | 2,478 ms | 0.8 ms | 3,180× |

Full numbers: [[Performance and Benchmarks]].

## Start here

| If you want to… | Read |
| --- | --- |
| Know what works today | [[Status and Roadmap]] |
| Install NF on a test site | [[Installation and Requirements]] |
| Understand how data is stored | [[Concepts]] |
| Move an ACF site's data into NF | [[Migrating from ACF]] |
| Run commands | [[WP-CLI Commands]] |
| Set up cron for background jobs | [[Background Jobs and Cron]] |
| Upgrade the database after a plugin update | [[Schema Upgrades]] |
| Sort repeater (Series) rows | [[Repeater Sorting]] |
| Call NF from PHP | [[PHP API]] and [[Hooks Reference]] |
| Query by field values | [[Query Builder]] and [[WP_Query and Timber]] |
| Expose fields to blocks and REST | [[REST API and Blocks]] |
| Know how NF protects a site | [[Security Model]] |
| Work on NF itself | [[Contributing]] |
| Quick answers | [[FAQ]] |

## Terms used in this wiki

- **Collection:** NF's name for a set of fields shown together. ACF calls it a *field group*. The ACF-compatible functions keep ACF's names.
- **Series:** NF's name for the repeater field. Each entry is a **row**. Code and ACF JSON still say `repeater`.
- **Typed tables:** `nf_int`, `nf_dec`, `nf_date`, `nf_str`, `nf_text`, `nf_json`. These are the source of truth.
- **Pivot:** one flat, indexed row per object, holding its filterable values. It is derived from the typed tables and can be rebuilt at any time.
- **Bridge mode:** ACF stays active, and NF mirrors every ACF write into its tables.
- **Standalone mode:** ACF is deactivated, and NF serves the ACF API itself.

## Links

- Repository: [gentecsys/normalized-fields](https://github.com/gentecsys/normalized-fields)
- Design document: [`docs/design.md`](https://github.com/gentecsys/normalized-fields/blob/main/docs/design.md)
- Build status board: [`PLAN.md`](https://github.com/gentecsys/normalized-fields/blob/main/PLAN.md)
- Decisions: [`DECISIONS.md`](https://github.com/gentecsys/normalized-fields/blob/main/DECISIONS.md)
- Licence: GPL v3 or later
