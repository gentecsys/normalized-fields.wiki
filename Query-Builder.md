# Query Builder

> **Status:** 🚧 The public builder `nf_query()` is WP 3.2. The SQL compiler under it is ✅ merged (WP 3.1a–c). The planner and `explain()` are next (WP 3.1d). The examples show the intended API; method names may change before release.

`nf_query()` is a fluent builder, **not an ORM**. It resolves conditions against the pivot, row pivot and typed tables, then hands the matching IDs back to WordPress. Every result is a native `WP_Post`, `WP_Term` or `WP_User`, so template tags, the loop, Timber and other plugins' hooks keep working.

## At a glance

```php
$events = nf_query( 'event' )                     // post type, 'term:genre' or 'user'
    ->status( 'publish' )
    ->where( 'is_featured', true )
    ->where( 'start_date', '>=', '2026-11-01' )
    ->where( 'price', '<', 50 )
    ->whereAny( 'category', [ 'music', 'food' ] )        // bitmask slot: one bitwise check
    ->whereRelated( 'artists', 123 )                     // index seek on nf_int
    ->whereRow( 'sessions', fn( $row ) => $row           // conditions on the SAME Series row
        ->whereBetween( 'session_date', [ '2026-11-03 18:00', '2026-11-04' ] )
        ->where( 'speaker', 42 ) )
    ->search( 'jazz' )
    ->tax( 'region', 'varna' )
    ->orderBy( 'start_date' )->orderBy( 'title' )
    ->with( [ 'artists', 'venue' ] )                     // eager-load related posts and their fields
    ->paginate( 20, $page, count: 'exact' );             // exact | capped | none
```

## Conditions

| Method | Example | Notes |
| --- | --- | --- |
| `where( $field, $value )` | `->where( 'is_featured', true )` | Equality |
| `where( $field, $op, $value )` | `->where( 'price', '<', 50 )` | Operators: `=` `!=` `<` `<=` `>` `>=` `between` `in` `not_in` `null` `not_null` |
| `whereBetween( $field, [ $min, $max ] )` | `->whereBetween( 'price', [ 10, 50 ] )` | Same as `where( $field, 'between', [ $min, $max ] )`; **both ends included**. Throws unless given exactly two values |
| `whereAny( $field, $values )` | `->whereAny( 'category', [ 'music', 'food' ] )` | Any of. On a bitmask slot: `m & mask <> 0` |
| `whereAll( $field, $values )` | `->whereAll( 'amenities', [ 'wifi', 'parking' ] )` | All of |
| `whereNone( $field, $values )` | `->whereNone( 'category', [ 'private' ] )` | None of |
| `whereRelated( $field, $id )` | `->whereRelated( 'artists', 123 )` | Reverse relationship: one index seek |
| `whereRow( $series, fn( $row ) => … )` | see below | All conditions must hold on the **same** row. The row builder has `where()` and `whereBetween()` |
| `search( $term )` | `->search( 'jazz' )` | Core post search |
| `tax( $taxonomy, $terms )` | `->tax( 'region', 'varna' )` | Core taxonomy, or a mirrored bitmask slot |
| `status( $status )`, `exclude( $ids )` | | |

### `whereBetween()`

```php
// Numbers
nf_query( 'product' )->whereBetween( 'price', [ 10, 50 ] )->posts();

// Dates: absolute or relative, as in where()
nf_query( 'event' )->whereBetween( 'start_date', [ '2026-01-01', '2026-12-31' ] )->ids();
nf_query( 'event' )->whereBetween( 'start_date', [ 'today', '+30 days' ] )->posts();

// Times on a Series row
nf_query( 'event' )
    ->whereRow( 'sessions', fn( $row ) => $row
        ->whereBetween( 'session_date', [ 'today 18:00', 'tomorrow 00:00' ] )
        ->where( 'room', 'main-stage' ) )
    ->posts();
```

