# Query Builder

> **Status:** ✅ `nf_query()` is on `main` (WP 3.1–3.2): conditions, `whereBetween()`, `whereRow()`, sorting, paging, cursors, `chunk()`, `ids()`, `posts()`, `terms()`, `users()`, `values()`, `wp_query()`, `count()`, `toSql()` and `explain()`. Items marked 🚧 below are still planned. NF isn't ready for production yet: read [Limits today](#limits-today) before using it.

`nf_query()` is a fluent builder, **not an ORM**. It compiles conditions to one statement on the pivot (plus probes into typed tables where needed) and hands the matching IDs back to WordPress. Results are native `WP_Post`, `WP_Term` or `WP_User` objects, so template tags, the loop, Timber and other plugins' hooks keep working.

## At a glance

```php
$events = nf_query( 'event' )                     // post type, 'term:genre' or 'user'
    ->status( 'publish' )
    ->where( 'is_featured', true )
    ->where( 'start_date', '>=', '2026-11-01' )
    ->whereBetween( 'price', [ 10, 50 ] )
    ->whereAny( 'category', [ 'music', 'food' ] )        // bitmask slot: one bitwise check
    ->whereRelated( 'artists', 123 )                     // reverse relationship
    ->whereRow( 'sessions', fn( $row ) => $row           // conditions on the SAME Series row
        ->whereBetween( 'session_date', [ '2026-11-03 18:00', '2026-11-04' ] )
        ->where( 'room', 'main-stage' ) )
    ->search( 'jazz' )
    ->tax( 'region', 'varna' )
    ->orderBy( 'start_date' )
    ->paginate( 20, $page )
    ->posts();
```

## Conditions

| Method | Example | Notes |
| --- | --- | --- |
| `where( $field, $value )` | `->where( 'is_featured', true )` | Equality. A `null` value means `IS NULL` |
| `where( $field, $op, $value )` | `->where( 'price', '<', 50 )` | Operators: `=` `!=` `<` `<=` `>` `>=` `between` `in` `not_in` `null` `not_null` |
| `whereBetween( $field, [ $min, $max ] )` | `->whereBetween( 'price', [ 10, 50 ] )` | Same as `where( $field, 'between', [ $min, $max ] )`; **both ends included** |
| `whereAny( $field, $values )` | `->whereAny( 'category', [ 'music', 'food' ] )` | Any of. On a bitmask slot: one bitwise check |
| `whereAll( $field, $values )` | `->whereAll( 'amenities', [ 'wifi', 'parking' ] )` | All of |
| `whereNone( $field, $values )` | `->whereNone( 'category', [ 'private' ] )` | None of |
| `whereRelated( $field, $id )` | `->whereRelated( 'artists', 123 )` | Posts whose relationship field contains `$id`. Same as `where( $field, '=', $id )` |
| `whereRow( $series, fn( $row ) => … )` | see below | All conditions must hold on the **same** row. The row builder has `where()` and `whereBetween()` |
| `search( $term )` | `->search( 'jazz' )` | Core post search (post queries only) |
| `tax( $taxonomy, $terms )` | `->tax( 'region', [ 'varna', 'sofia' ] )` | Core taxonomy, slugs or IDs; any of within one call, calls are ANDed. Child terms are not included |
| `status( $status )` | `->status( [ 'publish', 'future' ] )` | One status or a list. Default: `publish` |
| `exclude( $ids )` | | 🚧 Not yet |

Conditions are ANDed. Invalid input (empty field name, unknown operator or status, non-scalar values, an empty `in` list) throws `InvalidArgumentException` when you build the query.

### `whereBetween()`

```php
// Numbers
nf_query( 'product' )->whereBetween( 'price', [ 10, 50 ] )->posts();

// Dates and date-times
nf_query( 'event' )->whereBetween( 'start_date', [ '2026-01-01', '2026-12-31' ] )->ids();

// On a Series row
nf_query( 'event' )
    ->whereRow( 'sessions', fn( $row ) => $row
        ->whereBetween( 'session_date', [ '2026-11-03 18:00', '2026-11-04' ] )
        ->where( 'room', 'main-stage' ) )
    ->posts();
```

- Compiles to SQL `BETWEEN ? AND ?`, so `min` and `max` are both included. For a half-open range (`>= a AND < b`), use two `where()` calls.
- On a multi-valued field it matches when **any** value is in range, like the other operators.
- Anything other than exactly two values throws `InvalidArgumentException`.
- Dates must be absolute (`2026-11-03`, `2026-11-03 18:00`). Relative values like `'today'` or `'+30 days'` throw `UnsupportedQueryException`; pass `wp_date( 'Y-m-d' )` instead. 🚧 Relative dates are planned.

