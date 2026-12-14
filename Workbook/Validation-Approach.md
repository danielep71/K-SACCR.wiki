# ✅ Validation Approach

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Validated](https://img.shields.io/badge/Validated-Basel_CRE99_T01--T14-0969da?style=flat-square)
![CRR](https://img.shields.io/badge/CRR-production_reconciliation_%23667-2ea44f?style=flat-square)
![Evidence](https://img.shields.io/badge/Excel_evidence-manual%2C_exact_SHA-1f3a5f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [docs/EXCEL_EVIDENCE.md](https://github.com/danielep71/K-SACCR/blob/main/docs/EXCEL_EVIDENCE.md), [WORKBOOK_PROTECTION.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md), [TEST_CASES.md](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/TEST_CASES.md) and the [methodology › Assumptions and scope](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md#assumptions-and-scope) govern; where this page differs, the repository wins.

A green check mark can mean many different things. This page separates them:
which evidence exists, what each kind supports and does not, the policy
accepted for v1.0.0 and kept through v1.2.0, the validation evidence added from 1.3.0, how a run in Excel is recorded and validated against an
exact commit, and how to reconcile your own figures step by step.

---

## 🧭 Evidence classes and what each supports

| Evidence | What it supports | What it does **not** establish |
| --- | --- | --- |
| Static checks (`python tools/check.py`, CI job **Repository integrity**) | Source layout, VBA file integrity, jumps, conditional compilation, public API, test-case file format, the generated case and CSV modules, the evidence policy, changelog, whitespace; from 1.1.0 the CSV contract (`check_csv_contract`) and the template's protection against its matrix (`check_workbook_protection`); from 1.2.0 the Ribbon source and the `M_Ribbon` maps against their contract (`test_ribbon_contract.py`) and the Ribbon part of the template (`ribbon-template`) | That the VBA compiles, runs in Excel, or computes any SA-CCR number correctly |
| Compile and import in Excel | The recorded host accepts the code of that commit | Numerical correctness |
| `published` cases (T01–T14, CRE99) | The specific Basel quantities, within the tolerance of the printed rounding | All Basel rules; any CRR rule |
| `illustrative` cases (T15–T28 except the six that became `independent` in 1.3.0, four more, and from 1.0.2 the clearing, CCP and settled-to-market cases from `tests/derivations/`) | Regression: the behaviour does not change unnoticed | Validation of any kind |
| Invariants, aggregation and input-validation suites | Internal consistency, row-order independence, rejection of bad inputs | That the regulatory interpretation is right |
| CSV reader and import suites (`TEST_CsvReader`, `TEST_Import`, 1.1.0) | The VBA reader finds what the Python reference implementation finds; staged rows load, validate and commit as specified; committed rows run as the same rows typed by hand | That a bank's files are complete or correct, or any SA-CCR number |
| Workbook protection checks (14, `tools/Check-SACCR-Protection.ps1`, 1.1.0) | A production workbook built from the commit refuses edits to locked cells and still lets a user change the inputs and run every operation; from 1.2.0 it opens on Home, whose links work with macros disabled | Security: the protection has no password and is not a security boundary |
| Ribbon walk-through (9 steps, by hand, 1.2.0) | The K-SACCR tab of the certified development workbook: packaging, every command, Go to, the enabled states and labels, a VBA reset, Restore parameters, the CSV workflow from the tab, the buttons left and a saved file without `ksRibbonPointer` | Numerical correctness; it records what a person saw, not an automated result |
| FormulaTest | Excel's own formulas and the VBA functions agree on the inputs shown | Independent review of the rule itself |
| Reconciliation with a bank's figures | Where two implementations agree or differ, figure by figure | Independent validation of either (#100) |
| Independent implementation (from 1.3.0, [#100](https://github.com/danielep71/K-SACCR/issues/100)) | The CRR rules named by the outputs of eight synthetic cases (two on 250 business days of the TARGET calendar), of six catalogue values and of 14 FormulaTest checks, computed by the registered R package SACCR 3.4 (`IMPL-R-SACCR`) | Rules no output names (only exercised), Basel, clearing roles, MPOR floors and overrides, settled-to-market trades, commodity options |
| Production reconciliation (from 1.3.0, [#667](https://github.com/danielep71/K-SACCR/issues/667)) | The CRR rules a real bank portfolio exercises: every difference with the bank's production engine traced and explained | Rules the portfolio does not exercise; later changes, since it does not run again |
| `REGULATORY` run class | The calibration equals parameter set `CRE52-CRR-2026-10-09` | Valid inputs, regulatory approval or certification |

The repository's reference classes for expected values are:

| Class | Meaning | In v1.3.5 |
| --- | --- | --- |
| `published` | Printed in a registered source (CRE99 / BCBS 279 Annex 4a), checked against the text | T01–T14 |
| `independent` | Computed by an external implementation by another author, registered as a source with an ID starting `IMPL-`, from the same inputs (for example the R package SACCR of #352) | Since 1.3.0: the eight CRR cases `rsaccr-portfolio-*`, the catalogue values T15, T19, T21, T24, T25 and T28 and 14 of the 22 FormulaTest checks, from the R package SACCR (`IMPL-R-SACCR`, [#100](https://github.com/danielep71/K-SACCR/issues/100)). None in v1.2.0 and earlier |
| `illustrative` | Shows a format or a behaviour; not a validated figure | Every other expected value, including the clearing, CCP and settled-to-market values of 1.0.2, derived by the scripts in `tests/derivations/` |

From 1.0.2 **independent review is no longer required** anywhere: the project
has no separate reviewer: the code under test and its expected values come
from the same hand. A value derived within the project from a regulation stays
`illustrative`, however it was derived; an `independent` value can come only from an external
implementation registered as a source (#410). Acceptance criteria ask for
`published` values where a registered source prints them, and otherwise for
`illustrative` values from a derivation separate from the code under test.
Regression, boundary and rejection tests are evidence that the software
behaves as specified, not that a figure is correct.

### 🏦 Production reconciliation (from 1.3.0)

From 1.3.0, a comparison with a bank's production SA-CCR
engine on the bank's own portfolio counts as validation evidence for the rules
the portfolio exercises: the class `production-reconciliation` of
[TEST_CASES.md](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/TEST_CASES.md#production-reconciliation)
(#668). The data and the engine are confidential: the comparison is recorded in
an issue, with no name and no committed data, and every difference must be
traced and explained.

The first one, [#667](https://github.com/danielep71/K-SACCR/issues/667), covers the CRR at 30 June 2026:

- **Portfolio:** about 900 netting sets and about 4,300 trades (interest-rate,
  inflation and OIS swaps, caps and floors, bond options and futures, FX
  forwards, swaps and options, equity options).
- **Comparison:** netting set by netting set and trade by trade.
- **Result:** the day-count convention (business days of 252 a year at the
  bank, calendar days of 365 and 250 business days in K-SACCR) explains the
  differences in the add-ons; the remaining ones come from treatments of the
  comparison engine. No defect was found in K-SACCR.
- **Validated CRR rules:**
  - EAD and alpha, RC, multiplier, PFE;
  - supervisory duration, option delta and the lambda shift of interest-rate
    options;
  - maturity factors and MPOR;
  - interest-rate, FX and equity aggregation.
- **Not covered:**
  - the cap of margined netting sets;
  - credit, commodity and other risks;
  - CDO, basis, volatility and settled-to-market;
  - everything under Basel.

  The independent implementation below covers part of what it does not.

### 🔁 Independent implementation (from 1.3.0)

From 1.3.0, the R package SACCR 3.4 (CRAN, with Trading 3.2,
under R 4.3.3), an implementation of the CRR by another author, is registered
as the source `IMPL-R-SACCR` ([#100](https://github.com/danielep71/K-SACCR/issues/100), [#352](https://github.com/danielep71/K-SACCR/issues/352)).
Its values are `independent`.

- **Comparison:** a workbook run of a synthetic portfolio (seed 352: 40 netting
  sets, 10 margined, 384 trades in every asset class, CRR, EUR) against the
  package, netting set by netting set. 37 netting sets agree on every figure.
  The 13 differences, in 3 netting sets, come from the package: its commodity
  add-on keeps the absolute value of a running sum, so opposite commodity
  positions do not offset, and its multiplier uses min(V − C, V), so collateral
  posted by the bank does not raise it. No defect was found in K-SACCR.
- **Cases:** six agreeing netting sets, which together cover every asset class,
  interest-rate and equity options, and margined netting sets with threshold,
  MTA and NICA, are the `independent` cases `rsaccr-portfolio-*`; with two
  of them run on 250 business days of the TARGET calendar (#721), there are
  eight. On 2026-11-23 the comparison of the committed fixtures agreed on all
  99 values the package can compute: the catalogue values T15, T19, T21, T24,
  T25 and T28 and 14 of the 22 FormulaTest checks became `independent`
  ([Test Catalogue](Test-Catalogue)).
- **Validated CRR rules** (those their outputs name): EAD and alpha,
  unmargined and margined RC, multiplier, PFE and aggregate add-on, and the
  interest-rate, FX, credit, equity, commodity (positions of one sign in a
  hedging set) and other-risks add-ons. Credit, commodity and other risks are
  validated under CRR for the first time.
- **Exercised only:** supervisory duration, option delta, maturity factors,
  MPOR and the supervisory factors: the values depend on them, but no output
  names them.
- **Not covered:** the cap, the offset of opposite commodity positions, the
  climatic hedging set, clearing roles, MPOR floors and overrides,
  settled-to-market trades, commodity options and everything under Basel.

---

## 📜 Accepted policy (v1.0.0, kept through v1.2.0)

The policy ([#44](https://github.com/danielep71/K-SACCR/issues/44)):

- v1.2.0, like every release since v1.0.0, validates rules **only** with the
  `published` values of CRE99, checked against the registered text:
  **T01–T14**.
- There are no `independent` values; every other case stays `illustrative`
  and **never counts** as validation. That includes the client-clearing, CCP
  and settled-to-market rules added in 1.0.2: they are implemented and tested
  on illustrative values only.
- Because the published examples are Basel examples, they substantiate the
  Basel cases and the calculation paths they exercise, not the whole
  framework. **CRR rules are implemented and tested against illustrative
  values, but not numerically validated** in v1.2.0, and the release says so;
  CRR provisions were checked against the registered sources.
- v1.1.0 and v1.2.0 change no SA-CCR calculation. The CSV import and
  workbook protection of 1.1.0 are tested by `TEST_CsvReader`, `TEST_Import`,
  `TEST_MainState` and the 14 protection checks; the Ribbon tab and
  **Restore parameters** of 1.2.0 by `TEST_MainState`, the Ribbon contract
  gates and the Ribbon walk-through, and its zero-notional correction by
  `TEST_InputValidation`. They add no validated SA-CCR figure.
- A later release cross-checks results against a second source:
  [#100](https://github.com/danielep71/K-SACCR/issues/100)
  (milestone v1.3.0): delivered in 1.3.0, see the independent implementation
  above.
- From 1.3.0 the CRR rules exercised by the production reconciliation of
  #667 and those named by the outputs of the `independent` cases are
  validated as well; the rest of the policy is unchanged.

The completeness policy in TEST_CASES.md adds: a rule is validated for a
regime only when a `published` or `independent` case passes for it in that
regime, or, since 1.3.0, when a production reconciliation validates it; each implemented rule also needs a boundary case and each public
input domain an invalid case; every recorded regime difference has a case
that shows it.

---

## 🧾 The Excel evidence record

Static checks never stand in for Excel. A run in Excel is recorded in an
**evidence bundle** bound to one exact commit and checked offline by
`tools/check_excel_evidence.py`. Execution is **manual**: an operator runs
Excel interactively, with one command (from 1.1.0) or step by step; there is
no automated Excel job, and neither way changes macro security or Trust
Center settings.

### What a bundle binds

| Item | Bound to |
| --- | --- |
| Candidate | The full 40-character commit SHA; every log starts with `CANDIDATE=<sha>` |
| Sources | SHA-256 of every `.bas`, `.cls`, `.frm` (and `.frx`) under `src/` and `tests/` and of the template, **as stored in Git (LF)** — print them with `--inventory`, never with `Get-FileHash` |
| Policy | `.github/excel-evidence-policy.json` at that commit: the harness cases and assertions, every suite with its header, case count, check count per bitness, restoration field and first case |
| Environment | Excel version and build, Office bitness, Windows version, VBA runtime, the four references, macro policy and VBA-project access as found, `trust_changes: false` |
| Logs | SHA-256 of each cited log: one log per suite, each run **on its own**; the optional `Test_RunAll` summary must agree with them |

### One-command certification (from 1.1.0)

On a clean checkout of the candidate, `tools/Certify-SACCR.ps1` (or
`Certify-SACCR.cmd`, double-clicked) does the whole procedure
([#535](https://github.com/danielep71/K-SACCR/issues/535)):

1. takes the SHA from Git, refuses a working tree with changes, creates the
   bundle folder `saccr-evidence-SHORTSHA` next to the checkout and starts
   `session.log`;
2. records the environment as found and stops if *Trust access to the VBA
   project object model* is off; it never changes that or the macro setting;
3. builds a development workbook from the template and the source, opens it
   (the operator clicks **Enable Content** if asked) and compiles it;
4. runs `TEST_Suite.Certify`: the harness and every suite of the policy once
   each, on its own, then `Test_RunAll`, each into its own UTF-8 log whose
   first line is `CANDIDATE=` and the SHA;
5. closes the workbook without saving and runs
   `tools/Check-SACCR-Protection.ps1` (below);
6. writes `session.json` and runs `tools/write_excel_evidence.py`, which
   writes `host.json` from the logs and validates the bundle.

The exit code is 0 only when the bundle validates as `PASS` **and** the 14
protection checks pass. Keep a non-passing bundle as it is. See
[EXCEL_EVIDENCE.md › One-command certification](https://github.com/danielep71/K-SACCR/blob/main/docs/EXCEL_EVIDENCE.md#one-command-certification).

### Workbook protection checks (from 1.1.0)

[WORKBOOK_PROTECTION.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md#manual-checks)
lists 14 checks that act as a user does, since the suites act through the
macros, which protection does not restrict. From 1.2.0 check 2 also types
into Home, and check 14, with the macros disabled, checks that the workbook
opens on Home and that each of its links opens its sheet. `tools/Check-SACCR-Protection.ps1`
runs them on a **production** workbook built from the same checkout: checks
2, 3, 4, 6 and 14 with the macros disabled, checks 1 and 7 to 13 with the
macros enabled, through the silent entry points of `M_Main`, saving and
reopening where a check says so. It writes one line per check and a
`RESULT=` line to `protection-checks.txt` in the bundle. Two things stay for
a person: the confirmation dialog of **Commit import**, which the silent entry
point does not show, and the sheet-tab menu, whose effect, a protected
structure, the script tests. The script can also be run on its own.

### Ribbon walk-through (from 1.2.0)

Certification cannot press the controls of the K-SACCR tab or read its
labels. [RELEASING.md › Ribbon walk-through](https://github.com/danielep71/K-SACCR/blob/main/RELEASING.md#ribbon-walk-through)
therefore lists nine checks a person makes on the development workbook of
the bundle, in a visible Excel with macros enabled, recorded with the release
evidence: packaging (the workbook opens on Home, the tab shows its six
groups in 1.2.0, its nine groups from 1.3.5), every command, **Go to** (seven
sections from 1.3.5), the navigation bar toggle, the enabled states and labels, a VBA
reset, **Restore parameters**, the CSV workflow from the Ribbon, the
staging buttons left, and saving (the saved file holds no `ksRibbonPointer`).
For the branch of a pull request, `tools/Verify-SACCR-Branch.ps1` (or
`Verify-SACCR-Branch.cmd`) fetches and checks out the branch, runs
`Certify-SACCR.ps1` on it and prints a summary to report; checks made by
eye, such as the Ribbon's labels, stay with the operator.

### Procedure (summary)

The manual procedure remains the fallback when the script cannot be used.

1. Check out the exact commit; `git status` clean.
2. Create the bundle folder **outside** the checkout; start `session.log`
   (UTF-8) with the SHA and start time.
3. Record the environment **without changing it** (About Excel, winver,
   Trust Center settings).
4. Build a **development** workbook from that checkout (by hand, or with
   `Sync-SACCR-VBA.ps1 -Mode Development -IncludeSheets` only if VBA-project
   access was already on); compile.
5. For the harness and each suite in policy order: clear the Immediate
   window, run the entry point, copy the whole output into its own log
   (`harness.log`, `TEST_Formulas.log`, …) after a typed `CANDIDATE=` line.
   Keep a failing report as it is. Optionally run `Test_RunAll` last into
   `summary.log`. `TEST_Benchmark` is not a suite of the policy: its output
   is not part of the record. For a release candidate, also run the 14
   protection checks on a production workbook and note each outcome in
   `session.log`.
6. Note the harness `CLEANUP=` line and close the workbook.
7. Hash the logs; write `host.json` from the record template.
8. Validate:

```sh
python tools/check_excel_evidence.py --candidate-sha FULL_SHA \
  --evidence ../saccr-evidence-SHORTSHA/host.json \
  --output test-results/excel-evidence.json --summary test-results/excel-evidence.md
```

### Outcomes

| Outcome | Meaning |
| --- | --- |
| `PASS` | Complete, consistent record; every stage and the expected-error result passed |
| `IMPORT_FAILED` · `COMPILE_FAILED` | Import or compilation failed |
| `TEST_FAILED` | The harness or a suite reported a failure |
| `CLEANUP_FAILED` | Harness or operator cleanup failed |
| `EXECUTION_TIMEOUT` | A stage was abandoned as hung |
| `INCOMPLETE` | At least one stage did not run |
| `UNAVAILABLE` | No Excel run was attempted |
| `EVIDENCE_INVALID` | Missing, malformed, contradictory or stale-source record or logs |

A record can carry several outcomes. Exit code 0 is a consistent pass, 1 a
non-passing or invalid record, 2 a command or output error.

> ⚠️ **The ~200-line Immediate-window limit (manual procedure).** The VBE
> Immediate window keeps only about the last 200 lines, and outside
> `TEST_Suite.Certify` the suites print nowhere else. The one-command
> certification writes every log to a file, so the limit does not apply there. A run that
> prints more loses its first lines — the header and first `CASE` lines — and
> its log fails validation (`EVIDENCE_INVALID`). `TEST_InputValidation`
> prints 185 lines on a pass (183 in 1.1.0, 139 in 1.0.1), so a failing run
> with more than about 13 `FAILURE=` lines overflows. `TEST_MainState` and `TEST_Reconcile` run the
> workbook macros, whose run messages would overflow the window on their own;
> both set `M_Main.gQuietLog` for their run, as `Test_RunAll` does (#303).
> Before copying, check the first line in the
> window is the suite's header; if not, keep the partial copy, note the
> truncation in `session.log` and expect `EVIDENCE_INVALID`, never a pass.

### Limits of the record

Digests are identity controls, not proof of what a person did; the
`CANDIDATE=` line is typed by the operator, or written by `TEST_Suite.Certify`
from the SHA Git reports: either way it stops a log being cited for another
commit by mistake, not a deliberate forgery. A pass covers the recorded host
only, and validates SA-CCR numbers only as far as the cases do. The
`Test_RunAll` summary is an index checked against the suites' logs, never a
replacement. Keep logs free of credentials and client data.

A separate **source round trip** (`tools/Export-SACCR-VBA.ps1` and
`tools/compare_vba_export.py`, #34) checks that a built workbook holds
exactly the source of one commit.

---

## 📍 Where the evidence stands (release 1.3.5)

Release 1.3.5, tagged `v1.3.5` on 2026-12-08, records the Excel
certification of the tagged source in its release notes and tag message:
compile, the harness and the fourteen suites each run on its own, the
evidence validator and the 14 protection checks. The commit and the host are
given there; see the
[release](https://github.com/danielep71/K-SACCR/releases/tag/v1.3.5). The
latest full quick check of the release branch before it, a check and not a
certification, passed on 2026-12-06: compile, `Test_RunAll` 15 of 15 (615
cases, 2,779 checks), the sheet review of 30 sheets and the 14 protection
checks.

Release 1.2.0 was certified in Excel at
[`45909ab`](https://github.com/danielep71/K-SACCR/commit/45909ab5d0d132ca7652ed4f4552aa83c11ca94d),
the commit tagged `v1.2.0`, on Excel 16.0.20430.20180, 64-bit, Windows 11
Enterprise (build 26200) x64:
compile **PASS**; the harness and the nine suites **PASS**, each run on its
own and then in `Test_RunAll` (460 cases, 1,921 checks, 0 failures); the
evidence validator **PASS**; the 14 protection checks **14/14 PASS**, now
including the opening on Home and the Home links with macros disabled; the
Ribbon walk-through **9/9**; source round trips **PASS** with
`binding=VERIFIED` for the production workbook (31 components) and the
development workbook (44 components). No deviation is declared. The tag
message and the release notes record the certification; see
[Open Items and Limitations](Open-Items-and-Limitations).

Release 1.1.0 was certified in Excel at
[`9cc3898`](https://github.com/danielep71/K-SACCR/commit/9cc3898c0132920aac5177a34a8ea49d9ce8b976),
the commit tagged `v1.1.0`, on Excel 16.0.20430.20180, 64-bit, Windows 11
Enterprise (build 26200) x64, with `tools/Certify-SACCR.ps1`: compile
**PASS**; the harness and the nine suites **PASS**, each run on its own and
then in `Test_RunAll` (453 cases, 1,855 checks, 0 failures); the evidence
validator **PASS**; the 14 protection checks **14/14 PASS**, run by
`tools/Check-SACCR-Protection.ps1` on a production build; source round trips
**PASS** with `binding=VERIFIED` for the release workbook (29 components) and
the certified development workbook (42 components). One deviation is
declared: the certification of an earlier candidate, `a8787c9`, failed when
two runs of `TEST_MainState` in `Test_RunAll` were refused on a single
unfinished recalculation reading; that bundle is kept in the evidence.
[#571](https://github.com/danielep71/K-SACCR/issues/571) retries the
recalculation up to three times, and the certified commit includes it.

Release 1.0.2 was certified in Excel at
[`cfb88e5`](https://github.com/danielep71/K-SACCR/commit/cfb88e52d3958d7b0e210e14e8aa46d54492efba),
the commit tagged `v1.0.2`, on Excel for Microsoft 365, Version 2608 (Build
16.0.20326.20072), 64-bit, Windows 11 Enterprise 25H2 x64: compile **PASS**;
all eight suites **PASS**, each run on its own (288 cases, 1,283 checks); the
evidence validator **PASS**; source round trips **PASS** with
`binding=VERIFIED` for the release workbook (24 components) and the certified
development workbook (35 components). One deviation is declared: a first
attempt failed `TEST_MainState` on a recalculation interrupted in the Excel
session; it is kept in the evidence, and a second attempt on a fresh workbook
from the template passed every suite, with no code changed in between.

Release 1.0.1 was certified at
[`31222d1`](https://github.com/danielep71/K-SACCR/commit/31222d1054cd90e57985efa88c4056f50f59f202)
(230 cases, 1,033 checks) with no deviation
([#308](https://github.com/danielep71/K-SACCR/issues/308)).

Release 1.0.0 (`87194e8`, [#46](https://github.com/danielep71/K-SACCR/issues/46))
declared one deviation: its evidence validator rejected the record only
because the policy at that tag misnamed `TEST_InputValidation`'s first case;
1.0.1 ships the corrected policy.

---

## 🔁 Reconcile progressively

When your figures differ from K-SACCR's, compare from the top down and stop
at the first level that differs:

| # | Compare | Where in K-SACCR |
| ---: | --- | --- |
| 1 | Population and units: same netting sets, same trades, same regime, same reporting currency and scale | Results (count, status), TradeCalc, Checks, BankNettingSets scale |
| 2 | Status: excluded trades and withheld netting sets | Checks; Results status column |
| 3 | EAD | Reconciliation (`EAD`) |
| 4 | RC and PFE; then the multiplier (V, C) | Reconciliation (`RC`, `PFE`, `Multiplier`) |
| 5 | Aggregate add-on, then per asset class | Reconciliation (`AddOn aggregate`, `AddOn IR` … `AddOn OT`) |
| 6 | Hedging sets and buckets | HedgingSets, Buckets |
| 7 | Trade inputs and intermediates: notional, MtM, M, SD, d, delta, MF, effective notional, stand-alone add-on | TradeReconciliation |

Compare economic-trade counts with economic-trade counts and leg counts with
leg counts. Use the **Economic trade ID** column of TradeReconciliation to
group legs as your bank groups its trades. A margined set has two
calculations: check the margined columns and the cap columns (Z–AC) of
Results. See [Reconciliation and Evidence](Reconciliation-and-Evidence).

---

## 🔗 Related

- [Test Catalogue](Test-Catalogue) — T01–T28 and the fifteen suites
- [Worked Examples](Worked-Examples) · [Regulatory Sources](Regulatory-Sources) — the published references
- [Reconciliation and Evidence](Reconciliation-and-Evidence) — bank comparison and the CSV
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
