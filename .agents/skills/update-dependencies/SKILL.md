---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Python library managed with uv and published to PyPI.

## System tooling updates

Python has no LTS line. The library supports Python 3.12 and newer; do not raise `requires-python` for a
dependency update.

## Package updates

1. Run `uv lock --upgrade`. The ranges in `pyproject.toml` are minimums: raise one only when the code needs it.
2. Verify:

   ```bash
   uv sync --locked
   uv run ruff format --check .
   uv run ruff check .
   uv run mypy
   uv run pytest
   uv build
   uvx twine check --strict dist/*
   ```

## Landing

Pushing to `main` runs checks and publishes nothing. A routine update that passes every check can land on
`main`; anything else goes through a pull request. Never
create a release or tag: `publish.yml` uploads to PyPI.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- pytest warns that `asyncio_default_fixture_loop_scope` is not set (2026-12-28). It is harmless for now.
