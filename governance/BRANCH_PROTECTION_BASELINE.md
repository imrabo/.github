# Branch Protection Baseline

This document defines the branch rules to apply to the public ImRabo repositories. It is a policy specification, not an active GitHub ruleset. The connected GitHub integration can read branch and ruleset state but does not expose the administrative write operation required to create or update rulesets. A GitHub organization or repository administrator must apply and verify these controls.

## Scope verified on 2026-12-03

Apply the baseline to `main` in all 11 public repositories: `app`, `cli`, `cli-py`, `ai-sdk`, `browser-extension`, `vs-code-extension`, `workspace`, `desktop`, `website`, `connectors`, and `sub-agents`.

The `workspace` repository also has an existing `staging` branch; protect it with the same baseline. The `desktop` repository does not currently have a `staging` branch, so this policy does not create one.

## Required rules

1. Require pull requests before merging.
2. Require at least one approving review.
3. Dismiss stale approvals when new commits are pushed.
4. Require all review conversations to be resolved.
5. Block force pushes.
6. Block branch deletion.
7. Do not permit routine administrator or maintainer bypass. If emergency bypass is retained, restrict it to a named, documented emergency role and review its use.

## Status checks

Require each repository's actual CI checks only after identifying their exact GitHub check names. Do not guess names or configure a non-existent check, which can block all merges. First run CI on a pull request, record successful check names, then add those checks as required rules.

## Application

In GitHub, open each repository's **Settings → Rules → Rulesets**, create a branch ruleset targeting the exact branch name, set enforcement to **Active**, and configure the rules above. Repeat for `workspace/staging`.

If organization-level rulesets are available to the administrator, one organization ruleset can cover all 11 `main` branches, with a second targeted rule for `workspace/staging`. Confirm repository selection and branch conditions before activation.

## Verification checklist

- [ ] Ruleset exists and is Active for each of the 11 `main` branches.
- [ ] `workspace/staging` is protected.
- [ ] A test pull request cannot merge without the required approval.
- [ ] Force-push and deletion restrictions are effective.
- [ ] Required CI checks match checks emitted by each repository.
- [ ] Any bypass actors are explicitly justified and documented.

## State at audit time

The branch API reported `protected: false` for all 11 `main` branches and for `workspace/staging`. The rulesets API returned an empty collection for all 11 repositories. This document does not alter those settings.
