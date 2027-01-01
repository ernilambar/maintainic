# AGENTS

## Overview

Maintainic is a WordPress maintenance-mode plugin. Public requests are intercepted on `template_redirect` and served a 503 maintenance page; logged-in users with `manage_options` bypass it. Core stack: PHP (WordPress, PSR-4), pnpm for packaging.

## Setup

Requires PHP >= 8.0, Composer, Node.js 22+ with pnpm 12+; WordPress 6.6+ is useful for manual testing.

```bash
pnpm install        # JS tooling (packtor, easy-replace-in-files, flatlog)
composer install    # PHP dependencies + Composer scripts
```

## Commands

```bash
composer lint        # parallel-lint + phpcs (full code check)
composer lint-php    # PHP syntax check only
composer phpcs       # WordPress Coding Standards
composer format      # phpcbf autofix
composer validate    # validate composer.json
composer pot         # regenerate languages/maintainic.pot
composer po          # update .po files
composer mo          # compile .mo files
pnpm run vendor      # composer install --no-dev --no-scripts -o
pnpm run predeploy   # clean build/deploy/vendor, then vendor
pnpm run deploy      # build distributable zip via packtor
pnpm run version     # bump version via easy-replace-in-files
```

## Changelog

`readme.txt`'s `== Changelog ==` section is managed by [flatlog](https://github.com/ernilambar/flatlog), configured in `.flatlogrc.json` (which links its JSON Schema via `$schema`). Do not hand-edit it.

Format: `= X.Y.Z - YYYY-MM-DD =` headers; `* ` bullets prefixed `Added:`, `Changed:`, or `Fixed:` in that order. Only the oldest release may use `* Initial release`.

```bash
pnpm exec flatlog bullet --file readme.txt "Added: New setting"       # creates an unreleased block if none exists
pnpm exec flatlog release X.Y.Z --file readme.txt                    # promotes it; sets today's date
pnpm exec flatlog release X.Y.Z --date YYYY-MM-DD --file readme.txt  # explicit date
pnpm exec flatlog validate --file readme.txt
pnpm exec flatlog get-release-notes --unreleased --file readme.txt   # exits 1 when empty
```

`versionScheme` is `numeric`, so `release major|minor|patch` is unavailable; pass an explicit `X.Y.Z`. `get-release-notes --unreleased` exits 1 when there is no unreleased block or it is empty, so it can gate a PR. CI rejects an invalid changelog.

## Conventions

- **PSR-4 autoload**: `Maintainic\` maps to `app/`. Place new classes there and wire them from `Bootstrap::__construct()`.
- **Read options only through `Option::get($key)`** (`app/Setup/Option.php`) — never call `Manager` or the WP options API directly outside that facade. The Optiz instance ID is `'maintainic'`; the option key is `'maintainic_options'`.
- **`declare(strict_types=1);`** is required in every PHP class file.
- **No build step for CSS/JS** — the maintenance template is plain PHP with inline `<style>`.
- **PHP style is enforced by `.phpcs.xml.dist`** (WordPress Coding Standards plus project sniffs); `composer format` autofixes it.

## Gotchas

- `build/`, `deploy/`, and `vendor/` are generated and gitignored. `pnpm run predeploy` deletes and recreates them; `deploy/` holds the release zip.
- There is no automated test suite; verify changes in a WordPress 6.6+ install.
- Version strings live in `package.json`; `pnpm run version` syncs them into `maintainic.php` and `readme.txt` via `easy-replace.json`.

## Quality Gate

Run before declaring any task complete. All must exit 0:

```bash
composer format
composer validate
composer lint
pnpm exec flatlog validate --file readme.txt
```
