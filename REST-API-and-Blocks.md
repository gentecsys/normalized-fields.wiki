# REST API and Blocks

> **Status:** 🚧 Public REST API is WP 3.9; Block Bindings and Query Loop are WP 4.11. The contract is frozen as `nf/v1` in [`contracts/rest.md`](https://github.com/gentecsys/normalized-fields/blob/main/contracts/rest.md); a breaking change needs `nf/v2`.

Blocks, templates and REST clients all run on the same `nf_query()` compiler, loader and pagination rules, so they see the same results.

## Block Bindings: no custom block needed

NF registers the binding source **`nf/field`**, and also ACF's `acf/field` so content already bound to ACF fields keeps working.

```html
<!-- wp:paragraph {"metadata":{"bindings":{"content":{"source":"nf/field","args":{"key":"price"}}}}} -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:image {"metadata":{"bindings":{"url":{"source":"nf/field","args":{"key":"photo","object":"post:12"}}}}} -->
<figure class="wp-block-image"><img alt=""/></figure>
<!-- /wp:image -->
```

| Arg | Values |
| --- | --- |
| `key` | Field name |
| `object` | `current` (default), `post:12`, `term:5`, `option` |
| `format` | Optional output format |
| `row`, `sub` | A value inside a Series |

- Server rendering reads through the batched loader and never calls REST.
- Editors can change a bound field in place. Changes join the post's normal save. Options are read-only through bindings.
- Only fields with `show_in_rest` can be bound, on the server too, so a bound block can't leak a private field.

**Make a custom block bindable:**

```php
nf_register_bindable_attributes( 'my/event-card', [ 'title', 'price', 'ticketUrl' ] );
```

or in `block.json`:

```json
{ "name": "my/event-card", "nf": { "bindable": [ "title", "price", "ticketUrl" ] } }
```

Unknown attributes trigger `_doing_it_wrong()` under `WP_DEBUG`. The bindings UI only offers attributes that fit the field's type.

## Query Loop

NF registers `core/query` variations per post type, with inspector controls for NF filters, sort, count mode and per-page. The front end maps the block's `nf` attribute to the `nf` `WP_Query` argument; the editor preview applies the same translation, so both show the same posts. Filter blocks (facets, price range, search) update the loop through the Interactivity API.

## Public routes

| Route | Method | Purpose | Permission |
| --- | --- | --- | --- |
| `/nf/v1/collections`, `/nf/v1/collections/{key}` | GET | Public schema of `show_in_rest` fields | Anyone |
| `/nf/v1/{type}/{id}/fields` | GET | Values of one object; `?fields=` limits keys | The object's read permission |
| `/nf/v1/{type}/{id}/fields` | PATCH | Update values through the normal write path and validation | `edit_post` / `edit_term` / `edit_user` / `edit_comment` / the options page's capability |
| `/nf/v1/query/{post_type}` | GET | `nf_query()` over HTTP | Anyone, for public post types and `rest_filterable` fields |
| `/nf/v1/facets/{post_type}` | GET | Facet counts with the same filters | As `/query` |

`{type}` is `post`, `term`, `user`, `comment` or `options`.

### `/query` parameters

```
GET /wp-json/nf/v1/query/event
    ?where[price][between]=10,50
    &any[category]=music,food
    &related[artists]=123
    &row[sessions][session_date][between]=2026-11-03,2026-11-04
    &orderby=start_date,title&order=asc
    &per_page=20&page=1&count=capped
    &fields=id,title,start_date,venue.title
```

| Group | Parameters |
| --- | --- |
| Filters | `where[field][op]=` with op `eq` (default), `ne`, `lt`, `lte`, `gt`, `gte`, `between` (`a,b`), `in`, `nin`, `null` (`1`/`0`), `like` (prefix only, `abc%`); `any[field]=a,b`; `all[field]=a,b`; `related[field]=id`; `row[series][sub][op]=`; `search=`; `tax[taxonomy]=slug,slug` |
| Sort | `orderby=a,b` (`title`, `date`, `modified`, `menu_order`, `id` or a `rest_filterable` field), `order=asc\|desc`; ties break on `id` |
| Paging | `per_page` (1–100, default 10), `page` or `after` (signed cursor), `count=exact\|capped\|none` (anonymous default `capped`, cap 1,001) |
| Shape | `fields=` (projection, default `id,title,link`), `embed=` (related object under `_embedded`, one level) |

Response (no `WP_Post` built):

```json
{ "items": [ { "id": 812, "title": "Jazz Night", "link": "https://example.com/event/jazz-night/", "start_date": "2026-11-03" } ],
  "total": 1234, "total_capped": false, "next": "eyJ2IjoxLC…" }
```

Headers: `X-WP-Total` (omitted with `count=none`), `X-WP-TotalPages`, `X-NF-Total-Capped: 1` when the total is a cap, and `Link: <url>; rel="next"`. A cursor is valid only for the query it was issued for; otherwise `400 nf_rest_cursor_invalid`.

```js
// Front-end fetch
const res = await fetch( '/wp-json/nf/v1/query/event?where[start_date][gte]=2026-11-01&orderby=start_date&per_page=12&fields=id,title,start_date' );
const { items, total, next } = await res.json();
// next page: same URL with &after=${ next }
```

```js
// Editor: update a field with core-data
import apiFetch from '@wordpress/api-fetch';
await apiFetch( { path: `/nf/v1/post/${ postId }/fields`, method: 'PATCH', data: { price: 25 } } );
```

### Core endpoints

- `/wp/v2/{rest_base}` gains an `nf` field and `nf` query parameters, so `@wordpress/core-data` (`getEntityRecord`, `editEntityRecord`) works with NF data unchanged.
- ACF's `acf` field stays alongside it, with ACF's shape.
- Write routes allow `/batch/v1`.

## Exposure rules

- **`show_in_rest`** (per field, off by default) controls reading and binding.
- **`rest_filterable`** (per field, off by default) controls filtering, sorting and facets. A field that is readable but not filterable can't be used as a filter, so filters can't be used as an oracle for private values.
- Anonymous requests see `publish` only. Password-protected posts never return field values without the password.

## Anonymous load controls

NF doesn't try to identify bots. It limits how much work any anonymous request can cause:

- **Query profiles (default):** each collection declares the fields, operators, range buckets, sorts and page sizes anonymous requests may use. The URL space is finite, ranges snap to buckets, and anything else gets `400 nf_rest_query_not_allowed`. `nf_rest_anonymous_mode` is `profiles`, `open` or `off`.
- **Limits:** at most 100 per page, 8 conditions, one level of row conditions and `embed`. `count` defaults to `capped`. Page numbers past the cap fall back to cursors.
- **Early guard:** refuses `_method`, `_envelope`, `_jsonp`, the `rest_route=` form and over-long URLs, and redirects non-canonical parameter order to one canonical URL (308) so the edge cache key stays stable.
- **Cold-query slots:** a query that misses every cache takes one of a few site-wide slots under a 250 ms statement timeout. With no slot: counts return `total: null` with `X-NF-Degraded: count`; lists return `503 nf_rest_busy` with `Retry-After`.
- **Per-prefix limits** only with an object cache or APCu, charged by cold cost (never by cache hits) per IPv4 /32 and IPv6 /64. Past the budget: `429 nf_rest_rate_limited`.
- **Caching:** anonymous GETs send `Cache-Control: public, s-maxage=300, stale-while-revalidate=600, stale-if-error=3600` and `Surrogate-Key` tags; authenticated responses send `private, no-store`.
- **No writes:** an anonymous GET or HEAD never writes to any NF table, and no REST route saves field values for a logged-out request.

Details: [[Security Model]].
