# Contributing

## How NF is built

NF is built in **work packages (WPs)**, each with acceptance criteria in [`PLAN.md`](https://github.com/gentecsys/normalized-fields/blob/main/PLAN.md).

- **One WP = one branch (`wp/<id>-<slug>`) = one pull request.**
- Every PR gets a fresh-context review, CI, the differential suite against real ACF, and the benchmark gates.
- **Contracts before code:** `contracts/` (API, REST, schema, backend) is frozen per phase. Changes are logged in [`DECISIONS.md`](https://github.com/gentecsys/normalized-fields/blob/main/DECISIONS.md).
- Each WP leaves a report in `reports/WP-<id>.md`. Each phase ends with a gate report (`reports/gate-Gn.md`) that the owner approves.
- Project conventions: [`CLAUDE.md`](https://github.com/gentecsys/normalized-fields/blob/main/CLAUDE.md).

## Repository layout

```
normalized-fields.php   boot only: header, requirements, autoload, NF\Plugin::boot()
src/
  Acf/          bridge (mirrors ACF writes), meta interceptor, type map
  Backend/      backend adapter and SQL dialect (MySQL; PostgreSQL in Phase 5)
  Core/         requirements, background jobs
  Install/      schema, upgrader, migrations
  Migration/    ACF port: scan, copy, verify, jobs, WP-CLI
  Pivot/        pivot, row pivot, dictionary
  Query/        query spec and compiler
  Storage/      store, field map, archive, lifecycle, row sorting
  functions/    public procedural API (nf_*), thin wrappers only
contracts/      frozen contracts: api.md, rest.md, schema.sql, backend.md, nf-json.schema.json
docs/           design.md (design document), cron.md
bench/          dataset generator and benchmark (dev only, `wp nf-bench`)
tests/unit/     PHPUnit against the WordPress test suite
tests/differential/   the same scenarios against real ACF/SCF and NF
reports/        per-WP and gate reports
bin/            install-wp-tests.sh, install-scf.sh, build-release.sh
```

## Conventions

- PHP 8.1+, `declare(strict_types=1)`, one class per file, PSR-4 under `NF\` in `src/`.
- Internals are classes; **the developer-facing API is plain functions** (`nf_*` and the ACF proxy), each guarded by `function_exists()`.
- WordPress Coding Standards (PHPCS `WordPress`), PHPStan level 6.
- NF tables are read and written **only** through `nf_db()`, never `$wpdb`. No joins between NF and core tables.
- Every write path checks `Upgrader::isCurrent()` first; anonymous GET/HEAD never writes.
- Any change to background work updates `docs/cron.md` in the same PR.
- Terminology: "collection", not field group; "Series" for repeaters in the UI; no flexible content.
- Licence: GPL-3.0-or-later; dependencies must be GPL v3 compatible.

## Local setup

### With wp-env

```bash
git clone https://github.com/gentecsys/normalized-fields.git
cd normalized-fields
composer install
npm install
npm run env:start
```

### With any local WordPress (LocalWP, DDEV, Valet…)

Symlink the repo into `wp-content/plugins/normalized-fields`, run `composer install`, and activate. For the differential tests, install ACF PRO or Secure Custom Fields on that site.

## Tests

```bash
composer lint     # PHPCS
composer stan     # PHPStan level 6
composer test     # PHPUnit unit suite (needs the WP test suite)
```

Set up the WordPress test suite once:

```bash
bin/install-wp-tests.sh wp_test root root 127.0.0.1 latest
```

### Differential tests against real ACF

The same scenario runs through ACF's API and NF's, and the outputs are compared.

```bash
bin/install-scf.sh                                  # Secure Custom Fields (free, includes repeaters)
vendor/bin/phpunit -c phpunit-acf.xml.dist
```

To run against ACF PRO, point `NF_ACF_PLUGIN` at its main file:

```bash
NF_ACF_PLUGIN=/path/to/advanced-custom-fields-pro/acf.php vendor/bin/phpunit -c phpunit-acf.xml.dist
```

CI uses SCF only; ACF PRO runs locally with the developer's own licence.

### CI matrix

| Job | Covers |
| --- | --- |
| PHPCS + PHPStan | Coding standards, static analysis |
| PHPUnit | PHP 8.1–8.4, WordPress 7.0, 7.1 and nightly, MySQL 5.7 / 8.0 and MariaDB 10.4 / 10.11 (paired so each is covered at least twice) |
| Differential baseline | ACF vs ACF and SCF on the bench dataset |
| Spike benchmark | 10k posts, ACF meta vs NF pivot |
| Release zip | Ships `vendor/` and no dev files |

## Benchmarks

The bench plugin (`bench/`, not shipped) adds `wp nf-bench`. Load it with `--require`:

```bash
R="--require=$PWD/bench/bootstrap.php"

# Generate the event dataset into ACF's wp_postmeta format
wp $R nf-bench generate --posts=10000 --seed=1 --store=acf

# Write the same data into NF's tables (posts already exist)
wp $R nf-bench generate --posts=10000 --seed=1 --store=nf --posts-exist

# Check the dataset, run the spike benchmark, fingerprint the data
wp $R nf-bench verify --posts=10000 --seed=1
wp $R nf-bench spike  --posts=10000 --seed=1
wp $R nf-bench fingerprint --posts=10000 --seed=1
```

Use `--start-id` to place the dataset in a free ID range, and `--force` to replace data already there. Generate on a throwaway site: it writes thousands of posts.

## Writing docs

- The design document is maintained outside the repo and copied into `docs/design.md`. Propose changes in an issue or PR description rather than editing it directly.
- This wiki documents **what is on `main`**. Mark planned features 🚧 with their WP number, and update the page when the WP merges.
