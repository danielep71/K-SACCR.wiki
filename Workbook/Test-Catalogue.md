# 🧪 Test Catalogue

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Suites](https://img.shields.io/badge/Suites-15-2ea44f?style=flat-square)
![Cases](https://img.shields.io/badge/Cases-616-2ea44f?style=flat-square)
![Checks](https://img.shields.io/badge/Checks-2782-2ea44f?style=flat-square)
![Published](https://img.shields.io/badge/Published-T01--T14-0969da?style=flat-square)
![Independent](https://img.shields.io/badge/Independent-IMPL--R--SACCR-0969da?style=flat-square)

</p>

> 📌 **Guide, not policy.** [tests/README.md](https://github.com/danielep71/K-SACCR/blob/main/tests/README.md), the expected files in [`tests/expected/`](https://github.com/danielep71/K-SACCR/tree/main/tests/expected) and [`.github/excel-evidence-policy.json`](https://github.com/danielep71/K-SACCR/blob/main/.github/excel-evidence-policy.json) govern; where this page differs, the repository wins.

The tests of K-SACCR at `v1.3.5`: the **28 catalogue IDs** T01–T28
ported from the prototype workbook's TestCatalogue sheet (#59), the
illustrative cases for client clearing, CCP trade exposures and
settled-to-market trades added in 1.0.2, the eight `independent`
`rsaccr-portfolio-*` cases added in 1.3.0, the **fifteen Excel suites** (the
harness and fourteen policy suites; 1.3.0 adds `TEST_FormulaRandom`,
`TEST_Dashboard` and `TEST_Report`, 1.3.5 `TEST_Corep` and `TEST_Buttons`)
with their case and check counts, how to run them, and the TestCatalogue
sheet in the workbook. T01–T14 are `published` values; from 1.3.0 T15, T19,
T21, T24, T25 and T28 and the eight `rsaccr-portfolio-*` cases are
`independent`, computed by the R package `SACCR` 3.4 (`IMPL-R-SACCR`, #100);
everything else is `illustrative` and validates nothing (see
[Validation Approach](Validation-Approach)).

---

## 🏷️ The 28 catalogue IDs

Inputs come from the template's NettingSets and Trades, valued on
2026-09-30. The `cre99-example-*` cases are in **USD, unscaled**: CRE99
prints USD thousands, so their amounts and expected values are the printed
figures × 1,000, with a tolerance of half a printed unit (500 USD) for
amounts, except T15, which from 1.3.0 holds the R package's figure at full
precision. The other cases keep the template's figures, labelled EUR.

| Test | Case and regime | Quantity (trade) | Expected | Tolerance (abs / rel) | Class |
| --- | --- | --- | --- | --- | --- |
| T01 | `cre99-example-1.bcbs` | `adjusted_notional` (EX1-T1) | 78,694,000 USD | 500 / 0 | published |
| T02 | `cre99-example-1.bcbs` | `supervisory_delta` (EX1-T3) | -0.2694 | 0.00005 / 0 | published |
| T03 | `cre99-example-1.bcbs` | `add_on.interest_rate` | 347,000 USD | 500 / 0 | published |
| T04 | `cre99-example-1.bcbs` | `exposure_value` | 569,000 USD | 500 / 0 | published |
| T05 | `cre99-example-2.bcbs` | `multiplier` | 0.965 | 0.0005 / 0 | published |
| T06 | `cre99-example-2.bcbs` | `exposure_value` | 381,000 USD | 500 / 0 | published |
| T07 | `cre99-example-3.bcbs` | `exposure_value` | 5,406,000 USD | 500 / 0 | published |
| T08 | `cre99-example-4.bcbs` | `replacement_cost` | 40,000 USD | 500 / 0 | published |
| T09 | `cre99-example-4.bcbs` | `aggregate_add_on` | 629,000 USD | 500 / 0 | published |
| T10 | `cre99-example-4.bcbs` | `exposure_value` | 936,000 USD | 500 / 0 | published |
| T11 | `cre99-example-5.bcbs` | `margin_period_of_risk` | 14 business days | 0 / 0 | published |
| T12 | `cre99-example-5.bcbs` | `aggregate_add_on` | 1,401,000 USD | 500 / 0 | published |
| T13 | `cre99-example-5.bcbs` | `multiplier` | 0.958 | 0.0005 / 0 | published |
| T14 | `cre99-example-5.bcbs` | `exposure_value` | 1,879,000 USD | 500 / 0 | published |
| T15 | `cre99-example-5.crr` | `exposure_value` | 1879212.63150155 USD | 1e-6 / 1e-9 | independent |
| T16 | `illustrative-posted-vm-cap.bcbs` | `exposure_value` | 40774849.34860364 EUR | 1e-9 / 1e-9 | illustrative |
| T17 | `illustrative-posted-vm-cap.crr` | `exposure_value` | 40774849.34860364 EUR | 1e-9 / 1e-9 | illustrative |
| T18 | `illustrative-posted-vm-cap.crr` | `cap_applied` | `Y` | text | illustrative |
| T19 | `swaption-forward-1pct.crr` | `exposure_value` | 760.4939328393385 EUR | 1e-9 / 1e-9 | independent |
| T20 | `negative-ir-forward.crr` | `lambda_shift` (NIR-C) | 0.003 | 1e-12 / 0 | illustrative |
| T21 | `negative-ir-forward.crr` | `supervisory_delta` (NIR-C) | -0.9941752720429311 | 1e-9 / 1e-9 | independent |
| T22 | `illustrative-negative-ir-forward.bcbs` | `trade_status` (NIR-C) | `EXCLUDED` | text | illustrative |
| T23 | `illustrative-negative-commodity-price.crr` | `lambda_shift` (NCO-1) | 5.5 price | 1e-12 / 0 | illustrative |
| T24 | `other-risks.crr` | `add_on.other` | 880 EUR | 1e-9 / 0 | independent |
| T25 | `other-risks.crr` | `exposure_value` | 1,232 EUR | 1e-9 / 0 | independent |
| T26 | `illustrative-other-risks.bcbs` | `trade_status` (OT-1) | `EXCLUDED` | text | illustrative |
| T27 | `illustrative-climatic-commodity.crr` | `hedging_set` (CL-1) | `CO\|CLIMATIC\|STD` | text | illustrative |
| T28 | `credit-quality-step.crr` | `supervisory_factor` (B03) | 0.0042 | 1e-12 / 0 | independent |

A value matches when `|actual − expected| ≤ max(absolute, relative × |expected|)`.

**Notes from the repository:**

- `published` values were checked against the CRE99 text on 2026-10-09. T02
  is printed as −0.2694; the prototype catalogue had −0.27.
- CRE99 Example 3 prints a residual maturity of 9 months for trade 1, so its
  case runs with `YearConvention` 360 (up to 1.2.0 `DaysPerYear` 360) and
  270 days, exactly 0.75 years.
- T16 was revised in #39 (#130) to the cap with C = NICA only; T16 and T17
  therefore expect the same capped EAD in both regimes.
- T22 and T26 read trades `NIR-B` and `OT-X` in the workbook; the fixtures
  hold the same inputs as `NIR-C` and `OT-1`. T28 needs only trade `B03` of
  `NS-GAMMA`. Netting sets duplicated per regime in the workbook
  (`BCBS-EX5`/`CRR-EX5`, `BCBS-VMCAP`/`CRR-VMCAP`, `BCBS-NEGIR`/`CRR-NEGIR`)
  are one fixture with an expected file per regime, except where the CRR
  values became `independent` (from 1.3.0): a case named `illustrative-*`
  holds only illustrative values, so `negative-ir-forward` and `other-risks`
  hold the CRR expected file and `illustrative-negative-ir-forward` and
  `illustrative-other-risks` the BCBS one, on the same inputs; the CRR cases
  `swaption-forward-1pct` and `credit-quality-step` lost the prefix too.
- From 1.3.0 T15, T19, T21, T24, T25 and T28 are `independent`
  ([#100](https://github.com/danielep71/K-SACCR/issues/100)): the R package,
  run on their fixtures by `tools/rsaccr_crosscheck.py`, gives the same value
  at full precision (T15 within the catalogue's rounding of CRE99's 1,879,000
  USD, so the case now holds the package's figure). The other catalogue values
  stay `illustrative`: the package gives no BCBS value where the regimes differ
  (T22, T26), its agreement on the binding cap is not independent (T16–T18),
  it does not report the lambda (T20), has no commodity option (T23) and
  computes the climatic hedging set on another rule (T27).

**Four more expected files** carry no catalogue ID:
`illustrative-ir-sum-of-absolutes.bcbs` (the CRE52.57(5) sum of absolutes),
`illustrative-ir-swap-unmargined.bcbs` and `.crr`, and
`illustrative-partly-rejected.crr` (an `INCOMPLETE` netting set).

**Thirteen expected files added in 1.0.2**, all `illustrative`, with values
from the separate Python derivations in
[`tests/derivations/`](https://github.com/danielep71/K-SACCR/tree/main/tests/derivations),
which share no code with the engine (the four client-clearing, five CCP and
four settled-to-market files):

| Fixture | Regimes | Shows | Derivation |
| --- | --- | --- | --- |
| `illustrative-clearing-member-listed` | CRR, BCBS | A listed equity index future and call in a margined `CM` netting set, daily remargining: MPOR 5 in both regimes (#359) | `clearing_listed.py` |
| `illustrative-clearing-client-listed` | CRR, BCBS | The same as `CLIENT`, weekly remargining: MPOR 9 under CRR, 14 under BCBS (#359) | `clearing_listed.py` |
| `illustrative-ccp-trade-exposure` | CRR, BCBS | A margined `CCP` netting set facing a QCCP, daily remargining: MPOR 10, the same EAD in both regimes (#112) | `ccp_trade_exposure.py` |
| `illustrative-ccp-retained-vm` | CRR, BCBS | The same set with retained VM: trade margined maturity factors 0.3, 1.0592 and 1.5 (#112) | `ccp_trade_exposure.py` |
| `illustrative-ccp-non-qualifying` | CRR | The first set with QCCP = `N`: the same EAD (#112) | `ccp_trade_exposure.py` |
| `illustrative-settled-to-market-daily` | CRR, BCBS | An equity index future and call reset the next business day: MF 0.2 (#360) | `settled_to_market.py` |
| `illustrative-settled-to-market-periodic` | CRR, BCBS | A five-year swap, an equity call and a Brent forward reset in 30 days; the swap keeps its bucket by E, the forward's reset falls on its maturity (#360) | `settled_to_market.py` |

They check, depending on the case, MPOR, RC, deltas, add-ons, multiplier, EAD,
cap flag, status, and the trade quantities `remaining_maturity`,
`maturity_factor` and `maturity_factor_margined`.

**Eight `independent` expected files added in 1.3.0**,
`rsaccr-portfolio-*.crr` (rs-004, rs-010, rs-011, rs-014, rs-018, rs-024,
rs-010-y250-target and rs-011-y250-target): netting sets of the synthetic
portfolio of #352 whose values come from the R package `SACCR` 3.4. On six of
them, on the default day count, a workbook run agreed on every figure; the two
`-y250-target` files are two of the six on 250 business days of the TARGET
calendar (#721), their fixtures setting `YearConvention` 250 and `Calendar`
`TARGET`.

Together, the 16 catalogue files, the 17 illustrative files without a
catalogue ID and the 8 `rsaccr-portfolio-*` files make **41 expected files
with 261 checks**, which is exactly what `TEST_Cases` runs.

---

## 🧰 The fifteen suites

From the repository README (*Test suites*): the harness and fourteen suites;
counts are those of **64-bit Excel**.

| # | Suite | Entry point | Covers | Cases | Checks |
| ---: | --- | --- | --- | ---: | ---: |
| 1 | `TEST_Harness` | `TEST_Harness.RunTests` | Worksheet-function regression with a completeness and cleanup verdict (checks = assertions) | 4 | 6 |
| 2 | `TEST_Formulas` | `TEST_Formulas.RunFormulaTests` | Domain and Excel-error contract of every worksheet function, and the engine's calendar against `SACCR_BusinessDays` | 12 | 149 |
| 3 | `TEST_MainState` | `TEST_MainState.RunMainStateTests` | Excel state, stale-result detection, failure paths of the macros, output-table names, the workbook protection, Restore parameters, the Ribbon's states, the navigation bar toggle, the refusal of a dirty workbook, Download prices from both sources and the rebase of the FX table, the filter buttons of the output sheets, the text hash of the fingerprints, the lambda format of the commodity rows of TradeCalc and the progress indicator | 50 | 751 |
| 4 | `TEST_Cases` | `TEST_Cases.RunCaseTests` | The numerical cases generated from `tests/fixtures/` and `tests/expected/` | 41 | 261 |
| 5 | `TEST_InputValidation` | `TEST_InputValidation.RunInputValidationTests` | Rejection of malformed inputs and the input conventions, FX conversion in several currencies, the counterparty input and the COREP C 34 run checks | 217 | 400 |
| 6 | `TEST_Aggregation` | `TEST_Aggregation.RunAggregationTests` | Row-order independence, offsets and a mixed clearing population | 12 | 15 |
| 7 | `TEST_Invariants` | `TEST_Invariants.RunInvariantTests` | Relations every result must satisfy | 5 | 26 |
| 8 | `TEST_Reconcile` | `TEST_Reconcile.RunReconcileTests` | Netting-set and trade-leg reconciliation, the evidence export, the CSV templates and Clear bank figures | 24 | 253 |
| 9 | `TEST_CsvReader` | `TEST_CsvReader.RunCsvReaderTests` | The VBA CSV reader against every fixture, case, portfolio case, staged case and context case the reference implementation pins | 162 | 446 |
| 10 | `TEST_Import` | `TEST_Import.RunImportTests` | Loading, validating and committing the staging sheets, the import specification export, and the format and height of committed rows | 40 | 250 |
| 11 | `TEST_FormulaRandom` (1.3.0) | `TEST_FormulaRandom.RunFormulaRandomTests` | The FormulaTest sheet at scale: 1,000 reproducible random draws of each range set and draws around its branch points | 19 | 47 |
| 12 | `TEST_Dashboard` (1.3.0) | `TEST_Dashboard.RunDashboardTests` | Every block of the Dashboard against the figures computed from the output and input sheets | 6 | 65 |
| 13 | `TEST_Corep` (1.3.5) | `TEST_Corep.RunCorepTests` | The COREP C 34 sheets: reference portfolios and the demonstration run, cell by cell | 9 | 27 |
| 14 | `TEST_Report` (1.3.0) | `TEST_Report.RunReportTests` | The formatted run report: number texts, refusals, the XLSX read back, the PDF with the charts, failed writes | 5 | 56 |
| 15 | `TEST_Buttons` (1.3.5) | `TEST_Buttons.RunButtonTests` | The sheet buttons: the Help button of every visible sheet, the command buttons and their macros, the pressed look, simulated clicks | 10 | 30 |
| | **Total** | | | **616** | **2782** |

Up to 1.2.0 there were ten suites, 460 cases and 1,921 checks.

**On `release/1.3.6`** (not released yet; counts of 2026-12-25, from the
repository README): **sixteen suites, 666 cases and 3,178 checks**. 1.3.6 adds
`TEST_ReportViews` (the Reports sheet: Overview, Counterparty type, Top 10,
Limits and Netting set views, 23 cases, 150 checks) and grows `TEST_MainState`
(53 cases, 839 checks), `TEST_InputValidation` (221, 421), `TEST_Reconcile`
(29, 335), `TEST_CsvReader` (174, 486), `TEST_Dashboard` (6, 70),
`TEST_Corep` (10, 30), `TEST_Report` (6, 61, with the trade reconciliation
of the `.xlsx` report) and `TEST_Buttons` (11, 32); the other suites keep the
counts above.

On 32-bit Excel `TEST_Formulas` skips two `LongLong` checks (147). Suites 4–7
need `TEST_CaseRunner`; suites 2–8 and 10 run the real engine or write to
sheets, so **use a development workbook**. `TEST_CsvReader` touches no sheet.
The harness's four cases are `replacement-cost.exact`, `maturity-factor.tolerance`,
`cdo-delta.invalid-tranche` (an expected `#NUM!`) and
`option-delta.repeatability`.

What each suite checks, in short:

- **TEST_MainState** — the macros put calculation mode, events and screen
  updating back; operation and cleanup failures are raised separately and
  withdraw the failed run's results; results read out of date after an input
  edit (also after the Params tables moved) and not after formatting; a run
  in manual calculation recalculates first; every output table is found
  through its header name (`layout.output-header-names`, #253);
  `RunSACCR_Silent` restores its silent flag. From 1.1.0 (#421) it also checks
  that every sheet and the structure are protected as the matrix says, that a
  run protects them again after a maintenance unlock or a reopening without
  `Auto_Open`, and that a sheet a test makes unwritable stays so. From 1.2.0
  `params.restore`, `params.restore-failures` and `params.restore-refused`
  (#357) cover **Restore parameters**: a restore and its repetition, also in
  manual calculation with Results C5 read afterwards, the three failure paths
  with Params put back, and the refusal on a factor row below the table;
  `ribbon.enabled-states` checks the Ribbon's state table, and
  `ribbon.pointer` the format of the stored pointer and its removal before a
  save (#216). The suite sets `M_Main.gQuietLog` for its run, as
  `Test_RunAll` does, so the macros' run messages stay out of its report
  (#303).
- **TEST_Cases** — each case writes its fixture into NettingSets, Trades and
  Params, runs the engine, compares, and restores. Results are counted per
  reference class.
- **TEST_InputValidation** — missing and duplicate IDs, unreadable dates and
  codes, error values, broken layout names, out-of-range values, invalid
  netting-set terms, malformed economic trades, and the date, IR bucket, FX
  pair and number-format conventions, plus `REGULATORY` / `WHAT-IF`. From
  1.0.2 also the client-clearing floors with the large flag, disputes and
  overrides, role `MULTI`, the INFO lines (`netting-set-clearing-*`), the
  `CCP` inputs, floors, horizon, risk-weight texts and per-regime subtotal
  (`netting-set-ccp-*`, `netting-set-qccp-on-role-n`,
  `netting-set-retained-vm-on-role-cm`), and the settled-to-market rules
  (`stm-*`, `settlement-*`, `legs-settlement-*`, `legs-reset-differ`). From
  1.2.0 (#561) `trade-zero-notional` accepts a leg with a notional of 0 and
  `trade-negative-notional` rejects a negative one.
- **TEST_Aggregation** — the demo portfolio in original, reversed and rotated
  order gives the same Results; two opposite swaps in one bucket offset
  exactly; nothing offsets across currencies, IR and inflation, netting sets,
  entities, or standard and basis hedging sets. From 1.0.2,
  `aggregation-mixed-clearing-population` (#361) runs an ordinary, a `CM`, a
  `CLIENT` and a `CCP` netting set holding the same swap, and a `CCP` set
  without its QCCP status, under CRR: each `VALID` set takes its role's MPOR
  (10, 5, 5 and 10), `TOTAL CRR` sums the four and reads `4 of 5 netting
  set(s) VALID; 1 withheld`, and the CCP line on Checks names one of two CCP
  sets `VALID` with its EAD.
- **TEST_Invariants** — recomputes add-on, RC, multiplier, PFE, EAD, cap and
  the TOTAL rows from Results; a second run writes identical outputs;
  `IRBucketOffset` = FALSE makes a CRR set with IR trades `INVALID`;
  deliberately corrupted copies are caught.
- **TEST_Reconcile** — `CORE_Reconcile` with synthetic figures (tolerances,
  scale, missing, duplicates, regimes, withheld, excluded, unusable rows),
  the two reconciliation sheets and their status, CSV field encoding, and an
  export that is byte-identical when written twice and refused after an
  input, bank-figure or output edit. From 1.1.0 the case
  `export.csv-templates` writes each blank CSV template and checks it byte for
  byte. Like `TEST_MainState`, it sets `M_Main.gQuietLog` for its run (#303).
- **TEST_CsvReader** (1.1.0) — generated by `tools/generate_csv_vba.py` from
  `tests/csv/`: reads every CSV fixture and inline case through
  `CORE_CsvReader` and expects exactly the findings the reference
  implementation `tools/csv_contract.py` pins; also the portfolio, staged and
  Params-context cases, and six more cases on real files, read errors and
  `ReadCsv_Silent`.
- **TEST_Import** (1.1.0) — loads synthetic CSV files onto the staging
  sheets through `ImportCsv_Silent`, validates them through
  `ValidateStaging_Silent` (findings on Checks, marks, `VALID` / `INVALID` /
  `OUT OF DATE`, the rules against Params, the evidence export refused),
  commits them through `CommitStaging_Silent` (refusals, failures put back,
  typed values, one sheet alone), and exports the import specification. A run
  on committed rows must equal a run on the same rows typed by hand. It puts
  the staging, input and Checks sheets back and sets `M_Main.gQuietLog`.

A **failure-injection** mode proves a case-runner suite catches a wrong value:
`TEST_CaseRunner.InjectFailure: TEST_Cases.RunCaseTests` must end with
`RESULT=FAIL`; `TEST_Harness.RunTestsWithInjectedFailure` does the same for
the harness. Injected runs are never evidence logs.

`TEST_Benchmark.RunBenchmark`
([#292](https://github.com/danielep71/K-SACCR/issues/292)) is **not a
suite**: it times the engine on large synthetic portfolios, needs
`TEST_CaseRunner`, and neither `Test_RunAll` nor the Excel evidence includes
it. Its results are under
[Getting Started › Portfolio size](Getting-Started#-portfolio-size). From
1.1.0, `TEST_Benchmark.RunCsvBenchmark` times the CSV reader on synthetic
files up to the record limit; it is not a suite either.

---

## ▶️ Test_RunAll

In the Immediate window of a development workbook:

```vb
Test_RunAll
```

It runs the fifteen suites in the order above and prints one line per suite,
the failure lines of a suite that failed, and a final `RESULT=` line. An error
raised by a suite counts as its failure and the next suite still runs. The
run the repository README records at `v1.3.5`:

```text
SACCR TEST SUMMARY 2026-11-19 09:36:50
  PASS  TEST_Harness          completeness=COMPLETE; cases=4; assertions=6; failures=0; cleanup=PASS  (0,0 s)
  PASS  TEST_Formulas         cases=12; checks=149; failures=0; restore=PASS  (0,1 s)
  PASS  TEST_MainState        cases=50; checks=751; failures=0; restore=PASS  (27,8 s)
  PASS  TEST_Cases            cases=41; checks=261; failures=0; restore=PASS  (7,4 s)
  PASS  TEST_InputValidation  cases=217; checks=400; failures=0; restore=PASS  (28,4 s)
  PASS  TEST_Aggregation      cases=12; checks=15; failures=0; restore=PASS  (3,3 s)
  PASS  TEST_Invariants       cases=5; checks=26; failures=0; restore=PASS  (1,6 s)
  PASS  TEST_Reconcile        cases=24; checks=253; failures=0; restore=PASS  (10,7 s)
  PASS  TEST_CsvReader        cases=162; checks=446; failures=0; restore=PASS  (0,3 s)
  PASS  TEST_Import           cases=40; checks=250; failures=0; restore=PASS  (37,2 s)
  PASS  TEST_FormulaRandom    cases=19; checks=47; failures=0; restore=PASS  (3,1 s)
  PASS  TEST_Dashboard        cases=6; checks=65; failures=0; restore=PASS  (6,5 s)
  PASS  TEST_Corep            cases=9; checks=27; failures=0; restore=PASS  (6,1 s)
  PASS  TEST_Report           cases=5; checks=56; failures=0; restore=PASS  (19,8 s)
  PASS  TEST_Buttons          cases=10; checks=30; failures=0; restore=PASS  (16,2 s)
RESULT=PASS; suites=15; passed=15; failed=0; seconds=126,6
```

Run by hand, `Test_RunAll` and each suite print to the Immediate window,
which keeps only about the last 200 lines. From 1.1.0, `TEST_Suite.Certify`,
called by `tools/Certify-SACCR.ps1`, runs the harness and every suite once
each, on its own, then `Test_RunAll`, and **writes each report to its own
UTF-8 log file** (`harness.log`, `TEST_Formulas.log`, …, `summary.log`),
first line `CANDIDATE=` and the commit SHA. The 200-line limit then no
longer cuts a log.

The release notes and the tag message of 1.3.5 record its certification: the
harness and the fourteen suites each run on its own, the evidence validator
and the 14 protection checks. The certification of 1.2.0 ran that way at the tagged commit
[`45909ab`](https://github.com/danielep71/K-SACCR/commit/45909ab5d0d132ca7652ed4f4552aa83c11ca94d):
the harness and the nine suites each on its own, then `Test_RunAll`, all
passing (460 cases, 1,921 checks; see
[Open Items and Limitations](Open-Items-and-Limitations)), as 1.1.0 did at
[`9cc3898`](https://github.com/danielep71/K-SACCR/commit/9cc3898c0132920aac5177a34a8ea49d9ce8b976)
(453 cases, 1,855 checks). Certification cannot press the controls of the
K-SACCR tab: the release adds a
[Ribbon walk-through](https://github.com/danielep71/K-SACCR/blob/main/RELEASING.md#ribbon-walk-through)
by hand (see [Validation Approach](Validation-Approach)).
The summary is an index: the Excel evidence record needs each suite's own full
log (see [Validation Approach](Validation-Approach)).

---

## 📋 The TestCatalogue sheet

The workbook's **TestCatalogue** sheet keeps the 28 catalogue tests as
formulas over the **demonstration portfolio**: each row reads one output cell
by netting-set or trade ID and column header
(`INDEX`/`MATCH` on Results or TradeCalc), compares it with the expected value
and tolerance (`abs`, `rel` or `text`), and shows Engine, Difference and
Result. Columns: Test · Area · Description · Source · Source status · Regime ·
Sheet · Reference · Metric · Expected · Tolerance type · Tolerance · Engine ·
Difference · Result · Note. E36 summarises
(`28 passed, 0 failed of 28` on the recorded run). Up to 1.1.0 it carried
the **Run SA-CCR**, **Validate inputs** and **Clear outputs** buttons; from
1.2.0 these commands are on the K-SACCR tab (#217). From 1.1.0 the sheet is
protected: only the Expected column (L7:L34) can be changed.

It differs from the versioned cases above in units and one tolerance:

| | TestCatalogue sheet | `tests/expected/` (run by `TEST_Cases`) |
| --- | --- | --- |
| CRE99 amounts | USD **thousands**, as the demo portfolio enters them | USD unscaled (× 1,000) |
| T02 | −0.2694, tolerance 0.00005 (since [#267](https://github.com/danielep71/K-SACCR/issues/267)) | −0.2694, tolerance 0.00005 |
| T07 | 5,406, tolerance 2: the demo's 9-month leg is 274 days, 0.7507 years, as no date gives 0.75 years at 365 days, so the demo shows 5,404.62, 1.38 below; an input difference, not engine rounding (its Note says so from 1.0.2) | 5,406,000, tolerance 500 with exactly 0.75 years (`YearConvention` 360) |
| Authority | A workbook view; values shown are from the last run | The versioned reference, validated by `tools/check.py` and run in Excel |

Its source-status labels are "Official published value (rounded)" (T01–T14),
"Illustrative - separate unreviewed calculation", "Illustrative - unreviewed
hand calculation" and "Engineering scenario - not authoritative" (#274); the
repository's classes are `published` (T01–T14), from 1.3.0 `independent`
(T15, T19, T21, T24, T25, T28) and `illustrative` (the rest); the sheet's
labels were not changed (the template of 1.3.5 still labels T15
"Illustrative - separate unreviewed calculation" with an expected 1,879).

<details>
<summary>Screenshot: TestCatalogue after the demonstration run</summary>

<br>

![TestCatalogue sheet: 28 reference tests with area, source, source status, regime, the output cell read, expected value, tolerance, engine value, difference and PASS; summary 28 passed, 0 failed](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_TestCatalogue.png)

</details>

---

## ➕ Adding a case

Add a synthetic fixture under `tests/fixtures/` and its expected file(s)
under `tests/expected/` in the format of
[TEST_CASES.md](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/TEST_CASES.md),
with regime, units, locator, reference class and tolerance; then run
`python tools/generate_case_tests.py`, import the regenerated
`TEST_Cases.bas`, and update the evidence policy and README counts in the
same pull request (the `excel-evidence-policy` gate checks them). Never turn
current engine output into a `published` expectation. A CSV reader case goes
under [`tests/csv/`](https://github.com/danielep71/K-SACCR/tree/main/tests/csv)
instead; `python tools/generate_csv_vba.py` then regenerates
`TEST_CsvReader.bas`, and the same counts are updated.

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — what a PASS does and does not show
- [Worked Examples](Worked-Examples) — the CRE99 examples behind T01–T14
- [Worksheet Functions](Worksheet-Functions) — FormulaTest
- [Getting Started](Getting-Started) — building a development workbook
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
