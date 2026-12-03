# Public Repository Security and Contribution Audit

**Audit date:** 2026-12-03  
**Organization:** `imrabo`  
**Scope:** All 11 public repositories visible in the connected GitHub organization  
**Delivery:** Audit report only; no application code, workflows, repository settings, or existing documentation were changed.

## Executive summary

The public repository baseline needs attention before ImRabo scales external contributions.

| Control | Result |
|---|---:|
| Public repositories inspected | 11 / 11 |
| `main` branch protected | 0 / 11 |
| Repository rulesets returned | 0 / 11 |
| Repositories with a root README | 11 / 11 |
| Repositories with a CI/workflow directory | 9 / 11 |
| Repositories with a detected recognized license | 3 / 11 |
| Repositories with a repository-level SECURITY.md | 0 / 11 |
| Repositories with a repository-level CONTRIBUTING.md | 0 / 11 |
| Repositories with a repository-level CODE_OF_CONDUCT.md | 0 / 11 |
| Repositories with repository-level Dependabot config | 0 / 11 |
| Repositories with a PR template | 0 / 11 |

**Highest-priority finding:** all 11 public `main` branches returned `protected: false`, and the rulesets API returned an empty list for each repository. This leaves the default branches without the branch protection/ruleset controls checked in this audit.

## Repository inventory

