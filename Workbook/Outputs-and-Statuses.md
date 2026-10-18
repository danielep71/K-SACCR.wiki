# 📤 Outputs and Statuses

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Statuses](https://img.shields.io/badge/Statuses-VALID_%C2%B7_INVALID_%C2%B7_INCOMPLETE_%C2%B7_NO_TRADES-1f3a5f?style=flat-square)
![Totals](https://img.shields.io/badge/Totals-one_per_regime-0969da?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.0.1-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [support matrix › Results](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#support-matrix) and [INSTALLATION.md › Automation entry points](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/INSTALLATION.md#automation-entry-points) govern; where this page differs, the repository wins.

What **Run SA-CCR** writes, and how to tell whether it still describes the
inputs. The five output tables are **Results**, **HedgingSets**, **Buckets**,
**TradeCalc** and **Checks**. Every operation (run, validate, clear) empties
them first, so a stopped or validation-only run can never leave earlier
results looking current.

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
| AD | Status | See below |

For a margined netting set, columns K–T show the **margined** figures and
X the EAD after the cap; Z–AC show the unmargined calculation behind the cap
(CRE52.2, CRE52.10; CRR Art. 274(3), `EBA-QA-2023_6962`). The regulation is
explained on [Replacement Cost and Collateral](Replacement-Cost-and-Collateral)
and [Potential Future Exposure](Potential-Future-Exposure).

### Netting-set statuses

The checks run in this order, so a set with an invalid field and a rejected
trade is `INVALID`.

| Status (as written in AD) | Meaning | Figures |
| --- | --- | --- |
| `INVALID: N input error(s)` | A netting-set-level error: an invalid NettingSets field, the ID listed twice, one reference given two sub-classes by its trades, or IR trades in a CRR set while `IRBucketOffset` is FALSE | **None**: EAD withheld |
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

<details>
<summary>Screenshots: Results after the demonstration run</summary>

<br>

![Results sheet after a run, left part: one row per netting set with regime, margining, trade count, MPOR, V, C, RC, add-ons by asset class, aggregate add-on and multiplier, and TOTAL CRR and TOTAL BCBS rows](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_Results_AddOns.png)

![Results sheet after a run, right part: aggregate add-on, multiplier, PFE, alpha, margined EAD, unmargined cap, EAD, cap applied and status per netting set; two netting sets are INCOMPLETE because trades were rejected](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_Results_EAD.png)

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
notional in an unmargined set. An `EXCLUDED` trade has only its reasons in
**Messages**. Effective notional = delta × d × MF.

<details>
<summary>Screenshots: TradeCalc</summary>

<br>

![TradeCalc sheet, left part: per trade, netting set, asset class, status, hedging set, bucket, effective supervisory factor, notional and MtM in reporting currency, S, E, M, T, supervisory duration, adjusted notional and supervisory delta](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_TradeCalc_Inputs.png)

![TradeCalc sheet, right part: per trade, adjusted notional, supervisory delta, unmargined and margined maturity factors, effective notionals, IR bucket, stand-alone add-on, lambda and regime](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_TradeCalc_AddOns.png)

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

![HedgingSets sheet: per netting set and hedging set, the IR maturity-bucket effective notionals D1 to D3, systematic and idiosyncratic components, hedging-set add-on, unmargined add-on, basis and supervisory factor](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_HedgingSets.png)

![Buckets sheet: per netting set, hedging set and maturity bucket, entity or commodity type, the trade count, supervisory factor, correlation, effective notionals and entity add-ons, unmargined and margined](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_Buckets.png)

</details>

---

## 🚩 Checks

Header in row 5: **Severity**, **Sheet**, **Row**, **Reference**, **Message**.

| Severity | Meaning | Examples |
| --- | --- | --- |
| `ERROR` | An input rejected, a netting set withheld, or the run stopped | `Trade excluded: trade has matured (maturity <= reporting date)` · `EAD withheld: 1 trade(s) rejected - see the Trades messages.` · `Reporting currency missing.` |
| `WARNING` | Input accepted with an assumption, or a what-if difference | `Parameter missing - default 10 used.` · `MPOR override 3 BD is below the regulatory floor - 10 BD applied.` · `What-if: Alpha is 1.2 (regulatory 1.4).` |
| `INFO` | Information only | `Netting set has no trades - no EAD.` · `VM posted under a one-way margin agreement: …` · `No issues found.` |

`ERROR` and `WARNING` lines are the `errors` and `warnings` counts of the run
message and the result line; `INFO` lines are counted only in the evidence
CSV. A trade is listed once with **all** its reasons, separated by `;`. After
**Validate inputs**, Checks is the only output. Common messages and what to do
are on [Troubleshooting](Troubleshooting).

<details>
<summary>Screenshot: Checks after the demonstration run</summary>

<br>

![Checks sheet after the demonstration run: five ERROR lines, three trades excluded with their Trades row and reason, and two netting sets whose EAD is withheld](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_Checks.png)

</details>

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
Last run <yyyy-mm-dd hh:mm:ss> | reporting date 2026-09-30 | ccy EUR | economic trades used 62 of 65, legs 62 of 65 | errors 5, warnings 0 | regulatory parameters CRE52-CRR-2026-10-09 | inputs 74A6C31F | <seconds> s | EAD withheld for 2 netting set(s): BCBS 2
```

The figures are those the repository records for the demonstration run; the
time and duration change at every run. The withheld netting sets are split
by regime, for example `BCBS 1, CRR 1` (#276). Other forms:
`Last validation … | outputs cleared: press Run SA-CCR to calculate`,
`Last run … FAILED - see Checks sheet (N errors)`,
`Last run … FAILED - error …` and `Outputs cleared …`.

### C5: status formula

| C5 reads | `ResultsStatus()` | Meaning |
| --- | --- | --- |
| `Inputs unchanged since the last run (inputs XXXXXXXX); outputs are checked when evidence is exported` (1.0.0: `Results current (inputs XXXXXXXX)`) | `CURRENT` | The inputs equal those of the last completed run, and the outputs are still those it wrote |
| The same as `CURRENT` | `EDITED` (from 1.0.1) | The inputs are unchanged, but an output cell on Results, Checks or a reconciliation sheet was changed after the run |
| `OUT OF DATE - inputs changed since the last run; press Run SA-CCR.` (red) | `STALE` | An input changed after the run |
| `No results: press Run SA-CCR.` | `NONE` | No valid completed run |
| `Status unavailable: <reason>` | (raises `ERR_PARAMS_LAYOUT`) | A Params workbook name is missing or broken |

How it works: a completed run stores the **input fingerprint** (eight
hexadecimal characters) in the hidden workbook name **`SACCR_RunInputs`**,
which is emptied at the start of every run and validation, and by
**Clear outputs**. The formula
`=ResultsStatusText(SACCR_RunInputs, NettingSets!$C:$Q, Trades!$C:$AA, Params!$1:$1048576)`
watches the input sheets and the whole of Params, recomputes the fingerprint
and compares. The fingerprint covers NettingSets, Trades (except the
Comment), every Params parameter read through its name, the factor and FX
tables, the input headers, the **type** of each value (the number `47756`
and the text `'47756` differ, as do two error values) and the date system.
Descriptions, references, comments and formatting do not count, nor does a
header changed only in case or spacing. Params is read through its names, so
an edit is found also after its tables moved.

C5 checks the **inputs only**. Watching the output sheets as well would
recompute their fingerprint after every edit, for every row of a large
portfolio. An output cell changed by hand after the run is reported by
`ResultsStatus()` as `EDITED` (from 1.0.1), and the evidence export refuses it
(see [Reconciliation and Evidence](Reconciliation-and-Evidence)). When an
input changed as well, `ResultsStatus()` says `STALE`.

A completed run also stores the **output fingerprint** in the hidden name
**`SACCR_RunOutputs`**: the run summary, the reconciliation summaries and
the tables the evidence CSV copies (Results, the two reconciliations,
Checks). Every operation empties it first. An output cell edited after the
run no longer matches it, and **Export evidence** refuses (see
[Reconciliation and Evidence](Reconciliation-and-Evidence)).

> ⚠️ `NONE` does not prove every output cell is empty: a protected sheet may
> keep old values after a failed clear. The run error says so separately.

In **manual calculation**, press **F9** after an edit to refresh C5. A run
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
