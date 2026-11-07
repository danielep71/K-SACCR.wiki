# 📥 Inputs

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Params](https://img.shields.io/badge/Params-20_parameters-217346?style=flat-square)
![NettingSets](https://img.shields.io/badge/NettingSets-17_columns-0969da?style=flat-square)
![Trades](https://img.shields.io/badge/Trades-28_columns-0969da?style=flat-square)
![CSV](https://img.shields.io/badge/CSV_import-contract_v1-1f3a5f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [support matrix](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md#support-matrix) of the methodology, the [CSV input contract](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md) and the template govern; where this page differs, the repository wins.

The three input sheets, **Params**, **NettingSets** and **Trades**, column by
column as the template at `v1.2.0` lays them out, with what the engine
does with each value, and the two ways to fill them: typing or pasting, or a
CSV import through the staging sheets. Release 1.2.0 changes no input column,
code or table; two corrections of the input contract, kept apart from its
Ribbon changes, rename the NettingSets clearing-role header (#560) and accept
a zero notional on every path (#561). Yellow cells are inputs; from 1.1.0 the workbook protection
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
| Type or paste | Type into the yellow cells, or paste **values only** into the input columns; a paste into a locked cell is refused | Params, NettingSets, Trades and the bank sheets |
| CSV import (from 1.1.0) | **Import CSV** onto a staging sheet, correct, **Validate staging**, **Commit import**, then **Run SA-CCR** | NettingSets and Trades only. Params and the bank sheets are not imported |

Both ways give the same inputs: a run on committed rows gives the same result
line, input fingerprint and EADs as a run on the same rows typed by hand.

### CSV files (contract version 1)

One file per sheet: a **NettingSets file**, one record per netting set, and a
**Trades file**, one record per trade **leg**. Each CSV column fills one sheet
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
| Limits | 10,000 NettingSets records, 100,000 Trades records, 128 MiB per file; a file over a limit is rejected whole |

A file saved by Excel in a locale with a decimal comma or local dates is
rejected; write the files with a program that follows the contract. A
header-only file is valid and holds no record. To start a file, use the
**Templates** menu of the K-SACCR tab: **NettingSets template...** or
**Trades template...** writes the header line alone
(`K-SACCR_NettingSets_v1.csv`, `K-SACCR_Trades_v1.csv`; up to 1.1.0 the
**Export CSV template** buttons on `NettingSets` and `Trades`), and
**Import specification...**, like the **Export import specifications** button
on a staging sheet, saves one HTML page with every column, rule and finding
code, and an example of each file. The files of 1.1.0 are unchanged in
1.2.0: contract version 1, the same column names. The full contract is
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

From 1.1.0 only `AsOfDate`, `ReportingCcy` and `Regime` are yellow and
editable. Every other value is a reference regulatory parameter, filled grey
and locked: it is changed only through a
[maintenance unlock](Workbook-Guide#maintenance-unlock), and the run is then
`WHAT-IF`, except for the conventions `DaysPerYear` and `IRBucketOffset` (see
below). From 1.2.0 **Restore parameters** puts every one of them back to the
regulatory value, without an unlock (see
[below](#restore-parameters-from-120)).

| Code (workbook name) | Template value | Allowed | If missing | Reference |
| --- | --- | --- | --- | --- |
| `AsOfDate` | 2026-09-30 | A date (data validation 2000-01-01 to 2100-12-31) | **Run stops** | Reporting date; all dates are measured from it |
| `ReportingCcy` | `EUR` | Three letters A–Z, case and surrounding spaces ignored (format only, not ISO membership) | **Run stops** | Every amount is converted into it |
| `Alpha` | 1.4 | > 0 | Default 1.4, warning | CRE52.1; CRR Art. 274(2) |
| `MultiplierFloor` | 0.05 | ≥ 0 and < 1 | Default 0.05, warning | CRE52.23 |
| `DaysPerYear` | 365 | 360 to 366 | Default 365, warning | Day count for S, E, M, T (a convention) |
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

`DaysPerYear` and `IRBucketOffset` are **conventions**: changing them does
not change the class. The class is shown in the run message, in Results C4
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
| Restored | `Alpha`, `MultiplierFloor`, `BusinessDaysPerYear`, `MinMaturityBD`, `SDFloorBD`, `MPORFloorBilateral`, `MPORFloorCleared`, `MPORFloorLarge`, `BasisFactor`, `VolatilityFactor`, `IRCorrBucket12`, `IRCorrBucket23`, `IRCorrBucket13`, `LambdaThresholdIR` and `LambdaThresholdCO`; the conventions `DaysPerYear` (365) and `IRBucketOffset` (TRUE); and the 26 rows of the factor table, columns `SF_Key` to `Regimes` |
| Not changed | `AsOfDate`, `ReportingCcy`, `Regime`, the FX table, the descriptive Reference column of the factor table, and the alpha overrides on NettingSets, which are inputs |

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
   recalculated: Results reads `OUT OF DATE`, and the evidence export
   refuses, until the next **Run SA-CCR**. The status cells are recalculated
   before the Excel settings are restored, so C5 and the Ribbon follow the
   restore also in manual calculation.

It puts back the whole set at once, not a single value: write down a what-if
value before restoring if you need it again. Automation calls
`RestoreRegulatoryParameters_Silent()`, which asks nothing and returns
`RESULT=RESTORED; parameters=…; factor_rows=…`, `RESULT=UNCHANGED`,
`RESULT=REFUSED; reason=…` or `RESULT=FAILED; error=…; rollback=…`.

### Supervisory-factor table (`SF_Table`, C28:K54)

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
(`no supervisory factor for '…' (check sub-class)`).

<details>
<summary>Screenshot: the supervisory-factor table</summary>

<br>

![Params sheet, supervisory-factor table: per SF_Key the asset class, category, supervisory factor, correlation, supervisory option volatility, commodity hedging set, the regimes it applies to and its CRE52 or CRR reference; the climatic commodity and other-risk rows apply under CRR only](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Params_Supervisory.png)

</details>

### FX table (`FX_Table`, C57:E62)

| Column | Header | Content |
| --- | --- | --- |
| C | `FX_Ccy` | Three-letter code, unique |
| D | Currency | Description, not read |
| E | Units of reporting ccy per 1 unit | Rate > 0 |

The template rates (EUR 1, USD 0.86, GBP 1.16, JPY 0.0058, CHF 1.07) are
**illustrative**: K-SACCR sources no market data. The FX table and the rows
below it (C58:E257) are editable. Add currencies directly below the last row,
with no blank row. The rate of the reporting currency
**must be 1**, or the run stops (`Rate of the reporting currency must be 1
(found …)`). A missing or non-positive rate drops that currency with a
warning; a currency listed twice with different rates stops the run.

---

## 🧾 NettingSets

One row per legally enforceable netting set; header in row 6
(`NettingSets_Header` = C6), data from row 7. Amounts are **netting-set
totals in the reporting currency, after haircuts**; positive = held,
negative = posted. The template holds 17 netting sets.

| Col | Header | Allowed | Blank means | Engine behaviour |
| --- | --- | --- | --- | --- |
| C | `NettingSetID` | Unique text | — | A row with data but no ID is ignored with an error. A repeated ID: row ignored and the netting set `INVALID`. `TOTAL`, `TOTAL CRR`, `TOTAL BCBS` are reserved |
| D | Counterparty | Text | — | Copied to Results |
| E | Margined (Y/N) | `Y`, `N` | `N` | `Y` when a margin agreement exchanges variation margin |
| F | Client clearing role (N / CM / CLIENT / CCP; MULTI rejected) | `N`, `CM`, `CLIENT`, `CCP`, `MULTI` (from 1.2.0 the header names every code, #560; up to 1.1.0 it read `Client clearing role (N / CM / CLIENT)`) | `N` | `CM`: 5-day MPOR floor in both regimes. `CLIENT`: 5 days under CRR; under BCBS the 10-day floor, a conservative interpretation. `CCP` (from 1.0.2): the bank's trade exposure, as clearing member, to a CCP; 10-day floor in both regimes; R and S required. `MULTI` (from 1.0.2): a multi-level client structure, declared so that the set is **rejected** (`INVALID: multi-level client structure, not supported`). Every `CM`, `CLIENT` and `CCP` set gets an INFO line on Checks with its role, floor and rule |
| G | Remargin frequency N (BD) | Whole number 0 to 10,000 | 1 (daily) | MPOR adds N − 1. Below 1 is read as daily, with a warning |
| H | >5,000 trades or illiquid collateral (Y/N) | `Y`, `N` | `N` | `Y`: 20-day MPOR floor. A margined set with more than 5,000 trades and `N` gives a warning only |
| I | Margin disputes (Y/N) | `Y`, `N` | `N` | `Y` doubles the MPOR: 2 × (F + N − 1) in both regimes |
| J | MPOR override (BD) | Whole number > 0 | None | Used only if not below the computed MPOR; otherwise the floor applies, with a warning |
| K | Net VM held (+) / posted (−) | Number | 0 | VM held on an unmargined set is rejected. VM posted on an unmargined set: BCBS keeps it in C as a one-way agreement (information line); CRR rejects it — enter the set as margined |
| L | NICA | Number | 0 | Net independent collateral amount; leave out posted collateral that is segregated and bankruptcy remote (CRE52.17); C of the cap |
| M | Threshold TH | ≥ 0 | 0 | Margined RC floor TH + MTA − NICA |
| N | MTA | ≥ 0 | 0 | As above |
| O | Alpha override | > 0 | Params `Alpha` | Any value other than 1.4 makes the run `WHAT-IF` |
| P | Regime override (blank = Params) | `CRR`, `BCBS` | Params `Regime` | Every trade of the set takes this regime |
| Q | Margin agreements (blank / MIXED / SHARED) | blank, `MIXED`, `SHARED` | One agreement, or none, covering only this set | `MIXED` (several agreements, or margined and unmargined trades) and `SHARED` (one agreement over several sets) are declared so that the set is **rejected** (CRE52.74–.75; CRR Art. 274(4), 275(3)) |
| R | QCCP (Y/N) (from 1.0.2) | `Y`, `N`; role `CCP` only | Required for `CCP`; must be blank for every other role | `Y` if the CCP qualifies under the set's regime: under CRR authorised or recognised under EMIR (CRR Art. 4(1)(88)); under BCBS a QCCP as defined in CRE50.3. Your attestation. It sets the risk-weight rule stated on Checks, not the EAD |
| S | CCP retains VM, collateral not protected (Y/N) (from 1.0.2) | `Y`, `N`; role `CCP` only | Required for `CCP`; must be blank for every other role | `Y` if the CCP retains variation margin and the bank's collateral is not protected against the CCP's insolvency: each trade then takes its own horizon (CRE54.8(3); CRR Art. 304(3)(d)). Needs Margined = `Y` |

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
row 5. The template holds 65 trade rows. An empty row is skipped; a row with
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
| L | Basis / vol hedging-set label | Text without `\|` or `#` | Required for Basis and Volatility trades |
| M | Notional | ≥ 0 (zero accepted from 1.2.0, #561) | Unsigned; Direction gives the sign. A zero notional adds nothing to the add-on, and the leg's MtM still counts in V (CRR Art. 275(1); CRE52.10). A negative notional rejects the trade (`notional must not be negative (use Direction for the sign)`). EQ/CO: market price × units |
| N | Notional CCY | A code of the FX table | Blank = reporting currency |
| O | MtM | Number (signed, positive = asset) | **Required**: enter 0 if the trade has no value |
| P | MtM CCY | A code of the FX table | Blank = notional currency |
| Q | Start date (S) | Date | IR/CR: start of the referenced period; blank = already started. **Required** for IR and credit options (swaption exercise date, earliest if Bermudan; cap or floor: start of the first period) |
| R | End date (E) | Date after S | IR/CR: end of the period; also sets the IR maturity bucket. Blank = M |
| S | Maturity date (M) | Date | Latest date the contract may be active (the contractual maturity, also for a settled-to-market trade). Blank = E, then T |
| T | Option expiry (T) | Date | Options: latest exercise date |
| U | Underlying price P | Number | Options; may be negative before the lambda shift |
| V | Strike K | Number | Options; may be negative before the lambda shift |
| W | Lambda shift | ≥ 0 | Added to both P and K in the delta; enter it when P or K can be zero or negative (CRE52.40 FAQ2). Under CRR, IR and commodity options use the RTS lambda instead; a different value entered here is ignored with a warning |
| X | Attachment A | 0 to < 1 | CDO tranches |
| Y | Detachment D | > A, ≤ 1 | CDO tranches; nth-to-default as A = (n − 1)/k, D = n/k |
| Z | Economic trade ID | Text without `\|` or `#` | Legs of one economic trade share it; blank = the row is a whole trade |
| AA | MtM leg (Y/N) | `Y`, `N` | `Y` on the one leg carrying the economic trade's MtM; every other leg `N` with MtM 0. Blank on a whole trade |
| AB | Settlement type (N/STM) (from 1.0.2) | `N`, `STM` | Blank or `N`: ordinary treatment. `STM`: settled-to-market, see below |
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

S, E, M and T are years from `AsOfDate` on the `DaysPerYear` basis; S is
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
