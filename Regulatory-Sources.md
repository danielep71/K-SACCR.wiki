# 📚 Regulatory Sources

![EU: CRR consolidated 26-06-2026](https://img.shields.io/badge/EU-CRR%20consolidated%2026--06--2026-0969da?style=flat-square) ![Level 2: Del. Reg. 2021/931 + 2025/855](https://img.shields.io/badge/Level%202-Del.%20Reg.%202021%2F931%20%2B%202025%2F855-8250df?style=flat-square) ![Basel: CRE52 · CRE99](https://img.shields.io/badge/Basel-CRE52%20%C2%B7%20CRE99-1f3864?style=flat-square) ![EBA Q&A: 2023_6962](https://img.shields.io/badge/EBA%20Q%26A-2023__6962-1b7c83?style=flat-square)

> [!IMPORTANT]
> For an EU bank the **normative specification** is the CRR, its Delegated Regulations and the EBA Q&A. Basel CRE52 is the conceptual source and **CRE99 / BCBS 279** provides the numerical benchmarks for the shared mathematical core.

## 🏛️ Normative hierarchy

```mermaid
flowchart LR
    subgraph EU["🇪🇺  EU regime  (CRR)"]
        direction TB
        L1["<b>Level 1</b><br/>CRR Art. 273a – 282<br/>consolidated 26-06-2026"]
        L2["<b>Level 2</b><br/>Delegated Reg. (EU) 2021/931<br/>as amended by (EU) 2025/855"]
        QA["<b>Interpretation</b><br/>EBA final Q&A<br/>e.g. 2023_6962"]
        L1 --> L2 --> QA
    end
    subgraph BIS["🏦  Basel Committee"]
        direction TB
        B1["<b>Standard</b><br/>CRE52 (SA-CCR)"]
        B2["<b>FAQs</b><br/>under CRE52"]
        B3["<b>Worked examples</b><br/>CRE99 / BCBS 279 Annex 4"]
        B1 --> B2 --> B3
    end
    B3 -. "numerical benchmark<br/>for the common core" .-> L1
```

## 📑 Primary sources used

| | Source | Role in this project | Check |
|:-:|---|---|:-:|
| 🇪🇺 | [CRR Art. 274 (consolidated 26-06-2026)](https://judict.eu/en/hla/32013R0575-X/article-274) and following articles | Normative text: EAD, RC, PFE, mapping, hedging sets, add-ons, simplified methods | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 🇪🇺 | [Delegated Regulation (EU) 2025/855 — OJ copy](https://boe.es/doue/2025/855/L00001-00003.pdf) | Amends Del. Reg. 2021/931 Art. 5: λ for IR **and** commodity options | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 🇪🇺 | [EBA final report, amending RTS on SA-CCR (EBA/RTS/2024/16)](https://www.eba.europa.eu/sites/default/files/2024-06/82fcab13-3ae3-456d-a7ca-8303cb0b1716/Final%20report%20draft%20amending%20RTS%20on%20SA-CCR.pdf) | Exact λ formulas and thresholds (0.10 %, 0.1) | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 💬 | [EBA Q&A 2023_6962 (final, 15-03-2024)](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2023_6962) | Art. 274(3) cap: RC per Art. 275(1), **NICA excludes VM** | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 💬 | [EBA Q&A 2022_6354 (rejected)](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2022_6354) | Numerical illustration of the cap divergence — engineering scenario only | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 🏦 | [Basel Framework CRE52](https://www.bis.org/committees/bcbs/basel-framework/81403/chapter.pdf) | Conceptual standard and FAQs (λ, sold options, unpaid premia, inflation) | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 🏦 | [BCBS 279 — SA-CCR standard with Annex 4 examples](https://www.bis.org/publications/201403-standards-standardised-approach-measuring-counterparty-credit-risk-exposures.pdf) | Examples 1–5 (= CRE99 portfolios): golden values for the common core | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |

## 🏷️ Source-check legend

| Badge | Meaning |
|:-:|---|
| ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) | Read in the primary text (CRR, Delegated Regulation / EBA report, EBA Q&A, BIS document). |
| ![cited](https://img.shields.io/badge/cited-e3a008?style=flat-square) | Taken from the project's review note; not yet re-read in the primary text. |
| ![open](https://img.shields.io/badge/open-d73a49?style=flat-square) | Could not be confirmed — the value in the workbook is a flagged placeholder. |

> [!WARNING]
> Several online renderings of the CRR display **formulas and percentages as images**. Automated summaries of those pages produced invented values during the research (e.g. commodity supervisory factors). Numbers in this project are only accepted when they appear **as text** in a primary source, or are cross-checked against a second source.

## 🗺️ Article map

| Topic | Basel | CRR | Workbook |
|---|---|---|---|
| EAD, alpha | CRE52.1 | Art. 274(2) | `Results` ▸ EAD |
| Margined-EAD cap | CRE52.2 | Art. 274(3) + Q&A 2023_6962 | `Results` ▸ EAD cap |
| Replacement cost | CRE52.10, 52.18 | Art. 275 | `Results` ▸ RC |
| Multiplier, PFE | CRE52.20 – 52.23 | Art. 278 | `Results` ▸ Multiplier, PFE |
| Mapping to risk categories | primary risk driver | Art. 277 + Del. Reg. 2021/931 | `Trades` ▸ asset class |
| Hedging sets | CRE52.46 – 52.47, 52.57 – 52.70 | Art. 277a, 280 | `HedgingSets` |
| Supervisory delta, λ | CRE52.40 – 52.41 (+ FAQ) | Art. 279a + Del. Reg. 2021/931 Art. 5 | `TradeCalc` ▸ delta, λ |
| Adjusted notional, SD | CRE52.33 – 52.36 | Art. 279b | `TradeCalc` ▸ d, SD |
| Maturity factor, MPOR | CRE52.48 – 52.52 | Art. 279c, 285 | `TradeCalc` ▸ MF |
| IR / FX / CR / EQ / CO add-ons | CRE52.57 – 52.72 | Art. 280a – 280e | `HedgingSets`, `Buckets` |
| Other risks | — | Art. 280f | asset class `OT` |
| Simplified SA-CCR, OEM | — | Art. 273a, 281, 282 | not implemented |

## 🧾 Reading rules applied

1. **Level 1 beats Level 2 beats Q&A** for the EU regime; Basel FAQs are never used to override the CRR.
2. A **rejected** EBA Q&A is never an authority: its numbers are used only as an *engineering scenario*.
3. Published Basel figures are **rounded**; the engine never rounds intermediates, so tests use rounding tolerances.


---

<table width="100%"><tr><td align="left"><a href="Getting-Started">◀ Getting Started</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="Basel-vs-CRR">Basel vs CRR ▶</a></td></tr></table>
