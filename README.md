# CentralGitHubWorkflow

Single source of truth hosting reusable GitHub Actions workflows, administrative automation, and AWS infrastructure day-2 operations for CI/CD, security checks, documentation deployments, and repository lifecycle management across `devendra0905` — eliminating duplicated workflow logic.

## Workflows

All centralized workflows live in [`.github/workflows/`](.github/workflows/) and are organized into two categories:

### Reusable Workflows (`workflow_call`)
Called automatically by connected repositories for:
- Standardized linting and code quality checks.
- Java Maven & Docker CI builds (`central-java-docker-ci.yaml`).
- Security and IaC scanning (`central-security-scan.yaml`).
- Automated branch syncing (`master` → `release`).
- Automated release notes publishing to GitHub Pages (`gh-pages`).

### Administrative & Ops Workflows (`workflow_dispatch`)
Run manually to manage repositories and AWS infrastructure across `devendra0905`:
- Creating new standardized repositories.
- Archiving and unarchiving repositories.
- Creating and cleaning up standardized rollback tags (`create-rollback-tag.yaml`, `delete-old-tags.yaml`).
- Deleting repositories with safety checks.
- **Admin: AWS Compute Control (`central-aws-compute-control.yaml`):** Parameterized day-2 operations for EC2 start/stop, ASG scaling (`SCALE_UP`/`SCALE_DOWN` validation), `DRY_RUN` previews, protected instance guardrails, OIDC auth, and future-ready hooks for RDS, EKS, and ECS.
- **Admin: AWS Non-Default VPC Cleanup (`central-aws-vpc-cleanup.yaml`):** Safe cleanup workflow for non-default VPCs and dependent network resources (NAT Gateways, IGWs, Subnets, custom Route Tables, custom Security Groups) with strict AWS Default VPC protection and `DRY_RUN` preview mode.

## Highlights

- Automated dependency updates via `.github/dependabot.yaml`.
- Consistent CI/CD and quality standards across all connected repositories.
- Centralized maintenance — update once here to reflect across caller repos.
- Self-contained AWS infrastructure control UI in GitHub Actions (independent of local Jenkins hosts).
- Repository's Own Pages (gh-pages.yaml): Calls central-gh-pages.yaml on main/master pushes to publish to GitHub Pages.

---
For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
