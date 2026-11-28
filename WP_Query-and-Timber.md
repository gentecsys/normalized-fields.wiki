# WP_Query and Timber

> **Status:** `WP_Query` integration is **opt-in and experimental**. Turn it on from a must-use plugin (NF reads the filter on `plugins_loaded`, so a theme's `functions.php` is too late):
>
> ```php
> add_filter( 'nf/query/short_circuit', '__return_true' );
> ```
>
> When it's on:
> - ✅ **Full short-circuit:** a query NF can answer completely (one post type, NF field conditions and ordering, paging) is answered from NF's tables; `found_posts` and `max_num_pages` work as in core.
> - ✅ **Mixed queries:** when NF fields are combined with conditions NF doesn't own, NF resolves its own conditions to post IDs and hands core a `post__in` list. Core never reads NF fields from `wp_postmeta`.
> - ✅ **Large lists, exact totals:** above 5,000 IDs (`nf/hybrid/id_cap`), NF reads its matching IDs (in its own order, in chunks) and core reads its IDs once, and the two lists are intersected in PHP. `found_posts`, `max_num_pages` and every page are exact for every visitor and every order, with the same statuses core would return for the current user. Results are cached in the object cache until posts, terms or NF's data change. Each side may contribute up to 500,000 IDs (`nf/hybrid/set_max`); above that the query fails closed.
> - ✅ **Bounded load from anonymous visitors:** uncached intersections from logged-out requests (cron included) share 2 slots (`nf/hybrid/cold_slots`). When every slot is busy, the list comes back empty with `no-cache` headers and `Retry-After: 1`, and `nf/hybrid/busy` fires. Logged-in users and WP-CLI are never limited.
> - ✅ **Core conditions NF answers itself:** `date_query`, `post__in`, `post__not_in` and author lists no longer force a mixed query; NF answers them from its pivot. `tax_query` is not answered by NF yet.
> - ✅ **Several post types or `'any'`:** a meta key is treated as an NF field when it is one on any post type the query can reach, so it never falls through to `wp_postmeta`.
> - ✅ **No wrong rows:** when NF can't answer exactly, the query returns no rows. `nf/hybrid/failed` fires, and with `WP_DEBUG` a `_doing_it_wrong` notice gives the reason.
> - 🚧 Not available yet: the single-join mode, the batched loader and Timber integration. Conditions and `meta_value_num` ordering on number fields with decimals are not translated yet: with the filter on, such a query returns no rows and `nf/hybrid/failed` gives the reason "unsupported NF condition".
>
> With the filter off (the default), `WP_Query` runs on `wp_postmeta` as usual. `nf_query()->wp_query()` returns a real `WP_Query` either way ([[Query Builder]]).

Existing theme code gets NF's speed without changes: the same compiler that powers [[Query Builder]] sits behind `WP_Query`.

## Three modes

| Mode | When | What NF does |
| --- | --- | --- |
| **Full short-circuit** (`posts_pre_query`) | Every condition is something NF answers: field filters, status, type, date, author, mirrored taxonomies | Compiles to the pivot, supplies the total, returns the IDs. Core skips its own SQL; the result is a normal `WP_Query` |
| **Single join** (`posts_clauses`) | The query also uses things NF doesn't own: full-text `s`, complex `tax_query`, `post__not_in`, third-party clauses | Core stays in charge; NF replaces the N `wp_postmeta` joins with **one** join to `nf_pivot`. Series and relationship conditions become `EXISTS` subqueries |
| **Pass-through** | A meta key NF doesn't manage, `REGEXP` on a value | Untouched |

`toSql()` and the Query Monitor panel show which mode ran.

## Existing code, translated automatically

```php
$query = new WP_Query( [
    'post_type'  => 'event',
    'meta_key'   => 'start_date',
    'orderby'    => 'meta_value',
    'order'      => 'ASC',
    'meta_query' => [
        [ 'key' => 'is_featured', 'value' => 1 ],
        [ 'key' => 'start_date', 'value' => date( 'Ymd' ), 'compare' => '>=', 'type' => 'DATE' ],
    ],
] );
```

ACF's relationship idiom `[ 'key' => 'artists', 'value' => '"123"', 'compare' => 'LIKE' ]` is translated to an index seek on `nf_int`.

## The `nf` argument

For conditions `meta_query` can't express, any `WP_Query`, `get_posts()` or `Timber::get_posts()` call accepts an `nf` argument:

```php
$posts = Timber::get_posts( [
    'post_type'      => 'event',
    'posts_per_page' => 20,
    'meta_query'     => [ [ 'key' => 'is_featured', 'value' => 1 ] ],   // translated
    'nf'             => [
        'where'   => [ [ 'price', 'between', [ 10, 50 ] ] ],
        'any'     => [ 'category' => [ 'music' ] ],
        'row'     => [ 'sessions' => [ [ 'session_date', 'between', [ '2026-11-03', '2026-11-04' ] ] ] ],
        'related' => [ 'artists' => 123 ],
        'orderby' => [ 'start_date' => 'ASC' ],
        'count'   => 'capped',
    ],
    'nf_with'        => [ 'venue', 'artists.photo' ],                  // eager loading
] );
```

## Pagination parity

NF changes **how** the page of IDs and the total are computed, never **what they mean**:

- `paged`, `page`, `posts_per_page`, `posts_per_archive_page`, `offset`, `nopaging` and `-1` behave as in core; `offset` overrides `paged`.
- The total goes through core's path (`found_posts` filter), so `max_num_pages` and other `found_posts` filters behave as before. `no_found_rows` skips the count.
- A page past the last one returns a 404, as in core. The IDs and the total are read at the same pivot write version, so they can't disagree.
- Sticky posts are left to core.
- **Capped counts:** `found_posts` is 1,001, `$query->nf_count_capped` is `true`, and `paginate_links()` shows pages up to the cap plus "next". A deep link past the cap gets an exact count, so it never returns a false 404.
- Deep pages use a deferred join; `->after( $cursor )` gives seek pagination.

Each rule is a differential test: same IDs, order, `found_posts` and `max_num_pages` as core on `wp_postmeta`.

## Loading without N+1

| Pattern | ACF today (20 cards) | NF |
| --- | --- | --- |
| Related posts per card (`get_field( 'venue' )`) | 20+ queries | 2 for the whole listing |
| Image fields | 40+ queries | 2 |
| Fields of related posts (`artist.photo`) | 20 × n | One batch per level |
| A typical card listing | ~250 queries | ~12 |

NF loads a field **for the whole result set** the first time any item touches it. This works in native loops, `get_posts()` and Timber collections. Values are plain arrays and objects, exactly what ACF returns (no proxies), so `is_array()`, `count()`, `json_encode()` and Twig's `|length` all work.

In debug mode (or with Query Monitor), NF fires `nf/debug/n_plus_one` for a field fetched one object at a time more than five times in a request, with the calling file and line ([[Hooks Reference]]).

**Status:** the batch loader, Series row batches, the N+1 detector and `nf_with` are on `main`. ACF's `get_field()` reads through them only in standalone mode (not available yet); until then `nf_with` primes featured images (`thumbnail`) only.

## Timber

Timber 2 only loads its ACF integration when the `ACF` class exists, so in standalone mode NF registers its own integration through `timber/integrations`:

| Timber | NF |
| --- | --- |
| `post.meta('x')`, `term.meta()`, `user.meta()` | Returns `get_field()` output, honouring `format_value` |
| `post.meta()` with no name | All fields, like `get_fields()` |
| `transform_value` | Image → `Timber\Image`, post object / relationship → `Timber\Post`, taxonomy → `Timber\Term`, user → `Timber\User`, dates → date objects, built in one batch |
| `post.raw_meta('x')` | ACF's raw format |
| `for item in post.meta('sessions')` | Plain arrays, nested Series stay nested |
| `Timber::get_posts()`, `PostQuery` | Go through `WP_Query`, so translation and batched loading apply |
| ACF Blocks rendered with `Timber::render()` | `block`, `fields` and `is_preview` passed the same way |
| Timber 1.x | Legacy `timber_*_get_meta_field` filters, behind a setting |

```twig
{# single-event.twig: unchanged #}
<h1>{{ post.title }}</h1>
<p>{{ post.meta('start_date') }} at {{ post.meta('venue').title }}</p>
<ul>
{% for session in post.meta('sessions') %}
  <li>{{ session.date }} · {{ session.room }}</li>
{% endfor %}
</ul>
```

Per-call sort without touching the stored order:

```twig
{% for s in post.meta('sessions', { sort: 'post_date:speaker', order: 'desc' }) %}…{% endfor %}
```

```php
get_field( 'sessions', $id, true, [ 'sort' => 'title' ] );
```