- Compiles to SQL `BETWEEN ? AND ?`, so `min` and `max` are both included. For a half-open range (`>= a AND < b`), use two `where()` calls.
- On a multi-valued field it matches when **any** value is in range, like the other operators.
- Anything other than exactly two values throws `UnsupportedQueryException`.

## Sorting and paging

| Method | |
| --- | --- |
| `orderBy( $field, $dir = 'asc' )` | Repeatable. A pivot slot sorts by index order, with no filesort |
| `orderByRow( $series, $sub )` | Sort by the matching row, for example the session that matched |
| `limit( $n )`, `offset( $n )` | |
| `paginate( $per_page, $page, count: 'exact'\|'capped'\|'none' )` | Same pagination semantics as core |
| `after( $cursor )` | Seek pagination for infinite scroll, load more and REST |
| `count( 'exact'\|'capped'\|'none' )` | `capped` counts up to 1,001 ("1,000+") |

## Results

| Method | Returns | How |
| --- | --- | --- |
| `->ids()` | `int[]` | Pivot query only; no `wp_posts` read |
| `->posts()` | `WP_Post[]` | IDs, then `_prime_post_caches()` in one query, order kept |
| `->terms()`, `->users()` | `WP_Term[]`, `WP_User[]` | For `term:<taxonomy>` and `user` queries |
| `->wp_query()` | `WP_Query` | `found_posts`, `max_num_pages`, the loop and pagination functions work |
| `->timber()` | Timber post collection | Timber's class map applies |
| `->values( [ 'start_date', 'price', 'venue.title' ] )` | plain arrays | Typed projection straight from the pivot, for REST, AJAX and exports |
| `->count()`, `->facets( [ … ] )` | `int`, `array` | Served by the counting tier |
| `->chunk( $n, $callback )` | | Keyset pagination with constant memory |
| `->toSql()`, `->explain()` | `string`, `array` | The compiled SQL and the planner's choice |

## Examples

**Event archive, rendered by Timber**

```php
$page   = max( 1, get_query_var( 'paged' ) );
$events = nf_query( 'event' )
    ->status( 'publish' )
    ->where( 'start_date', '>=', 'today' )
    ->orderBy( 'start_date' )
    ->with( [ 'venue' ] )
    ->paginate( 20, $page )
    ->timber();

Timber::render( 'archive-event.twig', [ 'events' => $events ] );
```

```twig
{% for event in events %}
  <h3>{{ event.title }}</h3>
  <p>{{ event.meta('start_date') }} · {{ event.meta('venue').title }}</p>
{% endfor %}
{{ include('partials/pagination.twig', { pagination: events.pagination }) }}
```

**Faceted search from the request**

```php
$q = nf_query( 'event' )->status( 'publish' );

if ( $cats = $request->get( 'category' ) ) $q->whereAny( 'category', $cats );
$min = $request->get( 'min_price' );
$max = $request->get( 'max_price' );
if ( null !== $min && null !== $max ) $q->whereBetween( 'price', [ (float) $min, (float) $max ] );
if ( $term = $request->get( 's' ) ) $q->search( $term );

$results = $q->orderBy( 'start_date' )->paginate( 24, $request->get( 'page', 1 ), count: 'capped' );
$facets  = $q->facets( [ 'category', 'venue', 'price' => [ 0, 25, 50, 100 ] ] );
// [ 'category' => [ 'music' => 412, 'food' => 97 ], 'venue' => [ 18 => 33 ], 'price' => [ '0-25' => 120, … ] ]
```

**Reverse relationship: an artist's upcoming events**

```php
$events = nf_query( 'event' )
    ->whereRelated( 'artists', get_the_ID() )
    ->where( 'start_date', '>=', 'today' )
    ->orderBy( 'start_date' )
    ->posts();
```

**Related events, no total needed**

