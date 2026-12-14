# ⚙️ How It Works

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Modules](https://img.shields.io/badge/Production_modules-14-217346?style=flat-square)
![References](https://img.shields.io/badge/References-defaults_only-0969da?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.3.5-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [methodology](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md) owns the calculation rules and [REPOSITORY_STRUCTURE.md](https://github.com/danielep71/K-SACCR/blob/main/docs/REPOSITORY_STRUCTURE.md) the architecture; where this page differs, the repository wins.

What happens between pressing **Run** on the K-SACCR tab and reading
Results, how a CSV file reaches the input sheets, how the Ribbon tab reaches
the macros, which VBA module does what, and how a script can drive the
workbook. The formulas
themselves are explained in the regulation section:
[SA-CCR Overview](SA-CCR-Overview),
[Replacement Cost and Collateral](Replacement-Cost-and-Collateral),
[Margining and MPOR](Margining-and-MPOR) and
[Potential Future Exposure](Potential-Future-Exposure).

```text
EAD = alpha × (RC + PFE)          alpha = 1.4
PFE = multiplier × AddOn_aggregate
margined netting set: EAD = min(EAD margined, EAD as if unmargined with C = NICA)
```

---

## 🧮 Calculation flow

```text
Params ─┐
        ├─► validate ─► trades ─► hedging sets ─► asset-class ─► netting set
NettingSets              │          and buckets     add-ons         EAD
Trades ─┘                │                                           │
                         ▼                                           ▼
                      Checks                         Results · HedgingSets
                 (errors, warnings,                  Buckets · TradeCalc
                  what-if differences)                       │
                                                             ▼
BankNettingSets · BankTrades ─────────────────► Reconciliation · TradeReconciliation
                                                             │
                                                             ▼
                                                  Export evidence (CSV)
```

| # | Step | Where | What happens |
| ---: | --- | --- | --- |
| 0 | Prepare | `M_Main.ExecuteOperation` | Refuse a second operation; from 1.1.0 protect every sheet and the structure again (`ProtectWorkbook`); capture calculation mode, events and screen updating; withdraw both reconciliations and the output fingerprint; withdraw the input fingerprint and **recalculate** the workbook, trying up to three times from 1.1.0 (`ERR_RECALC_PENDING` if it never finishes) |
| 1 | Clear | `CORE_Engine.ClearOutputSheets` | Empty the five output tables, also for validation |
| 2 | Layout | `ValidateSchema` | Input sheets present; workbook names valid; NettingSets and Trades headers as expected; no parameter listed twice with different values |
| 3 | Load | `LoadParams`, `LoadSFTable`, `LoadFXTable`, `LoadNettingSets` | Parameters with range checks and defaults; factor and FX tables; netting sets with MPOR and collateral checks, the client-clearing role, and from 1.0.2 the QCCP and retained-VM columns of a `CCP` set and the INFO line of each `CM`, `CLIENT` and `CCP` set. A failure here stops the run (`RESULT=STOPPED`) |
| 4 | Classify | `ClassifyRun` | `REGULATORY` or `WHAT-IF` against `CRE52-CRR-2026-10-09`, one `What-if:` warning per difference |
| 5 | Trades | `ProcessTrades` | Per row: class and sub-class, amounts in reporting currency, S/E/M/T, delta (with the CRR lambda), hedging set and bucket, supervisory duration, adjusted notional, maturity factors (unmargined and margined), effective notional. From 1.0.2 the settlement type and next reset date (`ReadTradeSettlement`): M of an `STM` trade is the time to its reset; and, in a `CCP` set whose CCP retains VM, each trade's own margined maturity factor (`UseTrade`). An invalid trade is excluded **with all its reasons**; economic-trade groups are checked first and a malformed group rejects every leg |
| 6 | Aggregate | `ComputeHedgingSets` | Buckets into hedging sets: IR across the three maturity buckets, FX per pair, credit/equity/commodity by the single-factor formula; add-on per asset class, margined and unmargined |
| 7 | Exposure | `ComputeNettingSets` | Per netting set, in order: `INVALID`, `INCOMPLETE`, `NO TRADES`, else RC, multiplier, PFE, EAD, and for a margined set the cap; TOTAL row per regime over `VALID` sets, and from 1.0.2 an INFO line per regime with `CCP` sets giving their EAD in that total |
| 8 | Write | `WriteBuckets`, `WriteHedgingSets`, `WriteChecks`, `WriteRunInfo` | Outputs, Checks (or `No issues found.`; from 1.1.0 each line has the Origin `RUN`), run summary in Results C4 |
| 9 | Fingerprint | `CORE_Engine` | A completed run stores the input fingerprint in `SACCR_RunInputs`; validation never keeps one |
| 10 | Reconcile | `M_Main.ReconcileAfterRun` + `CORE_Reconcile` | Bank figures against Results and TradeCalc, when entered; fingerprints `SACCR_ReconInputs` / `SACCR_TradeReconInputs` |
| 10b | Dashboard and COREP (from 1.3.0 and 1.3.5) | `CORE_Dashboard`, `CORE_Corep` | A completed run writes the Dashboard after the two reconciliations, then the COREP C 34 sheets; a run that cannot write the COREP sheets leaves them empty and fails with `COREP sheets not written: …`. Every operation empties both first |
| 11 | Seal outputs | `M_Main.RememberRunOutputs` | Output fingerprint in `SACCR_RunOutputs`, used by **Export evidence** |
| 12 | Restore and report | `M_Main` | Recalculate the status cells, restore Excel's settings one by one, show the message (withheld netting sets split by regime, #276) or return the result line. From 1.2.0 a completed run brings Results to the front and a stopped run or a validation Checks (#589); a silent run activates no sheet. The macro then asks the Ribbon to refresh once Excel is idle (`M_Main.RibbonStateChanged`) |

Every regulatory formula — duration, maturity factor, deltas, IR effective
notional, single-factor aggregation, multiplier, replacement cost — is one of
the public `SACCR_*` functions, which the engine calls (see
[Worksheet Functions](Worksheet-Functions)). If one returns an error value for
inputs the engine had accepted, the run stops with `ERR_FORMULA_DOMAIN`.

An unexpected error during a run withdraws everything written so far, logs
`Run stopped by error N: …` on Checks and in C4, and is reported (or raised in
silent mode). Results never mix two runs.

### CSV import, before a run (from 1.1.0)

A CSV file never goes straight into NettingSets or Trades. It is loaded onto a
staging sheet, checked and corrected there, then committed. The calculation
itself is unchanged.

```text
CSV file ─► Import CSV ─► Import_NettingSets ─► Validate staging ─► Commit import ─► NettingSets ─► Run SA-CCR
                          Import_Trades          │                                   Trades
                                                 ▼
                                              Checks (Origin IMPORT)
```

| Step | Where | What happens |
| --- | --- | --- |
| Import CSV | `M_Main` with `CORE_CsvReader` and `CORE_CsvSchema` | Reads a file under the [CSV input contract](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md). A structural finding (encoding, delimiter, header, size…) loads nothing. Otherwise the records are written as text, each with its CSV line, and findings about values are listed. Status `LOADED`, then `EDITED` after a change |
| Validate staging | `M_Main` with `CORE_CsvReader` and `CORE_Engine` | Recalculates first. Checks the staged rows against the contract, the legs against each other and their netting sets, and against Params, the FX table and the factor table with the engine's own rules. Rewrites Checks with one line per finding and a link to its cell, marks the cells in red. Status `VALID` or `INVALID`; `OUT OF DATE` once anything it judged changes |
| Commit import | `M_Main` | Refuses unless `StagingValidationCurrent()` is `True`. Replaces whole each input sheet whose staging sheet holds rows, reads it back, and puts the inputs back on any failure. Status `COMMITTED`; Results reads `OUT OF DATE` until the next run |

Import and validation change neither the input sheets nor Results. After a
staging validation `ResultsStatus()` reads `EDITED` and **Export evidence**
refuses until the next run. A commit calculates nothing. Details are in the
[CSV contract](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md)
and [INSTALLATION.md › Automation entry points](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#automation-entry-points).

### The K-SACCR tab (from 1.2.0)

The Ribbon is not a second implementation: it reaches the same macros.

```text
K-SACCR tab ─► M_Ribbon.RibbonAction ─► M_Main macro (RunSACCR, ValidateInputs, …)
            ─► M_Ribbon.RibbonGoTo   ─► sheet by CodeName
            ◄─ RibbonGetLabel / RibbonGetEnabled ◄─ Results C5, Import_* D7, M_Main.OperationRunning
```

| Callback | What it does |
| --- | --- |
| `RibbonOnLoad` | Keeps the Ribbon object, and its pointer with the session's window handle in the hidden name `ksRibbonPointer` |
| `RibbonAction` | Runs the `M_Main` macro mapped to the control (`RibbonMacro`); a control with no command is reported in a message box and runs nothing |
| `RibbonGoTo` | Activates the sheet whose CodeName is mapped to the entry (`RibbonSheet`); `ksGo` opens Home |
| `RibbonGetLabel` | Reads Results C5 and the two staging status cells for the Status labels; never calculates |
| `RibbonGetEnabled` | Applies the state table of the pure function `EnabledFor` to the busy flag, Results C5 and the staging statuses |

`M_Main.RibbonStateChanged` schedules the refresh with `Application.OnTime`
after every operation that changes a state the tab shows (not in silent mode
or while Excel is hidden); the events of `ThisWorkbook` refresh it after a
cell edit and on activation, and remove `ksRibbonPointer` before every save
and write it back after (`HidePointer`, `ShowPointer`). After a VBA state
reset, `RefreshRibbon` rebuilds the Ribbon object from that pointer with
`RtlMoveMemory` of `kernel32`, the project's only Windows API declaration,
and only when the window handle is this session's. The maps, the state table
and the pointer's format (`PointerText`, `PointerFromText`) are pure
functions, checked against
[RIBBON.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/RIBBON.md)
by `tools/test_ribbon_contract.py` and by `TEST_MainState`. No callback
raises to Excel.

### Restore parameters (from 1.2.0)

`RestoreRegulatoryParameters` protects the workbook again, refuses while
another operation runs, and compares Params with the engine's own regulatory
set: `CORE_Engine.RegulatoryParameterCodes` and `RegulatoryFactorRows`, which
also serve `ClassifyRun`, so a restored workbook is classified `REGULATORY`
by the same definition. After its confirmation it writes only the cells that
differ, reads each back and on a failure writes back and checks the cells it
kept (`ERR_PARAMS_WRITE` when a cell does not read as written). It
recalculates the status cells before restoring Excel's settings, so Results
C5 reads `OUT OF DATE` also in manual calculation.

---

## 🧱 Module map

| Module | Folder | Visibility | Role |
| --- | --- | --- | --- |
| `CORE_Config` | `src/core/` | Internal | Sheet names, workbook names of the tables, column numbers, parameter codes, the reference parameter set, result labels, error numbers; from 1.1.0 also the CSV template headers, the staging names and statuses and the `PROTECT_` lists |
| `CORE_Corep` | `src/core/` | Internal | From 1.3.5: computes the cells of the COREP C 34 sheets a run fills from the rows of the output and input sheets (#666); reads no sheet |
| `CORE_CsvReader` | `src/core/` | Internal | From 1.1.0: reads a CSV file of the contract (Trades, NettingSets, and from 1.3.0 and 1.3.5 Counterparties, BankNettingSets or BankTrades) and reports every finding; writes nothing |
| `CORE_CsvSchema` | `src/core/` | Internal | From 1.1.0: the CSV input contract for the reader, generated from `docs/csv/contract.json` |
| `CORE_Dashboard` | `src/core/` | Internal | From 1.3.0: computes the blocks of the Dashboard from the rows of the output sheets; reads no sheet |
| `CORE_Engine` | `src/core/` | Internal | Loads and validates the inputs, calculates every trade, hedging set and netting set, writes the output sheets, owns the input fingerprint; from 1.1.0 shares its input rules with the staging validation |
| `CORE_Export` | `src/core/` | Internal | CSV encoding of the evidence report and its UTF-8 bytes, and from 1.3.0 the text of the formatted run report (#259); reads no sheet |
| `CORE_ImportSpec` | `src/core/` | Internal | From 1.1.0: the CSV import specification page and its example files, generated from `docs/csv/contract.json` |
| `CORE_Reconcile` | `src/core/` | Internal | Comparison of bank figures with Results and TradeCalc; reads no sheet |
| `CORE_Util` | `src/core/` | Internal | Value conversions (text, numbers, ISO dates, Booleans), keyed lookups on a VBA `Collection`, sheet helpers that locate tables through workbook names |
| `SACCR_Formulas` | `src/modules/` | **Public API** | The twelve `SACCR_*` worksheet functions (ten up to 1.2.0), listed in [docs/PUBLIC_API.txt](https://github.com/danielep71/K-SACCR/blob/main/docs/PUBLIC_API.txt) |
| `M_Main` | `src/workbook/` | Workbook glue | Command macros, silent entry points, status-cell functions, reading and writing the reconciliation sheets and the evidence file; from 1.1.0 the CSV import, staging and commit, the CSV and import-specification exports, and the workbook protection (`Auto_Open`, `ProtectWorkbook`); from 1.2.0 `RestoreRegulatoryParameters` and its silent entry point, the busy flag `OperationRunning` and `RibbonStateChanged`; from 1.3.0 and 1.3.5 `ExportReport`, `DownloadClosingPrices`, the counterparty and bank file commands, `OpenDesktopPreview`, `ShowSheetHelp` and the navigation bar macros |
| `M_FormulaTest` | `src/workbook/` | Workbook glue (from 1.3.0) | The macros of the Randomize inputs and Restore defaults buttons of the FormulaTest sheet and their generator |
| `M_Ribbon` | `src/workbook/` | Workbook glue (from 1.2.0) | The callbacks of the K-SACCR tab, its state table and label maps, the Ribbon pointer in `ksRibbonPointer` and its recovery with `RtlMoveMemory` (#215, #216, #329) |
| `ThisWorkbook`, `sh*` | `src/workbook/` | Document modules | Only `Option Explicit`, except `shImportNettingSets` and `shImportTrades`, whose change handler shows `EDITED` and whose activation handler refreshes the staging status, and from 1.2.0 `ThisWorkbook`, whose events refresh the Ribbon tab and keep its pointer out of every saved file. `shHome` is the Home sheet |
| `TEST_*` (19 modules) | `tests/modules/` | Development only | Harness, case runner, generated cases, the suites (from 1.1.0 also `TEST_CsvReader` and `TEST_Import`; from 1.3.0 `TEST_FormulaRandom`, `TEST_Dashboard` and `TEST_Report`; from 1.3.5 `TEST_Corep` and `TEST_Buttons`), the shared lifecycle `TEST_Kit`, `TEST_Suite` with `Test_RunAll` and `Certify`, and the benchmark `TEST_Benchmark`, which is not a suite (#292) |

Everything in `src/core/` declares `Option Private Module` and may change
without notice; only `SACCR_Formulas` is a supported interface. The list of
modules per workbook is in
[tools/vba-projects.json](https://github.com/danielep71/K-SACCR/blob/main/tools/vba-projects.json):
fourteen standard modules in a production workbook, 33 in a development
workbook, with the 32 document modules of the 31 sheets (the 30 visible
sheets and the hidden Lists) and `ThisWorkbook`.
The repository records some **known deviations** of the imported prototype
engine: `CORE_Engine` and `CORE_Util` read and write worksheets from
`src/core`, `M_Main` and `M_Ribbon` are standard modules kept with the
workbook glue, and the engine calls the public formula module. Separating the engine from Excel I/O is
planned in [#220](https://github.com/danielep71/K-SACCR/issues/220)
(v1.4.0, per the README roadmap at `v1.3.5`).

---

## 🔌 Entry points

| Entry point | Kind | Shows a message? | Returns / does |
| --- | --- | --- | --- |
| `RunSACCR` | Command macro (Ribbon) | Yes | Full run; opens Results, or Checks when the run stops |
| `ValidateInputs` | Command macro (Ribbon) | Yes | Validation only; opens Checks |
| `ClearOutputs` | Command macro (Ribbon) | No (C4 records the time) | Empties the outputs; the active sheet stays |
| `ExportEvidence` | Command macro (Ribbon) | Yes (save dialog) | Evidence CSV |
| `ExportTradesCsvTemplate`, `ExportNettingSetsCsvTemplate` | Command macros (1.1.0; Ribbon from 1.2.0) | Yes (save dialog) | Blank CSV template of the contract |
| `ImportTradesCsv`, `ImportNettingSetsCsv` | Command macros (1.1.0; Ribbon and staging buttons) | Yes (file dialog; asks before replacing changes) | Load a CSV file onto its staging sheet |
| `ValidateStaging` | Command macro (1.1.0; Ribbon and staging buttons) | Yes | Validate the staging sheets; findings on Checks |
| `CommitImport` | Command macro (1.1.0; Ribbon and staging buttons) | Yes (confirmation, Cancel by default) | Replace the input sheets with the staged rows |
| `ExportImportSpecification` | Command macro (1.1.0; Ribbon and staging buttons) | Yes (save dialog) | The CSV import specification page |
| `RestoreRegulatoryParameters` | Command macro (1.2.0, Ribbon) | Yes (confirmation, Cancel by default) | Write the regulatory parameter set back to Params |
| `CheckTradesCsv`, `CheckNettingSetsCsv` | Macros (1.1.0), from the Macros dialog | Yes | Check a file against the contract; write nothing |
| `ProtectWorkbook` | Macro (1.1.0) | No | Protect every sheet and the structure again; `Auto_Open` and every operation run it |
| `RunSACCR_Silent` | Function | No: messages to the Immediate window, failures **raised** to the caller | Result line |
| `ValidateInputs_Silent`, `ClearOutputs_Silent` | Functions (1.1.0) | No, as `RunSACCR_Silent` | Result line with `operation=validate` (same fields as a run) or `operation=clear` (only `cleanup`) |
| `ExportEvidence_Silent(filePath)` | Function | No | `RESULT=OK; lines=…; file=…` or `RESULT=REFUSED; reason=…` |
| `RestoreRegulatoryParameters_Silent()` | Function (1.2.0) | No: no confirmation | `RESULT=RESTORED; parameters=…; factor_rows=…`, `RESULT=UNCHANGED`, `RESULT=REFUSED; reason=…` or `RESULT=FAILED; error=…; rollback=…` |
| `ExportCsvTemplate_Silent(kind, filePath)` | Function (1.1.0) | No | `RESULT=OK; file=…` or `RESULT=REFUSED; reason=…` |
| `ExportImportSpecification_Silent(filePath, [replaceExisting])` | Function (1.1.0) | No | `RESULT=OK; bytes=…; file=…` or `RESULT=REFUSED; reason=…` |
| `ReadCsv_Silent(kind, filePath)` | Function (1.1.0) | No | `RESULT=ACCEPTED; records=…` or `RESULT=REJECTED; findings=…; first=…` |
| `ImportCsv_Silent(kind, filePath, [replaceEdits])` | Function (1.1.0) | No | `RESULT=LOADED`, `REJECTED` or `REFUSED` |
| `ValidateStaging_Silent()` | Function (1.1.0) | No | `RESULT=VALID`, `INVALID` or `REFUSED` |
| `CommitStaging_Silent()` | Function (1.1.0) | No | `RESULT=COMMITTED`, `REFUSED` or `FAILED` (with the put-back outcome) |
| `StagingValidationCurrent()` | Function (1.1.0) | No | `True` while the last `VALID` staging validation still matches the staged rows, the input sheets and Params |
| `ResultsStatus()` | Function | No | `CURRENT`, `EDITED` (from 1.0.1; from 1.1.0 also after a staging validation), `STALE` or `NONE` |
| `ResultsStatusText(…)`, `ReconciliationStatusText(…)`, `TradeReconciliationStatusText(…)` | Worksheet functions | No | The status cells C5 |
| `ExportReport`, `ExportReport_Silent(filePath)`, `DownloadClosingPrices`, `DownloadClosingPrices_Silent`, `RebaseFxTable_Silent`, `ImportCounterpartiesCsv`, `ClearCounterparties`, `ImportBankCsv_Silent`, `ClearBank_Silent`, `SetNavigationBar_Silent`, `ShowSheetHelp`, `OpenDesktopPreview` | Macros and functions (1.3.0 and 1.3.5) | Commands yes; `_Silent` functions no | See [Workbook Guide › What each command does](Workbook-Guide#what-each-command-does) and [INSTALLATION.md › Automation entry points](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#automation-entry-points) |

`RunSACCR_Silent` restores its silent flag also when the run raises; the
silent entry points activate no sheet. The macros and the Ribbon callbacks
are not part of `docs/PUBLIC_API.txt`. `kind` is `Trades` or
`NettingSets`. `tools/Check-SACCR-Protection.ps1` drives the workbook through
the silent entry points for the protection checks (see
[Validation Approach](Validation-Approach)). The full result lines are in
[INSTALLATION.md › Automation entry points](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#automation-entry-points).

### The result line

For the demonstration portfolio with the bank figures of the reconciliation
screenshot, entered on the bank sheets, which the template ships empty, the
repository records at `v1.3.5`:

```text
RESULT=OK; operation=run; errors=6; warnings=0; trades_used=62; trades_read=65; economic_trades_used=62; economic_trades_read=65; incomplete=2; total_ead_crr=48696280.320911; total_ead_bcbs=40784020.3398879; inputs=6423AAF0; run_class=REGULATORY; reconciliation=DONE; trade_reconciliation=NONE; year_convention=365; calendar=TABLE; weekend_mask=96; holiday_table=empty; fx_source=Manual; codes=TR-SHIFTED-PRICE,TR-OTHER-REGIME,TR-FACTOR-REGIME,TR-MATURED,NS-TRADE-INCOMPLETE; cleanup=PASS
```

| Key | Meaning |
| --- | --- |
| `RESULT` | `OK` (completed) or `STOPPED` (inputs could not be loaded; see Checks) |
| `operation` | `run` (the silent entry point always runs) |
| `errors`, `warnings` | `ERROR` and `WARNING` lines on Checks |
| `trades_used`, `trades_read` | Legs (rows) used and read |
| `economic_trades_used`, `economic_trades_read` | Economic trades, each counted once |
| `incomplete` | Netting sets whose EAD was withheld (`INVALID` or `INCOMPLETE`) |
| `total_ead_crr`, `total_ead_bcbs` | Totals of each regime's `VALID` sets, 0 when none; never added together. Numbers always use a decimal point |
| `inputs` | Input fingerprint, as in Results C4 |
| `run_class` | `REGULATORY` or `WHAT-IF` |
| `reconciliation`, `trade_reconciliation` | `DONE`, `NONE`, `FAILED` or `UNAVAILABLE` |
| `year_convention`, `calendar`, `weekend_mask`, `holiday_table` (from 1.3.0; `weekend_mask` from 1.3.5) | How the dates became years: the days of the conventional year, the calendar, the days of the weekend, and the table of closing days (`unused` with `TARGET`, `empty`, or its number of entries and fingerprint) |
| `fx_source` (from 1.3.0) | Where the FX rates came from: `ECB reference rate of …` or `Closing price of …`, `Manual (edited after … download)`, or `Manual` |
| `codes` (from 1.3.0) | The distinct diagnostic codes of the errors and warnings on Checks, comma-separated; empty when there are none |
| `cleanup` | `PASS` when Excel's settings were restored; in silent mode a cleanup failure raises `ERR_CLEANUP_FAILED` with the line in its description |

With the template's empty bank sheets, a fresh run reports
`reconciliation=NONE`; the bank figures do not enter the input fingerprint.
The fingerprint is that of a workbook built from the 1.3.5 template, whose
input headers and counterparties it covers, so the same inputs can give
another fingerprint in another version: the clearing-role header of 1.2.0
(#560) changed it from `3B2754CA` (1.0.2 and 1.1.0) to `119D94E2`, and the
1.0.1 release workbook gave `7B68D18F`.

---

## 🧯 Error constants you can meet

Errors raised by the workbook macros are in the project range
`vbObjectError + 2048` to `+ 4095`. A command macro shows them as
`Unexpected error <number>: <description>` (except the two marked †, shown
by their description alone); `RunSACCR_Silent` raises them unchanged.

| Constant | Number | When |
| --- | --- | --- |
| `ERR_RUN_ACTIVE` † | `vbObjectError + 2049` (−2147219455) | `An SA-CCR operation is already running.` |
| `ERR_CLEANUP_FAILED` | `+ 2050` (−2147219454) | Excel settings could not be restored (silent mode) |
| `ERR_CHECKS_WRITE` † | `+ 2053` (−2147219451) | The Checks sheet could not be written; results withdrawn |
| `ERR_PARAMS_LAYOUT` | `+ 2054` (−2147219450) | A Params, bank-setting or table name is missing or broken, so no fingerprint can be taken |
| `ERR_FORMULA_DOMAIN` | `+ 2055` (−2147219449) | A `SACCR_*` function returned an error for inputs the engine had accepted |
| `ERR_RECALC_PENDING` | `+ 2056` (−2147219448) | `Excel did not finish recalculating the inputs, so the operation was not started and the previous results are no longer reported as current.` |
| `ERR_EXPORT_WRITE` | `+ 2057` (−2147219447) | An older evidence file of that name could not be replaced whole; from 1.1.0 also a CSV template or the import specification |
| `ERR_OUTPUT_LAYOUT` | `+ 2058` (−2147219446) | `Workbook name '…_Header' is missing or no longer refers to the first header cell, in column C, of … - rebuild the workbook from the template.` From 1.1.0 also for the NettingSets or Trades table |
| `ERR_CSV_READ` | `+ 2059` (−2147219445) | From 1.1.0: a CSV file is missing or unreadable, its path is malformed, or the kind, file or column is not in the contract |
| `ERR_STAGING_WRITE` | `+ 2062` (−2147219442) | From 1.1.0: a staging sheet or its names are missing, or a sheet is not written as read (for example a value longer than a cell holds) |
| `ERR_PARAMS_WRITE` | `+ 2063` (−2147219441) | From 1.2.0: a Params cell does not read as **Restore parameters** wrote it; Params is put back, and the message or `RESULT=FAILED` says so |

`ERR_INJECTED_FAULT` (+ 2051) and `ERR_TEST_SETUP` (+ 2052) belong to the test
seams and the test runner; the harness uses its own + 2060 and + 2061. Invalid **inputs** are not VBA errors: they are
Checks lines. What to do about each is on [Troubleshooting](Troubleshooting).

---

## 🔗 Related

- [Inputs](Inputs) · [Outputs and Statuses](Outputs-and-Statuses) · [Reconciliation and Evidence](Reconciliation-and-Evidence)
- [Worksheet Functions](Worksheet-Functions) — the formula building blocks
- [Test Catalogue](Test-Catalogue) — the suites that exercise these paths
- Regulation: [SA-CCR Overview](SA-CCR-Overview) · [Potential Future Exposure](Potential-Future-Exposure) · [Basel vs CRR](Basel-vs-CRR)
- [Troubleshooting](Troubleshooting) · [Home](Home)
