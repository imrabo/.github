# Contributing to ImRabo

## Before opening a change

- Check the repository README and existing issues or pull requests.
- For substantial changes, open an issue or discussion first to agree on scope.
- Keep changes focused; avoid unrelated formatting or generated-file churn.
- Never commit credentials, tokens, private keys, personal data, or production configuration.

## Development

- Follow the repository's existing language, formatting, and testing conventions.
- Add or update tests for behavior changes and bug fixes.
- Update documentation when commands, configuration, APIs, or user-visible behavior change.
- Run the relevant checks locally and report any checks you could not run.

## Linting, formatting, and commit hooks

Repositories with a `.pre-commit-config.yaml` use pre-commit to run repository-specific lint, formatting, and file-hygiene checks. Install pre-commit using your preferred Python environment manager, install the repository's normal development dependencies/toolchain, then run:

```sh
pre-commit install --hook-type pre-commit --hook-type commit-msg
pre-commit run --all-files
```

The commit-message hook enforces the Conventional Commits format:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Common types include `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, and `revert`. Use imperative, concise descriptions. Breaking changes should use `!` after the type/scope or a `BREAKING CHANGE:` footer.

Examples:

- `feat(desktop): add connector detail settings`
- `fix(cli): handle missing model configuration`
- `docs: clarify local development setup`

Do not bypass hooks with `SKIP` or `--no-verify` except for a documented emergency; explain any bypass in the pull request.

## Pull requests

- Use a descriptive Conventional Commit title and explain the problem, approach, and user impact.
- Link related issues.
- Include test evidence and note breaking changes, migrations, or operational implications.
- Keep each pull request reviewable and avoid bundling unrelated work.
- Do not merge your own pull request where repository rules require independent review.

## Review

Reviewers may request changes for correctness, security, compatibility, maintainability, tests, or documentation. Resolve review conversations before merging. All contributions are subject to the license and terms applicable to the target repository.
