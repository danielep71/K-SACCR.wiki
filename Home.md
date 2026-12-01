<div align="center">

# 🏦 K-SACCR Wiki

**Independent SA-CCR exposure calculation and validation in Excel VBA**

[![Regimes](https://img.shields.io/badge/Regimes-EU_CRR_%C2%B7_Basel_CRE52-1f3a5f?style=flat-square)](Basel-vs-CRR)
[![Excel](https://img.shields.io/badge/Excel-Windows_64--bit-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](Getting-Started)
[![Release](https://img.shields.io/badge/Release-1.2.0-2ea44f?style=flat-square)](https://github.com/danielep71/K-SACCR/releases/tag/v1.2.0)
[![Regression](https://img.shields.io/badge/Regression-460_cases_%C2%B7_1921_checks-2ea44f?style=flat-square)](Test-Catalogue)
[![Evidence](https://img.shields.io/badge/Published_checks-CRE99_T01--T14-0969da?style=flat-square)](Validation-Approach)
[![Scale](https://img.shields.io/badge/Scale-500%2C000_legs_in_under_2_min-1f6feb?style=flat-square)](Getting-Started#-portfolio-size)
[![License](https://img.shields.io/badge/License-MPL_2.0-2ea44f?style=flat-square)](https://github.com/danielep71/K-SACCR/blob/main/LICENSE)

</div>

> 📌 **Guide, not policy.** The versioned documents in the
> [repository](https://github.com/danielep71/K-SACCR) govern: the
> [README](https://github.com/danielep71/K-SACCR/blob/main/README.md),
> the [methodology](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md)
> and [INSTALLATION.md](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md).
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

**Status: version 1.2.0 released on 2026-11-07** (tag `v1.2.0`), after 1.1.0
on 2026-11-05, 1.0.2 on 2026-10-23, 1.0.1 on 2026-10-18 and 1.0.0 on
2026-10-17. The
[GitHub Release](https://github.com/danielep71/K-SACCR/releases/tag/v1.2.0)
carries the production workbook `K-SACCR_1.2.0.xlsm`, the user manual
`K-SACCR_User_Manual_1.2.0.pdf` and `SHA256SUMS.txt`; see
[Getting Started](Getting-Started) to download it or build from source.
Release 1.2.0 puts every command on the workbook's own **K-SACCR** Ribbon
tab (**Alt, K, S**): Calculation, CSV import, Evidence, Parameters, Status
labels for the results and both staging sheets, and **Go to** for every
sheet. The workbook opens on a new **Home** sheet, whose links work with
macros disabled; **Restore parameters** writes the regulatory parameter set
back to Params; the calculation and export buttons leave the sheets, the
staging buttons stay. Two input-contract corrections come with it: the
NettingSets clearing-role header names every code, which changes the input
fingerprint, and a zero notional is accepted on every path. The SA-CCR
calculation and the input columns are unchanged
([moving inputs from 1.1.0](Getting-Started#-moving-inputs-from-110)). Only
Basel rules are validated, by the published CRE99 examples; CRR rules and the
clearing, CCP and settled-to-market rules are implemented and tested on
illustrative values. After 1.2.0, on the active release branch, the CRR
calculation has been validated against a bank's production SA-CCR engine on a
real portfolio ([#667](https://github.com/danielep71/K-SACCR/issues/667); [Validation Approach](Validation-Approach#-production-reconciliation-after-120)),
and by an independent implementation, the R package SACCR ([#100](https://github.com/danielep71/K-SACCR/issues/100); [Validation Approach](Validation-Approach#-independent-implementation-after-120)).
See [Open Items and Limitations](Open-Items-and-Limitations).
The next milestone is v1.3.0, *Diagnostics and independent validation*
([later milestones](Open-Items-and-Limitations#-later-milestones)).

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
| 🗺️ [Workbook Guide](Workbook-Guide) | The 19 sheets, the K-SACCR Ribbon tab, Home, the staging sheets and the workbook protection, with screenshots |
| 📥 [Inputs](Inputs) | Params, NettingSets and Trades, column by column, the input rules, Restore parameters, and the CSV import through the staging sheets |
| 📤 [Outputs and Statuses](Outputs-and-Statuses) | Results, TradeCalc, HedgingSets, Buckets, Checks with its INFO lines and Origin column, statuses and freshness |
| 🔁 [Reconciliation and Evidence](Reconciliation-and-Evidence) | Comparing a bank's figures and exporting the evidence CSV |
| ⚙️ [How It Works](How-It-Works) | The calculation flow, the Ribbon callbacks, the modules and the entry points |
| 🧾 [Worksheet Functions](Worksheet-Functions) | The ten `SACCR_*` functions and the FormulaTest sheet |
| 🧪 [Test Catalogue](Test-Catalogue) | Catalogue T01–T28 and the ten Excel suites, the harness included |
| ✅ [Validation Approach](Validation-Approach) | Evidence classes, the Excel evidence record and its validator |
| 🛠️ [Troubleshooting](Troubleshooting) | Checks messages, runs that stop, the K-SACCR tab, Restore parameters, CSV import and commit messages, protected cells, out-of-date results |
| 🚧 [Open Items and Limitations](Open-Items-and-Limitations) | Release 1.2.0, product limits and later milestones |


## 🐍 Python Interface

The Python side of K-SACCR: a desktop preview of the application planned for
v2.0.0, its settings, the Python tools of the repository and the roadmap of
the standalone Python engine. Nothing here calculates SA-CCR yet.

| Page | What it covers |
| --- | --- |
| 🐍 [Python Interface](Python-Interface) | What exists today, what is planned, and what stays the same |
| 🖥️ [Desktop Preview](Desktop-Preview) | The PySide6 mock-up: pages, demo data, setup, launcher, opening it from the Ribbon, troubleshooting |
| ⚙️ [Desktop Settings](Desktop-Settings) | Run Settings, Supervisory Parameters, FX Rates and Application; where the values come from and how they are saved |
| 🧰 [Python Tools](Python-Tools) | The portable checks, the offline CSV validator, the example portfolio and the generators |
| 🗺️ [Python Engine Roadmap](Python-Engine-Roadmap) | Milestone v2.0.0: the engine (#450–#459) and the desktop application (#694–#700) |

---

## 🔗 Repository

| Document | Purpose |
| --- | --- |
| [README](https://github.com/danielep71/K-SACCR/blob/main/README.md) | Overview, quick start, screenshots, test suites |
| [INSTALLATION.md](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md) | Building a workbook, the suites, automation entry points |
| [Methodology](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md) | Source register, scope, support matrix, regime differences, traceability |
| [Clearing coverage](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/CLEARING_COVERAGE.md) | Client clearing, CCPs and settled-to-market trades: arrangements, input contracts, rules, tests |
| [CSV contract](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md) | The Trades and NettingSets CSV input contract, version 1, its blank templates and the import through the staging sheets |
| [Ribbon contract](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/RIBBON.md) | The K-SACCR tab: groups, controls, keytips, macros, Go to sections, Status labels, enabled states and callbacks |
| [Workbook protection](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md) | The cells each sheet lets a user change, the maintenance unlock and the manual protection checks |
| [EXCEL_EVIDENCE.md](https://github.com/danielep71/K-SACCR/blob/main/docs/EXCEL_EVIDENCE.md) | The Excel evidence record and its validator |
| [CHANGELOG.md](https://github.com/danielep71/K-SACCR/blob/main/CHANGELOG.md) | What each release delivers |
| [Release 1.2.0](https://github.com/danielep71/K-SACCR/releases/tag/v1.2.0) | The production workbook, the user manual PDF and `SHA256SUMS.txt` |
| [Issues](https://github.com/danielep71/K-SACCR/issues) | Open work by milestone |
