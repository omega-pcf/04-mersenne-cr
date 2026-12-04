# Title clause removed and abstract reworded (Lean certifies, the manuscript proves)

| Field | Value |
|---|---|
| **id** | `PEND-04` |
| **title** | Title clause removed and abstract reworded (Lean certifies, the manuscript proves) |
| **status** | applied |
| **date** | 2026-12-03 |
| **version** | 1.0 |

**Scope.** Repository `04-mersenne-cr`. This report records two operator
rulings of 2026-12-03 and their mechanical application: (i) the cover title
loses the verification clause it carried since the release, and every
surface that still repeated it is swept; (ii) the abstract stops saying
that the paper *formally verifies* its results in Lean 4 and says instead
that it *proves* them while the derivations are *certified* in Lean 4. It
touches `main.tex`, `src/document-body.tex`, `package.json`,
`CITATION.cff`, `.zenodo.json`, `README.md` and the derived build
artifacts, and nothing else — the body's own wording is inventoried here
but deliberately left for the author (§5).

---

## 1. Ruling 1 — the title carries no verification clause

The cover title no longer carries *"with derivations certified in Lean 4
and every numerical claim recomputed by a test"*. The clause is redundant
in a title: it states a guarantee the abstract and §7 already state, and
it made the title two clauses long. The guarantee itself is untouched — it
still stands in the abstract and in the body.

Applied in `main.tex` / `package.json` at `33b49dd`; `CITATION.cff` and
the `.zenodo.json` description already carried the bare title (they are
generated from `package.json`), so only the `README.md` heading was left
behind, and it was aligned on 2026-12-03.

### 1.1 Sweep

Literal searched across the whole repository — `Certified in Lean`,
`Recomputed by a Test`, `Derivations Certified`, case-insensitive,
`node_modules/` and the git object store excluded, `docs/reports/`
examined separately as history:

| Surface | Hits before | Hits after |
|---|---|---|
| `README.md` (H1) | 1 | 0 |
| `package.json` (description, abstract, zenodo description, keywords) | 0 | 0 |
| `CITATION.cff` / `.zenodo.json` / `citation.csl.json` | 0 | 0 |
| `main.tex`, `src/**/*.tex` (including chapter docstrings) | 0 | 0 |
| `docs/**` (excluding `docs/reports/`) | 0 | 0 |
| `scripts/**`, `tests/**`, `lean/**` (comments, manifests, schemas) | 0 | 0 |
| `CHANGELOG.md` | 0 | 0 |
| `docs/reports/` (history) | 0 | 0 |

**One site**, the `README.md` H1. No generated surface consumed it: no
script reads the README heading (`selfcitations` rewrites only its marked
regions, `counts` and `manifest` read `main.tex` and the tree), and the
heading is outside every `<!-- selfcite:begin … -->` region, so the fix is
a single hand edit that the pipeline preserves.

### 1.2 The heading

Before:

```markdown
# Simultaneous Identities of the Golden Ratio and Euler's Identity over the Known Mersenne Prime Exponents, with Derivations Certified in Lean 4 and Every Numerical Claim Recomputed by a Test
```

After (canonical title, as in `main.tex` and `package.json.description`):

```markdown
# Simultaneous Identities of the Golden Ratio and Euler's Identity over the Known Mersenne Prime Exponents
```

---

## 2. Ruling 2 — the manuscript proves, Lean certifies

The abstract said *"We prove and formally verify in Lean 4 that the golden
ratio φ=(1+√5)/2 satisfies simultaneously twelve identities…"*. By §6.2 of
the family doctrine the manuscript is what proves; Lean certifies the
derivations. Saying the paper "formally verifies" its own result conflates
the two acts and claims for Lean a proof it does not carry (the reduction
to the statement of each identity is prose, and two inputs are axioms).

Approved by the operator on 2026-12-03 and applied.

### 2.1 Before / after (`main.tex`, abstract)

Before:

> … not in any representation in isolation.  We prove and formally verify in
> Lean~4 that the golden ratio $\golden=(1+\sqrt5)/2$ satisfies simultaneously
> twelve identities, inclusions, and identifications across five canonical
> structures: …

