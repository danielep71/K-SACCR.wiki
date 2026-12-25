# 🚀 Getting Started

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-Windows_64--bit-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![Python](https://img.shields.io/badge/Checks-Python_3.10+-0969da?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.3.5-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md) governs; where this page differs, the repository wins.

This page takes you from a fresh clone to a compiled workbook that has run the
demonstration portfolio and, if you want, the fifteen test suites (the harness
among them). Version 1.3.5 was released on 2026-12-08: you can either
**download the released workbook** (see [below](#-released-workbook)) or
**build** one from the macro-free template and the exported VBA source of one
commit, as the steps after it describe. From 1.2.0 every command is on the
workbook's **K-SACCR** Ribbon tab and the workbook opens on its Home sheet.
Coming from 1.3.0 or 1.2.0? NettingSets has a new last column, Counterparty
ID, and there is a new Counterparties sheet; from 1.2.0 the FX rates are also
the reciprocal and the input headers have moved: see
[Moving inputs from 1.3.0](#-moving-inputs-from-130).

> ⚠️ VBA runs with your Office permissions. Review the source, follow your
> organisation's macro policy, never enable macros in an untrusted workbook,
> and keep **real portfolio data** out of the repository, issues and pull
> requests.

---

## 📦 Released workbook

The [1.3.5 release](https://github.com/danielep71/K-SACCR/releases/tag/v1.3.5)
carries `K-SACCR_1.3.5.xlsm`, a **production** workbook (the template and the
engine and sheet macros of `src/` at `v1.3.5`, without the test modules,
with the demonstration portfolio), the user manual
`K-SACCR_User_Manual_1.3.5.pdf`, `SHA256SUMS.txt` and, from 1.3.0, a Sigstore
signature `<file>.sigstore.json` of each file, made by the workflow **Sign
release assets** with no long-lived key.

1. Download `K-SACCR_1.3.5.xlsm` and `SHA256SUMS.txt`.
2. Check the workbook's SHA-256 in PowerShell, in the download folder, with
   `Get-FileHash .\K-SACCR_1.3.5.xlsm -Algorithm SHA256`; it must equal the
   line for `K-SACCR_1.3.5.xlsm` in `SHA256SUMS.txt` (letter case aside). If
   it differs, delete the file.
3. Optionally, check the signature as well: with
   [cosign](https://docs.sigstore.dev/cosign/system_config/installation/)
   installed and `K-SACCR_1.3.5.xlsm.sigstore.json` downloaded, run in
   PowerShell

   ```powershell
   cosign verify-blob .\K-SACCR_1.3.5.xlsm --bundle .\K-SACCR_1.3.5.xlsm.sigstore.json `
     --certificate-oidc-issuer https://token.actions.githubusercontent.com `
     --certificate-identity-regexp '^https://github\.com/danielep71/K-SACCR/\.github/workflows/release-signing\.yml@refs/(heads/main|tags/v[0-9]+\.[0-9]+\.[0-9]+)$'
   ```

   It must print `Verified OK`; otherwise delete the file. The same command
   checks the user manual and `SHA256SUMS.txt` with their own bundles.
4. Only after the hash check, and if your macro policy allows it, unblock the
   file (right-click → **Properties** → **Unblock**, or
   `Unblock-File .\K-SACCR_1.3.5.xlsm`), open it and enable macros.

The workbook opens on **Home**, protected: only the yellow input cells can be
changed. Check that the Ribbon has a **K-SACCR** tab (**Alt, K, S**) with its
nine groups, Calculation, CSV import, Reconciliation, Evidence, Parameters,
Status, Navigate, COREP and Python app, and that its Status group reads
`Results: NONE` before any run (see [Workbook Guide](Workbook-Guide)).

Then go to step 6, *Run the demonstration portfolio*. Details:
[INSTALLATION.md › Released workbook](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#released-workbook).
To run the test suites, build a **development** workbook from source as below.

---

## 🧭 The route in one table

| Step | What you do | Result |
| ---: | --- | --- |
| 1 | Check the host | Windows desktop Excel, 64-bit |
| 2 | Clone and run `python tools/check.py` | Static gates pass on a clean checkout |
| 3 | Save the template as `.xlsm` | A workbook with the 30 visible sheets and the hidden Lists sheet, the K-SACCR tab and no VBA |
| 4 | Import the VBA (launcher or by hand) | Production or development workbook |
| 5 | **Debug → Compile VBAProject** | No compile error |
| 6 | Press **Run SA-CCR** on the K-SACCR tab | Results for the demonstration portfolio |
| 7 | `Test_RunAll` (development workbook only) | `RESULT=PASS; suites=15; passed=15; failed=0` |

---

## 🖥️ 1. Supported host

Decided in issue [#4](https://github.com/danielep71/K-SACCR/issues/4)
and recorded in [INSTALLATION.md › Supported hosts](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#supported-hosts):

| Host | Support level |
| --- | --- |
| Microsoft 365 or Excel 2016 and later, **Windows, 64-bit** | Supported target; the recorded Excel runs are on this host |
| Same versions, Windows, 32-bit | Best effort: kept compiling, not certified, untested |
| Excel for Mac, Excel for the web, Excel 2013 and earlier | Not supported |

The VBA project uses only the four default references of a new workbook:
*Visual Basic For Applications*, *Microsoft Excel 16.0 Object Library*,
*OLE Automation* and *Microsoft Office 16.0 Object Library*. No add-in, DLL,
COM component or `Scripting.Dictionary` is needed. From 1.2.0 the workbook
declares one function that is part of Windows, `RtlMoveMemory` of
`kernel32`, to keep its Ribbon tab updating after a VBA reset; nothing is
installed (see [Workbook Guide › When the tab updates](Workbook-Guide#when-the-tab-updates)).

| Tool | Needed for |
| --- | --- |
| Git | Cloning |
| Python 3.10 or later | `python tools/check.py` (standard library only) |
| Node.js 20 or later | `python tools/check.py`: the check of the label catalogue |
| Windows PowerShell, as shipped with Windows | The synchronizer `tools/Sync-SACCR-VBA.cmd`; not needed for a manual import |
| Microsoft Excel for Windows | Importing, compiling and running the VBA |

### ⚡ Portfolio size

Measured on 2026-10-17 with the `TEST_Benchmark` module on the
supported 64-bit host
([#291](https://github.com/danielep71/K-SACCR/issues/291)):
synthetic CRR portfolios in netting sets of 500 legs, every leg used and every
netting set `VALID`.

| Legs | Netting sets | Engine run |
| ---: | ---: | ---: |
| 1,000 | 2 | 0.31 s |
| 10,000 | 20 | 1.62 s |
| 50,000 | 100 | 8.50 s |
| **500,000** | **1,000** | **113.93 s** |

- No fixed trade limit: 500,000 is the largest size measured, not a cap. The
  time grows about linearly with the legs; it depends on the machine.
- From 1.3.5 the drop-down lists and input validation cover NettingSets rows
  5 to 10,004 and Trades rows 5 to 100,004, the limits of the CSV files; rows
  below calculate the same way but are entered without validation.
- A CSV import holds at most 10,000 netting sets and 100,000 legs (from 1.3.0
  also 10,000 netting sets and 50,000 legs of bank figures, from 1.3.5 10,000
  counterparties), in files of at most 128 MiB. Loading, validating and committing files at these limits
  has not been timed.
- A used range that reaches far below the data slows every run (1,000 legs
  took 1.79 s with the used range inflated to row 105,005, against 0.33 s):
  delete stray rows, not just their contents, and save.

**Whole steps at bank scale** (phase benchmark of #917, `release/1.3.6`, not
released yet). On 2026-12-24 the `benchmark` mode of the Excel quick check
timed every step a user takes on the pseudo-real portfolio and on ladders cut
from it, each in its own 64-bit Excel (Intel Core i7-1165G7, 16 GB), after
#1054 shortened the end of a run:

| Legs | Run SA-CCR | Validate inputs | Record run | Export report (.xlsx) | Peak memory |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1,000 | 3.1 s | 1.2 s | 0.4 s | 2.4 s | 576 MB |
| 10,000 | 9.1 s | 2.3 s | 1.9 s | 5.0 s | 690 MB |
| 18,159 (pseudo-real) | 17.8 s | 3.4 s | 4.4 s | 9.8 s | 1,068 MB |
| 50,000 | 44.6 s | 7.5 s | 12.0 s | 22.2 s | 2,056 MB |
| 100,000 | 90.6 s | 12.1 s | 25.4 s | 47.5 s | 3,568 MB |

Run SA-CCR here is the whole command (calculation, reconciliations,
Dashboard, Reports, Limits, COREP and status cells), not only the engine; it
took 160.3 s at 100,000 legs before #1054. The `.xlsx` report column is the
run of 2026-12-25, after #1055 (66.8 s on the pseudo-real portfolio and
328.8 s at 100,000 legs before). Against the threshold of 60 s, only Run
SA-CCR exceeds it, at 100,000 legs. Records:
[2026-12-25](https://github.com/danielep71/K-SACCR/blob/release/1.3.6/docs/excel-runs/2026-12-25-benchmark-d6f5e99.md),
[2026-12-24](https://github.com/danielep71/K-SACCR/blob/release/1.3.6/docs/excel-runs/2026-12-24-benchmark-46a301a.md),
[2026-12-23](https://github.com/danielep71/K-SACCR/blob/release/1.3.6/docs/excel-runs/2026-12-23-benchmark-6c87a54.md).

Details: [INSTALLATION.md › Portfolio size](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#portfolio-size).

---

## 📥 2. Clone and check

```sh
git clone https://github.com/danielep71/K-SACCR.git
cd K-SACCR
git switch --detach v1.3.5
python tools/check.py
```

All gates must pass; reports go to the ignored `test-results/` folder. The
gates are static: they never compile VBA or open Excel (see
[Validation Approach](Validation-Approach)). `v1.3.5` is the released source;
for current development, switch to the
[active release branch](https://github.com/danielep71/K-SACCR/blob/main/docs/GOVERNANCE.md#branches)
instead.

Use a **clone**. Do not use **Code → Download ZIP** (the archive omits
repository plumbing, so the checks do not behave as documented) and do not
download single modules through GitHub's **Raw** view: a clone checks the VBA
out with the CRLF line endings the VBE expects, Raw serves the LF form stored
in Git.

---

## 🏗️ 3. Build a workbook from the template

1. Open `src/workbook/SACCR_Template.xlsx` from the checkout.
2. **File → Save As → Excel Macro-Enabled Workbook (`.xlsm`)**, saved
   **outside** the checkout (or in the ignored `test-results/`). Built
   workbooks are never committed.

The template holds the 30 visible sheets and the hidden Lists sheet, the
workbook names, formulas, data validation, the rounded shapes that act as the
buttons of the sheets, the sheet protection and, from 1.2.0, the K-SACCR Ribbon
tab as its `customUI/customUI14.xml` part, and no VBA project. A **Save As**
`.xlsm` keeps the tab. Its demonstration portfolio has 6 synthetic
counterparties, 17 netting sets and 65 trade rows valued on 2026-09-30 in EUR;
from 1.3.0 the bank sheets are empty (see [Inputs](Inputs)).

Decide which kind of workbook you are building:

| Kind | Holds | Use |
| --- | --- | --- |
| **Production** | The fourteen standard modules of `src/` (engine, CSV reader, COREP and Dashboard modules, worksheet functions, FormulaTest, command macros, Ribbon callbacks) and the document modules | A workbook that calculates |
| **Development** | The production modules plus every module of `tests/modules/` | A workbook that runs the test suites, which **rewrite the input and output sheets** |

Never run the test suites in a workbook that holds data you care about.

---

## 🔌 4a. Import with the sync launcher (recommended)

1. In Excel, turn on **File → Options → Trust Center → Trust Center
   Settings → Macro Settings → Trust access to the VBA project object model**.
   The VBA project must not be password-locked.
2. **Close** the workbook.
3. **Drag the `.xlsm` onto `tools/Sync-SACCR-VBA.cmd`**, or run it with the
   workbook's full path:

   ```bat
   tools\Sync-SACCR-VBA.cmd "C:\path\to\K-SACCR.xlsm"
   ```

   Started without a workbook (for example by double-clicking it), the
   launcher builds a **development** workbook instead:
   `test-results\K-SACCR_Development.xlsm`, saved from the template of the
   checkout and filled with every module and the sheet code, without
   questions. It replaces an earlier one on every such run. Open it and go
   to step 5.

The synchronizer then asks two questions:

| # | Prompt | Answers |
| ---: | --- | --- |
| 1 | `Production or development? [P/D]` | **P**: engine, worksheet functions, command macros and Ribbon callbacks. **D**: those plus every test module. Any other answer cancels (exit code 2, workbook unchanged) |
| 2 | `Replace the code of these N sheet module(s) as well? [Y/N]` | Answer **Y** when building from the template. The worksheet modules hold only `Option Explicit`, except those of the two staging sheets, which show `EDITED` after a manual change and refresh their status when activated; from 1.2.0 `ThisWorkbook` refreshes the Ribbon tab and keeps its pointer out of every saved file. **N** with nothing else to import exits with code 2 and changes nothing |

It opens the workbook in its own Excel instance with macros, events,
external-link updates and automatic calculation disabled, checks that sheet
names and code names are unchanged, imports the components that
`tools/vba-projects.json` lists for the chosen mode, saves, and deletes the
temporary `*.pre-vba-sync.*` backup after a successful save (it keeps it on
failure). The window ends with `SUCCESS: SACCR VBA synchronization completed.`,
`NOT CHANGED: nothing was imported; the workbook was not changed.` (exit
code 2) or `FAILED: ... exit code N`, and pauses.

> ℹ️ A **production** synchronization never removes modules. If the workbook
> already holds `TEST_` modules it says so and leaves them; build the
> production workbook again from the template.

The same script can be run directly from the repository root, for example
`powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\Sync-SACCR-VBA.ps1 -WorkbookPath "C:\path\to\K-SACCR.xlsm" -Mode Development -IncludeSheets`
(where scripts are disabled, `.\tools\Sync-SACCR-VBA.ps1` alone is refused;
the bypass applies to that one process).
Full options, including `tools/Sync-SACCR-VBA-Downloads.cmd` for modules
received outside the repository, are in
[tools/README.md › Local VBA synchronization](https://github.com/danielep71/K-SACCR/blob/main/tools/README.md#local-vba-synchronization).

## ✋ 4b. Import by hand

No VBA-project access setting is needed. Open the VBE (**Alt+F11**), check
**Tools → References** shows only the four defaults, then **File → Import
File** in this order (alphabetical within each folder):

| # | File | Component | Workbook |
| ---: | --- | --- | --- |
| 1 | `src/core/CORE_Config.bas` | `CORE_Config` | Both |
| 2 | `src/core/CORE_Corep.bas` | `CORE_Corep` | Both |
| 3 | `src/core/CORE_CsvReader.bas` | `CORE_CsvReader` | Both |
| 4 | `src/core/CORE_CsvSchema.bas` | `CORE_CsvSchema` | Both |
| 5 | `src/core/CORE_Dashboard.bas` | `CORE_Dashboard` | Both |
| 6 | `src/core/CORE_Engine.bas` | `CORE_Engine` | Both |
| 7 | `src/core/CORE_Export.bas` | `CORE_Export` | Both |
| 8 | `src/core/CORE_ImportSpec.bas` | `CORE_ImportSpec` | Both |
| 9 | `src/core/CORE_Reconcile.bas` | `CORE_Reconcile` | Both |
| 10 | `src/core/CORE_Util.bas` | `CORE_Util` | Both |
| 11 | `src/modules/SACCR_Formulas.bas` | `SACCR_Formulas` | Both |
| 12 | `src/workbook/M_FormulaTest.bas` | `M_FormulaTest` | Both |
| 13 | `src/workbook/M_Main.bas` | `M_Main` | Both |
| 14 | `src/workbook/M_Ribbon.bas` | `M_Ribbon` | Both |
| 15–33 | `tests/modules/TEST_*.bas` (Aggregation, Benchmark, Buttons, CaseRunner, Cases, Corep, CsvReader, Dashboard, FormulaRandom, Formulas, Harness, Import, InputValidation, Invariants, Kit, MainState, Reconcile, Report, Suite) | `TEST_*` | Development only |

The Ribbon tab calls every command through `M_Ribbon`; the sheet buttons
(the staging, bank, Counterparties and Params commands, Clear outputs, Help
and the navigation bar toggle) call `M_Main`, and the two FormulaTest buttons
`M_FormulaTest`. Until those modules are imported a click shows that Excel
cannot find the macro.

**Document modules** (`ThisWorkbook.cls` and the `sh*.cls` sheet modules in
`src/workbook/`) are **not imported**: importing would create a new class such
as `ThisWorkbook1`. Open the `.cls` in a text editor, copy the code below the
`Attribute` lines and paste it into the existing module. Only
`shImportNettingSets`, `shImportTrades` and, from 1.2.0, `ThisWorkbook` hold
more than `Option Explicit`: the staging sheets' code shows `EDITED` on a
staging sheet changed by hand, and the events of `ThisWorkbook` refresh the
Ribbon tab and remove its hidden pointer name before every save. The Home
sheet's module is `shHome`; the FormulaTest sheet keeps the code name
`shTests`. Never paste source into arbitrarily named
modules: the component name (`VB_Name`) is part of the contract.

---

## 🧱 5. Compile

In the VBE run **Debug → Compile VBAProject**. It must finish with no error.
A compile error almost always means components from different commits, a
duplicate older copy of a module, or an extra reference (see
[Troubleshooting](Troubleshooting)). Save the workbook.

---

## ▶️ 6. Run the demonstration portfolio

Open the workbook with macros enabled: it opens on Home. Press **Run SA-CCR**
on the K-SACCR tab (named **Run** in 1.2.0 and 1.3.0; before 1.2.0, a button on
Trades, Results or TestCatalogue); the status bar shows its progress. A completed run
opens Results, and the message box reports the economic trades and legs used,
the total EAD per regime, the errors and warnings, and whether the parameters
are the regulatory set; the Status group then reads `Results: CURRENT`. For
the template's portfolio the repository records:

| Figure | Value |
| --- | --- |
| Trades used | 62 of 65 (legs and economic trades alike: the demo has no multi-leg trades) |
| Errors / warnings | 6 / 0 |
| Netting sets with EAD withheld | 2 |
| Total EAD CRR | 48,696,280 (1.0.0 to 1.2.0: 48,595,558) |
| Total EAD BCBS | 40,784,020 |
| Input fingerprint | `6423AAF0` (1.2.0: `119D94E2`; 1.0.2 and 1.1.0: `3B2754CA`; the 1.0.1 release workbook: `7B68D18F`) |
| Day count and FX source (from 1.3.0) | `year_convention=365; calendar=TABLE; weekend_mask=96; holiday_table=empty; fx_source=Manual` |
| Run class | `REGULATORY` (parameter set `CRE52-CRR-2026-10-09`) |

The six errors are deliberate: four lines exclude three trades and two netting sets
(including `DEMO-REJECTED`) have their EAD withheld; the message splits them
by regime (#276):
`EAD withheld for 2 netting set(s) with rejected trades or invalid inputs: BCBS 2.`
The two totals are never added together. Then read [Outputs and Statuses](Outputs-and-Statuses): the
Results status cell C5 should start with `Inputs unchanged since the last run
(inputs 6423AAF0)` (in 1.0.0: `Results current (inputs …)`). The fingerprint
covers the input headers, so the new columns of 1.0.2 changed it although the
demonstration inputs and their EADs did not change; 1.1.0 changed no input
header and kept it, the clearing-role header of 1.2.0 (#560) changed it
again, with the same EADs, and the new input layout of 1.3.0 (#756) changed it again.
In 1.3.5 it also covers Counterparties and `WeekendMask`, so the same inputs
give a different fingerprint in 1.3.5 than in 1.3.0. The bank figures do not
enter it.

<details>
<summary>Screenshot: Results after the demonstration run</summary>

<br>

![Results sheet after a run, left part: one row per netting set with regime, margining, trade count, MPOR, V, C, RC, add-ons by asset class, aggregate add-on and multiplier, and TOTAL CRR and TOTAL BCBS rows](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Results_AddOns.png)

</details>

---

## 🧪 7. Run the tests (development workbook)

In the Immediate window (**Ctrl+G**):

```vb
Test_RunAll
```

It runs the harness and the fourteen suites in turn and prints a summary; the
run of 2026-11-19 recorded in the README ended with:

```text
RESULT=PASS; suites=15; passed=15; failed=0; seconds=126,6
```

The suites rewrite inputs, outputs and Params and restore them afterwards.
Each suite can also be run alone (for example `TEST_Harness.RunTests`); the
summary is an index, not Excel evidence. See [Test Catalogue](Test-Catalogue)
for the suites and [Validation Approach](Validation-Approach) for the evidence
record. For a release, `tools/Certify-SACCR.ps1` builds the development
workbook, compiles it and runs every suite in one command
([EXCEL_EVIDENCE.md › One-command certification](https://github.com/danielep71/K-SACCR/blob/main/docs/EXCEL_EVIDENCE.md#one-command-certification)).

---

## 🔄 Updating a workbook: rebuild-from-template rule

| What changed since your workbook's commit | What to do |
| --- | --- |
| Only VBA | Drag the workbook onto `tools/Sync-SACCR-VBA.cmd` again (or re-import by hand), compile, rerun the tests that apply |
| The template (sheets, columns, headers, workbook names) | **Build a new workbook** from `src/workbook/SACCR_Template.xlsx` and copy your inputs into it. `git diff --stat <old-sha> HEAD -- src/workbook/SACCR_Template.xlsx` shows whether it changed |

The synchronizer changes **code only**: it never migrates sheets, cells,
formulas, names, validation or buttons. The engine finds every input and
output table through the workbook name of its first header cell
(`NettingSets_Header`, `Trades_Header`, `Results_Header`, `Checks_Header` and
the other `*_Header` names). A workbook built from an older template, or one
whose name was deleted, stops with:

```text
Workbook name '…_Header' is missing or no longer refers to the first header cell, in column C, of … - rebuild the workbook from the template.
```

For an output table this is the error `ERR_OUTPUT_LAYOUT`; for an input table
the same text is listed on Checks and the run stops. The cure is the same:
rebuild from the current template. A workbook holding retired module names
(`M_Config`, `M_Engine`, `M_Util`, `M_Formulas` and older test modules) is
refused by the synchronizer before anything changes. A workbook built from a
1.0.2 or earlier template has no staging sheets, no Origin column on Checks
and no protection; a synchronization of its sheet modules stops on the
missing staging modules. A workbook built from the 1.1.0 template has no
Home sheet and no Ribbon tab, and with the VBA of 1.2.0 a run stops at its
NettingSets header F6. A workbook built from the 1.2.0 template has its input
headers on row 6 and no Counterparties sheet, and one built from the 1.3.0
template no Counterparties sheet and no COREP sheets. Rebuild it from the
current template.

### 🔀 Moving inputs from 1.3.0

Version 1.3.5 keeps the layout of Trades, the bank sheets and the existing
columns of NettingSets, and the meaning of every existing setting. Moved as
described here, a 1.3.0 portfolio gives the same EAD in 1.3.5, on the same FX
rates and day count. Move the inputs into a copy of the new workbook, never
the workbook itself:

| Point | What to do |
| --- | --- |
| Demonstration rows | Clear the demonstration rows on Counterparties, NettingSets and Trades (rows cannot be deleted on a protected sheet: clear their cells, or use **Clear counterparties**). The bank sheets are delivered empty |
| Both workbooks are protected | Paste **values only**, column by column under the column of the same meaning, never the header row and never as one block |
| NettingSets | Columns C to T keep their order and meaning. Column U, **Counterparty ID**, is new and optional: leave it blank, or enter the ID of a counterparty of Counterparties |
| Counterparties | A new, optional input sheet: fill it, or leave it empty. No SA-CCR figure reads it; the COREP C 34.06 sheet needs it |
| Params | Move the run settings by their `Code`, the FX rates by currency code and the closing days in their table. `WeekendMask` (E28) is new: leave it blank or at 96 for the days of 1.3.0. `YearConvention` and `Calendar` accept new values; the existing ones keep their meaning |
| Reporting currency and FX table | `ReportingCcy` is now chosen from a list, the euro and the 29 ECB currencies. The FX table holds those 30 currencies with new illustrative rates; TWD is no longer in it (add it below the last row if you need it). Column F, **Pair**, is a locked label. Or press **Download prices** |
| Results | A new column, **EAD pre-CRM** (AD), stands before **Status**, which moves to AE. A process that reads Results by column letter must follow |
| The input fingerprint | It now covers Counterparties and `WeekendMask`, so the same inputs give a different fingerprint in 1.3.5. Compare the two versions by their Results |
| CSV files | NettingSets files of version 1 and 2, written for 1.2.0 and 1.3.0, import into 1.3.5 as they are, with the counterparty ID blank. Trades and bank files are unchanged (version 1). Counterparties have a file of their own. Params is not imported |
| What-if parameters | If you changed a reference parameter deliberately in 1.3.0, make the same change again by a maintenance unlock (the run is then `WHAT-IF`, except for `DaycountConvention` and `IRBucketOffset`); otherwise keep the delivered values, which **Restore parameters** can put back |

A portfolio still in a **1.2.0** workbook is moved first as the manual of
1.3.0 says, then as above. In particular, the FX rates of 1.2.0 are the
reciprocal of those of 1.3.0 and later (from 1.3.0 a rate is the units of the
currency per 1 unit of the reporting currency, and an old FX header is
refused), and from 1.3.0 the headers of NettingSets and Trades are short, on
row 4, with the data from row 5.

Either way, run both workbooks on the same inputs and compare their Results
before relying on the new one. A portfolio from 1.0.2 to 1.1.0 moves as one
from 1.2.0: 1.1.0 and 1.2.0 changed no input column. A portfolio from 1.0.1
or earlier lacks the four input columns of 1.0.2 (NettingSets R:S, Trades
AB:AC, with Comment moved to AD in the layout of that time): leave them blank
for an ordinary netting set or trade (see the
[CHANGELOG](https://github.com/danielep71/K-SACCR/blob/main/CHANGELOG.md)).

To remove K-SACCR, delete the `.xlsm`, any `*.pre-vba-sync.*` backup beside it
and any evidence or CSV files you exported, and turn **Trust access to the VBA
project object model** off again if you enabled it only for the build.

---

## 🔗 Related

- [Workbook Guide](Workbook-Guide) — the 30 sheets and the K-SACCR tab
- [Inputs](Inputs) — Params, Counterparties, NettingSets and Trades column by column
- [Outputs and Statuses](Outputs-and-Statuses) — reading Results and Checks
- [Troubleshooting](Troubleshooting) — run stops, launcher messages, macros disabled
- [Test Catalogue](Test-Catalogue) · [Validation Approach](Validation-Approach)
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
