# Tests

The verification entrypoint is `pnpm run verify`: the Python suite
(`uv run pytest tests/ -q -m 'not slow'`), Lean 4 `lake build`, and
`tsc --noEmit`.

The Python suite is new with `test_csl_schema.py`, which pins the CSL-JSON
severity policy by running `scripts/tasks/csl-validate.ts` against fixtures.
It follows the family form used by `05-kk-golden-throat`:
`[dependency-groups] dev = ["pytest>=8.0"]` plus
`[tool.pytest.ini_options] testpaths = ["tests"]` in `pyproject.toml`.

## Shared TypeScript harness

`pnpm run test:build` runs the TypeScript property tests that are not manuscript
claims. `scripts/tests/preprint-notes.test.ts` — a family-shared file, pinned in
`scripts/shared-files.json` — runs the release hook against synthetic fixtures:
the concept DOI decides whatever the key is called, the key list is the fallback
only when `package.json` has no `metadata.doi`, and a second pass is
byte-identical (`--check` then reports `up to date`).

That file is the **only** home of the preprint-notes contract. The pytest module
that used to mirror it (`tests/test_preprint_notes.py`, nine cases) was retired
once its assertions were shown to be a subset of the harness: with the guard
inverted, the TypeScript file fails, so nothing the pytest copy guaranteed is
lost by its absence from `tests/`.