After:

> … not in any representation in isolation.  We prove, and the derivations are
> certified in Lean~4, that the golden ratio $\golden=(1+\sqrt5)/2$ satisfies
> simultaneously twelve identities, inclusions, and identifications across five
> canonical structures: …

Plain-text form used on the metadata surfaces (same sentence, math in
Unicode):

> We prove, and the derivations are certified in Lean 4, that the golden ratio φ=(1+√5)/2 satisfies simultaneously twelve identities, …

Nothing else in the abstract moved: the twelve identities, the five
structures, the 52 exponents, the factor 3, the 44 GIMPS primalities and
the `0 sorry` statement are byte-identical.

### 2.2 Surfaces rewritten

| File | What changed | Source of truth |
|---|---|---|
| `main.tex` (abstract) | the sentence | hand |
| `src/document-body.tex` (abstract copy) | the sentence, identically | hand (unused by `main.tex`; kept in step) |
| `package.json` `metadata.abstract` | the sentence | hand — canonical metadata |
| `package.json` `metadata.zenodo_description` | the sentence | hand |
| `CITATION.cff` `abstract` | regenerated by `pnpm run build` from `metadata.abstract` | generated |
| `.zenodo.json` `description` | regenerated from `metadata.zenodo_description` | generated |
| `README.md` §Abstract | the sentence | hand |
| `build/document-v0.4.0.pdf`, `checksums.txt` | rebuilt | generated |

Keyword lines (`formal verification` among the printed keywords) are
phrases, not the clause, and were left alone.

### 2.3 Gate: the phrase is gone from published surfaces

```
$ grep -rIE 'formally verif' --exclude-dir=node_modules --exclude-dir=.lake --exclude-dir=.git .
./src/chapters/01-introduction.tex:351: All statements of this note are formally verified in
./src/chapters/08-closing-remark.tex:3: We have proved and formally verified a simultaneous identities
```

Zero hits in the abstract and in every metadata surface. The two remaining
hits are body sentences, left untouched by this ruling (§5).

---

## 3. Gates

| Gate | Result |
|---|---|
| `pnpm run validate` | exit 0 — `selfcitations:check`, `parity`, `counts:check`, `inventory:check`, `manifest:check`, `csl:check`, `test:build`, `verify:py`, `verify:lean` (18248 jobs, 0 `sorry`), `tsc --noEmit` |
| `pnpm run build` | exit 0 — 21 pages, deterministic `SOURCE_DATE_EPOCH=1773022139` |
| PDF diff | confined to the abstract sentence; the title block is word-identical to the pre-change render |

The PDF comparison was made against a rebuild of the same tree with
`main.tex` reverted to `HEAD`, so the two renders differ only in the
abstract. Downstream of the sentence the line-breaking moves
(`Gelfond–Schneider` hyphenates one word later; `2^p=M_p+1` tightens), the
TOC entry `φ^{−λ log}=1/2` extracts as `21` in one render and `12` in the
other (a stacked-fraction extraction artefact of `pdftotext -layout`, not
a change of content), and the printed `Last modified` line moves with the
content digest, as designed by `74f3301` — an edit to any source rewrites
that date.

---

## 4. Commits

- `docs(readme): align the title with the frontmatter`
- `docs(abstract): let Lean certify the derivations, not prove them`
- `docs(reports): record the title ruling`

---

## 5. Left to the author

Two body sentences still say the note *formally verifies* its statements.
They were out of the ruling's scope and are not edited here:

- `src/chapters/01-introduction.tex:351` — *"All statements of this note
  are formally verified in `golden_mersenne.lean`…"*
- `src/chapters/08-closing-remark.tex:3` — *"We have proved and formally
  verified a simultaneous identities theorem…"*

Under §6.2 the parallel reads *"all statements of this note are certified
in `golden_mersenne.lean`"* and *"we have proved, and the derivations are
certified in Lean 4, a simultaneous identities theorem…"*. Reported, not
applied.