```php
$related = nf_query( 'event' )
    ->whereAny( 'category', get_field( 'category' ) )
    ->where( 'start_date', '>=', 'today' )
    ->exclude( get_the_ID() )
    ->orderBy( 'start_date' )
    ->limit( 4 )
    ->count( 'none' )
    ->posts();
```

**JSON endpoint without building `WP_Post` objects**

```php
register_rest_route( 'site/v1', '/events', [
    'permission_callback' => '__return_true',
    'callback'            => fn() => nf_query( 'event' )
        ->status( 'publish' )
        ->where( 'start_date', '>=', 'today' )
        ->orderBy( 'start_date' )
        ->limit( 100 )
        ->values( [ 'id', 'title', 'start_date', 'price', 'venue.title' ] ),
] );
```

**Terms, users and options**

```php
$genres  = nf_query( 'term:genre' )->where( 'featured', true )->orderBy( 'sort_order' )->terms();
$editors = nf_query( 'user' )->where( 'team', 'editorial' )->whereAny( 'languages', [ 'en', 'bg' ] )->users();
$banner  = nf_options( 'site-settings' )->get( 'banner' );   // like get_field( 'banner', 'option' )
```

**Export a year in chunks**

```php
nf_query( 'event' )
    ->whereBetween( 'start_date', [ '2026-01-01', '2026-12-31' ] )
    ->orderBy( 'id' )
    ->chunk( 500, function ( array $rows ) use ( $csv ) {
        foreach ( $rows as $row ) fputcsv( $csv, $row );
    }, fields: [ 'id', 'title', 'start_date', 'price', 'category' ] );
```

**See what NF compiled**

```php
$q = nf_query( 'event' )->where( 'is_featured', true )->where( 'start_date', '>=', '2026-11-01' )->orderBy( 'start_date' )->limit( 20 );

$q->toSql();
// SELECT object_id FROM wp_nf_pivot FORCE INDEX (i1)
// WHERE pivot_id = 1 AND status = 1 AND i1 = 1 AND t1 >= '2026-11-01'
// ORDER BY t1 LIMIT 20

$q->explain();
// [ 'mode' => 'pivot', 'driver' => 'i1 (is_featured)', 'count' => 'rollup:i1×day', 'estimated_rows' => 3813, 'joins' => 0 ]
```

## How queries compile

| Condition on | Compiles to |
| --- | --- |
| A single-valued field with a pivot slot | A predicate on the object's `nf_pivot` row; no join |
| A multi-valued field with a bitmask slot | A bitwise check on the same pivot row |
| A field without a slot, or a high-cardinality multi-valued field | A semi-join probe into its typed table by `(field_id, value)` |
| `whereRelated()` | `=` on the relationship's `nf_int` `by_value` index |
| `whereRow()` | `EXISTS` on `nf_row_pivot`, all conditions on one row, after a rollup prefilter |
| Sort on a slot with a `LIMIT` | Walks the slot index in order and stops at the limit |
| Deep offsets (over 1,000 rows) | Deferred join: IDs from the covering index first, then the page |

The planner (WP 3.1d) orders probes by selectivity using `row_count` and `distinct_count` from `nf_fields`, and adds MySQL index hints when a slot is selective.

## Eager loading

Every result set remembers its IDs. The first time any item touches a field, NF loads that field **for the whole set** in one query per typed table, and primes related posts, users, terms and attachments in one batch. `with()` does the same up front, with dotted paths for deeper levels:

```php
->with( [ 'venue', 'artists.photo', 'sessions.speaker', 'thumbnail' ] )
```

The target is a 20-card listing in **≤ 15 queries** (WP 3.5), against about 250 with ACF.

## Anonymous requests

Front-end `nf_query()` calls from logged-out visitors run under a statement timeout and the count slots, since a template may pass URL input straight in. A list query that times out returns no rows and fires `nf/query/timeout`; it never throws at the theme. CLI, cron and logged-in requests are exempt. See [[Security Model]].
