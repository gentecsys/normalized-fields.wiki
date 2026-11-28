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
| `nf/hybrid/failed` | `string $reason`, `WP_Query $query` | A `WP_Query` on NF fields returned no rows because NF couldn't answer it exactly ([[WP_Query and Timber]]) |
| `nf/hybrid/busy` | `WP_Query $query` | An anonymous mixed query found every cold-intersection slot busy and returned no rows ([[WP_Query and Timber]]) |
| `nf/repeater/sorted` | `array $field` (`key`), `int $object_id`, `int[] $new_order` (row IDs) | Series rows were re-sorted and stored |
| `nf/debug/n_plus_one` | `string $field_key`, `int $count`, `array $caller` (`file`, `line`) | Debug mode only: a field was read one object at a time for more than five objects outside any result set, once per field per request. Fires for NF's own reads; `get_field()` reads go through NF only in standalone mode (not available yet) |

### Filters

| Filter | Value | Default | Purpose |
| --- | --- | --- | --- |
| `nf/meta/intercept` | `bool` | `false` | Answer the core meta API for NF fields. Will become the default in standalone mode (not available yet) |
| `nf/query/short_circuit` | `bool` | `false` | Let NF answer `WP_Query` calls on its fields. Read on `plugins_loaded`: add it from a must-use plugin ([[WP_Query and Timber]]) |
| `nf/hybrid/id_cap` | `int` | `5000` | Most IDs NF hands core as `post__in` for a mixed query before switching to its large-list paths |
| `nf/hybrid/set_max` | `int` | `500000` | Most IDs either side (NF or core) may contribute to an intersection; above it the query fails closed |
| `nf/hybrid/chunk` | `int` | `20000` | Rows per read of NF's ID list (at most 50,000) |
| `nf/hybrid/cold_slots` | `int` | `2` | Uncached intersections that anonymous requests may run at once (1–16) |
| `nf/hybrid/busy_headers` | `array $headers`, plus `WP_Query $query` | no-cache headers + `Retry-After: 1` | Headers sent when a busy slot empties a list |
| `nf/jobs/budget` | `int` seconds | `15` | Time budget per job slice |
| `nf/debug/enabled` | `bool` | `WP_DEBUG` on, or Query Monitor active | Turn the N+1 detector on or off |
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

## ACF hooks

In bridge mode, ACF fires its own hooks. In standalone mode (not available yet), NF will fire the same hooks at the same points with the same arguments, including the `/name=`, `/key=` and `/type=` variants. Highest priority:

`acf/init`, `acf/include_fields`, `acf/load_field`, `acf/prepare_field`, `acf/update_field`, `acf/load_value`, `acf/format_value`, `acf/update_value`, `acf/validate_value`, `acf/save_post`, `acf/pre_load_metadata`, `acf/pre_update_metadata`, `acf/pre_delete_metadata`, `acf/settings/*`.


