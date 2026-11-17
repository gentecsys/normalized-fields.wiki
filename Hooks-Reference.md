# Hooks Reference

NF's own hooks use the `nf/` namespace, like ACF's `acf/`. ACF's hooks are covered under [ACF hooks](#acf-hooks).

## Available ✅

### Actions

| Action | Arguments | Fires when |
| --- | --- | --- |
| `nf_loaded` | none | NF has registered all its services (on `plugins_loaded`) |
| `nf/upgraded` | `int $from`, `int $to` | A schema upgrade finished |
| `nf/bridge/schema_behind` | `array $queue` (list of `[ $post_id, $field ]`) | The ACF bridge skipped NF writes because the schema is behind |
| `nf/bridge/error` | `Throwable $e`, `array $field`, `int\|string $post_id` | Mirroring an ACF write into NF failed. ACF's own save is not affected |
| `nf/meta/error` | `Throwable $e`, `string $key`, `int $object_id` | Meta API interception failed for a key |
| `nf/lifecycle/schema_behind` | `ObjectType $type`, `int $id` | Deletion cleanup skipped because the schema is behind |
| `nf/lifecycle/error` | `Throwable $e`, `ObjectType $type`, `int $id` | Deletion cleanup failed |
| `nf/jobs/blocked` | `string $job_id` | A job can't run until the schema upgrade |
| `nf/jobs/done` | `string $job_id` | A job finished |
| `nf/jobs/failed` | `string $job_id`, `string $error` | A job failed 3 times in a row and stopped |
| `nf/repeater/sorted` | `array $field` (`key`), `int $object_id`, `int[] $new_order` (row IDs) | Series rows were re-sorted and stored |

### Filters

| Filter | Value | Default | Purpose |
| --- | --- | --- | --- |
| `nf/meta/intercept` | `bool` | `false` | Answer the core meta API for NF fields. Becomes the default in standalone mode (WP 3.6) |
| `nf/jobs/budget` | `int` seconds | `15` | Time budget per job slice |
| `nf/repeater/sort_rows` | `array $rows`, plus `array $field`, `int $object_id`, `array $sort` | sorted rows | Change or replace any Series sort |

## Examples

**Log every bridge failure with context:**

```php
add_action( 'nf/bridge/error', function ( Throwable $e, array $field, $post_id ) {
    error_log( sprintf(
        '[NF] mirror failed for %s on %s: %s',
        $field['name'] ?? $field['key'] ?? '?',
        is_scalar( $post_id ) ? $post_id : '?',
        $e->getMessage()
    ) );
}, 10, 3 );
```

**Notify on failed jobs and finished ports:**

```php
add_action( 'nf/jobs/failed', fn( $id, $error ) => wp_mail( get_option( 'admin_email' ), 'NF job failed', "{$id}: {$error}" ), 10, 2 );
add_action( 'nf/jobs/done', fn( $id ) => error_log( "NF job {$id} done" ) );
```

**Purge a page cache after a Series is re-sorted:**

```php
add_action( 'nf/repeater/sorted', function ( array $field, int $object_id ) {
    clean_post_cache( $object_id );
    if ( function_exists( 'pantheon_wp_clear_edge_keys' ) ) {
        pantheon_wp_clear_edge_keys( [ 'post-' . $object_id ] );
    }
}, 10, 2 );
```

**Shorter job slices on a host with a 20-second limit:**

```php
add_filter( 'nf/jobs/budget', fn() => 8 );
```

**Wait for NF before using its services:**

```php
add_action( 'nf_loaded', function () {
    nf_register_row_sorter( 'by_room', [
        'label'   => 'Room',
        'compare' => fn( $a, $b ) => strnatcasecmp( $a['room'] ?? '', $b['room'] ?? '' ),
    ] );
} );
```

## Planned 🚧

From the design document. Names may still change.

| Hook | Type | WP | Purpose |
| --- | --- | --- | --- |
| `nf/count_cache/ttl` | filter | 3.4 | Lifetime of count-cache rows (default one day) |
| `nf/query/timeout` | action | 3.9 | An anonymous front-end `nf_query()` hit the statement timeout |
| `nf/debug/n_plus_one` | action | 3.5 | A field was loaded one object at a time more than five times in a request |
| `nf/rest/cold_slots` | filter | 3.9 | Concurrent cold-query slots for anonymous REST (2 counts, 4 lists) |
| `nf/rest/statement_timeout_ms` | filter | 3.9 | Statement timeout for cold anonymous queries (250 ms) |
| `nf/rest/cost_budget` | filter | 3.9 | Per-IP-prefix budget for cold anonymous queries |
| `nf/rest/ipv6_prefix` | filter | 3.9 | Prefix length for IPv6 rate limiting |
| `nf/rest/max_keyspace`, `nf/rest/max_values` | filter | 3.9 | Limits on anonymous query profiles |
| `nf/forms/guest_rate_limit` | filter | 4.7 | Guest form submissions per IP per minute (5) |
| `nf/bindings/attributes` | filter | 4.11 | Attributes offered for one field in the Block Bindings UI |
| `nf.repeater.sortOptions` | JS filter (`@wordpress/hooks`) | 4.3 | Add sort options to the Series toolbar |

## ACF hooks

In bridge mode, ACF fires its own hooks. In standalone mode (WP 3.6), NF fires the same hooks at the same points with the same arguments, including the `/name=`, `/key=` and `/type=` variants. Highest priority:

`acf/init`, `acf/include_fields`, `acf/load_field`, `acf/prepare_field`, `acf/update_field`, `acf/load_value`, `acf/format_value`, `acf/update_value`, `acf/validate_value`, `acf/save_post`, `acf/pre_load_metadata`, `acf/pre_update_metadata`, `acf/pre_delete_metadata`, `acf/settings/*`.

The full ranked list is in [`contracts/api.md`](https://github.com/gentecsys/normalized-fields/blob/main/contracts/api.md#hooks).
