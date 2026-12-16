<!-- markdownlint-disable MD013 -->

# Contributing

Participants are expected to follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Issues

Security vulnerabilities are **not** tracked in public issues until addressed; see **[SECURITY.md](./SECURITY.md)**.

Use [GitHub Issues](https://github.com/garretpatten/system-scripts/issues) with the issue template. Include your OS and version, commands run, and relevant output or log lines (redact secrets and private paths).

## Pull requests

- Fork or branch from **`master`**, open a pull request, and keep each PR to a focused scope.
- **All commits must be signed** (see the repository's branch protection rules).
- Merging requires one approving review, including from a code owner (`.github/CODEOWNERS` → `@garretpatten`).
- **`backups/`** is a git submodule pointing at [backup-manager](https://github.com/garretpatten/backup-manager); make backup changes there and bump the submodule pin here by pull request.
- AI-generated contributions are acceptable provided they meet every other standard: signed commits, passing checks, no secrets, accurate documentation.

### Checks (from repo root)

```bash
npm ci

npx prettier --check .
npx markdownlint-cli "**/*.md" --ignore node_modules --ignore backups
shellcheck configuration/*.sh git-scripts/*.sh media-scripts/*.sh tmux/*.sh
yamllint .github .yamllint
actionlint
npm test
npm run typecheck
```

Lint and format checks in CI come from the **Quality Checks** reusable workflow; **Tests** CI runs `npm run test:coverage` and `npm run typecheck`. Clone with `--recurse-submodules` (or run `git submodule update --init --recursive`) so typecheck and tests can find `backups/`.

Documentation-only changes still need **`prettier`** and **`markdownlint`** on touched Markdown files.
