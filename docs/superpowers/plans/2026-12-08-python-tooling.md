# Python Tooling Modernization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace Poetry/Flake8/mypy tooling with uv/Ruff/ty while retaining Python 3.10 compatibility and the current package behavior.

**Architecture:** Move project metadata and development dependencies to standard `pyproject.toml` tables, use `uv.lock` and `uv_build`, and keep the existing flat `oeis` package. Configure Ruff and ty for Python 3.10, then route tox, pre-commit, GitHub Actions, and publishing through the new tools.

**Tech Stack:** uv, uv_build, Ruff, ty, pytest, tox-uv, pre-commit, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-08-python-tooling-design.md`

## Global Constraints

- Keep Python `>=3.10,<4`, test Python 3.10–3.15 in CI and tox, and retain pytest.
- Do not change runtime behavior, package APIs, release version, or the PyPI credential model.
- Keep the package's public API, algorithms, and top-level `oeis` layout unchanged.
- Keep non-overlapping developer tools and example dependencies unless migration reveals they are unused or incompatible.

## Review Focus

- **Python version compatibility:** keep Ruff and ty targets at 3.10; test the minimum py310 and newest py315 tox environments.
- **Flat-layout distribution contents:** build a wheel and verify `import oeis` from that wheel.
- **Lockfile reproducibility across environments:** run `uv lock --check` and make tox use the locked `dev` dependency group.
- **Preserved lint coverage and suppressions:** run Ruff and all pre-commit hooks against `oeis` and `tests`, including migrated noqa comments.
- **Publishing credential handling:** inspect the release workflow and validate YAML/action syntax; the secret must only enter through `UV_PUBLISH_TOKEN` and must not appear in command text or logs.

---

### Task 1: Migrate project metadata and lockfile

**Files:**
- Modify: `pyproject.toml`
- Delete: `poetry.lock`
- Create: `uv.lock`

**Interfaces:**
- Produces PEP 621 project metadata with `requires-python = ">=3.10,<4"`, a PEP 735 `dev` group, a uv lockfile, and a build configuration mapping the distribution `oeis-seq` to the existing top-level `oeis` package.
- Keeps version `0.1.9` and all current project metadata.

- [x] Convert Poetry-only metadata to `[project]`; configure `uv_build>=0.13.13,<0.14` with `module-name = "oeis"` and `module-root = ""`.
- [x] Use `uv add` to create the `dev` group, retain pytest and non-overlapping example/development dependencies, omit obsolete direct Black/Flake8/isort/mypy/pep8-naming packages from the converted metadata, and add `tox-uv` alongside tox.
- [x] Resolve a fresh `uv.lock` and remove `poetry.lock`.
- [x] Run `uv lock --check` and `uv sync --all-groups --locked`; both must complete successfully.
- [x] Run `uv build`, then run `uv run --isolated --no-project --with dist/*.whl python -c "import oeis"`; it must exit successfully.

### Task 2: Consolidate lint, formatting, and type checking

**Files:**
- Modify: `pyproject.toml`
- Modify: `.pre-commit-config.yaml`
- Modify: Python files containing `# flake8: noqa`
- Delete: `.flake8`

**Interfaces:**
- Consumes Task 1's `dev` dependency group.
- Produces Ruff lint/format/import-sort configuration targeting Python 3.10 and a ty configuration targeting Python 3.10.

- [x] Configure Ruff for the existing 88-character Black style and Python 3.10; map the current Flake8 plugin rule families to Ruff equivalents where available, select `ANN` to preserve mypy's missing-annotation checks, and retain supported ignores (`D100`, `E203`, `Q000`, `S311`, `COM812`).
- [x] Configure ty with `[tool.ty.environment] python-version = "3.10"`, fatal warnings, and error-level `redundant-cast` / `unused-ignore-comment` checks.
- [x] Remove obsolete Black, isort, and mypy configuration; replace their pre-commit hooks with Ruff lint/format hooks and a local ty hook that runs `uv run --locked --group dev ty check oeis tests`; retain Shed's refactor hook and unrelated hygiene/security hooks.
- [x] Change existing `# flake8: noqa` markers to Ruff suppression markers without changing test behavior.
- [x] Run `uv run --locked --group dev ruff check oeis tests`, `uv run --locked --group dev ruff format --check oeis tests`, `uv run --locked --group dev ty check oeis tests`, and `uv run --locked --group dev pre-commit run --all-files`; resolve only migration-related formatting or lint issues.

### Task 3: Move local and hosted workflows to uv

**Files:**
- Modify: `tox.ini`
- Modify: `.github/workflows/dev.yaml`
- Modify: `.github/workflows/coverage.yaml`
- Modify: `.github/workflows/publish.yaml`
- Modify: `.github/dependabot.yml`

**Interfaces:**
- Consumes Task 1's `uv.lock` and `dev` group, plus Task 2's Ruff and ty commands.
- Produces a tox matrix using `tox-uv`, uv-based CI/test/release workflows, and uv dependency update automation.

- [x] Configure tox to use `uv-venv-lock-runner` and install the locked `dev` dependency group; retain environments `py310`, `py311`, `py312`, and `py313`.
- [x] Replace Poetry setup in the development and coverage workflows with `astral-sh/setup-uv` pinned to `1db35dd8eee11c5894872e0b383ae6c406cf738d` (v10.4.0), uv `0.13.13`, and locked sync/run commands. Keep Ruff and ty checks in the development matrix; keep coverage's existing test-only purpose, Python matrix, and coverage outputs.
- [x] Replace Poetry build/publish commands with `uv build` and `uv publish`, passing the existing PyPI secret only as `UV_PUBLISH_TOKEN`.
- [x] Change Dependabot's Python package ecosystem from `pip` to `uv`, preserving its branch and schedule.
- [x] Run `uv run --locked --group dev tox -e py310,py311,py312,py313`; all four environments must pass. Run `uv run --locked --group dev pre-commit run check-yaml --all-files` and inspect the release workflow to confirm the token appears only as `UV_PUBLISH_TOKEN`, never in a command string.

### Task 4: Run end-to-end migration checks

**Files:**
- Verify: all files changed in Tasks 1–3

**Interfaces:**
- Consumes the completed uv/Ruff/ty toolchain and updated workflows.
- Produces evidence that the locked environment, package build, Python matrix, and existing tests still work.

- [x] Run `uv sync --all-groups --locked` and `uv lock --check`.
- [x] Run Ruff lint and format checks, `ty check oeis tests`, and `pre-commit run --all-files` through the locked `dev` group.
- [x] Run `uv run --locked --group dev pytest --cov=oeis --cov-branch --cov-report=xml -n auto` and the complete tox matrix; both must pass.
- [x] Run `uv build` and confirm the built artifact still imports as `oeis`.
- [x] Search tracked project configuration and workflows for stale Poetry, Flake8, Black, isort, and mypy commands/configuration; remaining mentions must be historical or explanatory only.

### Task 5: Extend the test matrix to Python 3.14 and 3.15

**Files:**
- Modify: `.github/workflows/dev.yaml`
- Modify: `tox.ini`
- Verify: `pyproject.toml` and `uv.lock`

**Interfaces:**
- Consumes the existing uv lock, tox-uv runner, and Python 3.10-targeted lint/type checks.
- Produces test coverage for Python 3.14 and 3.15 without changing the `>=3.10,<4` package requirement or the static-analysis targets.

- [x] Add Python `3.14` and `3.15` to the development workflow matrix and tox environments `py314` and `py315`; leave the coverage workflow on Python 3.10.
- [x] Run `uv lock --check`; it must remain current for the full Python range.
- [x] Run `uv run --locked --group dev tox -e py310,py311,py312,py313,py314,py315`; all six environments must pass.
- [x] Confirm Ruff and ty remain targeted at Python 3.10 and the package metadata still allows Python 3.14 and 3.15.

### Task 6: Close the reviewed ty generic-check gap

**Files:**
- Modify: `pyproject.toml`
- Verify: temporary ty diagnostic probe in the ignored SDD workspace

**Interfaces:**
- Consumes the approved ty configuration and Python 3.10 target.
- Produces an error for unparameterized generic annotations, preserving mypy's former `disallow_any_generics` intent.

- [x] Set `missing-type-argument = "error"` in `[tool.ty.rules]`.
- [x] Before and after the change, run ty on the temporary bare-generic probe and observe it change from clean to a `missing-type-argument` diagnostic; also confirm the mixed-equality probe is not diagnosed by ty.
- [x] Run `ty check oeis tests`, the full pre-commit suite, and the Python 3.10–3.15 tox matrix; all must pass.
- [x] Record the strict-equality limitation: ty 1.3.0 has no `strict-equality` rule, so no additional checker will be retained.
