# Branch Protection Baseline

This document defines the branch rules to apply to the public ImRabo repositories. It is a policy specification, not an active GitHub ruleset. The connected GitHub integration used for this change can read branch and ruleset state but does not expose the administrative write operation required to create or update rulesets. An organization/repository administrator must apply and verify these controls in GitHub.

## Scope verified on 2026-12-03

Apply the baseline to `main` in all 11 public repositories:

- `imrabo/app`
- `imrabo/cli`
- `imrabo/cli-py`
- `imrabo/ai-sdk`
- `imrabo/browser-extension`
- `imrabo/vs-code-extension`
- `imrabo/workspace`
- `imrabo/desktop`
- `imrabo/website`
- `imrabo/connectors`
- `imrabo/sub-agents`

The `imrabo/workspace` repository also has an existing `staging` branch; apply the same baseline to it. The `imrabo/desktop` repository does not currently have a `staging` branch, so this policy does not create one.

## Required rules

For each target branch:

1. Require pull requests before merging.
2. Require at least one approving review.
3. Dismiss stale approvals when new commits are pushed.
4. Require all review conversations to be resolved.
5. Block force pushes.
6. Block branch deletion.
7. Do not permit routine bypass by administrators or maintainers. If emergency bypass is retained, restrict it to a named, documented emergency role and review its use.

## Status checks

Require the repository's actual CI checks after identifying their exact GitHub check names. Do not guess check names or configure a non-existent check: that can block all merges. First run each repository's CI on a pull request, record the successful required check names, then add those checks as required rules.

## Application

In GitHub, open each repository's **Settings → Rules → Rulesets**, create a branch ruleset targeting the exact branch name, set enforcement to **Active**, and configure the rules above. Repeat for `workspace/staging`.

If organization-level rulesets are available to the administrator, a single organization ruleset can cover all 11 repositories' `main` branches, with a second targeted rule for `workspace/staging`. Confirm the repository selection and branch conditions before activation.

## Verification checklist

- [ ] Ruleset exists and is Active for each of the 11 `main` branches.
- [ ] `workspace/staging` is protected.
- [ ] A test pull request cannot merge without the required approval.
- [ ] Force-push and deletion restrictions are effective.
- [ ] Required CI checks match the actual checks emitted by each repository.
- [ ] Any bypass actors are explicitly justified and documented.

## State at audit time

The branch API reported `protected: false` for all 11 `main` branches. It also reported `protected: false` for `workspace/staging`. The rulesets API returned an empty collection for all 11 repositories. This change does not alter those settings.
