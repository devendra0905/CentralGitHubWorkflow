# CentralGitHubWorkflow

## Release Notes

**Date** - **27 December 2026**

- Supports `master`/`release` branch selection, auto-generated IST date and time (`<branch>_stable_<YYYY-MM-DD>_<HH-MM>`), customizable tag message, and duplicate tag validation.
- Added administrative workflow (`.github/workflows/create-rollback-tag.yaml`) to create standardized rollback tags and optional GitHub Releases across any repository using `ADMIN_PAT`.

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
