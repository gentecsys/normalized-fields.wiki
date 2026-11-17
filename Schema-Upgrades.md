# Schema Upgrades

✅ Available. NF's tables are versioned (current schema: **6**, stored in the option `nf_db_version`).

## Upgrades are manual

Updating NF's code, whether through wp-admin, an auto-update, Composer or a git deploy, **never changes the database**. The schema upgrade runs only from:

1. **Plugin activation.**
2. The **"Update the NF database"** button in the admin notice. It is a POST with a nonce and needs `activate_plugins`.
3. **`wp nf upgrade`**, for deploy hooks such as Pantheon Quicksilver. On multisite, run it per site.

No visitor, REST, admin-ajax, admin page load or cron request ever runs it. `wp-cron.php` is public, so NF doesn't treat cron as a trusted context.

Why manual: on large tables an upgrade can rebuild indexes for minutes. The site owner decides when that happens, not the first visitor after a deploy.

## While the schema is behind

Between the code update and the upgrade, NF **protects its tables** instead of guessing:

| Part | Behaviour |
| --- | --- |
| ACF bridge | Skips NF writes, fires `nf/bridge/schema_behind`, and lists each skipped object in `nf_needs_resync` (up to 5,000) |
| Meta API interception (standalone) | **Refuses** writes and deletes of NF-managed field names, so values never land in `wp_postmeta` where NF wouldn't see them. Reads fall through to core |
| Object deletion cleanup | Does nothing; fires `nf/lifecycle/schema_behind` |
| Background jobs | Report `blocked` and retry every 5 minutes |
| Reads | Never touch tables or columns the installed schema lacks |

An admin notice shows the pending upgrade to users who can run it.

## After the upgrade: re-sync

When the upgrade finishes (action `nf/upgraded`), NF re-copies from ACF every object whose write it skipped. That covers every field ACF holds a value for, and NF deletes values ACF no longer has.

| Started from | Re-syncs |
| --- | --- |
| Admin button | 200 objects; the notice asks for `wp nf resync` if more remain |
| `wp nf upgrade` | All listed objects |
| `wp nf resync` | The rest |
| `wp nf resync --all` | Every post with ACF values. Use it when more than 5,000 objects were skipped and the list was capped |

Re-sync needs ACF active. A site that has moved to NF no longer writes through ACF, so with ACF inactive the list is dropped and nothing is copied.

## Failures

A failed upgrade is recorded in `nf_upgrade_failed` (version, time, message) and shown in the notice. It is retried only when someone runs it again. A lock (`nf_upgrade_lock`, 10 minutes) stops two upgrades from running at once.

## Deploy hook examples

**Generic (SSH deploy):**

```bash
wp plugin update normalized-fields   # or your git/composer deploy
wp nf upgrade
```

**Pantheon Quicksilver** (`pantheon.yml`):

```yaml
api_version: 1
workflows:
  deploy:
    after:
      - type: webphp
        description: NF database upgrade
        script: private/scripts/nf-upgrade.php
```

```php
<?php
// private/scripts/nf-upgrade.php
passthru( 'wp nf upgrade 2>&1' );
```

## For developers

```php
// Run something once NF's schema reaches a new version
add_action( 'nf/upgraded', function ( int $from, int $to ) {
    error_log( "NF schema upgraded from {$from} to {$to}" );
}, 10, 2 );

// Alert when the bridge had to skip writes
add_action( 'nf/bridge/schema_behind', function ( array $queue ) {
    error_log( sprintf( 'NF skipped %d write(s) until the schema is upgraded', count( $queue ) ) );
} );
```

Migrations are additive where possible, so code can run against schema N−1 until the owner upgrades.
