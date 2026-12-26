# CentralGitHubWorkflow

Central repository hosting reusable GitHub Actions workflows and administrative automation for CI/CD, security checks, deployments, and repository lifecycle management across `devendra0905`.

## Overview

Instead of duplicating workflow logic in every repository, this repo acts as a single source of truth for CI/CD, security, documentation deployment, and repository lifecycle management.

## Workflows

All centralized workflows live in [`.github/workflows/`](.github/workflows/) and are organized into two categories:

### Reusable Workflows (`workflow_call`)
Called automatically by connected repositories for:
- Standardized linting and code quality checks.
- Security and IaC scanning.
- Automated branch syncing (`master` → `release`).
- Automated release notes publishing to GitHub Pages (`gh-pages`).

### Administrative Workflows (`workflow_dispatch`)
Run manually to manage the repository lifecycle across `devendra0905`:
- Creating new standardized repositories.
- Archiving and unarchiving repositories.
- Deleting repositories with safety checks.

## Highlights

- Consistent CI/CD and quality standards across all connected repositories.
- Centralized maintenance — update once here to reflect across caller repos.
- Automated dependency updates via `.github/dependabot.yaml`.

---

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
