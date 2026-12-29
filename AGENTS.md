# indevolt-modbus

Typed Python library for Indevolt batteries over Modbus, published on PyPI and
used by the `homeassistant-indevolt-modbus` integration.

- `enums.py`, `registers.py` and `components.py` in `src/indevolt_modbus/` are
  generated. Edit `docs/registers.json`, run `uv run script/generate.py`, then
  format with Ruff.
- Do not guess missing vendor data. Leave a register catalog-only when the
  source does not specify its length or meaning, and record sources in
  `docs/sources.json`. `docs/modeling.md` explains the model choices.
- The caller owns the connection. Keep the library free of Home Assistant code
  and of transport creation.
- Verify with `uv sync --locked`, `uv run ruff format --check .`,
  `uv run ruff check .`, `uv run mypy` and `uv run pytest`.
- Creating a GitHub release publishes to PyPI. Do not create one unless asked;
  tags have no `v` prefix (`RELEASING.md`).

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.
