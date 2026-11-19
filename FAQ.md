# FAQ

### Can I use NF on a live site?

Not yet. NF is under active development. Use it on staging copies; port and verify there. See [[Status and Roadmap]].

### Do I have to change my theme?

No, by design. Themes keep calling `get_field()`, `have_rows()`, `the_sub_field()`, `acf_add_local_field_group()`, and Timber's `post.meta()`. Today ACF still serves those calls (bridge mode); from WP 3.6, NF serves them with ACF deactivated.

### Does NF work with ACF PRO and Secure Custom Fields?

Yes, as migration sources. CI tests against SCF; local differential tests run against ACF PRO 6.x.

### What happens to my ACF data?

Nothing. NF reads it and writes copies into its own tables. `wp_postmeta` stays the source of truth until you choose to switch, and a later cleanup step (with a backup) is optional.

### Is flexible content supported?

No, by design. Blocks cover that pattern now. `wp nf port scan` reports field groups with flexible content, and those groups are skipped.

### My importer stores arrays in a text field. Will that break?

No. NF keeps the array as is and `get_field()` returns it unchanged. Such values aren't queryable. See [[Concepts#arrays-in-scalar-fields]].

### Does NF add a table per post type, or alter tables when I add fields?

Neither. NF has a fixed set of tables. Adding a field, collection or post type adds a row to `nf_fields`.

### Do I need Redis, Memcached or WP-CLI?

No. NF uses a persistent object cache when there is one, and WP-CLI is optional. You do need WP-Cron to fire every few minutes while background jobs run: [[Background Jobs and Cron]].

### Why doesn't NF upgrade its tables automatically after an update?

Because an upgrade on large tables can rebuild indexes for minutes, and the first visitor after a deploy shouldn't trigger that. Run `wp nf upgrade` or click the admin notice's button. Until then, NF stops writing rather than risk a broken write. See [[Schema Upgrades]].

### Why doesn't NF use Action Scheduler?

To have no hard dependencies and one predictable job runner. Jobs run in 15-second slices on WP-Cron, with a lock, retries and a failure cap.

### Will `WP_Query` with `meta_query` get faster?

Yes, from WP 3.3 (in progress): NF translates `meta_query`, `meta_key` and `orderby => meta_value` for its fields into pivot queries, with the same results and pagination. See [[WP_Query and Timber]].

### Is there a `whereBetween()`?

Yes: `->whereBetween( 'price', [ 10, 50 ] )`, inclusive at both ends, also inside `whereRow()`. Dates must be absolute for now. See [[Query Builder#wherebetween]].

### Can bots overload my site through NF's REST API?

NF limits how much work any anonymous request can cause: query profiles, a site-wide cap on uncached queries with a statement timeout, canonical cacheable URLs, and no writes on anonymous reads. See [[Security Model]].

### Does it work on Pantheon?

That's a primary target. Watch for two things: Pantheon Cron is hourly, so set up an external scheduler for jobs ([[Background Jobs and Cron#pantheon]]); and run `wp nf upgrade` from a Quicksilver deploy hook ([[Schema Upgrades]]).

### Multisite?

Yes. NF's tables are per site, like core's meta tables. User fields will be network-wide, as in ACF.

### PostgreSQL?

Planned for Phase 5, as an optional remote backend for NF's tables. WordPress itself stays on MySQL.

### Where's the admin UI?

Phase 4: a React admin built on WordPress's own packages (DataViews, DataForm), a collection builder, Series editor and import wizard. Until then, ACF's admin is used in bridge mode.
