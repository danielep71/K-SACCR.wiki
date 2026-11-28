# 🗺️ Workbook Guide

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Sheets](https://img.shields.io/badge/Sheets-19-217346?style=flat-square)
![Ribbon](https://img.shields.io/badge/Ribbon-K--SACCR_tab-0969da?style=flat-square)
![Protection](https://img.shields.io/badge/Protection-every_sheet-1f3a5f?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.2.0-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The template [`src/workbook/SACCR_Template.xlsx`](https://github.com/danielep71/K-SACCR/blob/main/src/workbook/SACCR_Template.xlsx), the [README](https://github.com/danielep71/K-SACCR/blob/main/README.md#how-a-run-works), [RIBBON.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/RIBBON.md) and [WORKBOOK_PROTECTION.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md) govern; where this page differs, the repository wins.

A map of the workbook built from the template at `v1.2.0`: what each of
the 19 sheets is for, where its table starts, the commands of the **K-SACCR**
Ribbon tab and the buttons left on the staging sheets, what the protection
lets you change, and how the workbook tells you whether its results still
describe the inputs. From 1.2.0 the workbook opens on **Home**, its first
sheet, and **README** is the last tab.

---

## 🧭 Sheet map

Every sheet keeps two narrow margin columns (A:B) and two margin rows (1:2);
every table starts in **column C**. Tables are found through **workbook
names**, not fixed rows, so rows can move without breaking the engine.

| # | Sheet | Kind | Table starts at (workbook name) | Holds |
| ---: | --- | --- | --- | --- |
| 1 | `Home` | Start page (from 1.2.0) | — | What K-SACCR calculates and does not cover (C5:D8), the six steps of a run with the commands they use (C10:D17), and a link to every other sheet (C19:D37); no input |
| 2 | `Params` | Input | `Params_Code` (C5), `SF_Table` (C28:K54), `FX_Table` (C57:E62) | Run parameters, supervisory-factor table, FX rates |
| 3 | `NettingSets` | Input | `NettingSets_Header` (C6) | One row per netting set, columns C–S |
| 4 | `Trades` | Input | `Trades_Header` (C4) | One row per trade leg, columns C–AD |
| 5 | `Import_NettingSets` | Staging (from 1.1.0) | `ImportNettingSets_Header` (C9); file, load time, records, status D4:D7 | Netting sets read from a CSV file, as text: `CSV line` in C, values in D–T from row 10 |
| 6 | `Import_Trades` | Staging (from 1.1.0) | `ImportTrades_Header` (C9); file, load time, records, status D4:D7 | Trade legs read from a CSV file, as text: `CSV line` in C, values in D–AE from row 10 |
| 7 | `Results` | Output | `Results_Header` (C6) | One row per netting set, TOTAL rows per regime; run summary C4, status C5 |
| 8 | `HedgingSets` | Output | `HedgingSets_Header` (C5) | Effective notionals and add-ons per hedging set |
| 9 | `Buckets` | Output | `Buckets_Header` (C5) | IR maturity buckets, FX pairs, credit/equity entities, commodity types |
| 10 | `TradeCalc` | Output | `TradeCalc_Header` (C5) | Every trade-level quantity, or the reasons a trade was excluded |
| 11 | `Checks` | Output | `Checks_Header` (C5) | Errors, warnings and information lines of a run, or the findings of a staging validation, each with its Origin |
| 12 | `BankNettingSets` | Input (optional) | `BankNettingSets_Header` (C8); settings D4:D6 | A bank's own figures per netting set |
| 13 | `Reconciliation` | Output | `Reconciliation_Header` (C6); summary C4, status C5 | Bank figures against Results |
| 14 | `BankTrades` | Input (optional) | `BankTrades_Header` (C8); settings D4:D6 | A bank's own figures per trade leg |
| 15 | `TradeReconciliation` | Output | `TradeReconciliation_Header` (C6); summary C4, status C5 | Bank figures against TradeCalc |
| 16 | `TestCatalogue` | Regression | Header row 6, tests in rows 7–34 | 28 reference tests read from Results and TradeCalc |
| 17 | `FormulaTest` | Unit tests | Tolerance E4 (`FormulaTest_Tolerance`), header row 6, tests in rows 7–28 | The `SACCR_*` functions against Excel's own formulas |
| 18 | `Basel_vs_CRR` | Documentation | Header row 5, rows 6–33 | 28 rows comparing CRE52 and the CRR, with the workbook treatment |
| 19 | `README` | Guide | — | How to use, sign and input conventions, methodology summary, sheet list, worksheet functions, scope and limitations, and the reference card picture (heading C78); the last tab from 1.2.0 |

Detailed column lists are on [Inputs](Inputs) (sheets 2–6),
[Outputs and Statuses](Outputs-and-Statuses) (7–11) and
[Reconciliation and Evidence](Reconciliation-and-Evidence) (12–15). The
sheets are listed in the order of their tabs, which is also the order of the
Go to menu.

---

## 🎛️ The K-SACCR Ribbon tab

From 1.2.0 every command is on the workbook's own Ribbon tab, **K-SACCR**
(#213–#216); **Alt, K, S** opens it from the keyboard. The template carries
the tab as its `customUI/customUI14.xml` part, from
[`src/workbook/customUI14.xml`](https://github.com/danielep71/K-SACCR/blob/main/src/workbook/customUI14.xml),
so every workbook built from it has the tab. The tab shows only while the
K-SACCR workbook is the active workbook, and every command acts on that
workbook only. It runs the existing macros of `M_Main` through the callbacks
of `M_Ribbon`; each macro keeps its own protection, refusal while another
operation runs, error handling and every gate of a staging validation, a
commit or an export. The contract, control by control, is
[RIBBON.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/RIBBON.md).

<details>
<summary>Screenshot: the K-SACCR tab</summary>

<br>

![The K-SACCR Ribbon tab, selected among Excel's tabs: the Calculation, CSV import, Evidence, Parameters, Status and Navigate groups; the status reads no results and both staging sheets empty](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Ribbon.png)

</details>

| Group | Controls |
| --- | --- |
| Calculation | Split button **Run**: the button runs **Run SA-CCR**; its menu holds **Run SA-CCR**, **Validate inputs** and **Clear outputs** |
| CSV import | Menu **Import CSV** (**NettingSets file...**, **Trades file...**) · **Validate staging** · **Commit import** · menu **Templates** (**NettingSets template...**, **Trades template...**, **Import specification...**) |
| Evidence | **Export evidence** |
| Parameters | **Restore parameters** |
| Status | Three read-only labels: Results, NettingSets staging, Trades staging |
| Navigate | Split button **Go to**: the button opens Home; its menu lists every sheet |

| Control | Keytip | Macro |
| --- | --- | --- |
| **Run** (split button) · **Run SA-CCR** in its menu | R · R | `RunSACCR` |
| **Validate inputs** | V | `ValidateInputs` |
| **Clear outputs** | C | `ClearOutputs` |
| **NettingSets file...** · **Trades file...** | I, N · I, T | `ImportNettingSetsCsv` · `ImportTradesCsv` |
| **Validate staging** | V | `ValidateStaging` |
| **Commit import** | M | `CommitImport` |
| **NettingSets template...** · **Trades template...** | P, N · P, T | `ExportNettingSetsCsvTemplate` · `ExportTradesCsvTemplate` |
| **Import specification...** | P, S | `ExportImportSpecification` |
| **Export evidence** | E | `ExportEvidence` |
| **Restore parameters** | A | `RestoreRegulatoryParameters` |
| **Go to** (split button) | G | — |

The keytip of a menu entry applies once its menu is open. The labels of the
large buttons are short; the full name is in the screentip. The **Templates**
menu writes blank CSV files or the import specification, which describe input
files; **Export evidence** writes the evidence CSV of a run. They are
different operations.

### What each command does

| Macro | What it does | What it leaves |
| --- | --- | --- |
| `RunSACCR` | Recalculates the workbook, validates every input, calculates, writes Results, HedgingSets, Buckets, TradeCalc and Checks, then both reconciliations | A message box with trades used, total EAD per regime, errors and warnings, run class, the netting sets whose EAD is withheld (split by regime), and the reconciliation lines. From 1.2.0 a completed run opens **Results**, and its message ends `See the Checks sheet for details.` when there are errors or warnings; a run that stops opens **Checks** (#589) |
| `ValidateInputs` | Clears the outputs, recalculates and validates; writes **Checks only** | Message `Validation finished: N error(s), M warning(s).` and **Checks** opened; Results C4 says `outputs cleared: press Run SA-CCR to calculate` |
| `ClearOutputs` | Empties the five output tables and both reconciliations | Results C4 reads `Outputs cleared <time>`; the active sheet stays |
| `ExportEvidence` | Writes the evidence CSV of the current run to a file you choose | Refused with a reason when anything is out of date; see [Reconciliation and Evidence](Reconciliation-and-Evidence) |
| `ExportNettingSetsCsvTemplate`, `ExportTradesCsvTemplate` | Writes the blank CSV template of that sheet, its header line alone, to a file you choose (`K-SACCR_NettingSets_v1.csv`, `K-SACCR_Trades_v1.csv`) | The workbook unchanged |
| `ImportNettingSetsCsv`, `ImportTradesCsv` | Reads a CSV file you choose and writes its records onto the staging sheet as text, each with its CSV line | The staging sheet reads `LOADED`; a structural finding loads nothing. The input sheets, Results and the run fingerprints unchanged |
| `ValidateStaging` | Recalculates, then checks the staged rows of both staging sheets against the CSV contract, each other, the input sheets and Params | Findings on Checks with the Origin `IMPORT`, staged cells with a finding in red, each staging sheet `VALID` or `INVALID`. The input sheets unchanged |
| `CommitImport` | After a confirmation (Cancel is the default), replaces `NettingSets`, `Trades` or both, whole, with the staged rows of a `VALID` validation that still holds | Committed staging sheets read `COMMITTED`; Results C5 reads `OUT OF DATE` until the next run. Calculates nothing |
| `ExportImportSpecification` | Saves the import specification, one HTML page describing both CSV files with an example of each (`K-SACCR_Import_Specification_v1.html`) | The workbook unchanged |
| `RestoreRegulatoryParameters` (from 1.2.0, #357) | After a confirmation that lists every value it overwrites (Cancel is the default), writes the regulatory parameter set `CRE52-CRR-2026-10-09` back to Params, without a maintenance unlock | The reference parameters, `DaysPerYear`, `IRBucketOffset` and the 26 factor rows as in the set; Results C5 reads `OUT OF DATE` and the evidence export refuses until the next run. See [Inputs › Restore parameters](Inputs#restore-parameters-from-120) |

Every operation captures Excel's calculation mode, events and screen updating,
changes them for speed, and restores them as it found them, also after a
failure. A second operation started while one runs is refused
(`An SA-CCR operation is already running.`). The CSV import from end to end
is on [Inputs](Inputs#-ways-to-fill-the-inputs). For callers without the
Ribbon there are silent entry points (`RunSACCR_Silent`,
`ValidateInputs_Silent`, `ClearOutputs_Silent`, `ExportEvidence_Silent`,
`ResultsStatus`, for the CSV import `ReadCsv_Silent`, `ImportCsv_Silent`,
`ValidateStaging_Silent`, `CommitStaging_Silent`,
`ExportCsvTemplate_Silent`, `ExportImportSpecification_Silent`, and from
1.2.0 `RestoreRegulatoryParameters_Silent`); a silent run activates no
sheet. See [How It Works](How-It-Works) and
[INSTALLATION.md › Automation entry points](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#automation-entry-points).
The macros `CheckNettingSetsCsv` and `CheckTradesCsv` (Macros dialog,
**Alt+F8**) check a CSV file against the contract without writing anything,
and `ProtectWorkbook` protects every sheet again after a maintenance unlock.

### Go to

The button of **Go to** opens Home (#329, #330). Its menu lists every sheet in
the order of the sheet tabs, in six titled sections:

| Section | Sheets |
| --- | --- |
| Start | Home |
| Inputs | Params, NettingSets, Trades |
| Staging | Import_NettingSets, Import_Trades |
| Outputs | Results, HedgingSets, Buckets, TradeCalc, Checks |
| Reconciliation | BankNettingSets, Reconciliation, BankTrades, TradeReconciliation |
| Reference and tests | TestCatalogue, FormulaTest, Basel_vs_CRR, README |

Each entry activates the sheet by its CodeName (FormulaTest is `shTests`),
so a renamed sheet tab cannot break it. A sheet the workbook does not have is
reported (`This workbook has no sheet for the Ribbon entry …`) and nothing
changes.

### Status labels

The Status group reads cells and never calculates or writes. The labels
describe the state in words; the controls carry no colour.

| Label | Reads | Shows |
| --- | --- | --- |
| Results | Results C5 | `Results: CURRENT` when the inputs are unchanged since the last run, `Results: OUT OF DATE` when they changed, `Results: NONE` before any run (`Results: UNKNOWN` for any other text in C5) |
| NettingSets staging | Import_NettingSets D7 | `NettingSets staging: ` and the status: `EMPTY`, `LOADED`, `EDITED`, `VALID`, `INVALID`, `OUT OF DATE` or `COMMITTED` |
| Trades staging | Import_Trades D7 | `Trades staging: ` and the same statuses |

Results C5 checks the inputs only, so the tab never shows `EDITED`: detecting
it would mean recomputing the output fingerprint, which a Ribbon callback
does not do. The evidence export still refuses edited results on its own.

### Enabled states

A disabled control is greyed out (#216). The tab decides from the same cells
as the Status labels and from whether an operation is running:

| Control | Enabled when |
| --- | --- |
| Every control | No operation is running |
| **Validate staging** | A staging sheet holds rows: its status is not `EMPTY` |
| **Commit import** | A staging sheet reads `VALID` |
| **Export evidence** | Results C5 says the inputs are unchanged since the last run: not `OUT OF DATE` and not `NONE` |
| Every other control | Always, apart from a running operation |

A status that cannot be read leaves its control enabled: a control is never
disabled on a guess, and the macro decides. The enabled states help the user;
they never replace the macros' own checks. An enabled **Commit import** still
refuses unless the last **Validate staging** found nothing and nothing it
judged has changed since, and an enabled **Export evidence** still refuses
edited outputs, a staging validation on Checks or a stale reconciliation.

### When the tab updates

The labels and enabled states are read again:

- after every operation, once Excel is idle, whether it was started from the
  tab, a staging button or the Macros dialog, and after a change on a staging
  sheet (not in silent mode or while Excel is hidden, as under automation);
- after any cell edit in the workbook, since an input edit recalculates
  Results C5;
- when the workbook or one of its sheets is activated;
- when the workbook is opened again.

In manual calculation C5, and so the Results label, changes only when Excel
recalculates: press **F9**, then select another sheet. The refresh is also
scheduled for a workbook whose file name holds an apostrophe, such as
`O'Brien.xlsm`.

**After a VBA reset.** An unhandled VBA error or an edit of the code resets
the project and with it the Ribbon object the workbook keeps. When the tab
loads, `M_Ribbon` therefore also stores the object's pointer, with the
window handle of the Excel session, in the hidden workbook name
`ksRibbonPointer`; after a reset it rebuilds the object from that pointer
with `RtlMoveMemory` of `kernel32`. The name is written without marking the
workbook as changed, is used only in the session whose handle it holds, and
is removed before every save and put back after it, so no saved file carries
it. Without a usable pointer the tab simply stops updating its labels and
states until the workbook is reopened; its commands still work, and each
still checks its own conditions. `?M_Ribbon.RibbonLoaded()` in the Immediate
window tells whether the session holds or can recover the object.

> 🔐 **One Windows function.** `RtlMoveMemory` is the project's only Windows
> API declaration (`Declare PtrSafe`, with `LongPtr`, in `M_Ribbon`), used
> for this one purpose. Nothing is installed, registered or loaded beyond
> `kernel32`, which every Windows process has: still no add-in, COM component
> or extra VBA reference. See
> [SECURITY.md › Runtime risk surface](https://github.com/danielep71/K-SACCR/blob/main/SECURITY.md#runtime-risk-surface).

**Macros disabled.** The tab is still shown, but nothing on it works: the
commands, the Status labels, the enabled states and **Go to** all need
macros. The workbook stays readable, and the links on Home and the sheet tabs
reach every sheet.

### Buttons on the staging sheets

Since #217 the sheets carry no calculation or export button: the 12 buttons
of 1.1.0 on Trades, Results, TestCatalogue, NettingSets and Reconciliation
are removed, and their commands are on the tab. The 8 buttons of the two
staging sheets stay, next to the rows they act on, and run the same macros as
the tab:

| Sheet | Buttons | Macros |
| --- | --- | --- |
| `Import_NettingSets` | **Import CSV** · **Validate staging** · **Commit import** · **Export import specifications** | `ImportNettingSetsCsv` · `ValidateStaging` · `CommitImport` · `ExportImportSpecification` |
| `Import_Trades` | **Import CSV** · **Validate staging** · **Commit import** · **Export import specifications** | `ImportTradesCsv` · `ValidateStaging` · `CommitImport` · `ExportImportSpecification` |

The buttons call the macros by name and the tab calls them through
`M_Ribbon`, so both work once `M_Main` and `M_Ribbon` are imported.

---

## 🔒 Protection

From 1.1.0 every sheet and the workbook structure are protected, without a
password, in the template and so in every workbook built from it. The
protection holds with macros disabled too. It guards against accidental
edits; it is not a security boundary, and the freshness status, the output
fingerprint and the evidence guards still apply.

### What each sheet lets you change

| Sheet | Cells you can change | Also allowed |
| --- | --- | --- |
| `Home` | None: it holds no input | — |
| `Params` | E6 (`AsOfDate`), E7 (`ReportingCcy`), E23 (`Regime`), and C58:E257: the FX table and the rows below it for added currencies | — |
| `NettingSets` | Columns C:S from row 7 down | Sorting, inserting rows |
| `Trades` | Columns C:AD from row 5 down | Sorting, filtering, inserting rows |
| `Import_NettingSets` | Columns D:T from row 10 down: the staged values | Inserting rows |
| `Import_Trades` | Columns D:AE from row 10 down: the staged values | Inserting rows |
| `Results`, `HedgingSets`, `Buckets`, `TradeCalc`, `Checks` | None | — |
| `BankNettingSets` | D4:D6 (amount scale and tolerances) and columns C:P from row 9 down | Sorting, inserting rows |
| `Reconciliation`, `TradeReconciliation` | None | — |
| `BankTrades` | D4:D6 and columns C:O from row 9 down | Sorting, inserting rows |
| `TestCatalogue` | L7:L34, the expected values | — |
| `FormulaTest` | E4, E7:F28, G9:G28, H13:J21, K15 | — |
| `Basel_vs_CRR` | None | Filtering |
| `README` | None | Opening and closing row groups |

Home is protected like README; its links to the other sheets work all the
same, also with macros disabled. The input columns are unlocked down to the last row of the sheet; their
header rows stay locked. On the staging sheets the `CSV line` column and the
file, load time, record count and status above the staged rows stay locked.
Selecting and copying any cell, a formula included, is always allowed. A
protected sheet refuses typing, pasting or clearing in a locked cell,
deleting rows or columns, inserting columns, formatting cells, and adding,
renaming, moving, hiding or deleting a sheet; to remove an input row, clear
its cells. Filtering works only on `Trades` and `Basel_vs_CRR`, through the
AutoFilter the template gives them.

When the workbook opens with macros enabled, and when **Run SA-CCR**,
**Validate inputs**, **Clear outputs**, **Import CSV**, **Validate staging**,
**Commit import** or, from 1.2.0, **Restore parameters** starts, the macro
`ProtectWorkbook` protects every sheet and the structure again, for the user
interface only, so that the macros write every sheet while you change only
the unlocked cells. The exports leave the protection as it is.

### Maintenance unlock

To change a locked cell on purpose, for example a reference parameter on
Params for a what-if analysis:

1. Work in a copy, and write down the cell, its old value and the reason.
2. Select the sheet and choose **Review › Unprotect Sheet**. No password is
   asked.
3. Make the change.
4. Protect the sheet again: run the macro `ProtectWorkbook` (**Alt+F8**), or
   start the next operation, such as **Run SA-CCR**, which protects every
   sheet first.

The change is kept. A run on changed reference parameters is `WHAT-IF`,
except for the conventions `DaysPerYear` and `IRBucketOffset` (see
[Inputs › Regulatory or what-if](Inputs#regulatory-or-what-if)). To go back,
press **Restore parameters** on the K-SACCR tab, which needs no unlock; a
factor row you added below the factor table must first be removed by hand,
after a maintenance unlock, since the restore refuses while it is there. An
output cell changed during an unlock makes `ResultsStatus()` read `EDITED`
and the evidence export refuse until the next run. Do not unlock a sheet to delete
rows, move columns or rename headers: a changed layout can stop a run. The
full matrix, the limits and the upgrade of an older workbook are in
[WORKBOOK_PROTECTION.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md).

---

## 🎨 Colour conventions

**Sheet style from 1.3.0** (on the release branch, not yet released). Every
sheet follows one style, written down in
[`docs/workbook/sheet-style.json`](https://github.com/danielep71/K-SACCR/blob/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/workbook/sheet-style.json)
and checked twice: by the gate `check_sheet_style` on the template, without
Excel, and by the sheet review of the quick Excel run (#706) on every sheet
after **Clear outputs** and after a run:

- every cell is in **Aptos** and **vertically centered**, including the cells
  a run or Clear outputs rewrites;
- every table header is **bold white 11 pt on navy** (`1F3864`), on every
  sheet, and its row is as tall as its wrapped text;
- each kind of value has one number format: dates `yyyy-mm-dd`, correlations
  as percentages (`0%`), day counts as integers;
- long text (counterparty descriptions, the CSV field names of the staging
  sheets, notes) wraps onto taller rows rather than widening its column;
- gridlines are off, and each tab has the color of its role: navy for Home,
  README and Basel_vs_CRR, gold for Params, NettingSets, Trades and the two
  bank sheets, purple for the staging sheets, blue for the outputs and the
  two reconciliations, green for TestCatalogue and FormulaTest;
- after Clear outputs, TestCatalogue reads `NOT RUN`, with no color, until the
  next run.

The workbook of 1.2.0 and earlier, and the screenshots taken on 2026-10-16
further down this page, still show blue output headers and mixed sizes.

| Convention | Meaning |
| --- | --- |
| **Yellow cells** | Inputs, and from 1.1.0 the only cells the protection leaves editable: no locked cell is yellow. The README sheet says so in step 1 ("only the yellow cells can be changed") and step 2 ("Yellow cells are inputs"), FormulaTest in its note ("on the yellow inputs") |
| **Grey cells** (from 1.1.0) | On Params, the reference regulatory parameters and the values of the factor table: locked. Params says so in its note ("Change the yellow values; the grey ones are regulatory parameters, and a change makes the run WHAT-IF, except for the conventions DaysPerYear and IRBucketOffset.") |
| Dropdowns and input messages | Data validation on Params, the factor and FX tables, NettingSets, Trades and the bank sheets explains each field and offers the allowed codes. The staging sheets have none: their value cells are formatted as text |
| Red staged cells (from 1.1.0) | A staged cell with a finding of the last **Validate staging**; each validation first removes the red marks of the one before |
| Red repeated keys | A repeated key in a keyed column is shown in red (conditional formatting) |
| Bold | The TOTAL rows on Results, and the severity cell of each ERROR line on Checks |
| Red status cell | Results C5 turns red when it reads `OUT OF DATE` |
| Light-red rows | Results rows whose status is `INVALID` or `INCOMPLETE` (conditional formatting, from 1.0.2), so withheld EADs stand out; `VALID`, `NO TRADES` and TOTAL rows are not highlighted |
| Basel_vs_CRR colours | Column G is green when it starts with "Same" and red bold otherwise; column K is black for `VERIFIED` and red bold otherwise (conditional formatting, #296) |

Data validation guides typing but does not protect against pasted values; the
engine checks every input again (see [Inputs](Inputs)).

---

## 🚦 Run status indicators

Results carries two cells above its table:

| Cell | Content | Written by |
| --- | --- | --- |
| **C4** — run summary | `Last run <time> \| reporting date … \| ccy … \| economic trades used … of …, legs … of … \| errors …, warnings … \| regulatory parameters CRE52-CRR-2026-10-09 \| inputs <fingerprint> \| <seconds> s`, plus `\| EAD withheld for N netting set(s): …` when any, split by regime (for example `\| EAD withheld for 2 netting set(s): BCBS 2`, #276). Other forms: `Last validation …`, `Last run … FAILED - …`, `Outputs cleared …` | The macro, at the end of each operation |
| **C5** — status | `Inputs unchanged since the last run (inputs XXXXXXXX); outputs are checked when evidence is exported` (1.0.0: `Results current (inputs XXXXXXXX)`), `OUT OF DATE - inputs changed since the last run; press Run SA-CCR.`, `No results: press Run SA-CCR.` or `Status unavailable: <reason>` | The formula `=ResultsStatusText(SACCR_RunInputs, NettingSets!$C:$S, Trades!$C:$AC, Params!$1:$1048576)` (`$C:$Q` and `$C:$AA` up to 1.0.1) |

C5 is a formula, not a macro write, so Excel recalculates it whenever an input
changes and Undo keeps working. In manual calculation press **F9** to refresh
it. Reconciliation C5 and TradeReconciliation C5 work the same way for the
comparison with the bank's figures. Each staging sheet shows its own status
in D7 (`EMPTY`, `LOADED`, `EDITED`, `VALID`, `INVALID`, `OUT OF DATE`,
`COMMITTED`). From 1.2.0 the Status group of the K-SACCR tab shows Results
C5 and both D7 cells in words, from any sheet (see
[Status labels](#status-labels)). Details are on
[Outputs and Statuses](Outputs-and-Statuses).

---

## 📚 Sheet by sheet

### Home

The first sheet from 1.2.0 (#330), on which the workbook opens. It says what
K-SACCR calculates and what it does not cover, lists the six steps of a run
(check Params, enter the inputs, validate, run, read the results, reconcile
and export) with the Ribbon commands they use, says that the commands need
macros enabled, and links to every other sheet, grouped as on the Go to
menu. The links are worksheet hyperlinks, so they work with macros disabled.
Home holds no input and is protected like README.

<details>
<summary>Screenshot: Home</summary>

<br>

![Home sheet: what the workbook does, the steps of a run, and a link to every sheet grouped as inputs, staging, outputs, reconciliation, reference and tests](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Home.png)

</details>

### README

The in-workbook guide, the last tab from 1.2.0: seven "How to use" steps
(enable macros, parameters, netting sets, trades, run, review, regime), the
sign and input conventions (direction, sub-class, risk factor, notional,
dates, nature, options), a methodology summary, the sheet list, the ten
worksheet functions, the scope and limitations, and the one-page EAD
reference card as a picture at the foot of the sheet: the link in D23 jumps
to it (README!C116 from 1.1.0, as the staging sheets moved its rows) instead
of opening GitHub (#283). From 1.1.0, step 1 explains the protection and when
it is applied again, and step 4 gives the CSV import route. From 1.2.0 step 5
reads "On the K-SACCR tab, click "Run" (macro RunSACCR)", with **Validate
inputs** and **Clear outputs** in the Run menu, and step 4 gets the file
layout from **Templates** on the K-SACCR tab or **Export import
specifications**.

<details>
<summary>Screenshot: README sheet</summary>

<br>

![README sheet in the workbook: the seven How to use steps (enable macros, parameters, netting sets, trades, run, review, regime) and the sign and input conventions for direction, sub-class, risk factor, notional, dates, nature and options](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_README_sheet.png)

</details>

### Params, NettingSets, Trades

The three input sheets; every column is described on [Inputs](Inputs). On
Params only the reporting date, the reporting currency, the default regime and
the FX table can be changed; the reference parameters are grey and locked
(see [Protection](#-protection)).

<details>
<summary>Screenshots: Params, NettingSets and Trades</summary>

<br>

![Params sheet: reporting date and currency, alpha, multiplier floor, MPOR floors, IR correlations, default regime and CRR lambda thresholds, each with its CRE52 or CRR reference](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Params.png)

![NettingSets sheet: the five CRE99 examples and further illustrative netting sets, with margining, clearing role, MPOR, collateral and regime override columns](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_NettingSets.png)

![Trades sheet: one row per trade leg with netting set, asset class, sub-class, risk factor, instrument, direction, option type, nature, notional, MtM and dates](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Trades.png)

</details>

### Import_NettingSets, Import_Trades

The two staging sheets (from 1.1.0), after Trades. **Import CSV** loads a
CSV file onto one of them as text, exactly as written, for checking and
correction before **Commit import** replaces `NettingSets` or `Trades` with
it. D4:D7 hold the source file, the load time, the record count and the
status; row 8 holds the CSV column names, row 9 the sheet headers, and the
staged rows start at row 10, each with its `CSV line` in column C.
**Run SA-CCR** and **Validate inputs** never read these sheets. The template
ships them `EMPTY`. From 1.2.0 the clearing-role header of Import_NettingSets
(G9) reads as on NettingSets (#560). See [Inputs › Ways to fill the inputs](Inputs#-ways-to-fill-the-inputs).

<details>
<summary>Screenshots: Import_NettingSets and Import_Trades after Import CSV of the example files</summary>

<br>

![Import_NettingSets sheet after Import CSV of the example file: the buttons, the source file, the time it was loaded, three records, the status LOADED, the CSV field-name row and the three staged netting sets as text, each with its CSV line](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Import_NettingSets.png)

![Import_Trades sheet after Import CSV of the example file: the buttons, the source file, the status LOADED, the CSV field-name row and the staged trade legs as text, each with its CSV line](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Import_Trades.png)

</details>

### Dashboard

The first output tab from 1.3.0 (#675): the last run on one page. Cards give EAD, RC and PFE per regime and the share of the ten largest netting sets; tables and bar charts follow, by counterparty sector, clearing role and asset class, with the largest netting sets, the maturity profile, data quality and the reconciliation. Amounts are in units of the reporting currency (#810). **Run SA-CCR** writes it and **Clear outputs** empties it; nothing on it can be typed into. **Export report** opens the formatted run report with it (#259).

<details>
<summary>Screenshots: Dashboard after the demonstration run</summary>

<br>

![Dashboard after a run of the demonstration portfolio: cards for EAD, RC and PFE per regime and the share of the ten largest netting sets, the run and its fingerprint, the key figures per regime, the counts, the units, and EAD by counterparty sector with its chart](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Dashboard.png)

![Dashboard after the same run, lower part: the further tables per regime with their bar charts](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Dashboard_Charts.png)

</details>

### Results, HedgingSets, Buckets, TradeCalc, Checks

The five output tables, cleared at the start of every operation and rewritten
by **Run SA-CCR**; **Validate staging** rewrites Checks only, with the Origin
`IMPORT`. Nothing on these sheets can be typed into. Read them top-down:
Results for the netting set, then HedgingSets and Buckets for aggregation,
then TradeCalc for each trade, and Checks for everything rejected or assumed.
See [Outputs and Statuses](Outputs-and-Statuses).

<details>
<summary>Screenshots: Results (EAD part) and Checks after the demonstration run</summary>

<br>

![Results sheet after a run, right part: aggregate add-on, multiplier, PFE, alpha, margined EAD, unmargined cap, EAD, cap applied and status per netting set; two netting sets are INCOMPLETE because trades were rejected](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Results_EAD.png)

![Checks sheet after the demonstration run: six ERROR lines, four for the three trades excluded, with their Trades row and reason, and two for the netting sets whose EAD is withheld](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Checks.png)

</details>

### BankNettingSets, Reconciliation, BankTrades, TradeReconciliation

Optional. Enter a bank's own figures; **Run SA-CCR** compares them with
Results and TradeCalc. The bank figures, the amount scale and the tolerances
are editable; the two reconciliation sheets are locked outputs. The template
ships both bank sheets **empty**. See
[Reconciliation and Evidence](Reconciliation-and-Evidence).
**ReconSummary**, after TradeReconciliation, sums both reconciliations per measure over the rows compared.

<details>
<summary>Screenshots: BankNettingSets, Reconciliation and ReconSummary</summary>

<br>

![BankNettingSets sheet: the buttons Import CSV, Export CSV template and Clear bank figures, the amount scale, absolute and relative tolerance, and the bank's EAD for BCBS-EX1 and BCBS-EX3 and a row for an unknown netting set, each with its comment](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_BankNettingSets.png)

![Reconciliation sheet: tiles with the counts of each result, the measure shown (EAD) and the sums of the two rows compared, 5,869.47 for the bank and 5,974.09 for the calculator; the bank's EAD for BCBS-EX1 is a MATCH, for BCBS-EX3 a DIFFERENCE of 104.62 (1.9740%, beyond the relative tolerance of 1%), an unknown bank netting set is MISSING IN CALCULATOR, and every other netting set is NOT IN BANK FILE, each with its note](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Reconciliation.png)

![ReconSummary sheet: one row per measure of the two reconciliations, with the rows shown, the count of each result and, over the rows compared, the sums of the bank's and the calculator's amounts and the sum and the largest of the absolute differences](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_ReconSummary.png)

</details>

### TestCatalogue

28 reference tests (T01–T28), each reading one output cell by netting-set or
trade ID and column header with `INDEX`/`MATCH`, and comparing it with an
expected value and tolerance; E36 summarises (`28 passed, 0 failed of 28` on
the recorded run). The sheet reads the demonstration portfolio, in which the
CRE99 amounts are entered in thousands; values shown are those of the last
run. Only the expected values (L7:L34) can be changed. See
[Test Catalogue](Test-Catalogue).

### FormulaTest

22 unit tests (rows 7–28) of the ten `SACCR_*` functions against the same
rule written with Excel's own functions, with a tolerance in E4. The
tolerance and the yellow test inputs can be changed. See
[Worksheet Functions](Worksheet-Functions).

<details>
<summary>Screenshots: TestCatalogue and FormulaTest</summary>

<br>

![TestCatalogue sheet: 28 reference tests with area, source, source status, regime, the output cell read, expected value, tolerance, engine value, difference and PASS; summary 28 passed, 0 failed](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_TestCatalogue.png)

![FormulaTest sheet: unit tests of the SACCR_ worksheet functions, each with its inputs, the value recomputed with Excel's own functions, the function's value, the relative difference, PASS and the CRE52 or CRR rule](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_FormulaTest.png)

</details>

### Basel_vs_CRR

28 numbered rows, each with the area, the Basel CRE52 rule, the EU CRR rule,
whether they are the same or different, the effect on the numbers, the
workbook treatment, the tests that cover it and the source-check status. In
1.0.2 (#389) eight rows were completed or qualified and three added (equity
and commodity adjusted notional, variable notional or quantity, multiple
exchanges and leverage); the Source check header says that it records a text
check, not numerical validation. Its header names the texts compared: the CRR consolidated version of 26/06/2026,
Delegated Regulation (EU) 2021/931 as amended by (EU) 2025/855, the EBA Q&A,
CRE52 with its FAQs and the CRE99 examples. The regulation section of this
wiki explains the differences: [Basel vs CRR](Basel-vs-CRR).

<details>
<summary>Screenshot: Basel_vs_CRR, first 11 rows</summary>

<br>

![Basel_vs_CRR sheet, first 11 comparison rows: for each area the Basel CRE52 rule, the EU CRR rule, whether they differ, the effect on the numbers, the workbook treatment, the tests that cover it and the source check](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Basel_vs_CRR.png)

</details>

> ℹ️ The screenshots were taken in Excel for Windows on
> 2026-10-16 with the demonstration portfolio, except Basel_vs_CRR, retaken on
> 2026-10-17 and on 2026-10-20 after the revision of its rows. They do not show
> the input columns and the Results highlight added in 1.0.2, nor the 1.1.0
> changes (the staging sheets, the Origin column of Checks and the grey
> reference parameters on Params), nor those of 1.2.0: the Home sheet, the
> K-SACCR tab, the calculation and export buttons removed from the sheets and
> the new NettingSets clearing-role header. Their numbers follow that
> machine's regional settings (decimal comma); the workbook itself reads and
> writes locale-independent values.

---

## 📸 Screenshots

Four sheets as the documentation screenshots of release 1.3.0 picture them: taken in Excel for Windows on 2026-11-27 by `tools/Take-SACCR-Screenshots.ps1` (#616), after the run of the demonstration portfolio, the Reconciliation with sample bank figures. [docs/assets/README.md](https://github.com/danielep71/K-SACCR/blob/main/docs/assets/README.md#-screenshots) lists every image with its commit and content. Click a picture for full size.

| Dashboard | Results |
| --- | --- |
| [<img width="420" alt="Dashboard after a run of the demonstration portfolio: cards for EAD, RC and PFE per regime and the share of the ten largest netting sets, the run and its fingerprint, the key figures per regime, the counts, the units, and EAD by counterparty sector with its chart" src="https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Dashboard.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Dashboard.png) | [<img width="420" alt="Results sheet after a run, right part: aggregate add-on, multiplier, PFE, alpha, margined EAD, unmargined cap, EAD, cap applied and status per netting set; two netting sets are INCOMPLETE because trades were rejected" src="https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Results_EAD.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Results_EAD.png) |
| **Checks** | **Reconciliation** |
| [<img width="420" alt="Checks sheet after the demonstration run: six ERROR lines, four for the three trades excluded, with their Trades row and reason, and two for the netting sets whose EAD is withheld" src="https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Checks.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Checks.png) | [<img width="420" alt="Reconciliation sheet: tiles with the counts of each result, the measure shown (EAD) and the sums of the two rows compared, 5,869.47 for the bank and 5,974.09 for the calculator; the bank's EAD for BCBS-EX1 is a MATCH, for BCBS-EX3 a DIFFERENCE of 104.62 (1.9740%, beyond the relative tolerance of 1%), an unknown bank netting set is MISSING IN CALCULATOR, and every other netting set is NOT IN BANK FILE, each with its note" src="https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Reconciliation.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Reconciliation.png) |

--- | --- |
| [<img width="420" alt="Results after the demonstration run: one row per netting set from regime and margining to EAD and status, two INCOMPLETE rows in light red, and the TOTAL CRR and TOTAL BCBS rows" src="https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-Results.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-Results.png) | [<img width="420" alt="Checks after the demonstration run: six ERROR lines with sheet, row, reference, message, origin, code and field" src="https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-Checks.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-Checks.png) |
| **NettingSets** (input) | **Params** (parameters) |
| [<img width="420" alt="NettingSets input sheet: one row per demonstration netting set with margining, clearing role, collateral, threshold, MTA and regime override, under navy headers" src="https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-NettingSets.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-NettingSets.png) | [<img width="420" alt="Params sheet: reporting date, currency and regime in yellow, the grey regulatory parameters, and the supervisory-factor table" src="https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-Params.png">](https://raw.githubusercontent.com/danielep71/K-SACCR/2f0c6852b0a2efe4585021ca8fe0a1b2d134ae26/docs/assets/screenshots/check-369abf4-Params.png) |

---

## 🔗 Related

- [Getting Started](Getting-Started) — build, compile and run
- [RIBBON.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/RIBBON.md) — the Ribbon contract
- [Inputs](Inputs) · [Outputs and Statuses](Outputs-and-Statuses) · [Reconciliation and Evidence](Reconciliation-and-Evidence)
- [How It Works](How-It-Works) — the calculation flow and modules
- [Worksheet Functions](Worksheet-Functions) · [Test Catalogue](Test-Catalogue)
- [Troubleshooting](Troubleshooting) · [Home](Home)
