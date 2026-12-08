# Python tooling refresh

## Intent

Modernize the development, test, build, and release tooling for `oeis-seq` while retaining Python 3.10 compatibility. The package's public API, algorithms, and top-level `oeis` layout stay unchanged.

## Goals and constraints

- Replace Poetry with uv for dependency management, environments, builds, and publishing.
- Replace Flake8, Black, and isort with Ruff's lint, format, and import-sorting commands. The repository has no current Pylint configuration.
- Replace mypy with ty.
- Keep Python `>=3.10,<4`, test Python 3.10–3.15 in CI and tox, and retain pytest.
- Keep non-overlapping developer tools and example dependencies unless migration reveals they are unused or incompatible; retain the existing Shed refactor hook.
- Do not change runtime behavior, package APIs, release version, or the PyPI credential model.

## Approaches

1. **Keep Poetry; replace only selected checkers.** Smallest tooling diff, but conflicts with the requested move to uv.
2. **Consolidate on uv, Ruff, and ty.** Replace Poetry's project metadata and lockfile, use Ruff for linting/formatting/import sorting, use ty for type checks, and update tox, pre-commit, CI, publishing, and dependency automation. This removes overlapping tools while preserving the existing test matrix. **Selected**, following the user's requested toolchain and the recommendation to consolidate the existing Black/isort checks into Ruff.
3. **Move to uv but keep Black and isort.** Less lint/format migration at first, but retains tools that Ruff can cover and leaves more duplicate configuration.

## Design

- Convert Poetry metadata to PEP 621 `[project]` metadata and put development dependencies in a PEP 735 `dev` group. Generate and commit `uv.lock`; remove `poetry.lock`.
- Use `uv_build` and explicitly map the existing flat-layout `oeis` package, without moving source files.
- Set Ruff's target to Python 3.10 and retain the current 88-character formatting width and relevant Flake8 rule coverage/ignores. Replace the direct Black/isort/Flake8 hooks and migrate `flake8: noqa` markers to Ruff equivalents; keep Shed's existing refactor hook.
- Configure ty for Python 3.10, replacing the existing mypy hook/configuration with a `ty check` run. Enable `missing-type-argument` to retain the former generic-annotation safeguard. Ty has no strict-equality rule; accept that specific limitation rather than retain a second type checker.
- Keep tox's Python 3.10–3.15 matrix, backed by `tox-uv` and the locked `dev` dependency group. Keep the existing non-Python pre-commit hooks.
- Update the development workflow to install/sync with uv and run Ruff, ty, and pytest; update coverage to sync with uv while retaining its test/coverage purpose. Update release publishing to use `uv build` and `uv publish`, passing the existing PyPI token through `UV_PUBLISH_TOKEN`.
- Update dependency automation to track the uv project/lockfile.

## Validation

Validate the generated lockfile, Ruff lint and format checks, ty checks, pytest with the existing coverage/parallel options, the Python 3.10–3.15 tox matrix, and `uv build`. Confirm the built distribution contains the existing `oeis` package and that Python 3.10 remains the declared minimum.

## Implementation calls left open

The implementer may tune Ruff's selected rules and ty's diagnostics to preserve the intent of the current checks, but should not weaken Python 3.10 compatibility or change runtime code to make the migration pass.
