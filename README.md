# Groceries Tracker Workspace

This repository is set up with lightweight automation so routine checks run without manual prompts.

## Workspace Plugins

VS Code recommendations are defined in `.vscode/extensions.json`:

- `github.vscode-github-actions`
- `vscjava.vscode-maven`
- `redhat.java`

Workspace save-time behavior is configured in `.vscode/settings.json`:

- format on save
- organize imports on save
- trim trailing whitespace and enforce final newline

## Automations

- CI workflow: `.github/workflows/automation.yml`
	- Runs on push and pull requests to `main` and `master`.
	- Executes `mvn -B verify` when `pom.xml` exists.
- Dependabot: `.github/dependabot.yml`
	- Creates weekly update PRs for GitHub Actions and Maven dependencies.
- PR automation: `.github/workflows/pr-automation.yml`
	- Applies labels based on changed files using `.github/labeler.yml`.
	- Auto-assigns PRs/reviewers using `.github/auto_assign.yml`.
- Local pre-commit hook: `.githooks/pre-commit`
	- Executes `mvn -B test` before each commit when `pom.xml` exists.
	- Hook path is configured to `.githooks` for this local clone.

## Notes

- Current repository state has no `pom.xml`, so Maven automation safely skips until the project is scaffolded.
