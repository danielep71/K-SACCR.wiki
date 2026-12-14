# 📥 Inputs

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Params](https://img.shields.io/badge/Params-23_parameters-217346?style=flat-square)
![NettingSets](https://img.shields.io/badge/NettingSets-19_columns-0969da?style=flat-square)
![Trades](https://img.shields.io/badge/Trades-28_columns-0969da?style=flat-square)
![CSV](https://img.shields.io/badge/CSV_import-contract_v5-1f3a5f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [support matrix](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md#support-matrix) of the methodology, the [CSV input contract](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md) and the template govern; where this page differs, the repository wins.

The input sheets, **Params**, **Counterparties** (from 1.3.5),
**NettingSets** and **Trades**, column by column as the template at `v1.3.5`
lays them out, with what the engine does with each value, and the ways to
fill them: typing or pasting, or a CSV import. From 1.3.0 the headers of
NettingSets and Trades are short, sit on row 4 with the data from row 5, and
each carries a note with the field's meaning, allowed values, blank meaning,
CSV field name and regulatory reference; `DaysPerYear` is replaced by the day
count settings, and the FX rates are quoted as the market quotes them. 1.3.5
adds the Counterparty ID column of NettingSets, the Counterparties sheet, the
`NONE` and `WEEKENDS` calendars, the weekend mask and the ACT/ACT
denominator. Yellow cells are inputs; from 1.1.0 the workbook protection
locks every cell that is not an input. Every input column has data
validation with an input message, but the engine checks every value again, because data
validation does not stop pasted values.

---

## 🧭 General input rules

| Rule | What happens |
| --- | --- |
| Values are read with `Range.Value2` | Stored values are used, never the displayed text: a Currency or Accounting format does not round a price or rate, and dates arrive as serials (#196) |
| A run recalculates first | **Run SA-CCR** and **Validate inputs** recalculate the workbook before reading; a recalculation that does not finish stops the operation with `ERR_RECALC_PENDING` |
| Codes and references | Compared trimmed and in upper case, with no aliases (`long` reads as `Long`; a code not in the list is rejected) |
| Error values | An Excel error (`#N/A`, `#VALUE!`, …) in an input is rejected, never read as blank |
| Dates | A date, a serial of the **1900** date system, or text `yyyy-mm-dd`. Any other text (`30/09/2031`, `09/30/2031`, a serial typed as text) is not read, because its meaning depends on the Windows regional settings: in a trade it rejects the trade, as the reporting date it stops the run |
| 1904 date system | A workbook set to **Use 1904 date system** stops the run: `The workbook uses the 1904 date system, which is not supported.` |
| Headers | The engine reads by column number and checks every header it reads (ignoring case, spaces and line breaks). A column inserted, deleted, moved or renamed stops the run with `Header must be '…' (found …)` |
| Workbook names | Every table is located through its name (`NettingSets_Header`, `Trades_Header`, `Params_Code`, `SF_Table`, …). A missing or broken name stops the run and asks for a rebuild from the template |
| Row order | Results do not depend on the order of the rows (#37) |
| Protection (from 1.1.0) | Only the input columns are unlocked, down to the last row of the sheet; the header rows are locked. Rows can be sorted and inserted, but not deleted: to remove a row, clear its cells. See [Workbook Guide › Protection](Workbook-Guide#-protection) |

---

## 📋 Ways to fill the inputs

| Way | How | Covers |
| --- | --- | --- |
| Type or paste | Type into the yellow cells, or paste **values only** into the input columns; a paste into a locked cell is refused | Params, Counterparties, NettingSets, Trades and the bank sheets |
| CSV import (from 1.1.0) | **Import CSV** onto a staging sheet, correct, **Validate staging**, **Commit import**, then **Run SA-CCR** | NettingSets and Trades |
| CSV import, direct (from 1.3.5) | A file accepted or rejected as a whole, written straight onto its sheet; then **Run SA-CCR** | Counterparties ([below](#-counterparties-from-135)) and the bank figures ([Reconciliation and Evidence](Reconciliation-and-Evidence)). Params is not imported |

Both ways give the same inputs: a run on committed rows gives the same result
line, input fingerprint and EADs as a run on the same rows typed by hand.

### CSV files (contract version 5)

One file per sheet: a **NettingSets file** (version 3), one record per
netting set, and a **Trades file** (version 1), one record per trade
**leg**; NettingSets files of versions 1 and 2, without
`counterparty_sector` and `counterparty_id` or without `counterparty_id`, are
still read, those columns blank. From 1.3.5 the contract also covers the
**Counterparties** file (version 2, which still reads version 1) and the
**BankNettingSets** and **BankTrades** files (version 1). Each CSV column fills one sheet
column, with the same meaning, allowed values and blank meaning.

| Item | Rule |
| --- | --- |
| Encoding | UTF-8, with or without a byte-order mark |
| Separator | `;` between fields, whatever Excel's regional settings; a field holding `;`, a quote or a line break is quoted, with a quote inside written twice |
| Header | The first record names every column exactly once, in any order, with the exact lower-case `snake_case` names. A missing, unknown or repeated column rejects the file. There are no optional columns, only optional values |
| Numbers | Decimal point `.`, no thousands separator, no `+`, no leading zero, at most 15 significant digits. `1,5` is rejected |
| Dates | `yyyy-mm-dd`, from 1950-01-01 to 2200-12-31; `31/03/2027` and serial numbers are rejected |
| Codes and flags | Exact spelling and case: `Linear`, not `linear`; `Y` or `N`, not `Yes` or `1` |
| Spaces | Part of the field: a leading or trailing space in a value other than text is rejected, never trimmed |
| Identifiers | At most 64 characters, no `\|` or `#`; read as text, so leading zeros stay |
| Formulas | Text starting with `=`, `+`, `-`, `@`, a tab or a carriage return is rejected; a negative number is a value |
| Limits | 10,000 NettingSets records, 100,000 Trades records, 10,000 Counterparties records, 10,000 BankNettingSets or 50,000 BankTrades records, 128 MiB per file; a file over a limit is rejected whole |

A file saved by Excel in a locale with a decimal comma or local dates is
rejected; write the files with a program that follows the contract. A
header-only file is valid and holds no record. To start a file, use the
**Templates** menu of the K-SACCR tab: **NettingSets template...** or
**Trades template...** writes the header line alone
(`K-SACCR_NettingSets_v3.csv`, `K-SACCR_Trades_v1.csv`; up to 1.1.0 the
**Export CSV template** buttons on `NettingSets` and `Trades`), and
**Import specification...**, like the **Export import specifications** button
on a staging sheet, saves one HTML page with every column, rule and finding
code, and an example of each file. The full contract is
[CSV_CONTRACT.md](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md);
the step-by-step walk-through is in the
[README › Importing a portfolio from CSV](https://github.com/danielep71/K-SACCR/blob/main/README.md#importing-a-portfolio-from-csv).

### Staging, validation and commit

| Step | Rule |
| --- | --- |
| **Import CSV** | Loads the file onto `Import_NettingSets` or `Import_Trades` as text, each record with its CSV line. A structural finding (encoding, syntax, delimiter, header, field count, size or record limit) loads nothing; findings about values are listed and the records stay, to be corrected. The workbook asks before it replaces changed staged rows. The input sheets are not changed |
| Correct | Type over a staged cell, as the file would hold it; add a record in the first empty row. Do not enter a formula: it refuses the validation. Rows cannot be deleted: correct the file and import it again, or import a header-only file to empty a staging sheet |
| **Validate staging** | Recalculates, then checks the staged rows of both sheets: each field against the contract, the legs against each other and against their netting sets (staged, or on `NettingSets` when none are staged), and the legs against Params (matured or expired trades, missing FX rates or factor rows, regime). Findings go to Checks with the Origin `IMPORT` and stable `CSV-*` codes; each sheet reads `VALID` or `INVALID` |
| **Commit import** | Refused unless the last validation found nothing and nothing it judged has changed since: the staged rows, `NettingSets`, `Trades` or Params. After a confirmation (Cancel is the default; Undo cannot take it back) it replaces **whole** each input sheet whose staging sheet holds rows, with no merge by key, and leaves the other as it is. On a failure the input sheets are put back and checked |
| **Run SA-CCR** | A commit calculates nothing: Results C5 reads `OUT OF DATE` until the next run, which applies the engine's own checks as for typed rows |

A validation does not judge everything a run judges (for example an option's
strike, the FX quote order or an `STM` trade in a margined netting set), so
a committed portfolio can still have `INVALID` netting sets and excluded
trades. Staging statuses and the Checks lines are on
[Outputs and Statuses](Outputs-and-Statuses).

---

## ⚙️ Params

### Run parameters

Each parameter is a row with its **Code** in column C (`Params_Code`) and
**Value** in column E (`Params_Value`), and is read through the workbook name
equal to its code, so the rows can move. A code listed twice with the same
value gives a warning; with different values it stops the run.

Only the **run configuration** is yellow and editable: `AsOfDate`,
`ReportingCcy` and `Regime` (from 1.1.0), and from 1.3.0 and 1.3.5
`YearConvention`, `Calendar`, `WeekendMask`, the FX table with the source of
**Download prices**, and the table of closing days. Every other value, from
`Alpha` to `DaycountConvention` and the factor table, is a reference
regulatory parameter, filled grey and locked: it is changed only through a
[maintenance unlock](Workbook-Guide#maintenance-unlock), and the run is then
`WHAT-IF`, except for the conventions `DaycountConvention` and
`IRBucketOffset` (see below). From 1.2.0 **Restore parameters** puts every one of them back to the
regulatory value, without an unlock (see
[below](#restore-parameters-from-120)).

| Code (workbook name) | Template value | Allowed | If missing | Reference |
| --- | --- | --- | --- | --- |
| `AsOfDate` | 2026-09-30 | A date (data validation 2000-01-01 to 2100-12-31) | **Run stops** | Reporting date; all dates are measured from it |
| `ReportingCcy` | `EUR` | Three letters A–Z, case and surrounding spaces ignored; from 1.3.5 chosen from a list of the euro and the 29 currencies of the ECB reference rates. Its FX rate must be 1; a change offers to rebase the FX table | **Run stops** | Every amount is converted into it |
| `Alpha` | 1.4 | > 0 | Default 1.4, warning | CRE52.1; CRR Art. 274(2) |
| `MultiplierFloor` | 0.05 | ≥ 0 and < 1 | Default 0.05, warning | CRE52.23 |
| `BusinessDaysPerYear` | 250 | Whole number 200 to 366 | Default 250, warning | CRE52.49, 52.53; CRR Art. 279c(1) |
| `MinMaturityBD` | 10 | Whole number 0 to 250 | Default 10, warning | Floor on M, unmargined MF (CRE52.48) |
| `SDFloorBD` | 10 | Whole number 0 to 250 (0 = none) | Default 10, warning | Floor on the supervisory duration (CRE52.34; CRR Art. 279b) |
| `MPORFloorBilateral` | 10 | Whole number 1 to 250 | Default 10, warning | CRE52.50 |
| `MPORFloorCleared` | 5 | Whole number 1 to 250 | Default 5, warning | CRE54.12; CRR Art. 279c(1)(b) (client clearing) |
| `MPORFloorLarge` | 20 | Whole number 1 to 250 | Default 20, warning | CRE52.51; CRR Art. 285(3) |
| `BasisFactor` | 0.5 | 0 to 1 | Default 0.5, warning | CRE52.46 |
| `VolatilityFactor` | 5 | 0 to 10 | Default 5, warning | CRE52.47 |
| `IRCorrBucket12` | 0.7 | 0 to 1, valid correlation matrix | Default 0.7, warning | CRE52.57 |
| `IRCorrBucket23` | 0.7 | 0 to 1, valid correlation matrix | Default 0.7, warning | CRE52.57 |
| `IRCorrBucket13` | 0.3 | 0 to 1, valid correlation matrix | Default 0.3, warning | CRE52.57 |
| `IRBucketOffset` | TRUE | TRUE (bucket formula with offsets) or FALSE (sum of absolute bucket values, Basel only) | — | CRE52.57(5); CRR Art. 280a(3) allows TRUE only |
| `Regime` | `CRR` | `CRR` or `BCBS`; default for every netting set without an override | CRR assumed, warning | See [Basel vs CRR](Basel-vs-CRR) |
| `LambdaThresholdIR` | 0.001 (0.10%) | 0 to 0.1 | Default 0.001, warning | Del. Reg. (EU) 2021/931 Art. 5 |
| `LambdaThresholdCO` | 0.1 | 0 to 1 | Default 0.1, warning | Del. Reg. (EU) 2021/931 Art. 5 |
| `DaycountConvention` (from 1.3.0) | `ACTUAL` | `ACTUAL` only | — | Numerator of the day count, a convention (locked) |
| `YearConvention` (from 1.3.0) | 365 | 366, 365, 364, 360, 252, 250 or `ACTUAL` (ACT/ACT ISDA, from 1.3.5) | Outside the list: **run stops** (`PRM-DAYCOUNT`) | Denominator of the day count for S, E, M, T (a run setting) |
| `Calendar` (from 1.3.0) | `TABLE` | `NONE`, `TABLE`, `TARGET`, `TARGET+TABLE`, `WEEKENDS`, `WEEKENDS+TABLE` (`NONE` and the `WEEKENDS` forms from 1.3.5) | Outside the list: **run stops** (`PRM-CALENDAR`) | Which days are counted (a run setting) |
| `WeekendMask` (from 1.3.5) | 96 (Saturday and Sunday) | Whole number 0 to 126, the sum of Monday 1 … Sunday 64; blank or 0 means 96 | Refused mask: **run stops** (`PRM-WEEKEND`) | The weekend of the business-day calendars (a run setting) |

A value outside its range stops the run (for example
`MultiplierFloor must be at least 0 and below 1 (found …)`). With
`IRBucketOffset` = FALSE, every **CRR** netting set with interest-rate trades
becomes `INVALID`, because the CRR prints only the formula with offsets.

### Regulatory or what-if

Every run is classified against the built-in parameter set
**`CRE52-CRR-2026-10-09`** (#41):

- **`REGULATORY`** when the Params values, every row of the factor table and
  every alpha override equal that set;
- **`WHAT-IF`** otherwise, with one Checks warning per difference, starting
  `What-if:` (for example `What-if: Alpha is 1.2 (regulatory 1.4).` or
  `What-if: factor row CR_BBB differs from the regulatory set (…)`).

`DaycountConvention` and `IRBucketOffset` are **conventions**, and
`YearConvention`, `Calendar` and `WeekendMask` **run settings**, like the
reporting date: changing them does not change the class, but they affect the
results and must be documented. The class is shown in the run message, in Results C4
and in the evidence CSV (`RUN;run_summary`). With the protection of 1.1.0, a
grey value or a factor row changes only after a deliberate maintenance unlock
of Params; the run on it is `WHAT-IF` as before. **Restore parameters**
(from 1.2.0) makes the parameters and the factor table equal the set again,
so that the next run on them is `REGULATORY`; it does not change an alpha
override, so a run with one stays `WHAT-IF`.

### Restore parameters (from 1.2.0)

**Restore parameters**, in the Parameters group of the K-SACCR tab (macro
`RestoreRegulatoryParameters`, #357), writes the regulatory set
`CRE52-CRR-2026-10-09` back to Params. Its values come from the engine's own
definition of the set, the one every run is compared with.

| | Scope |
| --- | --- |
| Restored | `Alpha`, `MultiplierFloor`, `BusinessDaysPerYear`, `MinMaturityBD`, `SDFloorBD`, `MPORFloorBilateral`, `MPORFloorCleared`, `MPORFloorLarge`, `BasisFactor`, `VolatilityFactor`, `IRCorrBucket12`, `IRCorrBucket23`, `IRCorrBucket13`, `LambdaThresholdIR` and `LambdaThresholdCO`; the conventions `DaycountConvention` (`ACTUAL`; up to 1.2.0 `DaysPerYear`, 365) and `IRBucketOffset` (TRUE); and the 26 rows of the factor table, columns `SF_Key` to `Regimes` |
| Not changed | `AsOfDate`, `ReportingCcy`, `Regime`, `YearConvention`, `Calendar`, `WeekendMask`, the FX table and the source of its rates, the table of closing days, the descriptive Reference column of the factor table, and the alpha overrides on NettingSets, which are inputs |

1. **Confirmation.** `Restore the regulatory parameter set
   CRE52-CRR-2026-10-09?` lists each value it will overwrite, now and in the
   set, and what it leaves unchanged. **Cancel** is the default and changes
   nothing. When Params already holds the set it says `Nothing was changed:
   the reference parameters and the factor table on Params already hold the
   regulatory parameter set CRE52-CRR-2026-10-09.`
2. **Write.** On **OK** it writes only the cells that differ, through the
   macros' protection, with no maintenance unlock, and reads each cell back.
   A failed write puts Params back as it was and checks it, as **Commit
   import** does, and the message says whether that succeeded.
3. **Refusal.** A factor row below the 26 rows of the factor table, right
   below them or further down above the FX table, refuses the restore
   (`Nothing was restored.`, with the row), since the restore would leave it
   in the table: remove it by hand after a maintenance unlock, then restore
   again. A missing or broken Params workbook name refuses it too.
4. **Effect.** `Restored the regulatory parameter set CRE52-CRR-2026-10-09.`
   with the number of parameters and factor rows changed. Nothing is
   recalculated: Results reads `OUT OF DATE`, and the two exports
   refuse, until the next **Run SA-CCR**. The status cells are recalculated
   before the Excel settings are restored, so C5 and the Ribbon follow the
   restore also in manual calculation.

It puts back the whole set at once, not a single value: write down a what-if
value before restoring if you need it again. Automation calls
`RestoreRegulatoryParameters_Silent()`, which asks nothing and returns
`RESULT=RESTORED; parameters=…; factor_rows=…`, `RESULT=UNCHANGED`,
`RESULT=REFUSED; reason=…` or `RESULT=FAILED; error=…; rollback=…`.

### Supervisory-factor table (`SF_Table`, header on row 31)

| Column | Header | Content |
| --- | --- | --- |
| C | `SF_Key` | Unique key: `IR`, `FX`, `OT`, or asset class + `_` + sub-class (`CR_BBB`, `EQ_INDEX`, `CO_OIL_GAS`) |
| D | Asset class | `IR`, `FX`, `CR`, `EQ`, `CO`, `OT` |
| E | Category | The sub-class (`AAA`…`CCC`, `CQS1`…`CQS6`, `IG_INDEX`, `SG_INDEX`, `SINGLE`, `INDEX`, `ELECTRICITY`, `OIL_GAS`, `METALS`, `AGRICULTURAL`, `OTHER`, `CLIMATIC`) |
| F | Supervisory factor | Decimal, 0 to 1 |
| G | Correlation | Credit, equity and commodity only; blank for IR, FX, OT |
| H | Supervisory option vol | Decimal, 0 to 5 |
| I | Commodity hedging set | `ENERGY`, `METALS`, `AGRICULTURAL`, `OTHER` or `CLIMATIC`; commodity rows only |
| J | Regimes | `BOTH`, `CRR` or `BCBS`: where the row applies (`CO_CLIMATIC` and `OT` are `CRR`) |
| K | Reference | Not read |

The template ships 26 rows, locked (grey values). The table runs from its
header down to the first blank key: rows below a blank row are not read and
stop the run. A key listed
twice with the same values gives a warning; with different values it stops
the run. A trade whose asset class and sub-class have no row is rejected
(`no supervisory factor for '…' (check sub-class)`). From 1.3.0 each regime
has its own credit scale (#659): `CR_AAA` to `CR_CCC` apply under BCBS only,
`CR_CQS1` to `CR_CQS6` under CRR only, and a single-name credit trade on the
other regime's scale is rejected (`TR-FACTOR-REGIME`); `IG_INDEX` and
`SG_INDEX` apply under both.

<details>
<summary>Screenshot: the supervisory-factor table</summary>

<br>

![Params sheet, supervisory-factor table: per SF_Key the asset class, category, supervisory factor, correlation, supervisory option volatility, commodity hedging set, the regimes it applies to and its CRE52 or CRR reference; the climatic commodity and other-risk rows apply under CRR only](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Params_Supervisory.png)

</details>

<a id="fx-table"></a>
### FX table (`FX_Table`, header on row 60)

| Column | Header | Content |
| --- | --- | --- |
| C | Currency Code | Three-letter code, unique |
| D | Currency Description | Description, not read |
| E | Units of ccy per 1 unit of reporting ccy | Rate > 0 |
| F | Pair (from 1.3.5) | Locked label of the pair, such as `EUR/USD`; not read |

From 1.3.0 the rates are quoted **as the market quotes them**: the number of
units of the currency per **one unit of the reporting currency** (reporting in
EUR, a EUR/USD rate of 1.16 is entered as `USD` 1.16), and an amount is
converted by **dividing** it by its currency's rate. Up to 1.2.0 the table
held the reciprocal quote; see
[Getting Started › Moving inputs from 1.3.0](Getting-Started#-moving-inputs-from-130).
The engine converts only notionals and MtM values: option prices and strikes
are ratios, and collateral is entered in the reporting currency.

From 1.3.5 the delivered table holds the euro and the 29 currencies of the ECB
reference rates, with **illustrative** rates as of 30 September 2026. Add a
currency directly below the last row, with no blank row; up to 200 rows below
the header can be edited. The rate of the reporting currency **must be 1**:
when `ReportingCcy` changes, the workbook offers, with **No** as the default,
to **rebase** the table on the new currency; without the rebase a run stops
with `FX-REPORTING-RATE`.

**Download prices** (from 1.3.0), a button beside the table, writes the rates
from the source chosen in `D59` (`FX_Source`): `Closing price`, through
Excel's `STOCKHISTORY` (Microsoft 365), or `ECB reference rate`, by one HTTPS
request to the ECB data portal. It asks first, writes values only, keeps the
rate of a currency that gets none and lists it, and shows the source and date
beside the button. Each run records the source in Results C4 and in the
evidence CSV (`fx_source`): `Closing price of` or `ECB reference rate of` and
the date, `Manual (edited after … download)`, or `Manual`. The record of the
download is part of the input fingerprint. Whatever the source, the rates are
the user's responsibility.

### Day count and closing days (from 1.3.0)

S, E, M, T and the time to a reset date are the days counted on `Calendar`
after `AsOfDate`, up to and including the date, divided by `YearConvention`.
The default, calendar days over 365 with an empty table, gives the same years
as 1.2.0.

- `TABLE` counts every day except those of the table of closing days, so an
  empty table gives calendar days; `NONE` (from 1.3.5) counts every calendar
  day and ignores the table. `TARGET` counts the business days of the EUR
  TARGET calendar, by rule from 1 January 1999 (an earlier reporting date
  stops a run under `TARGET`). `WEEKENDS` (from 1.3.5) closes the days of the
  weekend mask only. `TARGET+TABLE` and `WEEKENDS+TABLE` close the days of the
  table too.
- `YearConvention` `ACTUAL` (from 1.3.5) is ACT/ACT ISDA: the period is split
  on 1 January, and the days counted in each calendar year are divided by the
  days the calendar counts in that whole year.
- The **table of closing days** (`Holiday_Table`, `I61:J160` of Params,
  headers *Bank Holiday* and *Description*) holds up to 100 dates. Every row
  is read, also below a blank row; an entry that is not a date stops a run
  (`PRM-HOLIDAY`).
- The floors and periods in business days (MPOR, `MinMaturityBD`,
  `SDFloorBD`) still use `BusinessDaysPerYear` (250), whatever the calendar.
- The day count, the weekend mask and the table are recorded on Results C4,
  in the evidence CSV (`year_convention`, `calendar`, `weekend_mask`,
  `holiday_table`) and in the input fingerprint. Results on two day counts
  are different results.

---

## 🏢 Counterparties (from 1.3.5)

One row per counterparty, in columns C to L; header on row 4
(`Counterparties_Header` = C4), data from row 5 (#831, #863). The sheet is
optional: no SA-CCR rule reads it, so it changes no EAD, and an empty sheet
gives no finding. It describes who each netting set faces, for the checks of a
run and the COREP C 34.06 sheet; a netting set names its counterparty in the
NettingSets column **Counterparty ID**. The template holds 6 counterparties,
with synthetic names and LEIs that pass the check digits but belong to no
entity.

| Col | Header | Allowed |
| --- | --- | --- |
| C | `CounterpartyID` | Required, unique, compared ignoring case; at most 64 characters, without `\|` or `#` |
| D | Counterparty name | Required; reported in C 34.06 |
| E | Report category | `BANK`, `NBFI`, `CORPORATE`, `CCP` or `CLEARING_BROKER`; blank = not classified |
| F | Intragroup | `Y`, `N`; blank = not provided |
| G | Investment firm | `Y`, `N`; blank = not provided. Read only for a counterparty whose netting sets give the sector `OFC` |
| H | Internal EAD limit | A number ≥ 0 in the reporting currency; blank = no limit, `0` = a limit of zero. Recorded and checked for its form, not compared with the EAD |
| I | LEI | 20 capital letters or digits whose ISO 7064 MOD 97-10 check digits pass |
| J | National code | For a counterparty without an LEI |
| K | Country | An ISO 3166-1 alpha-2 code, from a drop-down |
| L | Comment | Not read |

The validation lists cover rows 5 to 204. **Run SA-CCR** and **Validate
inputs** write a finding for each broken rule; none withholds an EAD or changes
the run class:

| Code | Severity | Finding |
| --- | --- | --- |
| `CP-ID`, `CP-ID-DUPLICATE` | ERROR | A row with data but no ID, an ID too long or holding `\|` or `#`, or an ID repeated |
| `CP-NAME` | ERROR | No name |
| `CP-CATEGORY` | ERROR | A report category outside the list |
| `CP-INTRAGROUP`, `CP-INVESTMENT-FIRM` | ERROR | A flag other than `Y`, `N` or blank |
| `CP-LIMIT` | ERROR | A limit that is not a number, or is negative |
| `CP-LEI` | ERROR | An LEI of the wrong form, or whose check digits fail |
| `CP-COUNTRY` | ERROR | Not an assigned ISO 3166-1 alpha-2 code |
| `CP-LEI-REQUIRED` | WARNING | A `BANK` counterparty without an LEI |
| `NS-COUNTERPARTY-UNKNOWN` | WARNING | A netting set whose Counterparty ID is not on the sheet |

The sheet is part of the input fingerprint. It is loaded from a CSV file with
no staging sheet (**Import CSV** on the sheet, or **Import CSV > Counterparties
file...**): columns `counterparty_id`, `counterparty_name`, `report_category`,
`intragroup`, `investment_firm`, `internal_ead_limit`, `lei`, `national_code`,
`country` and `comment` (version 2; version 1, without `investment_firm`, is
still read). A file is accepted or rejected as a whole, holds at most 10,000
records, and asks before it replaces counterparties already on the sheet.
**Templates > Counterparties template...** writes
`K-SACCR_Counterparties_v2.csv`; **Clear counterparties** empties the sheet
after a confirmation.

---

## 🧾 NettingSets

One row per legally enforceable netting set, in columns C to U; from 1.3.0
the header is on row 4 (`NettingSets_Header` = C4) and the data from row 5
(up to 1.2.0, header on row 6 and data from row 7). Amounts are
**netting-set totals in the reporting currency, after haircuts**; positive =
held, negative = posted. The template holds 17 netting sets and formats the
first 200 rows; the drop-down lists and the highlight of a repeated ID cover
rows 5 to 10,004.

| Col | Header | Allowed | Blank means | Engine behaviour |
| --- | --- | --- | --- | --- |
| C | `NettingSetID` | Unique text | — | A row with data but no ID is ignored with an error. A repeated ID: row ignored and the netting set `INVALID`. `TOTAL`, `TOTAL CRR`, `TOTAL BCBS` are reserved |
| D | Counterparty | Text | — | Copied to Results |
| E | Margined | `Y`, `N` | `N` | `Y` when a margin agreement exchanges variation margin |
| F | Client clearing role | `N`, `CM`, `CLIENT`, `CCP`, `MULTI` (header in 1.2.0 `Client clearing role (N / CM / CLIENT / CCP; MULTI rejected)`, #560; up to 1.1.0 `Client clearing role (N / CM / CLIENT)`) | `N` | `CM`: 5-day MPOR floor in both regimes. `CLIENT`: 5 days under CRR; under BCBS the 10-day floor, a conservative interpretation. `CCP` (from 1.0.2): the bank's trade exposure, as clearing member, to a CCP; 10-day floor in both regimes; R and S required. `MULTI` (from 1.0.2): a multi-level client structure, declared so that the set is **rejected** (`INVALID: multi-level client structure, not supported`). Every `CM`, `CLIENT` and `CCP` set gets an INFO line on Checks with its role, floor and rule |
| G | Remargin freq. (BD) | Whole number 0 to 10,000 | 1 (daily) | MPOR adds N − 1. Below 1 is read as daily, with a warning |
| H | Large or illiquid | `Y`, `N` | `N` | `Y`: 20-day MPOR floor. A margined set with more than 5,000 trades and `N` gives a warning only |
| I | Margin disputes | `Y`, `N` | `N` | `Y` doubles the MPOR: 2 × (F + N − 1) in both regimes |
| J | MPOR override (BD) | Whole number > 0 | None | Used only if not below the computed MPOR; otherwise the floor applies, with a warning |
| K | Net VM | Number | 0 | VM held on an unmargined set is rejected. VM posted on an unmargined set: BCBS keeps it in C as a one-way agreement (information line); CRR rejects it — enter the set as margined |
| L | NICA | Number | 0 | Net independent collateral amount; leave out posted collateral that is segregated and bankruptcy remote (CRE52.17); C of the cap |
| M | Threshold (TH) | ≥ 0 | 0 | Margined RC floor TH + MTA − NICA |
| N | MTA | ≥ 0 | 0 | As above |
| O | Alpha override | > 0 | Params `Alpha` | Any value other than 1.4 makes the run `WHAT-IF` |
| P | Regime override | `CRR`, `BCBS` | Params `Regime` | Every trade of the set takes this regime |
| Q | Margin agreements | blank, `MIXED`, `SHARED` | One agreement, or none, covering only this set | `MIXED` (several agreements, or margined and unmargined trades) and `SHARED` (one agreement over several sets) are declared so that the set is **rejected** (CRE52.74–.75; CRR Art. 274(4), 275(3)) |
| R | QCCP (from 1.0.2) | `Y`, `N`; role `CCP` only | Required for `CCP`; must be blank for every other role | `Y` if the CCP qualifies under the set's regime: under CRR authorised or recognised under EMIR (CRR Art. 4(1)(88)); under BCBS a QCCP as defined in CRE50.3. Your attestation. It sets the risk-weight rule stated on Checks, not the EAD |
| S | CCP retains VM (from 1.0.2) | `Y`, `N`; role `CCP` only | Required for `CCP`; must be blank for every other role | `Y` if the CCP retains variation margin and the bank's collateral is not protected against the CCP's insolvency: each trade then takes its own horizon (CRE54.8(3); CRR Art. 304(3)(d)). Needs Margined = `Y` |
| T | Counterparty sector (from 1.3.0, #674) | `CB`, `GG`, `CI`, `OFC`, `NFC`, `HH` | Not classified | No SA-CCR rule reads it: it feeds the EAD by sector on the Dashboard and in the run report. Any other value is `NS-CODE` and makes the set `INVALID` |
| U | Counterparty ID (from 1.3.5, #831) | An ID on Counterparties, compared ignoring case | Not linked | No SA-CCR rule reads it: it lets C 34.06 rank the counterparty. An unknown ID is a warning (`NS-COUNTERPARTY-UNKNOWN`); the set is still calculated |

Any invalid field makes the netting set `INVALID` with its EAD withheld
(`EAD withheld: N invalid netting-set field(s).`). For role `CCP`, R or S
blank or not `Y`/`N`, or S = `Y` on an unmargined set, is such a field; so is
R or S filled for any other role (`QCCP applies only to Client clearing role
CCP - leave it blank (found …).`). The MPOR (margined sets only) is the
floor + (N − 1), doubled for disputes, or the override when it is not lower;
the floor is 10 business days for `N` and `CCP`, 5 for `CM` and for `CLIENT`
under CRR, 10 for `CLIENT` under BCBS, and 20 with the large or illiquid
flag.

**Trade exposures to a CCP (from 1.0.2, #112).** Enter the clearing member's
trade exposure to a CCP as its own netting set with role `CCP`: its own
trades, and client trades it must reimburse on the CCP's default. Client
trades it need not reimburse have an exposure value of zero and are not
entered. The EAD stays in the regime's total; Checks states the risk-weight
rule (2% for a QCCP; for a non-qualifying CCP the standardised weight, to be
determined outside K-SACCR) and does not apply it. A CCP entered with role
`N` is calculated as a bilateral counterparty and cannot be detected.
Default-fund contributions cannot be entered (#400).

The regulation behind each column is on
[Margining and MPOR](Margining-and-MPOR) and
[Replacement Cost and Collateral](Replacement-Cost-and-Collateral).

---

## 📈 Trades

One row per **trade leg**; header in row 4 (`Trades_Header` = C4), data from
row 5. The template holds 65 trade rows and formats the first 5,000; from
1.3.0 the drop-down lists and the highlight of a repeated ID cover rows 5 to
100,004. An empty row is skipped; a row with
data but no Trade ID is rejected and makes its netting set `INCOMPLETE`.

| Col | Header | Allowed | Notes |
| --- | --- | --- | --- |
| C | `TradeID` | Unique text | A repeated ID rejects the later trade |
| D | `NettingSetID` | An ID on NettingSets | Unknown netting set: trade rejected |
| E | Asset class | `IR`, `FX`, `CR`, `EQ`, `CO`, `OT` | `OT` (other risks) exists under CRR only; under BCBS it is rejected |
| F | Sub-class | See below | Asset class + `_` + sub-class must be a key of the factor table valid in the regime |
| G | Risk factor / reference | Text without `\|` or `#` | IR: currency (`EUR`) or `EUR-INFL` for inflation. FX: pair (`EUR/USD` or `EURUSD`). CR/EQ: entity or index name. CO: commodity type. OT: primary risk driver |
| H | Instrument | `Linear`, `Option`, `CDO` | `CDO` needs attachment and detachment |
| I | Direction | `Long`, `Short` | Sign of the supervisory delta. IR: Long = pay fixed. FX: long the first currency. CR: Long = protection bought. Options: Long = bought |
| J | Option type | `Call`, `Put` | Options only |
| K | Nature | `Standard`, `Basis`, `Volatility` | Basis (factor × `BasisFactor`) and Volatility (× `VolatilityFactor`) form their own hedging sets |
| L | Hedging-set label | Text without `\|` or `#` | Required for Basis and Volatility trades |
| M | Notional | ≥ 0 (zero accepted from 1.2.0, #561) | Unsigned; Direction gives the sign. A zero notional adds nothing to the add-on, and the leg's MtM still counts in V (CRR Art. 275(1); CRE52.10). A negative notional rejects the trade (`notional must not be negative (use Direction for the sign)`). EQ/CO: market price × units |
| N | Notional CCY | A code of the FX table | Blank = reporting currency |
| O | MtM | Number (signed, positive = asset) | **Required**: enter 0 if the trade has no value |
| P | MtM CCY | A code of the FX table | Blank = notional currency |
| Q | Start date (S) | Date | IR/CR: start of the referenced period; blank = already started. **Required** for IR and credit options (swaption exercise date, earliest if Bermudan; cap or floor: start of the first period) |
| R | End date (E) | Date after S | IR/CR: end of the period; also sets the IR maturity bucket. Blank = M |
| S | Maturity date (M) | Date | Latest date the contract may be active (the contractual maturity, also for a settled-to-market trade). Blank = E, then T |
| T | Option expiry (T) | Date | Options: latest exercise date |
| U | Underlying price (P) | Number | Options; may be negative before the lambda shift |
| V | Strike (K) | Number | Options; may be negative before the lambda shift |
| W | Lambda shift | ≥ 0 | Added to both P and K in the delta; enter it when P or K can be zero or negative (CRE52.40 FAQ2). Under CRR, IR and commodity options use the RTS lambda instead; a different value entered here is ignored with a warning |
| X | Attachment (A) | 0 to < 1 | CDO tranches |
| Y | Detachment (D) | > A, ≤ 1 | CDO tranches; nth-to-default as A = (n − 1)/k, D = n/k |
| Z | Economic trade ID | Text without `\|` or `#` | Legs of one economic trade share it; blank = the row is a whole trade |
| AA | MtM leg | `Y`, `N` | `Y` on the one leg carrying the economic trade's MtM; every other leg `N` with MtM 0. Blank on a whole trade |
| AB | Settlement type (from 1.0.2) | `N`, `STM` | Blank or `N`: ordinary treatment. `STM`: settled-to-market, see below |
| AC | Next reset date (from 1.0.2) | Date | `STM` only, and then required: the first reset after the reporting date, not after M. Blank for an ordinary trade |
| AD | Comment | Text, up to 500 characters | Not read by the engine. In AB up to 1.0.1; moved two columns right in 1.0.2 |

**Sub-classes:** IR, FX, OT blank. CR: `AAA`…`CCC` (Basel ratings) or
`CQS1`…`CQS6` (CRR credit quality steps), `IG_INDEX`, `SG_INDEX`; an unrated
single name is entered as `CQS3`, or `CQS5` where CRR Art. 128 applies. EQ:
`SINGLE`, `INDEX`. CO: `ELECTRICITY`, `OIL_GAS`, `METALS`, `AGRICULTURAL`,
`OTHER`, `CLIMATIC` (CRR only).

An **unlisted multi-name credit position** (a basket that is not an index
listed on a recognised exchange) is not supported and cannot be detected
(#580): no factor row computes the notional-weighted factor of its
constituents, and the `CQS1`–`CQS6` rows carry the single-name correlation of
50%, where a multi-name reference entity takes 80% (CRR Art. 280c(1)(b), (3),
(5)(b)(ii)). Do not relabel a basket as `IG_INDEX` or `SG_INDEX` or round its
factor to a credit quality step: the add-on would be wrong in a run still
classified `REGULATORY`. A factor-table row with the weighted factor and a
correlation of 80%, added after a maintenance unlock of Params, gives a
`WHAT-IF` run.

### Dates and years

S, E, M and T are years from `AsOfDate` on the day count of `YearConvention`
and `Calendar` (from 1.3.0; up to 1.2.0 `DaysPerYear`), see
[Day count and closing days](#day-count-and-closing-days-from-130); S is
floored at 0. A trade is rejected when M is on or before the reporting date,
an option has expired or expires after M, or an IR/credit trade has E not
after S. Interest-rate maturity buckets by E: under **CRR** up to and
including 1 year, over 1 to 5, over 5; under **BCBS** under 1 year, 1 to 5,
over 5 — an end date exactly 1 year away is bucket 1 under CRR and bucket 2
under BCBS (#191). For a settled-to-market trade, M in the maturity factor is
the time to the next reset date, floored at 10 business days; S, E and T keep
their meaning.

### Settled-to-market trades (from 1.0.2, #360)

`STM` declares that the contract settles its outstanding exposure and resets
its value to zero on set dates. **Daily variation margin alone is not
`STM`**: a contract margined daily but not settled stays an ordinary trade in
a margined netting set. The qualification is yours.

| Rule | Consequence of breaking it |
| --- | --- |
| The next reset date is after the reporting date (the MtM is the value after that day's settlement) and not after the maturity as entered; a reset on the maturity date is accepted | Trade rejected (`next reset date must be after the reporting date …`, `next reset date is after the maturity date`); netting set `INCOMPLETE` |
| `STM` has a reset date; blank or `N` has none; no other code | Trade rejected (`a settled-to-market trade (STM) needs its next reset date`, `a next reset date is given but the settlement type is not STM …`, `settlement type must be N, STM or blank (found …)`) |
| Legs of one economic trade share the settlement type (blank and `N` alike) and the reset date | Every leg of the economic trade is rejected (`its legs have different settlement types …`, `its legs have different next reset dates`) |
| An `STM` trade needs the unmargined treatment | In a margined netting set the set is `INVALID: STM requires unmargined treatment; mixed margined/unmargined netting sets are not supported` — a limitation of the engine, not a regulatory prohibition |

M stays the contractual maturity, so a settled option can expire after its
reset date. A trade whose 1.0.1 `Maturity date (M)` held the next reset date
of a settled-to-market contract is now entered with its contractual maturity
in M, `STM` and the reset date. With AB and AC blank every trade keeps its
1.0.1 result.

### FX conventions

- The notional is **one leg**, in that leg's currency, which must be one of
  the pair: the foreign-currency leg, or when both are foreign the larger in
  reporting currency. Choosing the leg is yours; the engine checks the
  currency only.
- Both currencies of the pair need an FX rate.
- The hedging set is the pair in alphabetical order; a pair entered the other
  way round has its delta sign reversed. Linear FX trades may use either
  order.
- An **FX option** must be entered in **market quote order**: the base is the
  currency listed first in `EUR GBP AUD NZD USD CAD CHF JPY`; an unlisted
  currency comes after the listed ones (`USD/SEK`), two unlisted ones
  alphabetically (`NOK/SEK`). `JPY/USD` is rejected — enter `USD/JPY` with
  price and strike in that quote (CRE52.59 FAQ1).

### Economic trades and legs (#38)

| Rule | Consequence of breaking it |
| --- | --- |
| Legs of one transaction share an Economic trade ID and the same netting set | Every leg of the economic trade is rejected |
| Exactly one leg has MtM leg = `Y` and carries the MtM; every other leg `N` with MtM 0 | As above |
| Legs in **different** asset classes map one transaction to several risk categories (CRR Art. 277(3); CRE52.28) | — |
| Legs in the **same** asset class must all be options: an option combination (CRR Art. 274(6); CRE52.42(4), .43) | As above; a swap may not be split |
| A whole trade (blank Economic trade ID) has MtM leg `Y` or blank | Trade rejected |

The engine counts economic trades and legs separately (`economic trades used
… of …, legs … of …`). It checks the declared structure only: the mapping of
risk drivers is yours. Digital options are not supported; option legs are
calculated as an ordinary combination (#120).

---

## 🔗 Related

- [Workbook Guide](Workbook-Guide) — where each sheet sits
- [Outputs and Statuses](Outputs-and-Statuses) — what the run makes of these inputs
- [Troubleshooting](Troubleshooting) — common Checks messages
- Regulation: [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) · [Margining and MPOR](Margining-and-MPOR) · [Potential Future Exposure](Potential-Future-Exposure) · [Basel vs CRR](Basel-vs-CRR)
- [Home](Home)
