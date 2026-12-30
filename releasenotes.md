# CentralGitHubWorkflow

## Release Notes

**Date** - **31 December 2026**

- Added manual AWS infrastructure control workflow (`.github/workflows/central-aws-infra-control.yaml` / `AWS Infrastructure Control`) triggered via `workflow_dispatch` to manage AWS EC2 and Auto Scaling Groups (ASG) directly from GitHub Actions with full audit logging (`github.actor`).
- Standardized parameters for safe operations: `TARGET_ID`, `TARGET_TYPE` (`ASG`, `EC2`, plus future-ready placeholders for `RDS`, `EKS_NODEGROUP`, `ECS_SERVICE`), `ACTION` (`STATUS`, `SCALE_ASG`, `START_EC2`, `STOP_EC2`), `SCALE_DIRECTION` (`NONE`, `SCALE_UP`, `SCALE_DOWN`), `DESIRED_CAPACITY`, `AWS_REGION` (`ap-southeast-2`, `ap-south-1`), `DRY_RUN` (default: `true`), and `PROTECTED_INSTANCE_ID`.
- Implemented directional ASG scaling validation against live `DesiredCapacity`, automatic post-scale `DescribeAutoScalingGroups` verification tables, and a protected instance guardrail to block accidental stops of critical/Jenkins EC2 hosts.
- Configured GitHub OIDC authentication (`aws-actions/configure-aws-credentials@v4`) with optional IAM key fallback.
- Enhanced `.github/workflows/delete-old-tags.yaml` (`Admin: Cleanup Old Rollback Tags`) with `set -euo pipefail` and explicit audit logs for protected oldest, protected latest, and deleted middle tags (verified on `TestRepo1` Run #2).

---
**Date** - **30 December 2026**

- Added centralized reusable Java Maven & Docker CI workflow (`.github/workflows/central-java-docker-ci.yaml`) triggered via `workflow_call` with configurable `java-version`, `image-name`, and `working-directory` inputs.
- Added safe project file validation (`pom.xml` and `Dockerfile`) to gracefully skip builds in non-Java repositories without failing PR checks.

---
**Date** - **27 December 2026**

- Supports `master`/`release` branch selection, auto-generated IST date and time (`<branch>_stable_<YYYY-MM-DD>_<HH-MM>`), customizable tag message, and duplicate tag validation.
- Added administrative workflow (`.github/workflows/create-rollback-tag.yaml`) to create standardized rollback tags and optional GitHub Releases across any repository using `ADMIN_PAT`.
- Added administrative workflow (`.github/workflows/delete-old-tags.yaml`) to clean up old rollback tags and optional GitHub Releases across any repository using `ADMIN_PAT`.
- Protects the oldest initial tags (default: `3`) and the latest tags (default: `7`), deleting only intermediate `*_stable_*` tags by branch (`master`, `release`, or `all`).

---
**Date** - **27 December 2026**

- Added central reusable ShellCheck lint workflow (`.github/workflows/central-shellcheck.yaml`) with configurable scan directory and severity inputs.
- Includes duplicate tag validation to prevent overwriting existing tags.
- Added administrative workflow (`.github/workflows/create-rollback-tag.yaml`) to create annotated rollback tags and optional GitHub Releases across any repository using `GH_PAT`.
- Supports `master`/`release` branch selection, semantic version input (with automatic `v` prefix), optional custom label, and auto-generated IST date (`<branch>_stable_[label_]<YYYY-MM-DD>_v<version>`).

---
**Date** - **24 December 2026**

- Upgraded `central-security-scan.yaml` to include Checkov (IaC), Semgrep (SAST), and Hadolint (Dockerfile) alongside Gitleaks and Trivy.
- Updated `create-repository.yaml` to generate `central-gh-pages.yaml` (`Deploy to gh-pages`) and standardized `mailto:` formatting.
- Updated `README.md` with the complete list of reusable and administrative workflows.

---
**Date** - **23 December 2026**

- Added multi-ecosystem `.github/dependabot.yaml` configuration for automated weekly dependency updates.
- Standardized repository documentation (`README.md`) and `About` metadata across central and template repositories.
- Enabled `protect-master` GitHub Ruleset for branch governance and mandatory status checks.
- Maintained centralized reusable CI/CD, security scanning, and `gh-pages` release notes workflows.

---
For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
