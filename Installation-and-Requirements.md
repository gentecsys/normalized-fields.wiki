# Installation and Requirements

> [!WARNING]
> NF is not ready for production. Install it on a local or staging copy only.

## Requirements

| | Minimum |
| --- | --- |
| WordPress | 7.0 |
| PHP | 8.1 (8.1–8.4 tested) |
| Database | MySQL 5.7+ or MariaDB 10.4+, InnoDB, utf8mb4 |
| Object cache | Not required; used when present |
| WP-CLI | Not required for normal use. Recommended for porting and large jobs |
| Cron | WP-Cron firing every 1–5 minutes while background jobs run. See [[Background Jobs and Cron]] |

If PHP or WordPress is too old, NF refuses to activate and shows an admin notice. It does not load half-way.

## Install from the repository

There's no release zip yet. Install from source:

```bash
cd wp-content/plugins
git clone https://github.com/gentecsys/normalized-fields.git
cd normalized-fields
composer install --no-dev --optimize-autoloader
```

Without `vendor/`, NF shows a notice asking you to run `composer install` and stays inactive.

Then activate it:

```bash
wp plugin activate normalized-fields
```

Activation creates NF's tables with `dbDelta()` and records the schema version in the option `nf_db_version`.

### Building a release zip

```bash
bin/build-release.sh
```

This produces a zip with `vendor/` included and dev files left out. CI checks it on every pull request.

## What gets created

Tables (prefixed with `$wpdb->prefix`, so `wp_` or `wp_2_` on multisite):

| Table | Holds |
| --- | --- |
| `nf_fields` | The field map: every field and sub-field with a small integer ID and its data table |
| `nf_rows` | One row per Series (repeater) entry, with order and nesting |
| `nf_int`, `nf_dec`, `nf_date`, `nf_str`, `nf_text`, `nf_json` | Field values, one table per data type |
| `nf_pivot_sets`, `nf_pivot_slots`, `nf_pivot` | One flat, indexed row per object for filtering and sorting |
| `nf_row_pivot` | One flat row per Series entry, for same-row conditions |
| `nf_dict` | Dictionary of short strings and bitmask bit positions |
| `nf_archive` | Revision and autosave snapshots |

Options: `nf_db_version`, `nf_offtype_fields` (autoloaded), and while relevant `nf_needs_resync`, `nf_upgrade_failed`, `nf_upgrade_lock`, and `nf_job_*` job records.

## Using NF next to ACF (bridge mode)

Today NF runs **next to ACF PRO or Secure Custom Fields**. Keep ACF active: ACF renders the admin, and NF mirrors every save into its tables. Then port existing data and verify it. See [[Migrating from ACF]].

Standalone mode (ACF deactivated) arrives with WP 3.6.

## Cron

Background jobs (pivot rebuilds, the ACF port) move forward only when WP-Cron fires. On a quiet or fully cached site, set up a real cron first: [[Background Jobs and Cron]].

## Updating the plugin

Updating NF's code **never changes the database**. After an update that brings a new schema version, an admin notice offers **Update the NF database**. You can also run:

```bash
wp nf upgrade
```

Until the upgrade runs, NF stops writing to its tables. See [[Schema Upgrades]].

## Multisite

- NF's tables are per site (`wp_2_nf_*`), as core's meta tables are.
- Run `wp nf upgrade` for each site (`--url=`).
- Planned: user fields in network-level tables, so a user's value is shared across sites, as ACF's `wp_usermeta` is.

## Deactivating and uninstalling

- Deactivating stops NF's hooks. It changes no data.
- Uninstalling removes NF's options (`nf_db_version`, `nf_upgrade_lock`, `nf_upgrade_failed`, `nf_needs_resync`) but **never drops field data tables**. Drop them by hand if you mean to remove the data.
- In bridge mode ACF's own `wp_postmeta` rows are untouched, so removing NF loses nothing.
