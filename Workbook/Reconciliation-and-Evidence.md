# 🔁 Reconciliation and Evidence

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Reconciliation](https://img.shields.io/badge/Reconciliation-netting_set_%C2%B7_trade_leg-0969da?style=flat-square)
![Evidence](https://img.shields.io/badge/Evidence-CSV_%3B_UTF--8-1f3a5f?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.3.5-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [README › Run](https://github.com/danielep71/K-SACCR/blob/main/README.md#3-run) and [INSTALLATION.md › ExportEvidence_Silent](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#automation-entry-points) govern; where this page differs, the repository wins.

K-SACCR can compare a bank's own SA-CCR figures with its results — per
netting set and per trade leg — and write the whole run, including both
comparisons, to one CSV evidence file. Both arrived with #45. From 1.3.0 the
bank figures can be loaded from CSV files, the reconciliation sheets have
summary tiles and a ReconSummary sheet sums them per measure, and **Export
report** writes a formatted PDF or XLSX report of the same run. A comparison
with a bank's figures is **not independent validation** of either side
(#100); a production reconciliation in which every difference is traced and
explained is (from 1.3.0, see
[Validation Approach](Validation-Approach#-production-reconciliation-from-130)).

---

## 🧭 Overview

| Bank figures on | Compared with | Written to | Fingerprint (hidden name) | Status cell |
| --- | --- | --- | --- | --- |
| `BankNettingSets` | Results | `Reconciliation` | `SACCR_ReconInputs` | Reconciliation C5 |
| `BankTrades` | TradeCalc | `TradeReconciliation` | `SACCR_TradeReconInputs` | TradeReconciliation C5 |

Both comparisons run automatically at the end of a **completed Run
SA-CCR**. There is no separate command. Every operation (run, validate,
clear) first withdraws both reconciliations, so none outlives the results it
compared. **Validate staging** and **Commit import** (from 1.1.0) and
**Restore parameters** (from 1.2.0) leave both reconciliations in place;
after a commit or a restore their C5 reads `OUT OF DATE`, as the inputs
changed. Loading or clearing bank figures (from 1.3.0) makes the
reconciliations, not Results, out of date until the next run. The template
ships both bank sheets **empty**; with no bank figure the reconciliation is
reported as not made.

**What you can change (from 1.1.0).** The bank sheets are inputs: their
settings D4:D6 and their table columns from row 9 down (C:P on
BankNettingSets, C:O on BankTrades) are unlocked, to the bottom of the sheet,
and rows can be sorted and inserted; the header rows are locked, and rows
cannot be deleted (clear their cells instead). Type or paste the figures, or
from 1.3.0 load them from a CSV file ([below](#load-and-clear-bank-figures-from-130)).
From 1.3.0 Reconciliation and TradeReconciliation are **not protected** at
all: you can sort, filter, add columns to the right and write notes, and a
run, **Validate inputs** and **Clear outputs** rewrite only the table;
sorting the table or changing one of its cells makes the two exports refuse
until the next run. ReconSummary is protected as an output sheet. See
[Workbook Guide › Protection](Workbook-Guide#-protection).

### Load and clear bank figures (from 1.3.0)

**Import bank figures > BankNettingSets file...** or **BankTrades file...**
in the Reconciliation group of the K-SACCR tab, or the **Import CSV** button
of each bank sheet, reads a file and writes its records straight onto the
sheet; there is no staging sheet.

- The columns are those of the sheet, in its order: `netting_set_id`,
  `regime` (required), `ead`, `rc`, `pfe`, `addon_aggregate`, `addon_ir` to
  `addon_ot`, `multiplier`, `comment`; or `trade_id`, `notional`, `mtm`,
  `maturity`, `supervisory_duration`, `adjusted_notional`,
  `supervisory_delta`, `mf_unmargined`, `mf_margined`,
  `effective_notional_unmargined`, `effective_notional_margined`,
  `standalone_addon`, `comment`. **Templates** or **Export CSV template**
  write `K-SACCR_BankNettingSets_v1.csv` and `K-SACCR_BankTrades_v1.csv`.
- A file carries no scale or tolerance: amounts are in the scale set on the
  sheet, and D4:D6 are neither read from the file nor changed.
- **All or nothing:** a file with a finding, over the limit (10,000 netting
  sets, 50,000 legs) or header-only changes nothing; the dialog lists the
  findings, and nothing is written to Checks. A sheet holding figures asks
  first, with **No** as the default. An ID not on NettingSets or Trades is
  reported by the reconciliation as `MISSING IN CALCULATOR`.

**Clear bank figures**, on each bank sheet or in the **Clear bank figures**
menu of the tab, clears every figure and comment of that sheet after a
confirmation (**No** is the default); the scale and the tolerances stay.

---

## 🏦 BankNettingSets → Reconciliation

### Settings (top of BankNettingSets)

| Cell | Workbook name | Template | Meaning |
| --- | --- | --- | --- |
| D4 | `BankNS_Scale` | 1 | Units of the reporting currency per bank amount: 1, 1000 (thousands) or 1000000 (millions). The multiplier is not scaled |
| D5 | `BankNS_AbsTol` | 1 | Absolute tolerance, in reporting-currency units. Not used for the multiplier |
| D6 | `BankNS_RelTol` | 0.01 (1%; 0.0001 up to 1.2.0) | Relative tolerance, as a share of the absolute bank figure; not applied when it is 0. Amounts match within either tolerance; the multiplier only within this one, or when equal |

A scale that is not a number or not above zero, or a negative or non-numeric
tolerance, stops the reconciliation (`Reconciliation not run …: the amount
scale (BankNS_Scale) must be greater than zero.`); the SA-CCR results stand.

### Table (header C8 = `BankNettingSets_Header`, data from row 9)

`NettingSetID` · `Regime (BCBS / CRR)` · `EAD` · `RC` · `PFE` ·
`AddOn aggregate` · `AddOn IR` · `AddOn FX` · `AddOn CR` · `AddOn EQ` ·
`AddOn CO` · `AddOn OT` · `Multiplier` · `Comment`

Enter one row per netting set with its regime, in the amount scale above. A
**blank figure is not compared**; enter only what you have. The comment is
not read.

### Comparison rule

```text
difference          = |calculator − bank|   (bank amount × scale; from 1.3.0 an absolute value)
relative difference = (calculator − bank) / |bank|, which keeps its sign
MATCH               : difference ≤ absolute tolerance  OR  |relative difference| ≤ relative tolerance
```

Ratios (the multiplier here) are not scaled and match only exactly or within
the **relative** tolerance. A bank figure of 0 has no relative difference, so
only the absolute tolerance applies to an amount. Rows are matched by ID,
trimmed and in upper case, and **never across regimes**.

### Reconciliation sheet

Header row 11 (`Reconciliation_Header`; row 6 up to 1.2.0): NettingSetID ·
Bank row · Bank regime · Calculator regime · Calculator status · Measure ·
Bank figure (amounts in units) · Calculator figure · Absolute difference ·
Relative difference · Result · Note. First the bank rows in their order — one row per figure
compared, or one row saying why the set is not compared — then one row per
Results netting set missing from the bank file. Amounts show two decimals,
factors six. The header row carries an AutoFilter down to row 100,000, and a
run applies a filter you set to the new rows. C4 holds the summary, for
example:

```text
Last reconciliation <time> | bank netting sets 3 | figures compared 2: MATCH 1, DIFFERENCE 1 | missing in calculator 1 | not in bank file … | duplicate rows 0 | regime mismatch 0 | withheld 0 | invalid input 0 | not applicable 0 | scale 1 | tolerance 1 or 0.01%
```

**Tiles (from 1.3.0, #819, #821).** Above the table, linked to formulas so
that they follow the filter: *Last reconciliation*, *Rows shown*, *Figures
compared*, *Match*, *Difference*, *Not in bank file*, *Missing in
calculator*, *Duplicate rows* and *Other results*, then, for the measure
shown, *Sum of bank figures*, *Sum of calc. figures*, *Sum of abs. diff.* and
*Largest abs. diff.*, over the rows compared (`MATCH` and `DIFFERENCE`) only.
Filter the `Measure` column to one measure to read the sums.

**ReconSummary (from 1.3.0).** One row per measure of each reconciliation,
with the rows shown, the count of each result, the sums of the bank and the
calculator figures compared, the sum and the largest of the absolute
differences and the row of the largest. It holds formulas only and follows
the filters of the two reconciliation sheets.

### Results and notes

A netting set is checked in this order; the first reason that applies is the
only row for it.

| Result | When | Note written |
| --- | --- | --- |
| `DUPLICATE` | The ID is listed more than once on BankNettingSets | `Listed N times on BankNettingSets: none of its rows is compared.` |
| `INVALID INPUT` | Regime not `BCBS`/`CRR`; ID missing; a figure that is not a number; a row with no figure | `Regime must be BCBS or CRR: the row is not compared.` · `NettingSetID missing: the row is not compared.` · `Not a number: …` · `No bank figure entered on the row.` |
| `MISSING IN CALCULATOR` | No netting set with this ID on Results | `No netting set with this ID on Results.` |
| `REGIME MISMATCH` | Bank regime differs from the Results regime | `Bank regime …, Results regime …: figures of different regimes are not compared.` |
| `WITHHELD` | The Results status is not `VALID` | `No EAD on Results for this netting set: see its status and the Checks sheet.` |
| `NOT APPLICABLE` | The calculator has no such figure for the row | `The calculator has no … for this row.` |
| `MATCH` | Within either tolerance | — |
| `DIFFERENCE` | Outside both tolerances | — |
| `NOT IN BANK FILE` | A Results netting set with no bank row (shown with its EAD) | `No row for this netting set on BankNettingSets.` |

The TOTAL rows of Results are never compared.

<details>
<summary>Screenshots: BankNettingSets, Reconciliation and ReconSummary</summary>

<br>

The bank figures below were entered for the screenshot: the bank's EAD for
`BCBS-EX1` copied from Results, 5,300 for `BCBS-EX3`, and an ID the
calculator does not have. The tiles count each result and sum the two rows compared (#819, #821).

![BankNettingSets sheet: the buttons Import CSV, Export CSV template and Clear bank figures, the amount scale, absolute and relative tolerance, and the bank's EAD for BCBS-EX1 and BCBS-EX3 and a row for an unknown netting set, each with its comment](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_BankNettingSets.png)

![Reconciliation sheet: tiles with the counts of each result, the measure shown (EAD) and the sums of the two rows compared, 5,869.47 for the bank and 5,974.09 for the calculator; the bank's EAD for BCBS-EX1 is a MATCH, for BCBS-EX3 a DIFFERENCE of 104.62 (1.9740%, beyond the relative tolerance of 1%), an unknown bank netting set is MISSING IN CALCULATOR, and every other netting set is NOT IN BANK FILE, each with its note](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Reconciliation.png)

![ReconSummary sheet: one row per measure of the two reconciliations, with the rows shown, the count of each result and, over the rows compared, the sums of the bank's and the calculator's amounts and the sum and the largest of the absolute differences](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_ReconSummary.png)

</details>

---

## 🧩 BankTrades → TradeReconciliation

Settings D4:D6 as above, under `BankTR_Scale`, `BankTR_AbsTol`,
`BankTR_RelTol` (templates 1, 1, 0.01; 0.0001 up to 1.2.0). Header C8 (`BankTrades_Header`),
data from row 9:

| Measure (bank column) | Compared with TradeCalc | Scaled? | Tolerance |
| --- | --- | --- | --- |
| Notional (rep ccy) | Notional (rep ccy) | Yes | Absolute or relative |
| MtM (rep ccy) | MtM (rep ccy) | Yes | Absolute or relative |
| M (years) | M (for a settled-to-market trade, from 1.0.2, the time to its next reset date) | No | Exact or relative |
| Supervisory duration | Supervisory duration | No | Exact or relative |
| Adjusted notional d | Adjusted notional d | Yes | Absolute or relative |
| Supervisory delta | Supervisory delta | No | Exact or relative |
| MF unmargined | MF unmargined | No | Exact or relative |
| MF margined | MF margined (the trade's own in a `CCP` set whose CCP retains VM, from 1.0.2) | No | Exact or relative |
| Effective notional unmargined | Effective notional unmargined | Yes | Absolute or relative |
| Effective notional margined | Effective notional margined | Yes | Absolute or relative |
| Stand-alone add-on | Stand-alone add-on | Yes | Absolute or relative |

Rows are matched by **Trade ID** (one row per leg, as on Trades). A trade
carries the regime of its netting set, so there is no regime check. The
TradeReconciliation sheet (header row 11) has the columns TradeID · Bank row ·
NettingSetID · Asset class · Calculator status · Measure · Bank figure
(amounts in units) · Calculator figure · Absolute difference · Relative difference · Result ·
Note · **Economic trade ID** — the last copied from Trades column Z (blank for
a whole trade), so legs can be grouped as the bank groups its trades.

Per leg the order is `DUPLICATE` (listed twice on BankTrades, or the Trade ID
repeated on Trades so that TradeCalc lists it more than once), `MISSING IN
CALCULATOR` (`No trade leg with this ID on TradeCalc.`), **`EXCLUDED`** (the
trade is excluded on TradeCalc; the note starts `Excluded on TradeCalc:` and
quotes its reasons), then per figure `INVALID INPUT`, **`NOT APPLICABLE`**
(for example a margined MF for a leg of an unmargined set, or a supervisory
duration outside IR and credit), `MATCH` or `DIFFERENCE`. Legs with no bank
row are listed as `NOT IN BANK FILE` with their notional.

---

## 🔄 Freshness of a reconciliation

When a reconciliation is made, its fingerprint — the **input fingerprint**
plus the bank table and the three settings — is stored in
`SACCR_ReconInputs` or `SACCR_TradeReconInputs`. C5 of each reconciliation
sheet is a formula:

```text
=ReconciliationStatusText(SACCR_ReconInputs,SACCR_RunInputs,BankNettingSets!$1:$1048576,NettingSets!$C:$U,Trades!$C:$AC,Params!$1:$1048576,Counterparties!$C:$L)
```

(as the template of 1.3.5 writes it; up to 1.2.0 `NettingSets!$C:$S` and no
Counterparties range).

TradeReconciliation C5 uses `TradeReconciliationStatusText` with
`SACCR_TradeReconInputs` and `BankTrades!$1:$1048576`. Up to 1.0.1 both
formulas watched `NettingSets!$C:$Q` and `Trades!$C:$AA`; the template of
1.0.2 widens them to the new input columns.

| C5 reads | Meaning |
| --- | --- |
| `Reconciliation current (bank figures and inputs XXXXXXXX)` | Matches the bank figures, settings and inputs as they are |
| `OUT OF DATE - bank figures or inputs changed since the last run; press Run SA-CCR (on the K-SACCR tab).` | A bank figure, a setting or an input changed after the run |
| `No reconciliation: enter bank figures on BankNettingSets and press Run SA-CCR (on the K-SACCR tab).` | None made, or no current results |

Up to 1.1.0 the two texts ended `(on Results or Trades).`, where the run
buttons were; the template's initial C4 now reads `No reconciliation yet:
enter bank figures on BankNettingSets and press Run SA-CCR (on the K-SACCR
tab).` (BankTrades on TradeReconciliation).
| `Status unavailable: <reason>` | A workbook name it needs is missing |

The run's result line reports each comparison as `reconciliation=` and
`trade_reconciliation=`: `DONE` (rows written), `NONE` (no bank figures),
`FAILED` (settings or headers unusable; C4 says why) or `UNAVAILABLE` (a
workbook built from a template without these sheets).

---

## 🧾 Export evidence

**Export evidence**, in the Evidence group of the K-SACCR tab (macro
`ExportEvidence`; up to 1.1.0 a button on Reconciliation), first recalculates
every cell that needs it, as a run does (from 1.3.5, #930), then writes the
current run to **one CSV file**, offered as `K-SACCR_evidence_<yyyymmdd-hhnnss>.csv`
in the workbook's folder. It works from any sheet. The tab disables it while
Results C5 reads `OUT OF DATE` or there is no run, and while another
operation runs; an enabled command does not mean the export will succeed,
since the export makes every check below itself.

### Format

| Property | Value |
| --- | --- |
| Separator | `;` |
| Decimal point | `.`, no thousands separator, up to 15 significant digits, whatever Excel's regional settings |
| Encoding | UTF-8 **without** byte-order mark |
| Line end | CR LF |
| First field of every line | The section name |
| First line | `RUN;format;K-SACCR evidence 1` |
| Logical values | `TRUE` / `FALSE` |
| Error values | Their Excel names (`#N/A`, `#SPILL!`, …) |
| Text | Quoted only when it holds `;`, a quote or a line break. Text starting with `=`, `+`, `-`, `@`, a tab or a carriage return gets a leading apostrophe, so Excel does not read it as a formula; numbers keep their sign |

### Sections

| Section | Content |
| --- | --- |
| `RUN` | `format`, `run_summary` (Results C4), from 1.3.0 the day count (`year_convention`, `calendar`, `holiday_table`, from 1.3.5 `weekend_mask`) and the source of the FX rates (`fx_source`), `results_status`, `inputs` (input fingerprint), `outputs` (`SACCR_RunOutputs`), `reporting_date`, `reporting_ccy`, `regime_default`, `reference_parameter_set` (`CRE52-CRR-2026-10-09`, the set the template ships), `total_ead_crr`/`total_status_crr` and `total_ead_bcbs`/`total_status_bcbs` for each TOTAL row present, `checks_errors`, `checks_warnings`, `checks_info`, then for each reconciliation its state (`CURRENT` or `NOT MADE`, or `UNAVAILABLE`), `_inputs`, `_summary` and — only when it was made — `_scale`, `_abs_tol`, `_rel_tol` |
| `PARAMS` | Every parameter code and its value, `WeekendMask` included |
| `SF_TABLE` | The factor table as the run read it, header to first blank key (also rows below the named range), columns `SF_Key` to `Regimes` |
| `FX_TABLE` | The FX table, the same way, in units of the currency per 1 unit of the reporting currency |
| `HOLIDAY_TABLE` (from 1.3.0) | The header of the table of closing days and every closing day in its 100 rows |
| `RESULTS` | The Results table with its header |
| `RECONCILIATION` | The Reconciliation table with its header |
| `TRADE_RECONCILIATION` | The TradeReconciliation table with its header |
| `CHECKS` | The Checks table with its header, from 1.1.0 with the Origin column and from 1.3.0 in its eight columns, with Code and Field. An evidence CSV written by 1.2.0 keeps its six-column section |
| `LIMITATIONS` | Seven numbered statements of what the report does and does not show |

The `LIMITATIONS` lines say, in substance: the report describes one run and
is not a regulatory certification; a comparison with a bank is not
independent validation (#100); illustrative expected values validate
nothing; totals cover one regime's `VALID` sets and regimes are never added;
`INVALID`, `INCOMPLETE` and `NO TRADES` sets have no EAD; bank amounts are
scaled as stated in `RUN`, ratios and times are not; lines holding a run or
reconciliation time change at every run, every other line depends only on the
inputs. TradeCalc, HedgingSets and Buckets are **not** exported, nor, from
1.3.5, the counterparties and the COREP sheets (the counterparties enter the
input fingerprint, and the COREP figures can be derived from what the file
records), and the
workbook's file name is not in the report (a Save As would change it for the
same run).

<details>
<summary>Screenshot: the start of an evidence CSV</summary>

<br>

![Evidence CSV opened in a text editor: RUN lines with the format, run summary, result and reconciliation status, input and output fingerprints, reporting date, currency, default regime, totals and status per regime, Checks counts, reconciliation summary and tolerances, then the PARAMS lines and the start of the SF_TABLE section](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Evidence_CSV.png)

</details>

### Refusal rules

The export never describes results that differ from the inputs or from what
the run wrote. It is refused, with `Evidence not exported: <reason>.`, when:

| Condition | Reason given |
| --- | --- |
| Excel does not finish the recalculation the export starts (from 1.3.5 a pending recalculation alone is no reason: the export recalculates first) | `Excel has not finished recalculating; press F9, then Run SA-CCR if the results are out of date` |
| Checks holds the lines of a staging validation (Origin `IMPORT`, from 1.1.0) | `Checks shows a staging validation, not the checks of the last run; press Run SA-CCR first` |
| `ResultsStatus()` is `STALE` or `NONE`, for example after a **Commit import**, a **Restore parameters** or **Download prices** | `the results are not those of the current inputs; press Run SA-CCR first` |
| A reconciliation does not match its bank figures, settings and inputs as they are now — also when every bank figure was removed after the run, or figures were entered or loaded from a file that were never compared | `the reconciliation of the bank figures on BankNettingSets is not current; press Run SA-CCR first` (or BankTrades) |
| No output fingerprint was recorded | `the outputs of the last run were not recorded; press Run SA-CCR first` |
| An output cell on Results, Checks or a reconciliation sheet differs from what the run wrote (`ResultsStatus()` is `EDITED`, from 1.0.1), for example after sorting the table of a reconciliation sheet | `an output cell on Results, Checks or a reconciliation sheet was changed after the run; press Run SA-CCR first` |

From 1.1.0 the output sheets are protected, so an output cell can only be
edited after a maintenance unlock of its sheet. The export still refuses
such an edit as `EDITED`, and the next **Run SA-CCR** rewrites the outputs
and protects the sheet again. The release checks test exactly this
([WORKBOOK_PROTECTION.md › Manual checks](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md#manual-checks),
check 11). The export itself leaves the protection as it is.

The new report is written whole to a new file beside the chosen one, and only
then replaces a file of that name; if the replacement fails, the older file
is put back unchanged. A read-only file is left alone and the write fails.
The repository's `TEST_Reconcile` suite checks that two exports of an
unchanged run are identical byte for byte and that an edit to an input, a
bank figure or an output makes the export refuse.

### `ExportEvidence_Silent`

For automation and tests, without a dialog:

```vb
? M_Main.ExportEvidence_Silent("C:\path\run.csv")
```

```text
RESULT=OK; lines=…; file=C:\path\run.csv
RESULT=REFUSED; reason=the results are not those of the current inputs; press Run SA-CCR first
```

The refusal reasons are those of the table above. A file that cannot be
written raises to the caller.

---

## 📄 Export report (from 1.3.0)

**Export report**, in the Evidence group of the K-SACCR tab (macro
`ExportReport`, #259), writes a formatted report of the last run for a
reviewer who reads results rather than parses them; the evidence CSV stays
the machine-readable record.

- **PDF or XLSX**, chosen by the extension in the Save As dialog.
- **The same run as the CSV, never another:** refused in the same cases as
  **Export evidence**, with the same reasons, and also when a figure of the
  Dashboard was changed after the run. It is enabled when **Export
  evidence** is.
- Built in a new, temporary workbook: the K-SACCR workbook is left as it is,
  and an older file of the same name is replaced only once the new one is
  saved.
- **Sections:** Run (with the day count, the calendar, the table of closing
  days, the FX source and the fingerprints), Dashboard, the ten Dashboard
  charts (PDF only), Totals, Results with its 29 columns, Checks (a row per
  code, then the rows grouped by code; the PDF keeps at most 10 rows of each
  code), Reconciliation (PDF: every row that is not `MATCH`) and Trade
  reconciliation (PDF: the 50 `DIFFERENCE` rows with the largest absolute
  difference). Under each summary a line says how many rows the PDF leaves
  out; the XLSX has them all.
- The XLSX holds values and number formats only. The PDF is A4 landscape, one
  page wide; its page setup depends on the printer driver.
- The report has no limitations section: archive it with the evidence CSV of
  the same run, which it does not replace.

`ExportReport_Silent(filePath)` does the same without a dialog, a PDF or an
XLSX by the extension, and returns `RESULT=OK; format=PDF|XLSX; sheets=N;
charts=N; page_setup=OK; file=...` (`page_setup=FAILED (...)` when a printer
driver refused a page setting, which does not stop a PDF) or
`RESULT=REFUSED; reason=...`.

---

## 🔗 Related

- [Outputs and Statuses](Outputs-and-Statuses) — Results, TradeCalc and freshness
- [How It Works](How-It-Works) — the entry points and the result line
- [Validation Approach](Validation-Approach) — reconcile progressively
- [Troubleshooting](Troubleshooting) — export refused, reconciliation failed
- [Workbook Guide](Workbook-Guide) · [Home](Home)
