# PHP API

NF has two PHP surfaces:

1. **NF's own functions** (`nf_*`), plain functions each guarded by `function_exists()`.
2. **ACF's API** (`get_field()`, `have_rows()`, `acf_add_local_field_group()`…), with the same signatures and return shapes, so theme code doesn't change.

## NF functions

| Function | Status | Purpose |
| --- | --- | --- |
| `nf_db()` | ✅ | The backend adapter for NF tables |
| `nf_register_row_sorter( $name, $args )` | ✅ | Register a custom Series row sorter ([[Repeater Sorting]]) |
| `nf_with( $post_ids, $paths )` | ⚠️ Partial | Eager-load fields for a list of posts, also as the `nf_with` argument of `WP_Query` / `get_posts()`. Today only `thumbnail` works; field paths such as `venue` or `artists.photo` load once standalone mode lands ([[WP_Query and Timber#loading-without-n1]]) |
| `nf_query( $type )` | ✅ | The query builder ([[Query Builder]]): `nf_query( 'event' )`, `nf_query( 'term:genre' )`, `nf_query( 'user' )` |
| `nf_options( $page )` | 🚧 Not scheduled yet | Read an options page: `nf_options( 'site-settings' )->get( 'banner' )` |
| `nf_register_bindable_attributes( $block, $attrs )` | 🚧 Not available yet | Make a custom block's attributes bindable to NF fields ([[REST API and Blocks]]) |
| `nf_register_collection()` | 🚧 Not available yet | Register a collection in PHP (NF's equivalent of `acf_add_local_field_group()`) |

`NF::query()` and `NF::options()` static aliases are not available yet.

### `nf_db()`

Returns `NF\Backend\BackendInterface`, the single seam all NF SQL goes through. It quotes table names for the active backend and site, so use it rather than `$wpdb` when you read NF tables directly:

```php
$db = nf_db();
```

Reading NF tables directly is supported for reporting, but the table layout is internal until 1.0. Prefer `get_field()` or, later, `nf_query()`.

### `nf_register_row_sorter()`

```php
nf_register_row_sorter( string $name, array $args ): bool
```

| Arg | |
| --- | --- |
| `$name` | Sorter name (sanitised with `sanitize_key()`); use as `callback:<name>` |
| `$args['label']` | Label shown in the admin sort menu |
| `$args['compare']` | `callable( array $a, array $b ): int`; rows are keyed by sub-field name |

```php
nf_register_row_sorter( 'newest_first', [
    'label'   => 'Newest first',
    'compare' => fn( $a, $b ) => strcmp( $b['date'], $a['date'] ),
] );
```

## ACF-compatible API

### In bridge mode (today) ✅

ACF is active and serves its own API. NF mirrors every write ACF makes:

```php
update_field( 'price', 25, $post_id );           // ACF writes postmeta; NF mirrors to nf_dec
add_row( 'sessions', [ 'date' => '20261103', 'room' => 'A' ], $post_id ); // NF re-syncs the Series
delete_field( 'price', $post_id );               // NF deletes its row too
```

Arrays that an importer writes with `update_post_meta()` into a text field are kept and read back unchanged ([[Concepts#arrays-in-scalar-fields]]).

### In standalone mode 🚧 Not available yet

With ACF deactivated, NF defines the ACF functions itself, each behind `function_exists()`. It will cover ACF's functions, starting with:

| Priority | Count | Meaning |
| --- | --- | --- |
| P0 | 51 | Theme API, implemented and differential-tested against real ACF first |
| P1 | 174 | Registration, data and structure API, implemented with the owning area |
| P2 | 211 | Helpers, implemented when a real caller is found |
| P3 | 148 | Admin and internals, not implemented (includes flexible content) |

P0 includes:

- **Reading:** `get_field`, `the_field`, `get_fields`, `get_field_object`, `get_field_objects`
- **Series loops:** `have_rows`, `the_row`, `get_sub_field`, `the_sub_field`, `get_row`, `get_row_index`, `reset_rows`
- **Writing:** `update_field`, `update_sub_field`, `add_row`, `update_row`, `delete_row`, `delete_field`, and the `*_sub_row` variants
- **Registration:** `acf_add_local_field_group`, `acf_add_local_field`, `acf_get_field`, `acf_get_fields`, `acf_get_field_groups`
- **Forms:** `acf_form`, `acf_form_head`

Rules NF follows:

- Same signatures as ACF, including `$escape_html` and ACF 6.2.5+'s escaping behaviour.
- Same `$post_id` conventions: `false`, int, `'option'`/`'options'`, `'options_<lang>'`, `'term_<id>'`, `'user_<id>'`, `'comment_<id>'`, `'block_<id>'`, and `WP_Post` / `WP_Term` / `WP_User` / `WP_Comment` objects.
- Same return formats per field setting: an image as an array, ID or URL; a relationship as `WP_Post[]` or `int[]`; dates in the configured format.
- The same `acf/load_value`, `acf/format_value`, `acf/update_value` and `acf/validate_value` filters fire, with `/name=`, `/key=` and `/type=` variants.
- ACF's nested `have_rows()` loop stack with 1-based `get_row_index()`.

```php
// Unchanged theme code, served by NF with ACF deactivated
if ( have_rows( 'sessions' ) ) {
    while ( have_rows( 'sessions' ) ) {
        the_row();
        printf( '<li>%s, room %s</li>', esc_html( get_sub_field( 'date' ) ), esc_html( get_sub_field( 'room' ) ) );
    }
}

$venue = get_field( 'venue' );      // WP_Post, primed in one batch for the whole listing
$photo = get_field( 'photo' );      // array / ID / URL per the field's return format
```

An opt-in **ACF shim** will define a minimal `ACF` class, `acf()` and `ACF_VERSION` for plugins that check `class_exists( 'ACF' )` before integrating.

## Core meta API

NF can answer `get_post_meta()`, `update_post_meta()`, `add_post_meta()` and `delete_post_meta()` (and the term, user and comment equivalents) for its field names. This is "Layer 1" compatibility, for plugins that read fields through the meta API.

| | Status |
| --- | --- |
| Top-level scalar and multi-valued fields | ✅ behind a filter (below) |
| `get_post_meta( $id )` with no key: NF merges its keys in ACF's raw format | ✅ |
| Series and Group raw keys (`sessions_0_room`) | 🚧 Fall through to core for now |
| On by default in standalone mode | 🚧 Not available yet |

It's off until standalone mode lands, because with ACF active the bridge already mirrors ACF's meta writes. To try it on a test site with ACF deactivated:

```php
add_filter( 'nf/meta/intercept', '__return_true' );
```

While the schema is behind, intercepted writes and deletes are **refused** (not passed to `wp_postmeta`), and reads fall through to core.

## Internal classes

`NF\Plugin` exposes NF's services: `store()`, `fields()`, `bridge()`, `jobs()`, `sorter()` and `db()`. The tests and the examples in this wiki use them, but they are **internal and may change before 1.0**. Code against the `nf_*` functions, the ACF API and the hooks instead.

```php
use NF\Plugin;
use NF\Storage\ObjectType;

// Raw read of a stored value by field key (no ACF formatting)
$raw  = Plugin::store()->get( ObjectType::Post, $post_id, 'field_price' );
// Series rows keyed by sub-field name
$rows = Plugin::store()->getRows( ObjectType::Post, $post_id, 'field_sessions' );
```
