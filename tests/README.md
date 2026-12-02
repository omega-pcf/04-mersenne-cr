# Tests

The verification entrypoint is `pnpm run verify`: the Python suite
(`uv run pytest tests/ -q -m 'not slow'`), Lean 4 `lake build`, and
`tsc --noEmit`.

The Python suite is new with `test_csl_schema.py`, which pins the CSL-JSON
severity policy by running `scripts/tasks/csl-validate.ts` against fixtures.
It follows the family form used by `05-kk-golden-throat`:
`[dependency-groups] dev = ["pytest>=8.0"]` plus
`[tool.pytest.ini_options] testpaths = ["tests"]` in `pyproject.toml`.