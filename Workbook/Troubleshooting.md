# 🛠️ Troubleshooting

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Host](https://img.shields.io/badge/Host-Windows_Excel_64--bit-217346?style=flat-square)
![Checks](https://img.shields.io/badge/Checks-ERROR_%C2%B7_WARNING_%C2%B7_INFO-d73a49?style=flat-square)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md) (its troubleshooting table) and [tools/README.md](https://github.com/danielep71/K-SACCR/blob/main/tools/README.md#local-vba-synchronization) govern; where this page differs, the repository wins.

Symptoms, what they mean and what to do, grouped by where you meet them.
Message texts are quoted as the code at `v1.3.5` writes them; `…`
stands for the variable part. Suspected security problems go through
[SECURITY.md](https://github.com/danielep71/K-SACCR/blob/main/SECURITY.md),
not issues.

---

## 🔐 Macros and build

| Symptom | Cause | What to do |
| --- | --- | --- |
| The K-SACCR tab is shown but nothing on it works, a staging button does nothing, or "macros have been disabled" | Macros not enabled for the file | Open the `.xlsm` and click **Enable Content**, within your organisation's macro policy. Until then the links on Home and the sheet tabs reach every sheet |
| "Microsoft has blocked macros from running because the source of this file is untrusted" | The file carries the downloaded-from-internet mark | Close it, right-click → **Properties** → tick **Unblock**, reopen (the README sheet's step 1). For the released `K-SACCR_1.3.5.xlsm`, check its SHA-256 against `SHA256SUMS.txt` (and, if you wish, its Sigstore signature) first ([INSTALLATION.md › Released workbook](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#released-workbook)) |
| A Ribbon command or a staging button says the macro cannot be found | `M_Main` or `M_Ribbon` not imported, or the workbook saved as `.xlsx` | Save as `.xlsm`; import `M_Main`, `M_Ribbon` and the other production modules |
| The workbook has no K-SACCR tab | Another workbook is active (the tab shows only while the K-SACCR workbook is active), or the workbook was built from a template older than 1.2.0 | Activate the K-SACCR workbook in desktop Excel for Windows; otherwise build a new workbook from the current template with **Save As** `.xlsm` |
| Compile error or missing procedure | Components from different commits, or an extra reference | Re-import everything from one commit; keep only the four default references |
| "Ambiguous name detected" | A duplicate or older copy of a module (for example `ThisWorkbook1`, or an old `M_Engine`) | Remove the duplicate; never import a `.cls` document module — paste its code |
| A production workbook holds `TEST_` modules | A production synchronization never removes modules | Build it again from the template |
| Garbled accented characters after import | Module copied from a browser or re-saved in another encoding | Import the file from a Git clone |

---

## 🔌 Sync launcher messages

| Message | Meaning | What to do |
| --- | --- | --- |
| `Building a development workbook from src\workbook\SACCR_Template.xlsx` | The launcher was started without a workbook (for example by double-click). It builds `test-results\K-SACCR_Development.xlsm` from the template, replacing an earlier one | Intended for a development workbook. To synchronize your own workbook, drag the closed `.xlsm` onto `tools/Sync-SACCR-VBA.cmd`, or pass its full path |
| `ERROR: Workbook not found:` | The path does not exist | Check the path; quote it if it has spaces |
| `WorkbookPath must point to an .xlsm file.` | An `.xlsx` or other file was given | Save the template as **Excel Macro-Enabled Workbook** first |
| `Cannot access the VBA project. Enable Excel Trust Center > Macro Settings > 'Trust access to the VBA project object model' and ensure the VBA project is not password-locked.` | The setting is off, or the project is locked | Turn the setting on (File → Options → Trust Center → Trust Center Settings → Macro Settings), or import by hand instead; turn it off again afterwards if you enabled it only for the build |
| `Workbook opened read-only. Close any other Excel instance using it.` | The workbook is open elsewhere | Close it in every Excel window and retry |
| `Cancelled: the workbook was not changed.` (exit code 2) | An answer other than P/D, or N to an import confirmation | Run again and answer **P** or **D** |
| `Nothing else to import: the workbook was not changed.` | You answered N to the sheet modules with nothing else to import | Answer Y, or run a full synchronization |
| `NOT CHANGED: nothing was imported; the workbook was not changed.` | The launcher's last line after exit code 2 (a cancel above) | Run again with the answers you want |
| `Workbook document module '…' was not found. Save aborted.` | The workbook lacks a sheet of the current template, such as the staging sheets `Import_NettingSets` and `Import_Trades` of 1.1.0 or the Home sheet (`shHome`) of 1.2.0 | Build a new workbook from the current template |
| `Retired repository component '…' found. Rebuild from the current template and source; no VBA changes have been made.` | The workbook holds a module from an old layout (`M_Config`, `M_Engine`, `M_Util`, `M_Formulas`, …) | Build a new workbook from the current template |
| `Component not listed in tools\vba-projects.json: …` | A `.bas`/`.cls` in `src/` or `tests/modules/` that the manifest does not list | Use a clean checkout of one commit |
| `FAILED: SACCR VBA synchronization returned exit code N.` | Any failure above; the `*.pre-vba-sync.*` backup is kept | Read the message printed before it |

---

## 🛑 Run stops

A run that cannot load its inputs reports `SA-CCR run stopped - see the
Checks sheet.` (`RESULT=STOPPED` in silent mode) and brings Checks forward.
Errors raised by the macros appear as `Unexpected error <number>: …`.

| Message | Cause | What to do |
| --- | --- | --- |
| `Workbook name '…_Header' is missing or no longer refers to the first header cell, in column C, of … - rebuild the workbook from the template.` (`ERR_OUTPUT_LAYOUT` for an output table, a Checks line for an input table) | The workbook was built from a template older than the `*_Header` names (#253), or a name was deleted or moved out of column C | **Rebuild the workbook from the current template** and copy your inputs in; syncing VBA does not add names |
| `Workbook name '…' is missing or no longer refers to a cell (#REF!); every parameter is read through its name.` | A Params name was deleted | Rebuild from the template, or restore the name |
| `Header must be '…' (found …) - a column was inserted, deleted or moved, or the header renamed.` | Columns of NettingSets or Trades changed | Undo the column change; the engine reads by column number |
| The same message for `QCCP (Y/N)` or `Settlement type (N/STM)` | A workbook built from a 1.0.1 or earlier template, run with the VBA of 1.0.2 or later: it lacks NettingSets R:S or Trades AB:AC (from 1.0.2) | Rebuild from the current template and move the inputs by header ([Getting Started › Moving inputs](Getting-Started#-moving-inputs-from-130)) |
| The same message for `Client clearing role (N / CM / CLIENT / CCP; MULTI rejected)`, at NettingSets F6 | A workbook built from the 1.1.0 or an earlier template, run with the VBA of 1.2.0: its header still reads `Client clearing role (N / CM / CLIENT)` (#560) | Build a new workbook from the current template and move the data rows into it, never the header row ([Getting Started › Moving inputs](Getting-Started#-moving-inputs-from-130)) |
| `Excel did not finish recalculating the inputs, so the operation was not started and the previous results are no longer reported as current.` (`ERR_RECALC_PENDING`) | The pre-run recalculation was interrupted (for example with **Esc**) or did not finish | Let Excel finish (F9 in manual calculation), then **Run SA-CCR** again |
| `The workbook uses the 1904 date system, which is not supported. Clear 'Use 1904 date system' in File > Options > Advanced and check the dates.` | The workbook (often one that came from a Mac) uses the 1904 system | Clear the option **and check every date**, as the message says: the same serial number means a different date in the two systems (about four years apart) |
| `Rate of the reporting currency must be 1 (found …): rates are units of the currency per 1 unit of the reporting currency, so that of the reporting currency is 1. After a change of the reporting currency, accept the rebase of the FX table the workbook offers, press Download prices, or divide every rate by that of the reporting currency.` (`FX-REPORTING-RATE`; up to 1.2.0 the rates were units of the reporting currency per unit) | The FX table gives the reporting currency a rate other than 1, typically after `ReportingCcy` was changed without a rebase | Accept the rebase offered when you change the reporting currency, press **Download prices**, or divide every rate by that of the reporting currency |
| A run stops with `PRM-DAYCOUNT`, `PRM-CALENDAR`, `PRM-WEEKEND` or `PRM-HOLIDAY` (from 1.3.0 and 1.3.5) | A `YearConvention` or `Calendar` outside its list, `TARGET` with a reporting date before 1999, a weekend mask of 127 or not a whole number from 0 to 126, or an entry of the table of closing days that is not a date | Correct the cell the message names on Params |
| `Reporting date missing or not a date (enter a date, or text in the form yyyy-mm-dd; found …)` | `AsOfDate` blank or locale-dependent text | Enter a real date or `yyyy-mm-dd` |
| `Reporting currency must be three letters A to Z, e.g. EUR (found …)` / `Reporting currency missing.` | `ReportingCcy` invalid | Enter a three-letter code |
| `… must be from … to … (found …).` | A Params value outside its range | Correct it (see [Inputs](Inputs)) |
| `Parameter listed twice with different values (rows … and …).` | A code appears twice on Params | Delete one row |
| `… row below a blank row - not read; remove the blank row.` | A blank row inside `SF_Table` or `FX_Table` | Remove the blank row |
| `The IR bucket correlations … do not form a valid correlation matrix …` | Inconsistent `IRCorrBucket*` values | Restore 0.7 / 0.7 / 0.3 or a valid set |
| `No netting sets defined.` / `No valid netting sets.` / `No trades found.` | Empty or fully invalid inputs | Enter inputs |
| `An SA-CCR operation is already running.` | A command or button used during a run (the tab disables its commands while one runs) | Wait for the first operation |
| `The Checks sheet could not be written (…); results withdrawn. Unprotect or repair the Checks sheet and run again.` (`ERR_CHECKS_WRITE`) | Checks could not be written; the reason is in the brackets | Unprotect or repair Checks and run again |
| `Excel settings could not be restored: …` | Calculation mode, events or screen updating could not be put back | Check them under Formulas → Calculation Options; restart Excel if needed |

---

## 🚩 Common Checks messages

### Rejected trades (`ERROR`, Sheet `Trades`)

From 1.3.0 a rejected trade gets one `ERROR` line for each rule it breaks,
each with its code (such as `TR-MATURED`) and the reason as its message; up to
1.2.0 one `Trade excluded: …` line joined every reason. Its netting set becomes
`INCOMPLETE` and its EAD is **withheld** — fix the trade rather than reading
an EAD from the rest.

| Reason in the message | What to do |
| --- | --- |
| `trade has matured (maturity <= reporting date)` | Remove the trade or correct M / the reporting date |
| `MtM missing (enter 0 if the trade has no value)` | Enter the MtM, 0 if none |
| `unknown netting set '…'` | Add the netting set or correct the ID |
| `duplicate Trade ID (first used on row …)` | Give each leg a unique ID |
| `… is not a date (found …)` | Enter a date or `yyyy-mm-dd`, not locale text |
| `no FX rate for notional currency '…'` / `no FX rate for currency '…' of the pair …` | Add the currency to the FX table |
| `notional currency '…' is not a currency of the pair …` | Enter the notional of one leg, in that leg's currency |
| `FX option must be entered in market quote order as …` | Enter e.g. `USD/JPY`, not `JPY/USD`, with price and strike in that quote |
| `an interest-rate or credit option needs the start date S of its underlying …` | Enter the swaption's exercise date (earliest if Bermudan) or the cap/floor's first period start |
| `option expiry is after the maturity date …` / `option has expired` | Correct T or M |
| `price and strike must be > 0 after lambda shift (BCBS: enter lambda per CRE52.40 FAQ)` | Under BCBS, enter a Lambda shift on the trade |
| `notional must not be negative (use Direction for the sign)` (1.1.0: `notional must be positive …`) | Enter the notional unsigned and give the sign in Direction. From 1.2.0 a notional of 0 is accepted (#561) |
| `asset class OT (other risks) exists only under CRR …` | Map the trade to its primary risk driver's class under BCBS, or use CRR |
| `no supervisory factor for '…' (check sub-class)` | Use a sub-class that exists in the factor table for the regime |
| `interest-rate risk factor must be a 3-letter currency code such as EUR, or EUR-INFL for inflation` | Correct the risk factor |
| `exactly one leg must be the MtM leg (MtM leg = Y), found …` / `… must be 0 (found …)` / `its legs are in different netting sets (…)` | Fix the economic trade: one Y leg carrying the MtM, the others N with MtM 0, all in one netting set |
| `a settled-to-market trade (STM) needs its next reset date` / `a next reset date is given but the settlement type is not STM …` / `settlement type must be N, STM or blank (found …)` (from 1.0.2) | Enter `STM` with its reset date, or clear the reset date of an ordinary trade |
| `next reset date must be after the reporting date (the MtM is the value after that day's settlement)` / `next reset date is after the maturity date` (from 1.0.2) | Enter the first reset after the reporting date, not after M; M stays the contractual maturity |
| `its legs have different settlement types (…)` / `its legs have different next reset dates` (from 1.0.2) | Give every leg of the economic trade the same settlement type and reset date |
| `Row has trade data but no Trade ID - trade rejected.` | Give the row an ID, or clear it completely |

### Withheld netting sets (`ERROR`, `EAD withheld: …`)

| Message | Status on Results | What to do |
| --- | --- | --- |
| `EAD withheld: N trade(s) rejected - see the Trades messages.` | `INCOMPLETE: N of M trade(s) rejected` | Fix the rejected trades listed above it |
| `EAD withheld: N invalid netting-set field(s).` | `INVALID: N input error(s)` | Fix the NettingSets fields reported for that ID (Y/N flags, negative TH or MTA, regime, MIXED/SHARED, VM on an unmargined set, the CCP columns, …) |
| `QCCP (Y/N) is required for Client clearing role CCP.` / `CCP retains VM (Y/N) is required for Client clearing role CCP.` (from 1.0.2) | `INVALID: N input error(s)` | Enter `Y` or `N` in R and S of the `CCP` netting set |
| `QCCP applies only to Client clearing role CCP - leave it blank (found …).` / `CCP retains VM applies only to Client clearing role CCP - leave it blank (found …).` (from 1.0.2) | `INVALID: N input error(s)` | Clear R and S on every netting set that is not `CCP` |
| `CCP retains VM is Y on an unmargined netting set: variation margin needs Margined = Y.` (from 1.0.2) | `INVALID: N input error(s)` | Set Margined = Y, or S = N |
| `A multi-level client structure is not supported (CRE54.14(3); CRR Art. 305(4)).` (from 1.0.2) | `INVALID: multi-level client structure, not supported` | Role `MULTI` is not calculated; K-SACCR does not model multi-level client structures |
| `Trade … is settled-to-market (STM) in a margined netting set: STM requires unmargined treatment; mixed margined/unmargined netting sets are not supported (CRE52.74; CRR Art. 274(4)) - netting set INVALID, EAD withheld.` (from 1.0.2) | `INVALID: STM requires unmargined treatment; mixed margined/unmargined netting sets are not supported` | Enter settled trades in an unmargined netting set; do not declare daily VM as `STM` |
| `Reference '…' … on another trade of the netting set - netting set INVALID, EAD withheld.` | `INVALID` | Give the entity or commodity one sub-class |
| `IRBucketOffset is FALSE, but the CRR allows only the formula with offsets across maturity buckets (Art. 280a(3)) - netting set INVALID, EAD withheld.` | `INVALID` | Set `IRBucketOffset` to TRUE, or use BCBS |
| `Netting set ID listed twice - row ignored and EAD withheld.` | `INVALID` | Make the IDs unique |
| `VM received on an unmargined netting set …` / `VM posted on an unmargined CRR netting set …` | `INVALID` | Set Margined = Y (see [Inputs](Inputs)) |

### Warnings

| Message | Meaning |
| --- | --- |
| `What-if: … is … (regulatory …).` / `What-if: factor row … differs from the regulatory set …` / `What-if: alpha override … (regulatory 1.4).` | A parameter, factor row or alpha differs from `CRE52-CRR-2026-10-09`; the run is `WHAT-IF`. Intended for sensitivity runs; for a `REGULATORY` run press **Restore parameters** (from 1.2.0) and clear the alpha overrides, which it leaves as they are |
| `Parameter missing - default … used.` | A blank parameter took its regulatory default |
| `Regime missing - CRR assumed.` | Params `Regime` blank |
| `MPOR override … BD is below the regulatory floor - … BD applied.` | The override is ignored |
| `Remargin frequency … BD is below 1 - daily remargining (1 BD) used.` | 0 read as daily |
| `Netting set has … trades, more than 5000: …` | Set the large/illiquid flag if the previous quarter also exceeded 5,000 |
| `lambda input ignored under CRR - RTS lambda applied` | Under CRR, IR and commodity options take the computed RTS lambda; a different value entered is ignored |
| `FX rate missing or not positive - currency ignored.` | That currency cannot be used |

---

## 🔒 Workbook protection

Every sheet and the workbook structure are protected, without a password.
Excel refuses a blocked edit with its own message. See
[WORKBOOK_PROTECTION.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md).

| Symptom | Cause | What to do |
| --- | --- | --- |
| Excel refuses to change a cell | The cell is locked: a header, a formula, an output cell, a grey Params value or a staging status | Change only the yellow input cells |
| A row cannot be deleted, or a column inserted, resized or formatted | Not allowed on a protected sheet | Clear the row's cells instead of deleting it; change the layout only by a deliberate maintenance unlock |
| A sheet cannot be added, renamed, moved, hidden or deleted | The workbook structure is protected | Leave the structure as it is; no operation of the workbook needs to change it |
| Filtering is refused | Only Trades, Basel_vs_CRR and, from 1.3.0, the five output sheets allow it, through their existing AutoFilter; the two reconciliation sheets are not protected at all | Filter there; a protected sheet cannot get a new AutoFilter |
| A grey reference parameter on Params must change (for a what-if run) | It is locked | In a copy: **Review → Unprotect Sheet**, change it, then run `ProtectWorkbook` or simply the next operation, which protects again. The run is `WHAT-IF`, except for `DaycountConvention` (up to 1.2.0 `DaysPerYear`) and `IRBucketOffset`. **Restore parameters** puts the set back without an unlock |
| A sheet unprotected by hand is protected again | `Auto_Open`, when the workbook opens with macros enabled, and every operation run `ProtectWorkbook` first | Intended; the change itself is kept |
| Nothing works with macros disabled, but the sheets are protected | The workbook is saved protected | Enable macros as your policy allows; the Home links still open every sheet |

---

## 📥 CSV import, staging and commit

Messages of **Import CSV**, **Validate staging** and **Commit import**. Each
finding has a code; the page that **Import specification...** (Templates
menu) or **Export import specifications** saves lists every code with its
meaning.

| Message or symptom | Cause | What to do |
| --- | --- | --- |
| `The file does not follow the … CSV contract: N findings.` … `Nothing was loaded: Import_… is unchanged.` | A structural finding: not UTF-8, invalid CSV, another delimiter (`CSV-DELIMITER`), a missing, unknown or repeated column, a wrong field count, or a file over a limit | Correct the file (UTF-8, `;` between fields, the exact header) and import it again |
| `N records loaded into Import_… as text: correct the findings there.` | Findings about values; the records are kept on the staging sheet | Correct the staged cells, or the file, then **Validate staging** |
| Many `CSV-TYPE` findings on numbers or dates | Decimal commas, thousands separators or local dates, as Excel's own CSV save can write | Write numbers with a decimal point and dates as `yyyy-mm-dd`, with a program that follows the CSV contract |
| `Import_… has changes since it was loaded from ….` / `Import_… has rows that were not loaded from a file.` … `Replace them with the records of …?` | The staging sheet was edited since its last load | **No** (the default) keeps them; **Yes** replaces them |
| `… characters; a cell holds 32767. Nothing was loaded.` | A value longer than an Excel cell holds | Shorten the value in the file |
| `Nothing was validated: Import_…!… holds a formula.` / `Enter the value itself, as text.` | A staged cell holds a formula | Type the value itself |
| `Nothing was validated: Import_NettingSets and Import_Trades hold no rows.` / `Import a CSV file first.` | Nothing is staged | Import a file first |
| A staging sheet reads `INVALID` | **Validate staging** found findings, listed on Checks with the origin `IMPORT`, each linked to its cell, marked in red | Correct the marked cells and validate again until both staging sheets read `VALID` |
| `CSV-NETTING-SET-UNKNOWN` on many legs | The netting sets were not staged and are not on NettingSets, or their IDs differ | Import the NettingSets file too, or correct the IDs; IDs are compared ignoring case |
| `CSV-CONTEXT-PARAMS` | A run would stop at Params; no staging sheet can be `VALID` | Correct the Params cell the finding names |
| A staging sheet reads `OUT OF DATE` | A staged row, NettingSets, Trades or Params changed after the `VALID` validation | Undo the change, or press **Validate staging** again |
| `Nothing was committed.` / `The staged rows have no VALID validation that still matches them, the input sheets and Params.` | No current `VALID` validation | **Validate staging**, correct every finding, then **Commit import** |
| `Nothing was committed.` / `Excel did not finish recalculating the inputs.` / `Press F9, then Commit import again.` | The recalculation before the commit did not finish | Press F9, then commit again |
| `Nothing was committed.` … `The input sheets were put back as they were and checked.` | A write or its read-back failed; the input sheets are unchanged | Read the error; commit again |
| `Nothing was committed.` … `The input sheets could not be put back as they were: …. Check NettingSets and Trades before any run.` | The put-back failed too | Check NettingSets and Trades by hand, or start again from a reference copy, before any run |
| A commit replaced an input sheet you meant to keep | Its staging sheet still held rows, for example from an earlier import | **Undo** cannot take a commit back: re-enter the sheet or import its file again. Empty a staging sheet with a header-only file before committing |
| A committed portfolio has `INVALID` netting sets or excluded trades | **Validate staging** leaves some rules to the run's own validation | Read Checks after **Run SA-CCR** and correct the inputs as for typed rows |

---

## 🎛️ K-SACCR tab (from 1.2.0)

See [Workbook Guide › The K-SACCR Ribbon tab](Workbook-Guide#-the-k-saccr-ribbon-tab).

| Symptom | Cause | What to do |
| --- | --- | --- |
| A command is greyed out | An operation is still running, or there is nothing it can act on: no staged rows (**Validate staging**), no `VALID` staging sheet (**Commit import**), Results `OUT OF DATE` or never run (**Export evidence** and **Export report**) | Wait for the operation; otherwise do what the Status labels show is missing, for example run again before exporting |
| A Status label does not match its sheet | Calculation is set to manual, so Results C5 was not recalculated, or the tab was not read again since the change | Press **F9**, then select another sheet |
| The Status labels and enabled states stop changing after a VBA error message | The error reset the project, and the tab could not be recovered in this session | The commands still work and check their own conditions. Save, close and reopen the workbook; `?M_Ribbon.RibbonLoaded()` in the Immediate window tells whether the session holds the tab |
| **Export evidence** or **Export report** is enabled but the export is refused | The tab reads Results C5 only, which checks the inputs; edited outputs, a staging validation on Checks or a stale reconciliation are found by the export itself | Read the reason (see [Export refused](#-export-refused)) |
| `This workbook has no sheet for the Ribbon entry …` | The workbook has no sheet with the CodeName of that **Go to** entry; nothing changed | Build a new workbook from the current template |
| `The Ribbon command could not be run: …` / `The sheet could not be opened: …` | The callback met an error; the description says which | Read the description and correct its cause |

## ↩️ Restore parameters (from 1.2.0)

| Message or symptom | Cause | What to do |
| --- | --- | --- |
| `Nothing was changed: the reference parameters and the factor table on Params already hold the regulatory parameter set CRE52-CRR-2026-10-09.` | Params already holds the set | Nothing to do. A run still `WHAT-IF` has an alpha override on NettingSets: see its `What-if:` warning on Checks |
| `Nothing was restored.` … `the factor table holds a row below its 26 regulatory rows (…); remove it by hand after a maintenance unlock` | A factor row stands below the factor table, right below it or further down above the FX table | Unprotect Params, clear that row, then **Restore parameters** again |
| `Nothing was restored.` … `the workbook name '…' is missing or no longer refers to a cell on Params` | A Params name is broken | Start again from the delivered workbook or the template |
| `Nothing was restored.` … `Params was put back as it was and checked.` | A write or its read-back failed; Params is unchanged | Read the error; restore again |
| `Nothing was restored.` … `Params could not be put back as it was: …. Check Params before any run.` | The put-back failed too | Check Params by hand, or start again from a reference copy, before any run |

---

## ⏳ OUT OF DATE results

| Symptom | Cause | What to do |
| --- | --- | --- |
| Results C5 red: `OUT OF DATE - inputs changed since the last run; press Run SA-CCR.` | An input, header or the date system changed after the run (formatting does not count) | Press **Run SA-CCR** |
| C5 still shows the old status after an edit | Calculation set to manual | Press **F9** |
| C5 still shows the old status after **Use 1904 date system** was switched | Switching only the date system changes no input cell, so Excel need not recalculate C5 | Press **Ctrl+Alt+F9** (recalculates every formula) or edit an input: C5 then reads `OUT OF DATE`. A run under the 1904 date system stops; clear the option, check the dates and run again |
| `No results: press Run SA-CCR.` right after **Validate inputs** | Validation clears outputs and never keeps a fingerprint | Run SA-CCR |
| C5 reads `OUT OF DATE` right after **Commit import** | A commit replaces the inputs and calculates nothing | Press **Run SA-CCR** |
| `Status unavailable: Workbook name '…' is missing …` | A Params name is broken | Rebuild from the template |
| C5 reads `OUT OF DATE` right after **Restore parameters** | The restore changed Params and calculates nothing | Press **Run SA-CCR** |
| C5 reads `OUT OF DATE` right after **Download prices** or a rebase of the FX table (from 1.3.0) | The record of the download is part of the input fingerprint, even when the rates are the same | Press **Run SA-CCR** |
| Reconciliation C5 `OUT OF DATE - bank figures or inputs changed …; press Run SA-CCR (on the K-SACCR tab).` | A bank figure, setting or input changed | Run SA-CCR again |

---

## 🚫 Export refused

`Evidence not exported: <reason>.` — every reason ends with what to do:

| Reason | What to do |
| --- | --- |
| `Excel has not finished recalculating; press F9, then Run SA-CCR if the results are out of date` | F9, then run if needed |
| `the results are not those of the current inputs; press Run SA-CCR first` | Run SA-CCR (also after **Commit import**) |
| `Checks shows a staging validation, not the checks of the last run; press Run SA-CCR first` | **Validate staging** rewrote Checks; run SA-CCR |
| `the reconciliation of the bank figures on BankNettingSets is not current; press Run SA-CCR first` (or BankTrades) | Run SA-CCR — also needed when you removed all bank figures after the run |
| `the outputs of the last run were not recorded; press Run SA-CCR first` | Run SA-CCR |
| `an output cell on Results, Checks or a reconciliation sheet was changed after the run; press Run SA-CCR first` | Do not edit output sheets; run again |
| `Could not write …` | The file is read-only, open elsewhere, or the folder is not writable; choose another path |

From 1.3.0 **Export report** refuses in the same cases, as `Report not
exported: <reason>.`, and also when a figure of the Dashboard was changed after
the run; a file name that does not end in `.pdf` or `.xlsx` is refused too.
From 1.3.5 a recalculation that was merely pending is no reason to refuse:
both exports recalculate first, and refuse only when that recalculation does
not finish (#930).

A **Reconciliation not run …: the amount scale (BankNS_Scale) must be greater
than zero** (or a tolerance message) in Reconciliation C4 means the bank
settings are unusable; correct D4:D6 and run again. A header message there
(`column N of the table is headed '…', expected '…'`) means the bank table's
columns were changed.

---

## 🔗 Related

- [Getting Started](Getting-Started) — the build steps
- [Inputs](Inputs) · [Outputs and Statuses](Outputs-and-Statuses) · [Reconciliation and Evidence](Reconciliation-and-Evidence)
- [How It Works](How-It-Works) — error constants and numbers
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
