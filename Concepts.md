# Concepts

How NF stores data, and why it's fast. The full reasoning is in the [design document](https://github.com/gentecsys/normalized-fields/blob/main/docs/design.md).

## The problem with `wp_postmeta`

ACF stores one `wp_postmeta` row per value **plus** one `_fieldname → field_abc123` reference row per value. A repeater with 5 rows of 3 sub-fields becomes 30+ rows with keys like `sessions_3_date`. Values are untyped `LONGTEXT`:

- Filtering by a field joins `wp_postmeta` once per condition and compares strings row by row.
- Sorting by a date or number casts every row and then filesorts.
- "Which events feature artist 123?" becomes `LIKE '%"123"%'` against serialized arrays, a full scan no index can serve.
- Filtering by a repeater sub-field means `meta_key LIKE 'sessions_%_date'`, which scans every sub-field key.

Reading the fields of **one** post is not the problem: WordPress loads all of a post's meta in one query. NF's gains are in listings, filters, repeaters and relationships.

## A fixed set of tables

NF never creates a table per post type or per field group, and never runs `ALTER TABLE` when you add fields. Adding a field, collection or post type adds a row to `nf_fields`.

```
Source of truth                         Derived, rebuildable
───────────────                         ────────────────────
nf_fields   field map                   nf_pivot_sets   one per post type / taxonomy / user / options
nf_rows     Series rows                 nf_pivot_slots  which field sits in which slot
nf_int      ┐                           nf_pivot        one flat row per object
nf_dec      │                           nf_row_pivot    one flat row per Series entry
nf_date     │ typed values              nf_dict         short strings → integers, bitmask bits
nf_str      │
nf_text     │
nf_json     ┘
nf_archive  revisions and autosaves
```

### Typed value tables

All six share one shape. Only the `value` column's type differs:

```sql
CREATE TABLE wp_nf_int (
  object_type TINYINT UNSIGNED NOT NULL,   -- 1 post, 2 term, 3 user, 4 comment, 5 option
  object_id   BIGINT UNSIGNED NOT NULL,
  field_id    INT UNSIGNED NOT NULL,       -- from nf_fields
  row_id      BIGINT UNSIGNED NOT NULL DEFAULT 0,   -- 0 = top level, else the Series row
  position    SMALLINT UNSIGNED NOT NULL DEFAULT 0, -- order of multi values
  value       BIGINT NOT NULL,
  PRIMARY KEY (object_type, object_id, field_id, row_id, position),
  KEY by_value (field_id, value, object_type, object_id)
);
```

Two indexes do the work:

- The **primary key** clusters an object's values, so loading a page of posts is one range read per table.
- **`by_value`** is covering: a filter on `(field_id, value)` returns the object IDs straight from the index.

### Field type → table

| ACF field type | Table | Notes |
| --- | --- | --- |
| Text, email, URL, password, color, select (single), radio, button group | `str` | Over 191 characters, the value goes to `text` and `str` keeps a 191-character prefix for equality and sorting |
| Textarea, WYSIWYG, oEmbed | `text` | |
| Number, range | `dec` | `DECIMAL(24,10)` |
| True/false | `int` | 0 / 1 |
| Date picker, date-time picker | `date` | Real `DATETIME`. ACF's `Ymd` storage and return formats are applied at the boundary |
| Time picker | `int` | Seconds since midnight |
| Image, file, post object, page link, user, relationship, taxonomy, gallery | `int` | One row per ID; `position` keeps the order |
| Select (multi), checkbox | `str` | One row per chosen value |
| Link | `str` | Split into `url`, `title`, `target` |
| Google Map | `dec` / `str` / `int` | `lat`, `lng` in `dec`; `address` in `str`; `zoom` in `int` |
| Group | none | Sub-fields stored on the parent object |
| Repeater (Series) | `rows` | One `nf_rows` row per entry; sub-values carry its `row_id` |
| Clone | none | Uses the cloned fields' storage |
| Third-party / unknown types | `json` | Raw value |
| Flexible content | not supported | Reported by the port scan; the collection is not ported |

### Arrays in scalar fields

Some importers write arrays into text fields directly with `update_post_meta()`, for example a list of websites or phone numbers in an ACF text field. The theme then reads them with `get_field()` and gets the array back.