| Repository | Main branch protected | Rulesets | Workflow files | License metadata |
|---|---:|---:|---:|---|
| [app](https://github.com/imrabo/app) | No | 0 | 2 | Not detected; no LICENSE file |
| [cli](https://github.com/imrabo/cli) | No | 0 | 1 | ISC |
| [cli-py](https://github.com/imrabo/cli-py) | No | 0 | 2 | NOASSERTION; LICENSE file is empty |
| [ai-sdk](https://github.com/imrabo/ai-sdk) | No | 0 | 4 | MIT |
| [browser-extension](https://github.com/imrabo/browser-extension) | No | 0 | 1 | Not detected; no LICENSE file |
| [vs-code-extension](https://github.com/imrabo/vs-code-extension) | No | 0 | 0 | MIT |
| [workspace](https://github.com/imrabo/workspace) | No | 0 | 2 | Not detected; no LICENSE file |
| [desktop](https://github.com/imrabo/desktop) | No | 0 | 2 | Not detected; no LICENSE file |
| [website](https://github.com/imrabo/website) | No | 0 | 2 | Not detected; no LICENSE file |
| [connectors](https://github.com/imrabo/connectors) | No | 0 | 0 | Not detected; no LICENSE file |
| [sub-agents](https://github.com/imrabo/sub-agents) | No | 0 | 1 | Not detected; no LICENSE file |

A missing or unrecognized license is not proof of a licensing violation. It does mean the intended reuse and contribution rights should be clarified before advertising a repository as open source. Confirm ownership and third-party license obligations before selecting a license.

## Community health files

No repository-level copies of the following were found in the 11 public repositories:

- `SECURITY.md`
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `SUPPORT.md`
- `.github/dependabot.yml`
- `.github/ISSUE_TEMPLATE/config.yml`
- `.github/PULL_REQUEST_TEMPLATE.md`

The organization `imrabo/.github` repository was also inspected. Its tree contains `README,md`, `profile/README.md`, and the profile directory; it does not currently contain the standard organization-level community health files. Therefore there is no shared default for these policies in the inspected organization repository.

## CI and workflow coverage

Nine repositories contain workflow files. Two do not:

- `vs-code-extension`: no workflow files found.
- `connectors`: no workflow files found.

Repository-specific observations:

### app

- Flutter CI exists and runs analysis, tests and an Android debug build.
- The inspected CI workflow explicitly sets `contents: read`.
- Add PR-facing security and dependency checks and confirm Android release signing is isolated from ordinary CI.

### cli

- npm release workflow exists and uses a scoped `contents: read` permission.
- Publishing uses a long-lived `NPM_TOKEN` secret.
- Evaluate npm trusted publishing/OIDC and add PR validation, dependency review and a release environment.

### cli-py

- Test and release workflows exist.
- Release workflow uses `actions/checkout@v3`, `actions/setup-python@v4`, and a long-lived `PYPI_API_TOKEN`.
- Upgrade old action references, constrain publishing to a protected environment and evaluate PyPI trusted publishing.
- The public README contains a developer-specific Windows path under `C:\\Users\\iampr\\AppData\\Roaming\\...`. Replace it with a generic documented example; this is local-environment disclosure, not evidence of a credential leak.

### ai-sdk

- CI, docs, release and release-triggered PyPI workflows exist.
- There are two separate PyPI publishing paths: tag-triggered `release.yml` and release-published `upload-to-pypi-on-release.yml`. Review whether both are intentionally required; otherwise consolidate to avoid duplicate or competing publication paths.
- `release.yml` grants `contents: write` and `packages: write`, while the release workflow also uses a PyPI API token. Reduce permissions to the minimum required by each job and prefer trusted publishing where supported.
- Pin third-party actions to immutable commit SHAs as a supply-chain hardening measure.

### browser-extension

- Build workflow runs on pushes to `main`, but the inspected trigger does not include pull requests.
- Uses `npm install`; use the repository's lockfile and `npm ci` if a package-lock is committed.
- Add explicit least-privilege token permissions and PR build/test validation.

### vs-code-extension

- No GitHub Actions workflow files were found.
- Add a PR workflow for dependency installation, lint/type checks, tests and extension packaging, using the repository's actual package manager and scripts.

### workspace

- Production Pages deployment has explicit `contents: read`, `pages: write`, and `id-token: write` permissions, plus a production environment.
- This is a useful baseline. Verify environment protection and ensure staging/production deployments cannot overwrite one another.

### desktop

- CI explicitly sets `contents: read` and runs frontend and Rust checks.
- Windows release workflow grants `contents: write`, commits version metadata directly to `main`, and pushes to that branch.
- Move release metadata changes to a release branch or generated release process, and use a protected release environment with narrowly scoped permissions. Preserve the current release behaviour only after validating a safe replacement.
- Review the `workflow_run` release trigger and ensure no untrusted workflow artifacts or PR-controlled inputs can influence privileged release execution.

### website

- CI and GitHub Pages deployment workflows exist.
- The inspected deploy workflow does not declare a top-level `permissions` block. Set explicit minimal permissions, typically read-only contents plus Pages write and OIDC token permissions for the deployment job only.
- Keep public registry rendering allow-listed and continue excluding secret references, tokens and private runtime configuration.

### connectors

- No workflow files were found.
- README describes useful manifest boundaries: untrusted declarative configuration, no executable scripts, safe credential handling and validation.
- Add PR validation for JSON schema, registry references, endpoint policy, duplicate IDs, dependency compatibility, secret patterns and documentation completeness.

### sub-agents

- Registry validation workflow runs on pull requests and pushes to main.
- Workflow declares `contents: read`.
- Extend validation with manifest size limits, URL/path checks, dependency resolution, policy regression tests and a security-focused fixture suite.

## Cross-repository priorities

### P0 — Address first

1. Protect `main` in all 11 public repositories with pull-request requirements, required checks, no force pushes and no branch deletion.
2. Decide and publish licensing for every public repository. Resolve the empty `cli-py/LICENSE`.
3. Add a shared organization-level security reporting policy and a consistent contributor entry point.
4. Add explicit least-privilege permissions to every workflow, especially release and deployment jobs.
5. Review release publishing credentials and move to OIDC/trusted publishing where the registry supports it.

### P1 — Next

1. Add Dependabot configuration for each repository's actual ecosystems.
2. Enable CodeQL or an appropriate language-specific SAST workflow where supported.
3. Add dependency review on pull requests.
4. Add PR templates, issue forms, CODEOWNERS and contribution guidance.
5. Add CI to `vs-code-extension` and `connectors`.
6. Pin third-party actions to full commit SHAs and configure automated update PRs.
7. Add SBOM generation and provenance attestations to release pipelines.

### P2 — Maturity

1. Add scheduled dependency and container scans where applicable.
2. Add release signing/checksum verification and documented incident response.
3. Add architecture, support, release and maintainer documentation.
4. Establish a recurring access, ruleset and vulnerability review cadence.

## Access and verification limitations

- The connected GitHub integration allowed repository trees, workflow files, branch metadata and ruleset reads.
- Branch metadata for each public `main` branch explicitly returned `protected: false`.
- The rulesets endpoint returned an empty array for each public repository.
- Secret scanning, push protection, Dependabot alert state, private vulnerability reporting, organization membership policy and environment protection settings were not fully observable through the available read surface. They are marked **not verified**, not disabled.
- No source-code SAST, DAST, dependency vulnerability scan, secret scan of Git history, or runtime penetration test was executed as part of this configuration audit.
- Workflow presence was assessed from repository trees and selected workflow files; workflow run health and all historical runs were not exhaustively evaluated.
- The audit reflects the repository state retrieved on 2026-12-03. Recheck before applying changes because repository settings and branches can change.

## Recommended next step

Approve a separate remediation pull request series, starting with branch protection and licensing decisions, then organization-wide community files, dependency/security workflows, and repository-specific CI/CD hardening. Do not silently change release or deployment semantics as part of a baseline cleanup.
