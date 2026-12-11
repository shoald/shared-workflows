# shared-workflows

Reusable GitHub Actions workflows. Callers reference `@main`, so a change here reaches every repo on its next run.

## Workflows

- `checks.yml`: Checks that every repo runs, whatever its language. It runs typos and zizmor.

## Usage

Add this file to a repo as `.github/workflows/checks.yml`:

```yaml
name: checks

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  checks:
    uses: shoald/shared-workflows/.github/workflows/checks.yml@main
```

## Contributing

A change here runs in every repo at once. Open a PR, and merge it only after the checks pass.

Decisions about this repo are recorded in [docs/adr](docs/adr).
