# Contributing

See [AGENTS.md](AGENTS.md) for setup, commands, conventions, changelog workflow and the quality gate.

## Commits and pull requests

- Use a concise imperative subject with a capital letter (`Add settings panel`); no `feat:`-style prefixes.
- Keep each PR focused, describe the change and testing, and link the issue when one exists.
- CI (`.github/workflows/code-quality.yml`) runs `composer validate`, `composer lint`, and `pnpm exec flatlog validate --file readme.txt`; PRs must pass the quality gate in AGENTS.md.

## Releasing

1. Update `version` in `package.json`.
2. Run `pnpm run version` to sync it into `maintainic.php` and `readme.txt`.
3. Promote the changelog entry with `pnpm exec flatlog release X.Y.Z --file readme.txt` (add `--date YYYY-MM-DD` if needed).
4. Commit, tag, and push:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

The `Release` workflow builds the zip with `pnpm run deploy` and publishes a GitHub release whose notes come from `flatlog get-release-notes`, followed by a Full Changelog link.

## Bugs

Report bugs through the [issue tracker](https://github.com/ernilambar/maintainic/issues) with reproduction steps, expected vs. actual behavior, and WordPress/PHP versions. Report security issues privately.