## Sorting and paging

| Method | Notes |
| --- | --- |
| `orderBy( $field, $dir = 'ASC' )` | Repeatable. A slotted field, or a core column: `date`, `modified`, `author`, `parent`, `menu_order`, `ID`. The object ID is always the final tie-break |
| `limit( $n )`, `offset( $n )` | |
| `paginate( $per_page, $page = 1, $count = 'exact' )` | Sets limit and offset. `$count` is `exact`, `capped` or `none`; `capped` currently counts exactly (🚧 WP 3.4) |
| `after( $cursor )`, `cursor( $id )` | Keyset ("seek") pagination for load-more and infinite scroll. `cursor( $id )` returns an opaque, URL-safe string for a row; can't be combined with `offset` |
| `chunk( $size, $callback )` | Walks every match by cursor in constant memory; the callback gets native objects; return `false` to stop. Returns the number of rows visited |
| `orderByRow( $series, $sub )` | 🚧 Not yet |
| Sorting by `title` | 🚧 Not yet: throws `UnsupportedQueryException` (`title` isn't mirrored on the pivot) |

NULLs sort first ascending and last descending, as in MySQL.

```php
// Load more: the client sends back the last cursor
$q = nf_query( 'event' )->where( 'start_date', '>=', wp_date( 'Y-m-d' ) )->orderBy( 'start_date' )->limit( 12 );
if ( $after = sanitize_text_field( $_GET['after'] ?? '' ) ) {
    $q->after( $after );
}
$ids  = $q->ids();
$next = $ids ? $q->cursor( end( $ids ) ) : null;
```

## Results

| Method | Returns | How |
| --- | --- | --- |
| `->ids()` | `int[]` | Pivot query only; no `wp_posts` read |
| `->posts()` | `WP_Post[]` | IDs, then one `_prime_post_caches()`; query order kept |
| `->terms()`, `->users()` | `WP_Term[]`, `WP_User[]` | For `term:<taxonomy>` and `user` queries. Users are network-wide |
| `->wp_query()` | `WP_Query` | A real `WP_Query` answered by NF through `posts_pre_query`; `found_posts`, `max_num_pages`, the loop and pagination functions work |
| `->values( [ 'start_date', 'price' ] )` | `array[]` | One row per match: `id` plus the fields, typed as stored (multi-valued fields as lists, missing values as `null` or `[]`). No `WP_Post` is built |
| `->count()` | `int` | Live count of all matches (ignores limit and offset) |
| `->toSql()`, `->explain()` | `string`, `array` | The compiled SQL, and the plan plus the database's own `EXPLAIN` |
| `->with( [ … ] )` | | 🚧 WP 3.5 (batched loading) |
| `->timber()` | | 🚧 WP 3.7 |
| `->facets( [ … ] )` | | 🚧 WP 3.4 (counting tier) |

`values()` returns stored values, not ACF-formatted ones: dates as `Y-m-d H:i:s`, numbers from the decimal table as strings (`'25.0000000000'`), an image field as an attachment ID. It doesn't take core columns like `title` or dotted paths like `venue.title` yet (🚧). Arrays stored in scalar fields come back as `null`.

## Examples

**Event archive with core pagination**

```php
$paged  = max( 1, get_query_var( 'paged' ) );
$events = nf_query( 'event' )
    ->where( 'start_date', '>=', wp_date( 'Y-m-d' ) )
    ->orderBy( 'start_date' )
    ->paginate( 20, $paged )
    ->wp_query();

while ( $events->have_posts() ) {
    $events->the_post();
    get_template_part( 'parts/event-card' );
}
wp_reset_postdata();

echo paginate_links( [ 'total' => $events->max_num_pages, 'current' => $paged ] );
```

**Filters from the request**

```php
$q = nf_query( 'event' );

if ( $cats = array_filter( (array) ( $_GET['category'] ?? [] ), 'is_string' ) ) {
    $q->whereAny( 'category', array_map( 'sanitize_key', $cats ) );
}
if ( isset( $_GET['min_price'], $_GET['max_price'] ) ) {
    $q->whereBetween( 'price', [ (float) $_GET['min_price'], (float) $_GET['max_price'] ] );
}
if ( $s = sanitize_text_field( $_GET['s'] ?? '' ) ) {
    $q->search( $s );
}

$posts = $q->orderBy( 'start_date' )->paginate( 24, max( 1, (int) ( $_GET['pg'] ?? 1 ) ) )->posts();
```

**Reverse relationship: an artist's upcoming events**

```php
$events = nf_query( 'event' )
    ->whereRelated( 'artists', get_the_ID() )
    ->where( 'start_date', '>=', wp_date( 'Y-m-d' ) )
    ->orderBy( 'start_date' )
    ->posts();
```

**JSON endpoint without building `WP_Post` objects**

```php
register_rest_route( 'site/v1', '/events', [
    'permission_callback' => '__return_true',
    'callback'            => fn() => nf_query( 'event' )
        ->where( 'start_date', '>=', wp_date( 'Y-m-d' ) )
        ->orderBy( 'start_date' )
        ->limit( 100 )                       // always bound anonymous queries
        ->values( [ 'start_date', 'price', 'venue' ] ),
] );
// [ [ 'id' => 812, 'start_date' => '2026-11-21 00:00:00', 'price' => '25.0000000000', 'venue' => 'Main hall' ], … ]
```

**Terms and users**

```php
$genres  = nf_query( 'term:genre' )->where( 'featured', true )->orderBy( 'sort_order' )->terms();
$editors = nf_query( 'user' )->where( 'team', 'editorial' )->whereAny( 'languages', [ 'en', 'bg' ] )->users();
```

**Export a year in chunks**

```php
$csv = fopen( 'php://output', 'w' );
nf_query( 'event' )
    ->whereBetween( 'start_date', [ '2026-01-01', '2026-12-31' ] )
    ->orderBy( 'ID' )
    ->chunk( 500, function ( array $posts ) use ( $csv ) {
        foreach ( $posts as $post ) {
            fputcsv( $csv, [ $post->ID, $post->post_title, get_field( 'start_date', $post->ID ) ] );
        }
    } );
```

**See what NF compiled**

```php
$q = nf_query( 'event' )->where( 'is_featured', true )->where( 'start_date', '>=', '2026-11-01' )->orderBy( 'start_date' )->limit( 20 );

$q->toSql();
// SELECT `object_id` FROM wp_nf_pivot WHERE `pivot_id` = 1 AND `status` IN (1) AND `i1` = 1
//   AND `t1` >= '2026-11-01 00:00:00' ORDER BY `t1` IS NULL DESC, `t1` ASC, `object_id` ASC LIMIT 20 OFFSET 0

$q->explain();
// [ 'plan' => [ 'mode' => 'pivot', 'conditions' => [ 'is_featured', 'start_date' ], 'clause_order' => [ … ],
//               'driver' => '…', 'estimated_rows' => 330, 'deferred_join' => false, 'joins' => 0, … ],
//   'sql'  => '…',
//   'db'   => [ /* MySQL EXPLAIN rows */ ] ]
```

## How queries compile

| Condition on | Compiles to |
| --- | --- |
| A single-valued field with a pivot slot | A predicate on the object's `nf_pivot` row; no join |
| A multi-valued field with a bitmask slot | A bitwise check on the same pivot row |
| A field without a slot, or a multi-valued field without a bitmask slot | A semi-join probe into its typed table by `(field_id, value)` |
| `whereRelated()` | `=` on the relationship's `nf_int` value index |
| `whereRow()` | `EXISTS` on `nf_row_pivot`, all conditions on one row |
| `search()`, `tax()` | Resolved by core first, then an `ID IN (…)` condition (up to 1,000 IDs; more throws `UnsupportedQueryException` for now) |
| Offsets over 1,000 rows | Deferred join: IDs from the index first, then the page |

**Planner (WP 3.1d).** With field statistics (`row_count`, `distinct_count` in `nf_fields`), conditions run most selective first. A slot condition that matches 5% of the set or less drives the query with `FORCE INDEX`; otherwise, with a `LIMIT` and one sort key, the sort column's index drives and the scan stops at the limit. Statistics aren't maintained yet, so today the database's own optimizer usually picks the index. Check with `explain()`.

## Limits today

- **Pivot sets need setting up.** A post type, taxonomy or user set is queryable once it has a pivot set and its fields have slots. NF doesn't create them yet (🚧 WP 3.0c–3.0d: automatic sets and slots, `wp nf pivot sync`), and `nf_query()` returns no results for a type without a pivot set.
- **Anonymous requests aren't guarded yet.** The statement timeout and per-site limits for logged-out requests come with WP 3.9 ([[Security Model]]). Until then, always set a `limit()` on front-end queries that take URL input, and don't call `ids()` unbounded.
- **Field names are resolved across collections.** If two collections use the same field name with different types, the first registered wins. Use distinct names for now.
- `count()` with `after()` counts only the rows after the cursor.
- `search()` and `tax()` are re-resolved for every chunk in `chunk()`.
- There's no `NF::query()` alias yet (🚧 WP 3.6).

Existing `WP_Query` and `meta_query` calls aren't routed through NF yet: that's WP 3.3, and its first part (the argument translator) is in review. See [[WP_Query and Timber]].