NF keeps these values exactly as ACF would return them:

- The array goes to `nf_json` instead of the field's typed table, and reads return it unchanged.
- Fields that have ever held one are listed in the autoloaded option `nf_offtype_fields`. Only those fields pay for the extra lookup.
- These values are **not queryable**, and the pivot and archive skip them.
- An image or post array that has an `ID` is still stored as the ID.
- `wp nf port scan` warns about such fields before you port.

```php
// An importer does this:
update_post_meta( $post_id, 'websites', [ [ 'business' => 'https://example.com/', 'booking' => '' ] ] );

// With NF, the theme still gets the array back:
get_field( 'websites', $post_id ); // [ [ 'business' => 'https://example.com/', 'booking' => '' ] ]
```

## Series (repeaters)

Each row is one `nf_rows` record (`object`, `field`, `parent_row_id`, `row_order`). Sub-values sit in the typed tables with that `row_id`. Consequences:

- **Reordering** rows rewrites `row_order` with one statement. ACF rewrites every value because the row index is part of the key name.
- **Deleting a middle row** deletes one structure row and its values. ACF renames hundreds of keys.
- **Nested Series** use `parent_row_id`.
- **Filtering on a sub-field** is a range scan like any other field, and two conditions on the **same row** join on `row_id`.

Row order can be sorted automatically: [[Repeater Sorting]].

## The pivot

The typed tables answer single conditions fast. Listings combine several conditions plus a sort, so NF also keeps **one flat row per object** in `nf_pivot`:

```
nf_pivot: pivot_id, object_id, status, author_id, published, menu_order,
          i1…i8   integers, booleans, single IDs
          n1…n4   numbers
          t1…t6   dates
          s1…s8   dictionary IDs for short strings
          m1…m4   64-bit bitmasks for multi-valued fields
```

- **Which fields get a slot:** top-level, single-valued, filterable or sortable fields. Other fields stay queryable through the typed tables.
- **Status, author, publish date and menu order** are copied in, so most listings never join `wp_posts`.
- Each typed slot has an index `(pivot_id, slot)`. One save rewrites one pivot row.
- **Rebuild:** the `pivot_rebuild` job rebuilds a set from the typed tables. A sync bug costs a rebuild, never data.

### Dictionary and bitmasks

- `nf_dict` gives each distinct short string an integer per field, so string filters compare integers.
- Multi-valued fields with up to 64 distinct values (checkboxes, multi-selects, small taxonomies) get a **bitmask slot**. "Any of" is `m1 & mask <> 0`, "all of" is `m1 & mask = mask`, "none of" is `m1 & mask = 0`. That is a bitwise check on a row the index already found, with no join.

### Row pivot and rollups

- `nf_row_pivot` holds one flat row per Series entry, so "a session on Nov 3 **in room A**" checks both conditions on the same row.
- **Rollups** put `min`, `max` or `count` of a sub-field on the object's pivot row. "Has a session on Nov 3" first checks `min_date ≤ Nov 3 ≤ max_date` on the object row. Only the survivors read their own rows.
- A Series feeds **one pivot set only**. Assigning row slots for a Series already used by another set throws an error naming that set.

## Revisions

Each revision or autosave is **one** `nf_archive` row: a JSON snapshot of every field. Previews and the revision screen read the snapshot; restoring writes it back to the typed tables. Revisions therefore don't grow the typed tables.

## Object lifecycle

When WordPress deletes a post, term, user or comment, by any route (admin, REST, WP-CLI, emptying the trash from cron), NF deletes its values, Series rows, pivot row and archive snapshots. While the schema is behind, it does nothing and fires `nf/lifecycle/schema_behind`.

## Bridge and standalone modes

| | Bridge mode ✅ | Standalone mode 🚧 WP 3.6 |
| --- | --- | --- |
| ACF | Active; renders the admin | Deactivated |
| Writes | ACF writes `wp_postmeta`; NF mirrors each save into its tables | NF only |
| `get_field()` | ACF's | NF's own implementation, same signatures and return shapes |
| `get_post_meta()` on field names | Core | Answered by NF (meta interception) |
| Purpose | Port, verify, run both side by side | Target state |
