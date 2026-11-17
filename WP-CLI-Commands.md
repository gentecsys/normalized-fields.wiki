# WP-CLI Commands

Every command below is ✅ available on `main`. WP-CLI is optional for running NF but is the only interface for porting until the admin screens arrive (Phase 4).

| Command | Purpose |
| --- | --- |
| [`wp nf upgrade`](#wp-nf-upgrade) | Bring the NF database schema up to date |
| [`wp nf resync`](#wp-nf-resync) | Re-copy objects NF skipped while the schema was behind |
| [`wp nf port scan`](#wp-nf-port-scan) | Dry-run report of what will port from ACF |
| [`wp nf port run`](#wp-nf-port-run) | Port one post type's ACF values into NF |
| [`wp nf port verify`](#wp-nf-port-verify) | Compare ACF and NF values for one post type |
| [`wp nf job run`](#wp-nf-job-run) | Start any background job and run it to the end |
| [`wp nf job status`](#wp-nf-job-status) | Show a job's status |

All of them work per site. On multisite, add `--url=<site>`.

---

## `wp nf upgrade`

Runs the schema upgrade. Updating the plugin code never does this by itself ([[Schema Upgrades]]).

```bash
wp nf upgrade
# Success: NF schema upgraded from 5 to 6.

wp nf upgrade
# Success: NF schema is current (6).
```

| Outcome | Output |
| --- | --- |
| Upgraded | `Success: NF schema upgraded from N to M.` |
| Already current | `Success: NF schema is current (M).` |
| Failed | `Error: NF schema upgrade failed: <message>`. The failure is also stored in `nf_upgrade_failed` and shown in the admin notice |
| Another upgrade holds the lock | `Error: Another NF upgrade is running; try again shortly.` The lock expires after 10 minutes |

Good places to call it: a deploy hook (for example Pantheon Quicksilver), or after `wp plugin update normalized-fields`.

```bash
# Multisite: every site
wp site list --field=url | xargs -I{} wp nf upgrade --url={}
```

## `wp nf resync`

While the schema was behind, the ACF bridge skipped NF writes and listed the affected objects in `nf_needs_resync`. After an upgrade, NF re-copies them from ACF automatically: 200 objects from the admin button, or all of them with `wp nf upgrade`. This command does the rest by hand.

```bash
wp nf resync
wp nf resync --all   # when more than 5,000 objects were affected: re-copy every post with ACF values
```

It needs ACF active. A site already running without ACF has nothing to re-copy, so the list is just dropped.

## `wp nf port scan`

```bash
wp nf port scan
wp nf port scan --format=json
```

| Option | |
| --- | --- |
| `--format=<format>` | `table` (default): one line per field group with `portable` or `skipped`, plus a warning per field that holds arrays in a scalar field. `json`: the full report |

Needs ACF or Secure Custom Fields active.

## `wp nf port run`

```bash
wp nf port run --post-type=event
# Success: Ported 101292 value(s) from 3633 post(s).
```

| Option | |
| --- | --- |
| `--post-type=<post_type>` | Required. The post type to port |

- Resumable job, 50 posts per step, run to the end in this process.
- Safe to repeat: it is also the re-port.
- A failed job prints its error: `Error: Job <id> ended as failed: <message>`.

## `wp nf port verify`

```bash
wp nf port verify --post-type=event
# Success: Zero mismatches in 3633 post(s).
```

| Option | |
| --- | --- |
| `--post-type=<post_type>` | Required |

Read-only. Prints one `Mismatch:` line per object and field with the differing paths, then exits with an error when any were found, so it can gate a CI or deploy script:

```bash
wp nf port verify --post-type=event || { echo "NF verify failed"; exit 1; }
```

## `wp nf job run`

```bash
wp nf job run <key> [--args=<json>]
```

Starts a job and runs it to the end in this process, with no cron needed. Job types:

| Key | Arguments | Does |
| --- | --- | --- |
| `pivot_rebuild` | `{"pivot_id":1}` | Rebuild one pivot set from the typed tables |
| `port_posts` | `{"post_type":"event"}`, optional `"chunk":50` | Same as `wp nf port run` |
| `port_verify` | `{"post_type":"event"}` | Same as `wp nf port verify` |
| `port_objects` | `{"kind":"term"}` (`term`, `user`, `comment`, `option`), optional `"chunk"` | Port values of terms, users, comments or options pages |

```bash
wp nf job run pivot_rebuild --args='{"pivot_id":1}'
# Success: Job 7f3a… finished.
```

| Error | Meaning |
| --- | --- |
| `Invalid --args JSON.` | `--args` is not a JSON object |
| `Unknown job type, or the NF schema is behind (run wp nf upgrade).` | Wrong key, or upgrade first |
| `Job <id> failed: <message>` | A step threw 3 times in a row; see [[Background Jobs and Cron#a-job-that-keeps-failing]] |

## `wp nf job status`

```bash
wp nf job status <job-id>
# running: 12 step(s), state {"post_type":"event","after":600,"posts":600,"values":16800}
# failed: 4 step(s), state {...}
# Error after 3 attempt(s): <message>
```

Jobs started from the admin (Phase 4) run on WP-Cron; check what's queued with:

```bash
wp cron event list --hook=nf_run_job
```

## Bench and development commands

The benchmark plugin in `bench/` adds `wp nf-bench` for generating datasets and running the spike benchmark. It is for development only and is not shipped in the release zip. See [[Contributing]].

## Planned commands 🚧

| Command | WP |
| --- | --- |
| `wp nf schema import <file> [--dry-run]`, `wp nf schema export --format=nf\|acf\|php` | 4.5 |
| `wp nf purge` (values of retired fields) | 4.2 |
| Backfill, rollback, fields sync (mirroring the Tools screen) | 4.4 |
