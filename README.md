# CentralGitHubWorkflow

Central repository hosting reusable GitHub Actions workflows and administrative automation for CI/CD, security checks, deployments, and repository lifecycle management across `devendra0905`.

## Overview

Instead of duplicating workflow logic in every repository, this repo acts as a single source of truth for CI/CD, security, documentation deployment, and repository lifecycle management.

## Workflows

### Reusable Workflows (`workflow_call`)
- `central-gh-pages.yaml` — Builds and deploys `releasenotes.md` to GitHub Pages (`gh-pages`).
- `central-lint.yaml` — Runs standardized linting checks across caller repositories.
- `central-security-scan.yaml` — Runs standardized security scanning across caller repositories.

### Administrative Workflows (`workflow_dispatch`)
- `create-repository.yaml` — Creates a new standardized repository with `master`, `release`, and `gh-pages` branches, caller workflows, and GitHub Pages enabled.
- `archive-unarchive-repository.yaml` — Archives or unarchives target repositories.
- `delete-repository.yaml` — Deletes target repositories with safety checks.

## Highlights

- Consistent CI/CD and quality standards across all connected repositories
- Centralized maintenance — update once here to reflect across caller repos
- Automated dependency updates via `.github/dependabot.yaml` (scoped exclusively to this repo)

---

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
