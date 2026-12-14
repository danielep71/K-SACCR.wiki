# 📤 Outputs and Statuses

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Statuses](https://img.shields.io/badge/Statuses-VALID_%C2%B7_INVALID_%C2%B7_INCOMPLETE_%C2%B7_NO_TRADES-1f3a5f?style=flat-square)
![Totals](https://img.shields.io/badge/Totals-one_per_regime-0969da?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.3.5-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [support matrix › Results](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md#support-matrix) and [INSTALLATION.md › Automation entry points](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#automation-entry-points) govern; where this page differs, the repository wins.

What **Run SA-CCR** writes, and how to tell whether it still describes the
inputs. The five output tables are **Results**, **HedgingSets**, **Buckets**,
**TradeCalc** and **Checks**. Every operation (run, validate, clear) empties
them first, so a stopped or validation-only run can never leave earlier
results looking current. **Validate staging** (from 1.1.0) rewrites Checks
only. From 1.2.0 the commands are on the K-SACCR Ribbon tab, and a completed
run opens Results; a run that stops, and **Validate inputs**, open Checks;
**Clear outputs** keeps the active sheet (#589). From 1.1.0 every output sheet is protected: none of its cells can be
typed into, pasted into or cleared, while the macros still write them (see
[Workbook Guide › Protection](Workbook-Guide#-protection)). From 1.3.0 the
five output sheets carry filter buttons on their header row, which work on the
protected sheet; a run keeps them and applies a filter you set to the new
rows. A completed run also writes the **Dashboard** (from 1.3.0) and, from
1.3.5, the **COREP C 34 sheets**; both are emptied by every operation as the
output tables are (see [below](#-dashboard-from-130)).

---

## 🧾 Results

One row per input netting set, in input order, then one **TOTAL** row per
regime present. Header in row 6 (`Results_Header` = C6); run summary in C4,
status in C5.

| Col | Header | Content |
| --- | --- | --- |
| C | NettingSetID | ID, or `TOTAL CRR` / `TOTAL BCBS` |
| D | Counterparty | From NettingSets |
| E | Regime | `CRR` or `BCBS` used for the set |
| F | Margined | `Y` / `N` |
| G | Trades used | Valid trade legs |
| H | MPOR (BD) | Margined sets only |
| I | V (sum MtM) | Sum of the trades' MtM in reporting currency |
| J | C (VM + NICA) | Collateral |
| K | RC | Replacement cost (margined RC for a margined set) |
| L–Q | AddOn IR · FX · CR · EQ · CO · OT | Asset-class add-ons (OT under CRR only) |
| R | AddOn aggregate | Sum of the asset-class add-ons |
| S | Multiplier | PFE multiplier |
| T | PFE | Multiplier × aggregate add-on |
| U | Alpha | 1.4 or the override |
| V | EAD margined | Margined sets: alpha × (RC + PFE) before the cap |
| W | EAD cap (unmargined) | Margined sets: the same set calculated as unmargined |
| X | **EAD** | The reported EAD: the lower of V and W for a margined set |
| Y | Cap applied | `Y` / `N` for margined sets; `n/a` for unmargined |
| Z | C (cap basis) | C of the cap: **NICA only**, in both regimes |
| AA | RC (cap basis) | RC of the unmargined calculation |
| AB | AddOn unmargined | Aggregate add-on with unmargined maturity factors |
| AC | Multiplier (cap basis) | Multiplier of the unmargined calculation |
| AD | EAD pre-CRM (from 1.3.5) | Alpha × (RC + PFE) computed as if the set were unmargined and held no collateral (`C = 0`, the unmargined maturity factors and the multiplier recomputed): the figure COREP C 34.02 reports, not the EAD. The TOTAL rows sum it |
| AE | Status | See below (column AD up to 1.3.0) |

From 1.3.5 Results has 29 columns. A process that reads Results by column
letter must follow the move of **Status** to AE; read it by header instead.

For a margined netting set, columns K–T show the **margined** figures and
X the EAD after the cap; Z–AC show the unmargined calculation behind the cap
(CRE52.2, CRE52.10; CRR Art. 274(3), `EBA-QA-2023_6962`). The regulation is
explained on [Replacement Cost and Collateral](Replacement-Cost-and-Collateral)
and [Potential Future Exposure](Potential-Future-Exposure).

### Netting-set statuses

The checks run in this order, so a set with an invalid field and a rejected
trade is `INVALID`. When a set with one of the two reasoned `INVALID`
statuses has further input errors, the status adds `; N other input error(s)`.
From 1.0.2, a conditional format highlights every `INVALID` and `INCOMPLETE`
row in **light red**, so withheld EADs stand out; `VALID`, `NO TRADES` and the
TOTAL rows are not highlighted. The format is part of the template: a workbook
that only receives the synchronized VBA keeps its Results sheet without it.

| Status (as written in AE) | Meaning | Figures |
| --- | --- | --- |
| `INVALID: N input error(s)` | A netting-set-level error: an invalid NettingSets field (from 1.0.2 also a missing or misplaced QCCP or retained-VM value), the ID listed twice, one reference given two sub-classes by its trades, or IR trades in a CRR set while `IRBucketOffset` is FALSE | **None**: EAD withheld |
| `INVALID: multi-level client structure, not supported` (from 1.0.2) | Client clearing role `MULTI` | **None**: EAD withheld |
| `INVALID: STM requires unmargined treatment; mixed margined/unmargined netting sets are not supported` (from 1.0.2) | A settled-to-market trade in a margined netting set | **None**: EAD withheld |
| `INCOMPLETE: N of M trade(s) rejected` | At least one of its trades was rejected | **None**: EAD withheld, never calculated from the remaining trades |
| `NO TRADES` | No trades refer to it (information line on Checks) | None, and not counted as withheld |
| `VALID` | Everything above passed | All columns |

### TOTAL rows

After the netting-set rows, `TOTAL CRR` then `TOTAL BCBS`, each only when the
regime has netting sets. Each sums, over **that regime's `VALID` netting sets
only**, V, C, RC, the six add-ons, the aggregate add-on, PFE and EAD; the
multiplier and the other columns stay empty. Its status says what it covers:

```text
6 of 8 netting set(s) VALID; 2 withheld
```

There is **no total across regimes**: a CRR and a BCBS EAD of the same
portfolio are alternatives, not parts (#198). `TOTAL`, `TOTAL CRR` and
`TOTAL BCBS` cannot be used as netting-set IDs. The TOTAL rows are bold.

Trade exposures to a CCP (role `CCP`, from 1.0.2) stay in their regime's
total. Checks names their share in an INFO line per regime that has `CCP`
netting sets, with reference `TOTAL CRR` or `TOTAL BCBS`:

```text
Trade exposures to CCPs in this total: 1 of 2 CCP netting set(s) VALID, EAD …; risk weights not applied.
```

<details>
<summary>Screenshots: Results after the demonstration run</summary>

<br>

![Results sheet after a run, left part: one row per netting set with regime, margining, trade count, MPOR, V, C, RC, add-ons by asset class, aggregate add-on and multiplier, and TOTAL CRR and TOTAL BCBS rows](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Results_AddOns.png)

![Results sheet after a run, right part: aggregate add-on, multiplier, PFE, alpha, margined EAD, unmargined cap, EAD, cap applied and status per netting set; two netting sets are INCOMPLETE because trades were rejected](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Results_EAD.png)

</details>

> ℹ️ The demonstration workbook enters CRE99 Example 3's WTI trade with actual
> dates over 365 days, so TradeCalc shows M = 0.7507 and `BCBS-EX3` shows an
> EAD of 5,405 (thousands) against the 5,406 printed in CRE99. The regression
> case enters exactly 0.75 years and matches 5,406.

---

## 🧮 TradeCalc

One row per trade leg read, valid or not. Header in row 5.

| Col | Header | Col | Header |
| --- | --- | --- | --- |
| C | TradeID | P | Supervisory duration |
| D | NettingSetID | Q | Adjusted notional d |
| E | Asset class | R | Supervisory delta |
| F | Status (`OK` / `EXCLUDED`) | S | MF unmargined |
| G | Hedging set (key such as `CO\|CLIMATIC\|STD`) | T | MF margined |
| H | Bucket / entity / type | U | Effective notional unmargined |
| I | SF (effective) | V | Effective notional margined |
| J | Notional (rep ccy) | W | IR bucket |
| K | MtM (rep ccy) | X | Stand-alone add-on |
| L | S | Y | Lambda |
| M | E | Z | Regime |
| N | M | AA | Messages |
| O | T (option) | | |

A column that does not apply is blank: T for a non-option, the supervisory
duration outside interest rate and credit, the margined MF and effective
notional in an unmargined set. For a settled-to-market trade (from 1.0.2),
**M** is the time to its next reset date, the remaining maturity the maturity
factor uses. In a `CCP` netting set whose CCP retains VM, **MF margined** is
each trade's own, so it can differ between the trades of the set. An `EXCLUDED` trade has only its reasons in
**Messages**. Effective notional = delta × d × MF.

<details>
<summary>Screenshots: TradeCalc</summary>

<br>

![TradeCalc sheet, left part: per trade, netting set, asset class, status, hedging set, bucket, effective supervisory factor, notional and MtM in reporting currency, S, E, M, T, supervisory duration, adjusted notional and supervisory delta](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_TradeCalc_Inputs.png)

![TradeCalc sheet, right part: per trade, adjusted notional, supervisory delta, unmargined and margined maturity factors, effective notionals, IR bucket, stand-alone add-on, lambda and regime](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_TradeCalc_AddOns.png)

</details>

---

## 🧱 HedgingSets and Buckets

**HedgingSets** (header row 5): NettingSetID, Asset class, Hedging set,
Trades, D1 (<1y; CRR <=1y), D2 (1-5y), D3 (>5y), Effective notional (IR / FX / OT),
Systematic: sum rho × A, Idiosyncratic: sqrt(sum (1−rho²) A²), Hedging-set
add-on, Add-on unmargined, Figures basis, SF effective (IR / FX / OT). Margined sets are shown
with the margined maturity factor; *Add-on unmargined* always shows the
unmargined add-on used for the cap.

**Buckets** (header row 5): NettingSetID, Asset class, Hedging set,
Bucket / entity / type, Trades, SF (effective), Correlation, Effective notional
unmargined and margined, Entity / type add-on unmargined and margined. A
bucket is an IR maturity bucket (on E), an FX currency pair, a credit or
equity reference entity, a commodity type, or an other-risks primary risk
driver.

<details>
<summary>Screenshots: HedgingSets and Buckets</summary>

<br>

![HedgingSets sheet: per netting set and hedging set, the IR maturity-bucket effective notionals D1 to D3, systematic and idiosyncratic components, hedging-set add-on, unmargined add-on, basis and supervisory factor](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_HedgingSets.png)

![Buckets sheet: per netting set, hedging set and maturity bucket, entity or commodity type, the trade count, supervisory factor, correlation, effective notionals and entity add-ons, unmargined and margined](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Buckets.png)

</details>

---

## 🚩 Checks

Header in row 5: **Severity**, **Sheet**, **Row**, **Reference**, **Message**,
from 1.1.0 **Origin** (column H), and from 1.3.0 **Code** (I) and **Field**
(J). Origin is `RUN` for the lines of
**Run SA-CCR** and **Validate inputs**, and `IMPORT` for those of
**Validate staging**, which replace them.

**Code** (from 1.3.0, #81) is the stable diagnostic code of the rule, such as
`TR-MATURED`, `NS-CODE` or `CSV-TYPE`: case-sensitive, it keeps its meaning
from version to version, while the wording of a message can change. INFO lines
have codes too, such as `NS-MPOR-INFO`, and a clean run writes one line,
`RUN-CLEAN`. The prefixes: `PRM-` and `LAYOUT-` for Params and the layout,
`SF-` and `FX-` for the two tables, `TABLE-` for their rows, `NS-` for netting
sets, `TR-` and `ECON-` for trades and economic trades, `RUN-` for the run,
`CP-` for the counterparties and `C34-` for the COREP sheets (from 1.3.5),
`CSV-` and `IMPORT-SUMMARY` for a staging validation. **Field** names the
field the line concerns, such as `Sub-class` or `QCCP`, or is blank for a rule
that spans fields or the whole run. Filter Checks by **Code**, not by the
wording of a message. A completed run whose message
reports errors or warnings ends it with `See the Checks sheet for details.`

| Severity | Meaning | Examples |
| --- | --- | --- |
| `ERROR` | An input rejected, a netting set withheld, or the run stopped | `trade has matured (maturity <= reporting date)` (code `TR-MATURED`; up to 1.2.0 prefixed `Trade excluded:`) · `EAD withheld: 1 trade(s) rejected - see the Trades messages.` · `Reporting currency missing.` |
| `WARNING` | Input accepted with an assumption, or a what-if difference | `Parameter missing - default 10 used.` · `MPOR override 3 BD is below the regulatory floor - 10 BD applied.` · `What-if: Alpha is 1.2 (regulatory 1.4).` |
| `INFO` | Information only | `Netting set has no trades - no EAD.` · `VM posted under a one-way margin agreement: …` · `Client facing its clearing member under CRR: MPOR floor 5 BD (CRR Art. 279c(1)).` · `Trade exposures to CCPs in this total: …` · `No issues found.` |

`ERROR` and `WARNING` lines are the `errors` and `warnings` counts of the run
message and the result line; `INFO` lines are counted only in the evidence
CSV. From 1.3.0 a rejected trade gets **one `ERROR` line for each rule it
breaks**, each with its code (up to 1.2.0 one line joined every reason); its
reason on TradeCalc still joins them. The error count therefore can be higher
than the number of rejected trades. After **Validate inputs**, Checks is the
only output. Common messages and what to do
are on [Troubleshooting](Troubleshooting).

**Role lines (from 1.0.2).** Every `CM`, `CLIENT` and `CCP` netting set gets
an INFO line naming its role, the MPOR floor and the rule applied, so the role
and method are in the run's evidence without a new Results column:

| Role | INFO line (margined set) |
| --- | --- |
| `CM` | `Clearing member facing its client: MPOR floor 5 BD (CRE54.12; CRR Art. 279c(1)).` |
| `CLIENT`, CRR | `Client facing its clearing member under CRR: MPOR floor 5 BD (CRR Art. 279c(1)).` |
| `CLIENT`, BCBS | `Client facing its clearing member under BCBS: MPOR floor 10 BD (a conservative interpretation: …).` |
| `CCP` | `Trade exposure to a QCCP: MPOR floor 10 BD (CRE54.8(2); CRR Art. 304(3)(b)); risk weight 2% (CRE54.7; CRR Art. 306(1)(a)), not applied.` |

When the large or illiquid flag raises the floor, the line adds `raised to 20
BD by the large or illiquid flag (CRE52.51; CRR Art. 285(3))`. For a `CCP`
set whose CCP retains VM, it adds the per-trade horizon. A non-qualifying CCP
reads `Trade exposure to a non-qualifying CCP` and `standardised risk weight
of the CCP (CRE54.41; CRR Art. 306(1)(b)), to be determined outside K-SACCR`;
with QCCP blank or invalid, `Trade exposure to a CCP of unknown QCCP status`
and no risk-weight rule. An unmargined `CM`, `CLIENT` or `CCP` set gets a line
saying that no MPOR floor applies. The risk weight is stated, never applied.

**IMPORT lines (from 1.1.0).** A staging validation writes an `INFO` summary
first, with its time and the rows and errors of each staging sheet, for
example:

```text
Staging validation <yyyy-mm-dd hh:mm:ss>: Import_NettingSets 3 rows, 0 errors; Import_Trades 5 rows, 0 errors, against the netting sets on Import_NettingSets. No issues found. Nothing was copied to NettingSets or Trades; Run SA-CCR writes the checks of a run here again.
```

Then one `ERROR` line per finding, in bold, with its sheet and row, a link in
**Reference** that leads to its cell, and its code, column, text and CSV line
in **Message**. Every finding is an error; at most 10,000 are listed and the
summary gives the full count. The codes are stable and start with `CSV-`:

| Group | Codes |
| --- | --- |
| Structural (Import CSV loads nothing) | `CSV-ENCODING`, `CSV-SYNTAX`, `CSV-EMPTY`, `CSV-DELIMITER`, `CSV-HEADER-DUPLICATE`, `CSV-HEADER-MISSING`, `CSV-HEADER-UNKNOWN`, `CSV-FIELD-COUNT`, `CSV-TOO-MANY-RECORDS`, `CSV-TOO-LARGE` |
| Values of a record | `CSV-BLANK-RECORD`, `CSV-REQUIRED`, `CSV-TYPE`, `CSV-RANGE`, `CSV-ALLOWED`, `CSV-LENGTH`, `CSV-FORMULA`, `CSV-DUPLICATE-KEY`, `CSV-RESERVED-KEY`, `CSV-ROW-RULE` |
| Between records | `CSV-NETTING-SET-UNKNOWN`, `CSV-ECON-MTM-LEG`, `CSV-ECON-MTM-VALUE`, `CSV-ECON-NETTING-SET`, `CSV-ECON-SETTLEMENT`, `CSV-ECON-ASSET-CLASS` |
| Against Params (staging validation only) | `CSV-CONTEXT-PARAMS`, `CSV-CONTEXT-MATURED`, `CSV-CONTEXT-EXPIRED`, `CSV-CONTEXT-RESET`, `CSV-CONTEXT-CURRENCY`, `CSV-CONTEXT-PAIR`, `CSV-CONTEXT-FACTOR`, `CSV-CONTEXT-REGIME` |

The meaning of each code is in the import specification page and in
[CSV_CONTRACT.md](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md) (Findings).
IMPORT lines leave Results and the run fingerprints as they are, but Checks
no longer shows the checks of the last run: until the next **Run SA-CCR**,
`ResultsStatus()` reads `EDITED` and the two exports refuse.

<details>
<summary>Screenshot: Checks after the demonstration run</summary>

<br>

![Checks sheet after the demonstration run: six ERROR lines, four for the three trades excluded, with their Trades row and reason, and two for the netting sets whose EAD is withheld](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_Checks.png)

</details>

---

## 📊 Dashboard (from 1.3.0)

The **Dashboard** sheet, the first output tab, gives the last run in one page
(#675). A run that completes writes it after the two reconciliations; every
operation (run, validate, clear) first empties it, so a run that fails leaves
no Dashboard. It adds **no calculation**: every figure is a count, a sum, a
share or a ranking of what the run wrote on Results, TradeCalc and Checks, of
the NettingSets inputs, or of the reconciliation sheets.

- Each regime apart: one column per regime, CRR then BCBS, never added.
- Amounts, rankings and shares use the `VALID` netting sets; amounts are in
  units of the reporting currency.
- Four cards (EAD, RC, PFE per regime and the share of the ten largest netting
  sets), then the run, key figures, counts and units, and eleven numbered
  views: EAD by counterparty sector, EAD by clearing role, add-on by asset
  class, EAD composition, ten largest netting sets, concentration (with the
  Herfindahl index), maturity profile, trades by asset class, data quality and
  diagnostic codes, reconciliation, and from notional to EAD.
- Its status cell shows `Results!C5` and turns red when the inputs change.
  The sheet is protected like the other output sheets.

It is a summary for reading, not a source: use the figures of Results, not
its rounded ones. The formatted run report copies it (see
[Reconciliation and Evidence](Reconciliation-and-Evidence)).

---

## 🏛️ COREP C 34 sheets (from 1.3.5)

Eight sheets after ReconSummary, with a teal tab, reproduce the layout of the
EBA templates COREP C 34 of reporting framework 4.2 (#666). They are a working
copy for reading and checking, **not a submission**: no XBRL is written and
many cells stay empty.

| Sheet | Template | Filled by a run |
| --- | --- | --- |
| `C_34.02.a(0001)` | C 34.02, CCR exposures by approach: all CCR exposures | Row 0030, SA-CCR for derivatives |
| `C_34.02.a(0002)` | The same, excluding exposures to CCPs | Row 0030 |
| `C_34.02.b(0001)`, `C_34.02.b(0002)` | C 34.02, part b: IMM, SFT methods and totals | None |
| `C_34.03(0001)` | C 34.03, SA-CCR exposures by risk category | Every cell |
| `C_34.03(0002)` | C 34.03 for the simplified SA-CCR | None yet |
| `C_34.06` | C 34.06, the twenty largest counterparties by exposure value | Every cell but the risk-weighted amount |
| `C_34.10` | C 34.10, exposures to CCPs | None |

A filled cell is white; an orange cell reads `Not yet: #850` or
`Not yet: #851` (simplified SA-CCR, original exposure method); a grey cell is
not filled and its note says why; a hatched cell has no datapoint. Row 7 of
each sheet explains the colours, and **Help** summarizes the sheet.

- **CRR, `VALID` netting sets only.** Cell C8 says how many CRR netting sets
  were read and how many were withheld; read it first. Row 5 shows the status
  of the results, as on Results.
- **Sources:** Results, TradeCalc and HedgingSets, and the inputs NettingSets,
  Trades and Counterparties; amounts in the reporting currency, unscaled.
- **When:** after the Dashboard; every run, **Validate inputs** and **Clear
  outputs** first empty the filled cells and C8. A run that cannot write them
  all fails with `COREP sheets not written: …`.
- **Figures:** an economic trade counts once; the exposure value pre-CRM is
  the sum of Results **EAD pre-CRM**; the incurred CVA loss is taken as zero,
  so the exposure value post-CRM equals the exposure value.
- **C 34.06** groups the netting sets by their **Counterparty ID**, ranks the
  counterparties by exposure value and reports the first twenty with the name,
  LEI or national code, sector, counterparty type and residency from
  [Counterparties](Inputs#-counterparties-from-135); the enumerated cells hold
  EBA data point model member codes.

Run findings, all WARNING lines that change no EAD: `C34-CODE-MISSING`,
`C34-SECTOR`, `C34-INVESTMENT-FIRM`, `C34-UNRANKED` and `CP-LEI-REQUIRED`.
Some EBA validation rules on C 34.03, of severity warning, can fail on
K-SACCR's figures; check those rows before relying on them.

---

## 🧺 Staging statuses

From 1.1.0 each staging sheet, `Import_NettingSets` and `Import_Trades`,
shows its status in D7, under the source file (D4), the load time (D5) and
the record count (D6). The cells are locked; the macros write them.

| Status | Meaning |
| --- | --- |
| `EMPTY` | Nothing has been loaded (as the template ships) |
| `LOADED` | A file was loaded and nothing on the sheet changed since; a header-only file reads `LOADED` with 0 records |
| `EDITED` | A staged cell was changed after the last load, validation or commit |
| `VALID` | The last **Validate staging** found nothing on this sheet |
| `INVALID` | The last **Validate staging** found at least one finding on this sheet, listed on Checks |
| `OUT OF DATE` | The sheet read `VALID`, but a staged row, `NettingSets`, `Trades` or Params changed since. Shown when the sheet is activated; it reads `VALID` again if the change is undone |
| `COMMITTED` | **Commit import** wrote the sheet's rows to its input sheet; the rows stay as a record of what was loaded |

From 1.2.0 the Status group of the K-SACCR tab shows both statuses, as
`NettingSets staging: …` and `Trades staging: …`, and **Validate staging** is
enabled only while a staging sheet is not `EMPTY`, **Commit import** only
while one reads `VALID` (see
[Workbook Guide › Enabled states](Workbook-Guide#enabled-states)).

The status is for the user. **Commit import** does not rely on it: it checks
itself that a validation without findings still matches the staged rows, the
input sheets and Params, so a `VALID` saved with the workbook is never enough
to commit. A commit uses the validation up: committing again needs a new
one. The staging sheets are not inputs of a run, so loading, editing or
validating them leaves Results C5 as it is.

---

## 🏷️ REGULATORY or WHAT-IF

Every run and validation is classified against parameter set
`CRE52-CRR-2026-10-09` (see [Inputs › Regulatory or what-if](Inputs#regulatory-or-what-if)):

| Class | Shown as |
| --- | --- |
| `REGULATORY` | Message `Parameters: regulatory set CRE52-CRR-2026-10-09`; C4 `\| regulatory parameters CRE52-CRR-2026-10-09` |
| `WHAT-IF` | Message `WHAT-IF RUN: N parameter(s) differ from the regulatory set (listed on Checks).`; C4 `\| WHAT-IF: N parameter(s) differ from CRE52-CRR-2026-10-09`; one `What-if:` warning per difference |

`REGULATORY` means the calibration equals the reference set. It is not a
statement that every input is valid, nor a regulatory approval.

---

## 🕒 Run info and freshness

### C4: run summary

```text
Last run <yyyy-mm-dd hh:mm:ss> | reporting date 2026-09-30 | ccy EUR | economic trades used 62 of 65, legs 62 of 65 | errors 6, warnings 0 | regulatory parameters CRE52-CRR-2026-10-09 | year 365 days, calendar TABLE | FX Manual | inputs 6423AAF0 | <seconds> s | EAD withheld for 2 netting set(s): …
```

The figures are those of the demonstration run of `INSTALLATION.md` at
`v1.3.5` (`errors=6`, `inputs=6423AAF0`). From 1.3.0 the summary adds the day
count and the source of the FX rates (`| year … days, calendar … | FX …`),
with the entries and fingerprint of the table of closing days when the
calendar uses it. The fingerprint covers the input headers and, from 1.3.5,
the counterparties, so the same inputs can have another fingerprint in another
version: the clearing-role header of 1.2.0 (#560) changed it from `3B2754CA`
(1.0.2 and 1.1.0) to `119D94E2`, as the new input columns of 1.0.2 had changed
it from `7B68D18F` (the 1.0.1 release workbook), and 1.3.0 and 1.3.5 give
others again. The time and duration change at every run. The withheld netting sets are split
by regime, for example `BCBS 1, CRR 1` (#276). Other forms:
`Last validation … | outputs cleared: press Run SA-CCR to calculate`,
`Last run … FAILED - see Checks sheet (N errors)`,
`Last run … FAILED - error …` and `Outputs cleared …`.

### C5: status formula

| C5 reads | `ResultsStatus()` | Meaning |
| --- | --- | --- |
| `Inputs unchanged since the last run (inputs XXXXXXXX); outputs are checked when evidence is exported` (1.0.0: `Results current (inputs XXXXXXXX)`) | `CURRENT` | The inputs equal those of the last completed run, and the outputs are still those it wrote |
| The same as `CURRENT` | `EDITED` (from 1.0.1) | The inputs are unchanged, but an output cell on Results, Checks or a reconciliation sheet was changed after the run, or (from 1.1.0) **Validate staging** rewrote Checks |
| `OUT OF DATE - inputs changed since the last run; press Run SA-CCR.` (red) | `STALE` | An input changed after the run, also through **Commit import** (from 1.1.0) or **Restore parameters** (from 1.2.0) |
| `No results: press Run SA-CCR.` | `NONE` | No valid completed run |
| `Status unavailable: <reason>` | (raises `ERR_PARAMS_LAYOUT`) | A Params workbook name is missing or broken |

How it works: a completed run stores the **input fingerprint** (eight
hexadecimal characters) in the hidden workbook name **`SACCR_RunInputs`**,
which is emptied at the start of every run and validation, and by
**Clear outputs**. The formula
`=ResultsStatusText(SACCR_RunInputs,NettingSets!$C:$U,Trades!$C:$AC,Params!$1:$1048576,Counterparties!$C:$L)`
(from 1.3.5; `NettingSets!$C:$S` without Counterparties up to 1.2.0, and
`$C:$Q` and `$C:$AA` up to 1.0.1) watches the input sheets and the whole
of Params, recomputes the fingerprint and compares. The fingerprint covers
Counterparties (from 1.3.5), NettingSets, Trades (every column before the
Comment, so from 1.0.2 also the settlement type and next reset date), every
Params parameter read through its name, the factor and FX tables, the day
count, the weekend mask and the table of closing days, the record of an FX
download, the input headers, the **type** of each value (the number `47756`
and the text `'47756` differ, as do two error values) and the date system.
Descriptions, references, comments and formatting do not count, nor does a
header changed only in case or spacing. Params is read through its names, so
an edit is found also after its tables moved.

C5 checks the **inputs only**. Watching the output sheets as well would
recompute their fingerprint after every edit, for every row of a large
portfolio. An output cell changed by hand after the run is reported by
`ResultsStatus()` as `EDITED` (from 1.0.1), and the two exports refuse it
(see [Reconciliation and Evidence](Reconciliation-and-Evidence)). When an
input changed as well, `ResultsStatus()` says `STALE`. From 1.1.0 the output
sheets are protected, so an output cell changes by hand only after a
maintenance unlock; the protection does not replace this check.

A completed run also stores the **output fingerprint** in the hidden name
**`SACCR_RunOutputs`**: the run summary, the reconciliation summaries and
the tables the evidence CSV copies (Results, the two reconciliations,
Checks). Every operation empties it first. An output cell edited after the
run no longer matches it, and **Export evidence** and **Export report** refuse (see
[Reconciliation and Evidence](Reconciliation-and-Evidence)).

**On the Ribbon (from 1.2.0).** The Results label of the K-SACCR tab reads
C5: `Results: CURRENT`, `Results: OUT OF DATE` or `Results: NONE`
(`Results: UNKNOWN` for any other text, such as `Status unavailable`). It
never shows `EDITED`, which only `ResultsStatus()` and the exports detect.
**Export evidence** and **Export report** are disabled while the label reads
`OUT OF DATE` or `NONE`; an enabled export can still refuse. The Dashboard
shows the same status as C5.

> ⚠️ `NONE` does not prove every output cell is empty: a protected sheet may
> keep old values after a failed clear. The run error says so separately.

In **manual calculation**, press **F9** after an edit to refresh C5; then
select another sheet, and the Ribbon's Results label follows. A run
always recalculates first; if the recalculation does not finish (for example
after **Esc**) the run stops with `ERR_RECALC_PENDING` and the earlier
results are no longer reported as current.

---

## 🔗 Related

- [Inputs](Inputs) — what feeds these tables
- [Reconciliation and Evidence](Reconciliation-and-Evidence) — comparing with a bank and exporting the run
- [How It Works](How-It-Works) — the calculation flow and the result line
- [Troubleshooting](Troubleshooting) — Checks messages and run stops
- [Workbook Guide](Workbook-Guide) · [Home](Home)
