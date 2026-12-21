# CIT-001 — Registry verification of the 21 records: the propagation wave's live pass and its 9 findings

| Field | Value |
|---|---|
| **id** | `CIT-001` |
| **title** | Registry verification of the 21 records: the propagation wave's live pass and its 9 findings |
| **status** | applied |
| **date** | 2026-12-20 |
| **version** | 1.0 |
| **repository** | `04-mersenne-cr` at the wave head of `wave/q7-propagation` |

**Scope.** The findings of ONE live pass of
`scripts/tasks/verify-citations.ts --live` over all 21 records of
`citation.csl.json`, run by the propagation wave that carries the
verification process from `08-sp-clock` to this repository. The report
itemises every row the pass made a FINDING (7 `MISMATCH`, 2
`NO-DOI-CANDIDATE`) with the register's own values quoted, so that the
stamped clauses of those rows read `discrepancy reported (CIT-001)`. No
record field was edited by this wave: the only change to
`citation.csl.json` is the embedded clause. The 12 rows that came back
`NO-DOI-NEGATIVE` are counted, not itemised; they carry
`no DOI record (negative title search)` and need no report id.

## Method

- Resolve: a `10.5281`/`10.48550` DOI at DataCite, every other `10.x` DOI
  at Crossref, a record with no DOI to the negative title search (both
  routes are the script's own; one request per 1.1 s, one retry, a 900 s
  runtime budget, every record answered — 0 blocked, 0 retries exhausted).
- Compare field by field: `title`, `author` family sequence, `issued`
  year, `container-title`, `volume`/`issue`/`page`, `type` through the
  closed Crossref→CSL map; case and punctuation are representation.
- The `donsetch search` second path over the no-DOI rows was NOT run by
  this wave (the tool is not available in this session); the two in-script
  routes are quoted below for those rows and the second path stays open as
  an open item, without affecting any clause.

## Counts

| Quantity | Value |
|---|---|
| records verified | 21 of 21 |
| records with a DOI | 9 |
| `MISMATCH` (finding) | **7** |
| `NO-DOI-CANDIDATE` (finding) | **2** |
| `NO-DOI-NEGATIVE` (no finding) | 12 |
| `BLOCKED` / `UNRESOLVED` | 0 / 0 |
| records edited by this wave | 0 — report, never fix |

## The 9 findings, with the register's own values

| key | field | record | registry |
|---|---|---|---|
| `boyer-1951` | page | `223--226` | `223-226` (10.1080/00029890.1951.11999664) |
| `acevedo-2020` | title | `A complete classification of the Mersenne's primes and its implications for computing` | `A complete classification of de mersenne´s primes and its iomplications for computing` (wording differs); page `111--119` vs `111-119` (10.33571/rpolitec.v16n32a10) |
| `acevedo-2021` | author | `acevedo agudelo` | `agudelo` (names differ); page `127--161` vs `127-161` (10.17654/nt052010127) |
| `connes-consani-site` | page | `971--975` | `971-975` (10.1016/j.crma.2014.07.009) |
| `lehmer` | container-title | `Annals of Mathematics (2)` | `The Annals of Mathematics` (different venue) (10.2307/1968235) |
| `schneider` | title / container-title / page | `Transzendenzuntersuchungen periodischer Funktionen. I`; `Journal für die reine und angewandte Mathematik`; `65--69` | `Transzendenzuntersuchungen periodischer Funktionen II. Transzendenzeigenschaften elliptischer Funktionen.` (one title contains the other); `crll`; `70-74` (10.1515/crll.1935.172.70) |
| `santos-vitruvio` | author / issued | `dos santos`; `2019` | `santos` (names differ); `2020` (published-online/issued/created) — no registry year equals the record (10.14195/1984-249X_28_4) |
| `godel-1931` | DOI | (absent) | candidate Crossref `10.1007/bf01700692` — title+year match a registry record; reported, never auto-added |
| `mathlib` | DOI | (absent) | candidate Crossref `10.1145/3372885.3373824` — title+year match a registry record; reported, never auto-added |

The rows are classified as the pass classified them. Read against the
process's definition of a material difference (title wording, an author
that is not there, a year no register date equals, a different venue, an
unresolvable DOI), two of the seven `MISMATCH` rows are pagination
rendering only (`boyer-1951` and `connes-consani-site`: the record keeps
the LaTeX en-dash range `223--226`, the register prints `223-226`) and
are listed here because the pass made them findings; the other five carry
a field the process names — `acevedo-2020` (title wording),
`acevedo-2021` (author names), `lehmer` (venue),
`schneider` (a different article behind the same DOI, plus the venue
abbreviation and the page range) and `santos-vitruvio` (author name and
the 2019/2020 year). None of them is repaired here: the record stays
exactly as cited, and the fix — if the author rules on one — is a
separate, explicit act.

## The 12 no-DOI rows (counted)

`dirichlet`, `gelfond`, `gimps`, `grisales`, `kline-1972`,
`karatarakis-wiedijk`, `manin-1995`, `tarski-1948`,
`tits-1957`, `foucault-1966`, `weil-1940`, `weil-1948` — negative at
Crossref and at DataCite by title (top hits rejected on title/year, each
rejection quoted in the pass's own table), clause
`no DOI record (negative title search)`.

## Disposition

- The 9 findings are stamped `Registry check: <Authority>, 2026-12-20;
  discrepancy reported (CIT-001).` and the 12 negative rows
  `… no DOI record (negative title search).`; `pnpm run csl:verify`
  re-checks the clauses offline.
- Open: the `donsetch search` second path over the 12 no-DOI rows; the
  author's ruling on `schneider` (a DOI pointing at a different article),
  `santos-vitruvio` (the 2019/2020 year) and the two DOI candidates
  (`godel-1931`, `mathlib`).

---

## Related documents

- `docs/citations.md` §4 step 1 — the process this pass executes, named
  family-wide.
- `08-sp-clock` `docs/reports/20261220_CIT-002_61_record_registry_verification.md`
  — the first application of the process.


---

## Addendum (2026-12-21) — MATERIAL fixes applied

Applied on branch `wave/cit-material` under the operator's ruling on the
triage `CIT_TRIAGE_20261221`: every MATERIAL row of that triage is applied,
the `type` rows included at the triage's medium confidence, one rejection
noted below. The rows of this report stay untouched as the snapshot of the
pass; this section records the settlement.

| key | field | before | after | authority |
|---|---|---|---|---|
| `schneider` | DOI | `10.1515/crll.1935.172.70` | `10.1515/crll.1935.172.65` | Crossref, 2026-12-21 (Part I, pp 65-69 — the article the record cites by title and pages) |
| `santos-vitruvio` | issued | `2019` | `2020` | Crossref 10.14195/1984-249X_28_4 |

Both records keep their `Registry check: Crossref, …; discrepancy reported
(CIT-001).` clause: it still names the owning register and the report that
itemised the finding.

Derived artifacts were regenerated with `pnpm run metadata`
(`src/bibliography.bib` and `CITATION.cff` follow the records; `.zenodo.json`
moves only in the reference and related-identifier lines these records drive
and is byte-identical across regeneration runs). Gates after the edit:
`csl:check`, `csl:verify`, `selfcitations:check`, `preprint-notes:check`
(where the repository carries it), `type-check`, `test:build` and the full
`validate`. Nothing was pushed; the work is a local `--no-ff` merge of
`wave/cit-material`.
