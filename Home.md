<div align="center">

# 🏦 K-SACCR Wiki

**Independent SA-CCR exposure calculation and validation in Excel VBA**

[![Regimes](https://img.shields.io/badge/Regimes-EU_CRR_%C2%B7_Basel_CRE52-1f3a5f?style=flat-square)](Basel-vs-CRR)
[![Excel](https://img.shields.io/badge/Excel-Windows_64--bit-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](Getting-Started)
[![Release](https://img.shields.io/badge/Release-1.0.2-2ea44f?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.2)
[![Regression](https://img.shields.io/badge/Regression-288_cases_%C2%B7_1283_checks-2ea44f?style=flat-square)](Test-Catalogue)
[![Evidence](https://img.shields.io/badge/Published_checks-CRE99_T01--T14-0969da?style=flat-square)](Validation-Approach)
[![Scale](https://img.shields.io/badge/Scale-500%2C000_legs_in_under_2_min-1f6feb?style=flat-square)](Getting-Started#-portfolio-size)
[![License](https://img.shields.io/badge/License-MPL_2.0-2ea44f?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/LICENSE)

</div>

> 📌 **Guide, not policy.** The versioned documents in the
> [repository](https://github.com/danielep71/VBA-SACCR-Toolkit) govern: the
> [README](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/README.md),
> the [methodology](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md)
> and [INSTALLATION.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/INSTALLATION.md).
> Where a wiki page differs from them, the repository wins.

K-SACCR calculates the SA-CCR exposure at default of derivative netting sets
under the **EU CRR** (default) and **Basel CRE52**, chosen per netting set, and
shows every step from trade to EAD so that a bank's own figures can be checked
and reconciled, including client-clearing netting sets and a clearing member's
trade exposures to a CCP. It is a workbook with reviewable VBA source: no add-in, no DLL,
no installer, and no real portfolio data in the repository. A synthetic
portfolio of **500,000 trade legs** in 1,000 netting sets calculates in
**under two minutes** on the supported 64-bit Excel host
([portfolio size](Getting-Started#-portfolio-size)).

**Status: version 1.0.2 released on 2026-10-23** (tag `v1.0.2`), after 1.0.1
on 2026-10-18 and 1.0.0 on 2026-10-17. The
[GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.2)
carries the production workbook `K-SACCR_1.0.2.xlsm`, the user manual
`K-SACCR_User_Manual_1.0.2.pdf` and `SHA256SUMS.txt`; see
[Getting Started](Getting-Started) to download it or build from source.
Release 1.0.2 adds trade exposures to a CCP, settled-to-market trades, the
role `MULTI`, INFO lines on Checks for client-clearing and CCP netting sets,
and a highlight of withheld rows on Results; its new input columns change the
layout of NettingSets and Trades
([moving inputs from 1.0.1](Getting-Started#-moving-inputs-from-101)). Only
Basel rules are validated, by the published CRE99 examples; CRR rules and the
clearing, CCP and settled-to-market rules are implemented and tested on
illustrative values. See [Open Items and Limitations](Open-Items-and-Limitations).

---

## ⚖️ Regulation

What SA-CCR requires, as K-SACCR implements it, with the CRR and CRE52 references.

| Page | What it covers |
| --- | --- |
| 📐 [SA-CCR Overview](SA-CCR-Overview) | EAD = α × (RC + PFE), netting sets, the building blocks and the reference card |
| 📚 [Regulatory Sources](Regulatory-Sources) | The registered texts (CRR, CRR-CCP, CRR-RTS, CRE50, CRE52, CRE54, CRE99, EBA Q&A), their versions, hashes and evidence labels |
| 🧭 [Regulatory Basis](Regulatory-Basis) | Regimes, scope, REGULATORY and WHAT-IF runs, the validation boundary |
| 🛡️ [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) | RC unmargined and margined, collateral, one-way margining, the margined EAD cap |
| ⏱️ [Margining and MPOR](Margining-and-MPOR) | Maturity factors, MPOR floors, client clearing, trade exposures to a CCP, settled-to-market trades, disputes and large netting sets |
| 📊 [Potential Future Exposure](Potential-Future-Exposure) | Multiplier, add-ons by asset class, supervisory factors, deltas, hedging sets |
| ⚖️ [Basel vs CRR](Basel-vs-CRR) | Every difference between the two regimes, with locators and covering tests |
| 🧮 [Worked Examples](Worked-Examples) | The five CRE99 examples and the illustrative cases, including clearing, CCP and settled-to-market, with their figures |

## 🧮 Workbook

How to build, run and check the workbook.

| Page | What it covers |
| --- | --- |
| 🚀 [Getting Started](Getting-Started) | Host, the released workbook or a build from the template, import the VBA, compile, first run |
| 🗺️ [Workbook Guide](Workbook-Guide) | The 16 sheets, their buttons and conventions, with screenshots |
| 📥 [Inputs](Inputs) | Params, NettingSets and Trades, column by column (with the CCP and settlement columns of 1.0.2), and the input rules |
| 📤 [Outputs and Statuses](Outputs-and-Statuses) | Results, TradeCalc, HedgingSets, Buckets, Checks and its INFO lines, statuses and freshness |
| 🔁 [Reconciliation and Evidence](Reconciliation-and-Evidence) | Comparing a bank's figures and exporting the evidence CSV |
| ⚙️ [How It Works](How-It-Works) | The calculation flow, the modules and the entry points |
| 🧾 [Worksheet Functions](Worksheet-Functions) | The ten `SACCR_*` functions and the FormulaTest sheet |
| 🧪 [Test Catalogue](Test-Catalogue) | Catalogue T01–T28 and the eight Excel suites |
| ✅ [Validation Approach](Validation-Approach) | Evidence classes, the Excel evidence record and its validator |
| 🛠️ [Troubleshooting](Troubleshooting) | Checks messages, runs that stop, out-of-date results |
| 🚧 [Open Items and Limitations](Open-Items-and-Limitations) | Release 1.0.2, product limits and later milestones |

---

## 🔗 Repository

| Document | Purpose |
| --- | --- |
| [README](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/README.md) | Overview, quick start, screenshots, test suites |
| [INSTALLATION.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/INSTALLATION.md) | Building a workbook, the suites, automation entry points |
| [Methodology](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) | Source register, scope, support matrix, regime differences, traceability |
| [Clearing coverage](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/CLEARING_COVERAGE.md) | Client clearing, CCPs and settled-to-market trades: arrangements, input contracts, rules, tests |
| [EXCEL_EVIDENCE.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/EXCEL_EVIDENCE.md) | The Excel evidence record and its validator |
| [CHANGELOG.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/CHANGELOG.md) | What each release delivers |
| [Release 1.0.2](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.2) | The production workbook, the user manual PDF and `SHA256SUMS.txt` |
| [Issues](https://github.com/danielep71/VBA-SACCR-Toolkit/issues) | Open work by milestone |
