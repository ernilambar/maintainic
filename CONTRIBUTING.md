# Contributing to Maintainic

Thanks for taking the time to contribute. This document covers local setup, coding standards, and the release process.

## Requirements

- PHP 8.0 or newer
- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) with [pnpm](https://pnpm.io/)
- A WordPress 6.6+ installation for manual testing

## Getting started

1. Fork and clone the repository.
2. Install dependencies:

   ```bash
   composer install
   pnpm install
   ```

3. Make your changes, then run the checks:

   ```bash
   composer lint
   ```

## Project structure

- `app/` - PHP classes, autoloaded via PSR-4 (`Maintainic\` namespace)
- `templates/` - maintenance page template
- `languages/` - translation files
- `maintainic.php` - plugin bootstrap

New classes go in `app/` and are wired up from `Maintainic\Core\Bootstrap`.

## Coding standards

The project follows the WordPress Coding Standards, enforced by PHPCS (see `.phpcs.xml.dist`).

- Every PHP class file starts with `declare(strict_types=1);`.
- Use short array syntax (`[]`, never `array()`).
- Keep `use` statements alphabetically sorted, one per import, with no grouped or fully-qualified imports.
- Use tabs for indentation in PHP.
- All user-facing strings must use the `maintainic` text domain.
- Read plugin options through `Maintainic\Setup\Option::get()`; never call the WordPress options API or `Manager` directly outside that facade.

Fix auto-fixable issues with:

```bash
composer format
```

## Commit messages

- Start with a capitalized imperative verb, e.g. `Add settings panel` or `Fix login validation`.
- Do not use conventional-commit prefixes such as `feat:` or `fix:`.
- Keep the subject line concise; explain the "why" in the body if needed.

## Pull requests

- Keep each pull request focused on a single change.
- Make sure `composer lint` passes before opening the PR.
- Describe what changed and how you tested it.
- Link the related issue when one exists.

## Translations

```bash
composer pot   # regenerate languages/maintainic.pot
composer po    # update existing .po files
composer mo    # compile .mo files
```

## Building and releasing

Build a distributable zip locally with:

```bash
pnpm run deploy
```

This runs `predeploy` (cleans `build/`, `deploy/`, and `vendor/`, then installs production dependencies) before packaging with [packtor](https://www.npmjs.com/package/packtor). The zip is written to `deploy/`.

To cut a release:

1. Bump the version in `package.json`.
2. Run `pnpm run version` to sync the version into `maintainic.php` and `readme.txt`.
3. Add a `= X.Y.Z - DD Mon YYYY =` section under `== Changelog ==` in `readme.txt`.
4. Commit the changes, then tag and push:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

The `Release` GitHub Actions workflow builds the zip and publishes a GitHub release. Release notes are taken from the matching changelog section in `readme.txt`, followed by a Full Changelog compare link.

## Reporting bugs

Open an issue with steps to reproduce, expected vs. actual behavior, and your WordPress/PHP versions. For security vulnerabilities, please report them privately instead of opening a public issue.
