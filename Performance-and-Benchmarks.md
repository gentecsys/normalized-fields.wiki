# Performance and Benchmarks

## Design benchmark

The same synthetic event catalogue was loaded into ACF-style `wp_postmeta` and into NF's tables, and each query ran against both. **For every filter query, NF returned exactly the same post IDs as ACF.**

**Setup:** MariaDB 10.11, 2 vCPU, 3 GB buffer pool, warm cache (all data in memory, the best case for ACF). Each event has 17 top-level fields and a 5-row × 3-sub-field `sessions` Series: 66 `wp_postmeta` rows per post. ACF queries are written the way `WP_Query` `meta_query` generates them. Medians of 7 runs. **ACF tuned** adds the indexes that performance plugins install: `(post_id, meta_key, meta_id)` and `(meta_key, meta_value(32), post_id)`.

### 100,000 posts (6.6M `wp_postmeta` rows)

| Query | ACF stock | ACF tuned | NF | NF vs tuned |
| --- | --- | --- | --- | --- |
| Archive: featured, upcoming, by date, page 1 + total | 11,051 ms | 54 ms | 13.9 ms | 4× |
| Multi-filter: price, capacity, category, date range + total | 10,708 ms | 575 ms | 24.4 ms | 24× |
| Reverse relationship: events featuring artist 123 | 218 ms | 417 ms | 0.8 ms | 520× |
| Repeater sub-field: a session on Nov 3 after 18:00 | 7,131 ms | 2,478 ms | 0.8 ms | 3,180× |
| Facet counts: categories for 2026 events | 7,973 ms | 400 ms | 24.6 ms | 16× |
| Deep page: all events by date, page 50 + total | 327 ms | 438 ms | 16.1 ms | 27× |
| Listing load: field data for 20 cards | 3.9 ms | 5.9 ms | 0.8 ms | 7× |
| Detail page: all fields of one post | 0.66 ms | 0.67 ms | 0.36 ms | 2× |

The repeater filter reads 6.1M rows in both ACF variants and 204 in NF.

### 10,000 posts (660k `wp_postmeta` rows)

| Query | ACF stock | ACF tuned | NF |
| --- | --- | --- | --- |
| Archive + total | 974 ms | 3.4 ms | 2.3 ms |
| Multi-filter + total | 1,046 ms | 49 ms | 3.1 ms |
| Reverse relationship | 21 ms | 26 ms | 0.14 ms |
| Repeater sub-field | 737 ms | 230 ms | 0.16 ms |
| Facet counts | 854 ms | 31 ms | 3.1 ms |
| Deep page + total | 30 ms | 26 ms | 2.5 ms |
| Listing load (20 cards) | 4.2 ms | 6.3 ms | 1.0 ms |
| Detail page | 0.61 ms | 0.77 ms | 0.55 ms |

### What the numbers say

- **Stock ACF scales linearly and badly:** 10× the data made every filter query about 11× slower.
- **Index tuning fixes simple filters, not structural ones.** Repeater sub-fields still scan every `sessions_*` key, and serialized relationships still need `LIKE '%"123"%'`.
- **NF's index seeks stay flat:** reverse relationships and repeater filters stay under 1 ms at both sizes.
- **NF's remaining linear cost is counting**, which the counting tier (WP 3.4) removes: an archive total drops from 15.2 ms to 0.42 ms, facet counts from 21.1 ms to 2.1 ms, for 0.74 ms added per save.
- **Storage at 100k:** ACF's meta used 1,222 MB for 6.55M rows; all NF tables together, pivots included, 667 MB for 4.6M rows.
- **Single-post reads barely change.** NF's case rests on listings, filters and Series.

## Gate G1: spike benchmark on real ACF PRO

At the end of Phase 1, the spike benchmark in CI and on a local LocalWP site compared NF's minimal pivot against ACF PRO's own queries on the 10k-post dataset: **9× to 77× faster**, with identical results. CI runs it on every pull request (`Spike benchmark (10k posts, ACF meta vs NF pivot)`).

## Gate G2: a real site

Port and verify on a staging copy of a real client site:

| | |
| --- | --- |
| Post types | 20 |
| Posts / values | 7,470 / 127,684 |
| Mismatches | **0** |
| Largest post type | 3,633 posts, 101,292 values: port 24 s, verify 10 s |

## Large Series

For an `event` with 50 sessions × 15 sub-fields across 10,000 posts:

| | ACF | NF |
| --- | --- | --- |
| Rows per post | 1,502 | 950 (normalized) / 51 (packed, planned) |
| Listing of 20 posts | Primes **all** meta: ~30,000 rows, ~3 MB | Pivot only: 20 rows |
| Save | ~3,000 queries | A few multi-row upserts in one transaction |
| Move row 1 to the end | 750 value rewrites | 50 `row_order` updates, one statement |
| "A session on Nov 3" | ~7.5M index entries scanned | Rollup prefilter, then only matching rows |

## Phase 3 targets

| Target | WP |
| --- | --- |
| 20-card listing in ≤ 15 queries | 3.5 |
| Rollup counts equal live `COUNT(*)` in fuzz tests | 3.4 |
| Benchmark gates in CI at 100k posts | 3.8 |
| REST under k6 on a 1-CPU, no-cache rig at 100k and 1M posts | 3.9 |

## Running the benchmark yourself

See [[Contributing#benchmarks]].
