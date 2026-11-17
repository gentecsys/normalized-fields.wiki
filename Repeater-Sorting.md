# Repeater Sorting

Series (repeater) rows can be ordered alphabetically by a sub-field, by a date sub-field, by the `post_date` of a linked post, or by your own comparator. Sorting happens either once on demand, on every save, or on every read.

| Part | Status |
| --- | --- |
| Sort engine: modes, keys, compare modes, empty values, stable ties | ✅ |
| `nf_register_row_sorter()` and the `nf/repeater/sort_rows` filter, `nf/repeater/sorted` action | ✅ |
| Rules set in PHP through the sorter service | ✅ |
| `nf_sort` read from the field's settings / ACF JSON | 🚧 With the collection builder (Phase 4) |
| Sort menu and "Row order" settings in the admin | 🚧 WP 4.3 |
| Per-call sort in `get_field()` and Timber's `post.meta()` | 🚧 WP 3.6 / 3.7 |
| Re-sort when a linked post's date changes | 🚧 |

## The rule

The intended field setting, stored under an `nf_sort` key that ACF ignores, so field groups still round-trip through ACF JSON:

```php
'nf_sort' => [
    'mode'    => 'on_save',          // manual | on_save | on_read
    'by'      => 'sub_field:title',  // sub_field:<name> | post_date:<sub_field> | callback:<sorter>
    'order'   => 'asc',              // asc | desc
    'compare' => 'locale',           // locale | natural | binary
    'empty'   => 'last',             // first | last
],
```

### Modes

| Mode | When it sorts | Cost |
| --- | --- | --- |
| `manual` (default) | Only when asked (`sortRows()`, later the editor's Sort menu) | One `row_order` rewrite per request |
| `on_save` | Every time the rows are saved; the order is stored | One statement updating `row_order`; reads stay a plain index scan |
| `on_read` | When rows are loaded; the stored order is untouched | Sort in PHP on load |

### Sort keys

| `by` | Sorts by | Works on |
| --- | --- | --- |
| `sub_field:<name>` | The sub-field's value | Text, select, radio, number, date |
| `post_date:<sub_field>` | `post_date` of the first post in a post object or relationship sub-field, fetched in one query | Post object, relationship |
| `callback:<name>` | A comparator registered with `nf_register_row_sorter()` | Anything |

### Compare modes

- **`locale`**: PHP `intl` `Collator` with the site locale and numeric collation, so accented and non-Latin alphabets sort correctly. Falls back to natural order when `intl` is missing.
- **`natural`**: `Room 3` before `Room 18`.
- **`binary`**: byte order.

Ties keep their previous order (stable sort). Empty values go `first` or `last`.

## Setting a rule in PHP (today)

Until the collection builder reads `nf_sort` from field settings, set rules on NF's sorter service, for example on `nf_loaded`:

```php
use NF\Plugin;
use NF\Storage\RowSortRule;

add_action( 'nf_loaded', function () {
    // Keep "sessions" rows sorted by room name on every save
    Plugin::sorter()->setRule(
        'field_sessions',                               // the Series field key
        new RowSortRule( RowSortRule::ON_SAVE, 'sub_field:room', 'asc', 'natural' )
    );

    // Or build it from the same array the field setting will use
    Plugin::sorter()->setRule(
        'field_speakers',
        RowSortRule::fromArray( [ 'mode' => 'on_read', 'by' => 'post_date:speaker', 'order' => 'desc' ] )
    );
} );
```

`NF\Plugin` and `NF\Storage\RowSortRule` are internal classes and may change before 1.0. The `nf_sort` field setting is the stable interface.

Sort the stored rows of one object once, whatever the mode:

```php
use NF\Storage\ObjectType;

NF\Plugin::store()->sortRows( ObjectType::Post, $post_id, 'field_sessions' );
// Pass a rule to override the field's own one:
NF\Plugin::store()->sortRows(
    ObjectType::Post, $post_id, 'field_sessions',
    new RowSortRule( RowSortRule::MANUAL, 'sub_field:date', 'desc' )
);
```

## Custom sorters

```php
add_action( 'nf_loaded', function () {
    nf_register_row_sorter( 'price_then_title', [
        'label'   => __( 'Price, then title', 'my-theme' ),
        'compare' => fn( array $a, array $b ): int =>
            [ (float) $a['price'], $a['title'] ] <=> [ (float) $b['price'], $b['title'] ],
    ] );
} );

// Use it as callback:<name>
NF\Plugin::sorter()->setRule(
    'field_tickets',
    new NF\Storage\RowSortRule( NF\Storage\RowSortRule::ON_SAVE, 'callback:price_then_title' )
);
```

- Rows are arrays keyed by **sub-field name**.
- `nf_register_row_sorter()` returns `false` when the name is empty or `compare` isn't callable.
- An unknown `callback:` name leaves the order unchanged.

## Hooks

```php
// Change or replace the result of any sort
add_filter( 'nf/repeater/sort_rows', function ( array $rows, array $field, int $object_id, array $sort ) {
    if ( 'field_sessions' === $field['key'] ) {
        // Keep cancelled sessions at the end, whatever the rule
        usort( $rows, fn( $a, $b ) => (int) ! empty( $a['cancelled'] ) <=> (int) ! empty( $b['cancelled'] ) );
    }
    return $rows;
}, 10, 4 );

// After rows were re-sorted and stored (on_save or sortRows())
add_action( 'nf/repeater/sorted', function ( array $field, int $object_id, array $new_order ) {
    // $new_order: row IDs in their new order
    clean_post_cache( $object_id );
}, 10, 3 );
```

`$sort` holds `mode`, `by`, `order`, `compare` and `empty`. `$field` holds the Series `key`. `usort()` is stable on PHP 8+, so equal rows keep the rule's order.

## Planned admin

- A **Sort** menu in the Series toolbar: A–Z / Z–A per text sub-field, Oldest / Newest per date or linked post, and registered sorters, with an undo snackbar.
- With `on_save`, the toolbar shows the active rule, drag handles are hidden, and new rows drop into their sorted position.
- JS sorters register through `@wordpress/hooks` (`nf.repeater.sortOptions`). The server always re-applies the PHP comparator on save.
