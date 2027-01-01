# Agent instructions

Rules for AI coding agents working in this repository. [CONTRIBUTING.md](CONTRIBUTING.md) is the
source of truth; read it for details and for anything not covered here.

## Project

mkdocs-source-links is a MkDocs plugin that rewrites `[text](../path)` inline links and
`[ref]: ../path` definitions to forge view URLs during `on_page_markdown`. It supports Python 3.11+
and keeps runtime dependencies minimal (MkDocs only); everything is pinned in `uv.lock`.

## Layout

- `src/mkdocs_source_links/`: the plugin package. `plugin.py` is the MkDocs entry point,
  `rewrite.py` rewrites links, `urls.py` and `anchors.py` build forge URLs, and `branch.py` and
  `ref.py` resolve the git ref. Modules prefixed with `_` are private helpers.
- `tests/`: the pytest suite.
- `scripts/release.py`: release helper behind `make release-prep` and `make release-tag`
  (maintainers only).
- `docs/` and `mkdocs.yml`: the documentation site.
- `.github/scripts/`: shell scripts used by CI.
- `.agents/skills/`: workflow skills in SKILL.md format (`commit-and-pr-workflow`,
  `github-issue-workflow`). `.claude/skills/` symlinks to them.

## Commands

- `make install`: install Python 3.11 with uv, sync all dependency groups, install pre-commit hooks.
- `make ci`: the full pre-PR suite; run it before opening a PR. It runs:
  - `make sync`: `uv sync --all-groups`
  - `make lint`: every pre-commit hook on all files (auto-fixes where supported)
  - `make audit`: pip-audit dependency vulnerability scan
  - `make test`: pytest with branch coverage
  - `make docs`: `mkdocs build --strict`

`make lint` needs [ShellCheck](https://www.shellcheck.net) installed locally.

## Rules

- Never commit to `main` (the `no-commit-to-branch` hook blocks it). Work on a branch with a
  conventional prefix: `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`.
- Write conventional commit messages and PR titles (`fix: ...`, `feat: ...`). PRs target `main`.
- Sign off every commit for the DCO with `git commit -s`; the DCO workflow rejects PR commits
  without a matching `Signed-off-by` trailer. `main` also requires signed commits.
- Keep 100% branch coverage over `src/` and `scripts/` (`fail_under = 100`), and add tests with
  every change.
- Add a hand-written entry under `## [Unreleased]` in `CHANGELOG.md` for user-visible changes.
- Public functions need NumPy-style docstrings; pydoclint checks them. Only tests and
  `_`-prefixed names may omit docstrings.
- Python must pass ruff (format and lint, including bandit and annotation rules), mypy, pylint,
  and pydoclint. Maximum line length is 100.
- Markdown must pass markdownlint (`.markdownlint.yaml`), TOML is formatted with taplo, and
  `.github/scripts/*.sh` must pass ShellCheck.
