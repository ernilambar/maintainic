# Contributing to Maintainic

Thanks for contributing. This guide covers setup, checks, and releasing.

## Setup

Requires PHP 8.0+, Composer, and Node.js 22+ with pnpm 12+. A WordPress 6.6+ install is useful for manual testing.

```bash
composer install
pnpm install
```

## Checks

Run before opening a PR:

```bash
composer lint                                  # parallel-lint + PHPCS
pnpm exec flatlog validate --file readme.txt   # changelog structure
```

Fix auto-fixable PHP issues with `composer format`. CI runs both checks in `code-quality.yml`.

## Coding standards

Follow the WordPress Coding Standards (`.phpcs.xml.dist`).

- Start every PHP class file with `declare(strict_types=1);`.
- Use short arrays (`[]`), tabs for indentation, and alphabetically sorted, ungrouped `use` statements.
- Prefix all user-facing strings with the `maintainic` text domain.
- Read options only through `Maintainic\Setup\Option::get()`.

New classes go in `app/` under the `Maintainic\` PSR-4 namespace and are wired from `Maintainic\Core\Bootstrap`.

## Commits and pull requests

- Use a concise imperative subject with a capital letter (`Add settings panel`); no `feat:`-style prefixes.
- Keep each PR focused, describe the change and testing, and link the issue when one exists.

## Changelog

The changelog lives under `== Changelog ==` in `readme.txt` and is managed by [flatlog](https://github.com/ernilambar/flatlog), configured in `.flatlogrc.json`. Do not hand-edit the section.

Format: `= X.Y.Z - YYYY-MM-DD =` headers, `* ` bullets prefixed `Added:`, `Changed:`, or `Fixed:`, grouped in that order. Only the oldest release may use `* Initial release`.

```bash
pnpm exec flatlog bullet --file readme.txt "Added: New setting"
pnpm exec flatlog release X.Y.Z --file readme.txt   # sets today's date
pnpm exec flatlog validate --file readme.txt
```

`bullet` creates an unreleased block if none exists; `release` promotes it. CI rejects an invalid changelog.

## Releasing

1. Update `version` in `package.json`.
2. Run `pnpm run version` to sync it into `maintainic.php` and `readme.txt`.
3. Promote the changelog entry with `flatlog release X.Y.Z`.
4. Commit, tag, and push:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

The `Release` workflow builds the zip with `pnpm run deploy` and publishes a GitHub release whose notes come from `flatlog get-release-notes`, followed by a Full Changelog link.

## Translations

```bash
composer pot   # regenerate languages/maintainic.pot
composer po    # update .po files
composer mo    # compile .mo files
```

## Bugs

Open an issue with reproduction steps, expected vs. actual behavior, and WordPress/PHP versions. Report security issues privately.
