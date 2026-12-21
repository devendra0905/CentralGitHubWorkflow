# CentralGitHubWorkflow

Central repository hosting reusable **GitHub Actions** workflows used across all repositories under `devendra0905`.

## Available Workflows

### `central-gh-pages.yaml`
Automatically copies `releasenotes.md` from the caller repository as `README.md` and deploys it to the `gh-pages` branch (so GitHub Pages and the `gh-pages` branch preview always show the latest release notes).

- **Workflow path:** `.github/workflows/central-gh-pages.yaml`
- **Trigger:** `workflow_call`
- **Branch ref:** `@master`

## How to Use in a Repository
Add `.github/workflows/central-pages.yaml` to the target repository's default branch (`master` or `main`):

```yaml
name: Deploy Pages

on:
  push:
    branches:
      - master   # change to 'main' if that is the default branch

permissions:
  contents: write

jobs:
  call-gh-pages:
    uses: devendra0905/CentralGitHubWorkflow/.github/workflows/central-gh-pages.yaml@master
    with:
      publish_dir: '.'
