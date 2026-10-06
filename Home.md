<div align="center">

# 🛡️ SA-CCR Calculator

### Standardised Approach for Counterparty Credit Risk · Excel VBA engine

*A common **Basel CRE52** calculation core with an explicit **EU CRR** rules layer, an article-level comparison and a regulatory test catalogue.*

![version: 1.1.0](https://img.shields.io/badge/version-1.1.0-1f3864?style=for-the-badge) ![Excel: VBA · no references](https://img.shields.io/badge/Excel-VBA%20%C2%B7%20no%20references-217346?style=for-the-badge) ![regimes: BCBS | CRR](https://img.shields.io/badge/regimes-BCBS%20%7C%20CRR-0969da?style=for-the-badge)

![test catalogue: 28/28 pass](https://img.shields.io/badge/test%20catalogue-28%2F28%20pass-2ea44f?style=for-the-badge) ![unit tests: 22/22 pass](https://img.shields.io/badge/unit%20tests-22%2F22%20pass-2ea44f?style=for-the-badge) ![CRR text: consolidated 26-06-2026](https://img.shields.io/badge/CRR%20text-consolidated%2026--06--2026-8250df?style=for-the-badge)

</div>

> [!NOTE]
> This wiki explains **where the numbers come from** (sources), **where Basel and the EU differ**, **how the engine computes** an exposure, and **worked examples** you can reproduce by hand. Every figure on these pages is generated from the reference run of the engine.

## ✨ Highlights

| Feature | What it means |
|---|---|
| 🧱 **One core, two regimes** | Basel CRE52 maths shared; EU rules switched per netting set (`BCBS` / `CRR`), never hidden inside formula functions. |
| ⚖️ **EU Art. 274(3) cap** | Margined-EAD cap with variation margin excluded from NICA, as required by EBA Q&A 2023_6962. |
| 🌐 **Six risk categories** | Adds the CRR *other risks* category (Art. 280f, 8 %) and the *climatic conditions* commodity hedging set. |
| 📉 **Negative rates & prices** | Supervisory delta with the RTS λ-shift for IR **and** commodity options (Del. Reg. 2021/931 as amended by 2025/855). |
| 🔍 **Fully transparent** | Every trade-level intermediate (S, E, M, T, SD, d, δ, MF, effective notional) and every hedging set is written to a sheet. |
| 🧪 **Evidence-based testing** | 28 reference tests with source, source status, regime, expected value and tolerance — Basel and EU kept separate. |

## 🧭 Wiki map

| | Page | What you will find |
|:-:|---|---|
| 🚀 | [Getting Started](Getting-Started) | Install, enable macros, first run, inputs and troubleshooting |
| 📚 | [Regulatory Sources](Regulatory-Sources) | Normative hierarchy, primary texts, how each source was verified |
| ⚖️ | [Basel vs CRR](Basel-vs-CRR) | 25 areas compared, with impact and workbook treatment |
| ⚙️ | [How It Works](How-It-Works) | Calculation pipeline, formulas, regime layer, sheets and VBA modules |
| 🧮 | [Worked Examples](Worked-Examples) | Basel examples 1–5 and five EU scenarios, step by step |
| 🧪 | [Test Catalogue](Test-Catalogue) | The 28 reference tests and how to extend them |
| 🚧 | [Open Items & Limitations](Open-Items-and-Limitations) | What is still to be confirmed and what is out of scope |

## ⚡ The formula in one line

```math
\mathrm{EAD} = \alpha \cdot \left(\mathrm{RC} + \mathrm{multiplier} \cdot \mathrm{AddOn}^{\mathrm{aggregate}}\right), \qquad \alpha = 1.4
```

Replacement cost (**RC**) captures today's loss on default; the potential future exposure (**PFE**) adds the supervisory add-ons of each asset class, reduced by the multiplier when the netting set is over-collateralised.

## 📊 Reference results at a glance

| Regime | Portfolio | Engine EAD | Published | Status |
|:-:|---|--:|--:|:-:|
| ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | Example 1 · interest rates | **569.5** | 569 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | Example 2 · credit | **381.2** | 381 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | Example 3 · commodities | **5,404.6** | 5,406 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | Example 4 · IR + credit | **936.5** | 936 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | Example 5 · margined IR + commodity | **1,879.2** | 1,879 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | Posted-VM scenario · Art. 274(3) cap | **40.8m** | ≈ 41m ¹ | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | Same scenario · Basel cap | **376.6m** | ≈ 378m ¹ | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |

<sub>Amounts in thousands for the Basel examples. ¹ Pattern of the (rejected) EBA Q&A 2022_6354 illustration — see [Worked Examples](Worked-Examples#-scenario-a--article-2743-cap-with-posted-variation-margin). Example 3 differs by 1.4 because the 9-month leg is entered as 274 days.</sub>

## 🗂️ What is in the release

| File | Content |
|---|---|
| 📗 `SACCR_Calculator.xlsm` | Workbook: inputs, engine, outputs, `Basel_vs_CRR`, `TestCatalogue`, `Tests` |
| 📦 `SACCR_VBA_source.zip` | `M_Main`, `M_Engine`, `M_Formulas`, `M_Config`, `M_Util`, `ThisWorkbook` — plain-text modules for version control |

> [!IMPORTANT]
> The workbook is a calculation and validation aid. It does not replace the legal text: always read the CRR, the Delegated Regulations and the EBA Q&A that apply to your reporting date.


---

<table width="100%"><tr><td align="left"></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="Getting-Started">Getting Started ▶</a></td></tr></table>
