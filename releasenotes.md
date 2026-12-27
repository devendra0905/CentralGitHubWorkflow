# CentralGitHubWorkflow

## Release Notes

**Date** - **27 December 2026**

- Added central reusable ShellCheck lint workflow (`.github/workflows/central-shellcheck.yaml`) with configurable scan directory and severity inputs.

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
