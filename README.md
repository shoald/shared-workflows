# shared-workflows

Reusable GitHub Actions workflows. Callers reference `@main`, so a change here reaches every repo on its next run.

## Workflows

- `checks.yml`: Checks that every repo runs, whatever its language. It runs typos and zizmor, and on PRs it checks that the title follows the commit format.

## Usage

Add this file to a repo as `.github/workflows/checks.yml`:

```yaml
name: checks

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  shared:
    # @main on purpose: changes in shared-workflows should reach every repo at once.
    uses: shoald/shared-workflows/.github/workflows/checks.yml@main # zizmor: ignore[unpinned-uses]
```

zizmor flags references that aren't pinned to a SHA. The comment at the end of the `uses` line tells it that `@main` is on purpose here.

## Contributing

A change here runs in every repo at once. Open a PR, and merge it only after the checks pass.

Decisions about this repo are recorded in [docs/adr](docs/adr).
