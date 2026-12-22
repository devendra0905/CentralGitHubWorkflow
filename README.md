# CentralGitHubWorkflow

Central repository hosting reusable **GitHub Actions** workflows and administrative automation used across repositories under `devendra0905`.

## Overview

Instead of duplicating workflow logic in every repository, this repo acts as a single source of truth for CI/CD, security, documentation deployment, and repository lifecycle management.

- **Administrative Workflows (`workflow_dispatch`):** Run manually from this repo for tasks.
- **Reusable Workflows (`workflow_call`):** Called by target repositories to standardize deployments, linting, and security checks.

## Highlights

- Consistent CI/CD and quality standards across all connected repositories
- Centralized maintenance — update once here to reflect across caller repos
- Built-in audit logging and safety checks for administrative operations
