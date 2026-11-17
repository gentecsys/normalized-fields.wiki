# Background Jobs and Cron

NF runs long work as **background jobs on WP-Cron**: pivot rebuilds, the ACF port, verify, and later backfills and statistics. NF does **not** use Action Scheduler.

Each job runs in slices of about **15 seconds** and queues its next slice straight away, so **a job moves forward only as often as WP-Cron fires**. How you set up cron decides whether a 100k-post rebuild takes minutes or days.

> The canonical copy of this guide is [`docs/cron.md`](https://github.com/gentecsys/normalized-fields/blob/main/docs/cron.md) in the repository.

## What NF needs

| Need | Why |
| --- | --- |
| WP-Cron fires **every 1–5 minutes** | Each firing runs one slice of each due job. Hourly cron means one 15-second slice per hour |
| A PHP time limit of **30 s or more** for cron requests | A slice stops at 15 s plus one step. With a lower limit, slices are cut short; the job resumes, but more slowly |
| Nothing else | Jobs are queued only by an admin action, WP-CLI or a running job. An anonymous request to `wp-cron.php` runs only what those queued; it cannot start a job. Schema upgrades never run from cron |

## Recommended: turn off traffic cron and run a real one

By default WP-Cron fires only when someone visits the site, so a quiet or fully cached site may barely run it.

**1. `wp-config.php`:**

```php
define( 'DISABLE_WP_CRON', true );
```

**2. One system cron entry, preferably with WP-CLI.** It makes no HTTP request, has no web server time limit, and works when `wp-cron.php` is blocked at the server:

```cron
# Every minute: run all due WP-Cron events, including NF jobs.
* * * * * cd /var/www/example.com/htdocs && /usr/local/bin/wp cron event run --due-now --quiet >/dev/null 2>&1
```

Run it as the PHP user that owns the site (for example `crontab -u www-data -e`), so files keep the right owner.

**Or over HTTP**, when you can't run WP-CLI on the server:

```cron
*/2 * * * * curl -fsS --max-time 60 https://example.com/wp-cron.php >/dev/null 2>&1
```

### Multisite

Each site has its own cron:

```cron
*/2 * * * * cd /var/www/example.com/htdocs && /usr/local/bin/wp site list --field=url --archived=0 --deleted=0 | xargs -I{} /usr/local/bin/wp cron event run --due-now --quiet --url={} >/dev/null 2>&1
```

### Pantheon

- Pantheon's WordPress upstream disables WP-Cron and runs **Pantheon Cron once an hour**. That's too slow for NF jobs, and it doesn't run on sleeping environments.
- Use an external scheduler every 1–5 minutes while jobs run: an HTTP cron service on `https://<env>-<site>.pantheonsite.io/wp-cron.php`, or Terminus from a scheduler you control:

```yaml
# .github/workflows/nf-cron.yml (GitHub schedules run at most every 5 minutes, and may run late)
name: NF cron
on:
  schedule:
    - cron: '*/5 * * * *'
  workflow_dispatch:
jobs:
  cron:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: pantheon-systems/terminus-github-actions@v1
        with:
          pantheon-machine-token: ${{ secrets.PANTHEON_MACHINE_TOKEN }}
      - run: terminus wp my-site.live -- cron event run --due-now
```

- Pantheon caps a cron run at 180 seconds; 15-second slices fit.
- For one-off large jobs (the first port, a full rebuild), running them to the end from WP-CLI is faster than waiting for cron:

```bash
terminus wp my-site.live -- nf job run pivot_rebuild --args='{"pivot_id":1}'
```

### Managed hosts

Many managed hosts already run a server cron for WordPress. If it fires less often than every 5 minutes, add your own entry or ask the host to shorten it.

## Running and checking jobs

```bash
# Start a job and run it to the end in this process (no cron needed)
wp nf job run pivot_rebuild --args='{"pivot_id":1}'

# Port one post type (resumable, 50 posts a step; needs ACF active)
wp nf job run port_posts --args='{"post_type":"post"}'

# Compare ACF and NF values for one post type (read only)
wp nf job run port_verify --args='{"post_type":"post"}'

# Port terms, users, comments or options pages
wp nf job run port_objects --args='{"kind":"term"}'

# Status of a job
wp nf job status <job-id>

# Anything queued, and when is it due?
wp cron event list --hook=nf_run_job

# Run what's due now (same as one cron firing)
wp cron event run --due-now
```

## How a job runs

| Property | Value |
| --- | --- |
| Slice budget | 15 s (filter `nf/jobs/budget`) |
| Lock | One runner per job; a second run returns at once. A lock left by a killed request expires after 120 s |
| Job record | Option `nf_job_<id>`: status, steps, state, attempts, error |
| Statuses | `queued`, `running`, `done`, `failed`, `blocked` |
| Schema behind | The job reports `blocked`, fires `nf/jobs/blocked`, and retries after 5 minutes. It resumes once the upgrade has run |
| Finished | Fires `nf/jobs/done` |

Shorter slices for a host with a strict time limit:

```php
add_filter( 'nf/jobs/budget', fn() => 8 );
```

## A job that keeps failing

If a step throws, NF retries it on the next run. After **3 failed attempts in a row** the job is marked `failed`:

- it stops, and nothing more is queued;
- `nf/jobs/failed` fires with the job ID and error message;
- `wp nf job status <job-id>` shows the error.

Fix the cause, then start the job again. A failed job starts over from the beginning.

Alert on failures:

```php
add_action( 'nf/jobs/failed', function ( string $job_id, string $error ) {
    wp_mail( get_option( 'admin_email' ), 'NF job failed', "Job {$job_id}: {$error}" );
}, 10, 2 );
```

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| A job stays `queued` and its step count never changes | Cron isn't firing: `DISABLE_WP_CRON` without a system cron, or a sleeping environment. Check `wp cron event list --hook=nf_run_job` |
| A job moves very slowly | Cron fires rarely (hourly host cron, low traffic), or the PHP time limit for cron is below 30 s |
| A job reports `blocked` | The NF database update hasn't run. Use the admin notice's button or `wp nf upgrade` |
| `running` from two places at once | Expected: the second run returns while the first holds the lock |
