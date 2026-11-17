# Migrating from ACF

NF is built so an ACF site can move to it **without changing theme code**, one verified step at a time. `wp_postmeta` stays the source of truth until NF's copy has been verified against it.

> **Today (✅):** bridge mode, then porting and verifying with WP-CLI.
> **Later (🚧 Phase 4):** a guided **Import from ACF** screen, a switch to standalone mode, and optional cleanup of ACF's rows.

## The path

| Step | What happens | Status |
| --- | --- | --- |
| 1. Install NF next to ACF | Bridge mode: every ACF save from now on is mirrored into NF | ✅ |
| 2. Scan | Dry-run report per field group: what will port, what won't | ✅ `wp nf port scan` |
| 3. Port | Copy existing values into NF in resumable batches | ✅ `wp nf port run`, `port_objects` job |
| 4. Verify | Load every post through ACF and NF and compare values | ✅ `wp nf port verify` (posts) |
| 5. Read from NF | Front end and queries use NF; meta is still written | 🚧 |
| 6. Standalone | ACF deactivated; NF serves `get_field()` and the admin | 🚧 WP 3.6 / Phase 4 |
| 7. Cleanup (optional) | Remove ported ACF rows after a backup | 🚧 Phase 4 |

You can stop or roll back at any step before cleanup: ACF's data is never modified by NF.

## 1. Install next to ACF

Install NF ([[Installation and Requirements]]) on a **staging copy** with ACF PRO or Secure Custom Fields active. From then on:

- Every `update_field()`, ACF admin save, `add_row()` or `delete_field()` is mirrored into NF's tables.
- When a sub-field of a Series is saved on its own, NF re-syncs the whole Series.
- When WordPress deletes an object, NF deletes its rows.
- If the NF schema is behind the code, the mirror skips the write and records the object for a re-sync (see [[Schema Upgrades]]).

Mirror errors never break ACF's save. They fire `nf/bridge/error` ([[Hooks Reference]]).

## 2. Scan

```bash
wp nf port scan
```

```
Event details: portable
Venue details: portable
Page builder: skipped
Warning: Field websites (text) holds arrays in at least 2000 value(s); NF keeps them in nf_json and they are not queryable.
```

- A field group is `skipped` when it contains flexible content, which NF does not support.
- The warning lists fields where an importer stored arrays in a scalar field. NF keeps them as is ([[Concepts#arrays-in-scalar-fields]]). The count is sampled and capped, hence "at least".

For the full report (field and type counts per group, Series, unsupported fields):

```bash
wp nf port scan --format=json > nf-scan.json
```

## 3. Port

Port each post type:

```bash
wp nf port run --post-type=event
# Success: Ported 101292 value(s) from 3633 post(s).
```

- Values are read through ACF with formatting off (exact raw values) and written through NF's store, 50 posts per step.
- The command is **safe to repeat**: running it again re-ports.
- It runs to the end in the WP-CLI process; no cron needed.

Loop over every post type that has ACF fields:

```bash
for pt in $(wp post-type list --field=name); do
  wp nf port run --post-type="$pt"
done
```

Port terms, users, comments and options pages with the `port_objects` job:

```bash
wp nf job run port_objects --args='{"kind":"term"}'
wp nf job run port_objects --args='{"kind":"user"}'
wp nf job run port_objects --args='{"kind":"comment"}'
wp nf job run port_objects --args='{"kind":"option"}'
```

- User values are network-wide on multisite, as in ACF.
- Comments of every status are included.
- Options pages are ported in one step.

Until the admin screens arrive (Phase 4), porting needs WP-CLI. On hosts without a shell, Terminus or similar tools can run the same commands (`terminus wp site.env -- nf port run --post-type=event`).

## 4. Verify

```bash
wp nf port verify --post-type=event
# Success: Zero mismatches in 3633 post(s).
```

Verify loads each post's values through ACF and through NF and compares them after normalising both sides:

- Date pickers (`20260130` vs `2026-01-30 00:00:00`) and time pickers (`08:30` vs seconds) compare as the same value.
- Series rows compare by sub-field name, and sorted Series (`on_save` / `on_read`) are compared in their sorted order.
- Arrays kept in scalar fields compare as arrays.

Mismatches are listed by post, field and path:

```
Mismatch: object 812, field sessions (sessions[1].room)
Error: 1 mismatch(es) in 3633 post(s). Run "wp nf port run" for them again, then verify.
```

**Verify covers posts only** today. Terms, users, comments and options are ported but not yet verified.

### A complete run on a staging copy

```bash
wp nf upgrade                               # schema current
wp nf port scan                             # read the report first
for pt in event venue artist post page; do
  wp nf port run    --post-type="$pt"
  wp nf port verify --post-type="$pt"
done
for kind in term user comment option; do
  wp nf job run port_objects --args="{\"kind\":\"$kind\"}"
done
```

Gate G2 used exactly this on a staging copy of a real client site: 20 post types, 7,470 posts, 127,684 values, **zero mismatches**. The largest type (3,633 posts, 101,292 values) ported in 24 s and verified in 10 s.

## What does not port

| Item | Why | What to do |
| --- | --- | --- |
| Flexible content fields | Not supported by design; blocks cover that pattern | The whole field group is skipped. Rebuild that layout with blocks |
| Third-party field types | No adapter yet | Stored raw in `nf_json`; their admin UIs need an NF adapter (Phase 4) |
| Orphaned meta (fields that no longer exist) | Nothing to map it to | Counted for the report; left in `wp_postmeta` |
| Code that runs raw SQL on `wp_postmeta` | Can't be intercepted | Found by the compatibility scan (Phase 4); rewrite to use `get_field()` or the query builder |

## Planned: the rest of the path

- **Import from ACF screen (WP 4.4):** the same scan, port and verify with a progress bar and a re-port button per mismatch. Also ports ACF-managed post types, taxonomies and options pages, so they survive ACF's deactivation.
- **Schema import and export (WP 4.5):** read `acf-json` folders, ACF Tools → Export JSON and `acf_add_local_field_group()` registrations; write NF JSON (a superset of ACF JSON) or ACF JSON back. CLI: `wp nf schema import file.json --dry-run`, `wp nf schema export --format=acf`.
- **Cleanup levels:** keep everything; remove ported ACF values; or remove everything ACF. NF writes a restorable JSON backup of every row first, and **Undo** restores it and returns to bridge mode.
- **Compatibility scanner:** lists active plugins with known integrations, and theme or plugin code that queries `postmeta` directly or checks `class_exists( 'ACF' )`.
