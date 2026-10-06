# ⚖️ Basel CRE52 vs EU CRR

![areas compared: 25](https://img.shields.io/badge/areas%20compared-25-1f3864?style=flat-square) ![not identical: 12](https://img.shields.io/badge/not%20identical-12-d73a49?style=flat-square) ![regime switches in the engine: 4](https://img.shields.io/badge/regime%20switches%20in%20the%20engine-4-0969da?style=flat-square) ![open checks: 3](https://img.shields.io/badge/open%20checks-3-d73a49?style=flat-square) ![cited, not re-read: 3](https://img.shields.io/badge/cited%2C%20not%20re--read-3-e3a008?style=flat-square)

> [!TIP]
> **Short version.** The architecture is the same, but an EU implementation must not be “CRE52 with CRR article numbers”. Five points change numbers: the **Art. 274(3) cap**, the **other risks** category, **climatic conditions**, the **λ-shift for negative rates and prices**, and the **CRR mapping rules** (credit quality steps, risk drivers).

## 🔥 The five divergences that change numbers

| | Divergence | Basel | EU | Impact | Workbook |
|:-:|---|---|---|---|---|
| 1️⃣ | **Margined-EAD cap** | cap on an unmargined basis, posted VM stays in C | cap “not subject to any margin agreement”; **NICA excludes VM** | ![can be very large](https://img.shields.io/badge/can%20be%20very%20large-d73a49?style=flat-square) | regime branch in the cap |
| 2️⃣ | **Other risks** | no such class | 6th category, SF 8 % | ![new add-on](https://img.shields.io/badge/new%20add--on-e3a008?style=flat-square) | asset class `OT` |
| 3️⃣ | **Option λ-shift** | judgement (FAQ) | formula per option, IR & commodity | ![delta near zero rates](https://img.shields.io/badge/delta%20near%20zero%20rates-e3a008?style=flat-square) | computed under CRR |
| 4️⃣ | **Climatic conditions** | inside “other” commodities | own commodity hedging set | ![less offset](https://img.shields.io/badge/less%20offset-e3a008?style=flat-square) | sub-class `CLIMATIC` |
| 5️⃣ | **Risk-driver mapping** | principle-based | Art. 277 + RTS 2021/931 | ![classification](https://img.shields.io/badge/classification-0969da?style=flat-square) | user maps per RTS |

## 🎯 Deep dive · Article 274(3) cap

```mermaid
flowchart LR
    A["Margined netting set"] --> M["EAD<sub>margined</sub><br/>RC = max(V − VM − NICA, TH + MTA − NICA, 0)"]
    A --> C{"Regime?"}
    C -- BCBS --> B["Cap: unmargined basis<br/>C = VM + NICA"]
    C -- CRR --> E["Cap: Art. 275(1) with<br/>NICA only (VM excluded)"]
    B --> X["EAD = min(EAD<sub>margined</sub>, cap)"]
    E --> X
    M --> X
```

The CRR wording — the exposure of the same netting set *“not subject to any form of margin agreement”* — was settled by **EBA Q&A 2023_6962**: the hypothetical unmargined RC uses Art. 275(1) and **NICA does not include the variation margin posted or received**. When a bank has posted large VM, the cap can fall far below the margined EAD:

| Scenario (CMV −1.1bn, VM posted 1.3bn, NICA 0) | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) |
|---|--:|--:|
| EAD margined | 376.6m | 376.6m |
| Cap (unmargined calculation) | 602.0m | 40.8m |
| **Final EAD** | **376.6m** | **40.8m** |

Step-by-step derivation: [Worked Examples ▸ Scenario A](Worked-Examples#-scenario-a--article-2743-cap-with-posted-variation-margin).

## 📉 Deep dive · negative rates and prices

```math
\delta = \mathrm{sign} \cdot N\!\left(\mathrm{type} \cdot \frac{\ln\frac{P+\lambda}{K+\lambda} + \tfrac12 \sigma^2 T}{\sigma \sqrt{T}}\right)
```

| | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) CRE52.40 FAQ | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) Del. Reg. 2021/931 Art. 5 (as amended by 2025/855) |
|---|---|---|
| Interest-rate options | λ = “presumed lowest possible extent” rates can become negative — **judgement** | $`\lambda = \max(0.10\% - \min(P,K),\,0)`$ per option |
| Commodity options | not addressed | $`\lambda = \max(-(1+0.1)\cdot\min(P,K),\,0)`$ per option |
| Workbook | λ read from the trade; trade rejected if *P+λ* or *K+λ* ≤ 0 | λ computed; any input is ignored with a warning |

## 📋 Full comparison

![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) identical rule · ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) changes numbers or classification · ![EU only](https://img.shields.io/badge/EU%20only-0969da?style=flat-square) no Basel counterpart · ![similar](https://img.shields.io/badge/similar-e3a008?style=flat-square) same idea, test separately · ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) ![cited](https://img.shields.io/badge/cited-e3a008?style=flat-square) ![open](https://img.shields.io/badge/open-d73a49?style=flat-square) see [source legend](Regulatory-Sources#%EF%B8%8F-source-check-legend)

| # | Area | Basel CRE52 | EU CRR | | Workbook treatment | Tests | Check |
|:-:|---|---|---|:-:|---|:-:|:-:|
| 1 | **Normative hierarchy** | CRE52 + CRE52 FAQs; CRE99 / BCBS 279 Annex 4 worked examples. | CRR Art. 273a-282 (Level 1) -> Delegated Reg. (EU) 2021/931 as amended (incl. 2025/855) -> EBA Q&A. | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | Regime on Params (default CRR), override per netting set. Regime rules sit in the engine, not inside the SACCR_* formula functions. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 2 | **EAD and alpha** | EAD = 1.4 x (RC + PFE) [CRE52.1]. | Art. 274(2): alpha = 1.4; the consolidated text has no alpha exception by counterparty type. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common core. Alpha override per netting set exists only for what-if use. | T04 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 3 | **Cap of margined EAD** | Capped at the EAD of the same netting set "calculated on an unmargined basis" [CRE52.2]; collateral C keeps posted VM with a negative sign. | Art. 274(3): capped at the exposure of the same netting set "not subject to any form of margin agreement". RC per Art. 275(1); NICA does not include VM posted or received (EBA Q&A 2023_6962, final, 15/03/2024). | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | Implemented. CRR cap: C(cap) = NICA for RC and multiplier; BCBS cap: C = VM + NICA. Results shows C, RC and multiplier on the cap basis. | T15-T18 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) ![cited](https://img.shields.io/badge/cited-e3a008?style=flat-square) |
| 4 | **RC - unmargined** | RC = max(V - C, 0) [CRE52.10]. | RC = max(CMV - NICA, 0) [Art. 275(1)]; collateral per CRR definitions (Art. 272(12a), 276). | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Enter collateral after haircuts. For an unmargined set put collateral in NICA (warning if VM is used). | T08 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 5 | **RC - margined** | RC = max(V - C, TH + MTA - NICA, 0) [CRE52.18]. | RC = max(CMV - VM - NICA, TH + MTA - NICA, 0) [Art. 275(2)]. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common core. | T14 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 6 | **Multiplier** | min(1; 5% + 95% exp((V - C) / (2 x 95% x AddOn))) [CRE52.23]. | Art. 278(3): same; z = CMV - VM - NICA (margined), CMV - NICA (unmargined). | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common core. | T05, T13 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 7 | **Asset classes** | Five: IR, FX, credit, equity, commodity. | Six: adds "other risks" [Art. 277(1)(f)]. | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | Asset class OT, allowed only in CRR netting sets; rejected (Checks) under BCBS. | T24-T26 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 8 | **Other-risks add-on** | No equivalent. | Art. 280f: per hedging set, AddOn = coefficient x 8% x \|effective notional\|; supervisory option volatility 150% [Art. 279a Table 1]. | ![EU only](https://img.shields.io/badge/EU%20only-0969da?style=flat-square) | Hedging set per primary risk driver (risk-factor text) and nature; FX-style aggregation. | T24, T25 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) ![open](https://img.shields.io/badge/open-d73a49?style=flat-square) |
| 9 | **Risk-driver mapping** | Primary risk driver; for complex trades supervisors may require allocation to more than one class. | Art. 277(2)-(3): one vs several material risk drivers, mapped once per risk category; method fixed in Delegated Reg. (EU) 2021/931. | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | Not automated: enter one row per risk-category leg, classified per the RTS. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 10 | **Commodity hedging sets** | Energy, metals, agricultural, other [CRE52.70]; no specific rule for weather. | Energy, metals, agricultural goods, other, climatic conditions [Art. 277a]; climatic variables mapped to commodity [Art. 277(4)(b)]. | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | CO sub-class CLIMATIC (CRR-only row, own hedging set). | T27 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) ![open](https://img.shields.io/badge/open-d73a49?style=flat-square) |
| 11 | **Inflation** | Basel FAQ: interest-rate class, separate hedging set per currency, SF 0.5%. | Mapped to interest rate. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Enter as IR; a distinct risk-factor label (e.g. EUR-INFL) gives a separate hedging set. | - | ![cited](https://img.shields.io/badge/cited-e3a008?style=flat-square) |
| 12 | **Option delta - negative rates / prices** | Shift lambda = "presumed lowest possible extent" rates can become negative - judgement [CRE52.40 FAQ2]. | Delegated Reg. 2021/931 Art. 5 (am. 2025/855), per option: IR lambda = max(0.10% - min(P,K); 0); commodity lambda = max(-(1 + 0.1) x min(P,K); 0). | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | CRR: lambda computed (input ignored with a warning). BCBS: lambda from the trade; rejected if P or K + lambda <= 0. | T20-T23 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 13 | **Supervisory option volatilities** | CRE52.72 table. | Art. 279a Table 1: FX 15%, credit 100% / 80%, equity 120% / 75%, electricity 150%, other commodities 70%, other risks 150%; IR 50% (RTS). | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common table on Params. | Tests sheet | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 14 | **Credit supervisory factors** | By rating AAA ... CCC and IG / SG index [CRE52.72]; no rule for unrated names. | By credit quality step 1-6: 0.38 / 0.42 / 0.54 / 1.06 / 1.60 / 6.00%; index IG 0.38%, non-IG 1.06% [Art. 280c Tables 3-4]; Art. 280c sets the unrated treatment. | ![partly](https://img.shields.io/badge/same%20values%20%C2%B7%20different%20mapping-e3a008?style=flat-square) | Sub-classes CQS1-CQS6 added. Unrated: choose the CQS per Art. 280c (not automated). | T28 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) ![open](https://img.shields.io/badge/open-d73a49?style=flat-square) |
| 15 | **Supervisory duration** | SD = (exp(-0.05 S) - exp(-0.05 E)) / 0.05, floored at 10 business days [CRE52.34]. | Art. 279b(1)(a): same, floor 10 / OneBusinessYear; S, E in the relevant business-day convention. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | DaysPerYear and BusinessDaysPerYear on Params. | T01 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 16 | **Maturity factor and MPOR** | Unmargined sqrt(min(M,1)), M floored at 10 BD; margined 1.5 sqrt(MPOR/250) [CRE52.48-52.52]. | Art. 279c, MPOR per Art. 285(2)-(5); 5 BD for client clearing. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common core; MPOR floors are parameters. | T11 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 17 | **Basis and volatility transactions** | SF x 0.5 / x 5, own hedging sets [CRE52.46-52.47]. | Art. 277a(2) hedging sets; coefficients 0.5 / 5 [Art. 280]. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common core (Nature column). | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 18 | **IR aggregation** | Buckets on E (<1y, 1-5y, >5y), cross terms 1.4 / 1.4 / 0.6, optional no-offset formula [CRE52.57]. | Art. 280a. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Common core; IRBucketOffset switch. | T03 | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 19 | **FX adjusted notional** | Foreign leg; if both legs foreign, the larger converted leg [CRE52.35]. | Art. 279b(1)(b): same. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Enter the relevant leg (larger leg if both are foreign). | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 20 | **Sold options / sold protection** | FAQs under CRE52.1: EAD may be zero for sold options outside netting and margin agreements; sold credit protection may be capped at unpaid premia. | Art. 274(5) (sold-options netting set: zero) and 274(7) (cap at unpaid premium) in Level 1. | ![same](https://img.shields.io/badge/same-2ea44f?style=flat-square) | Not automated: put such trades in their own netting set and handle outside the engine. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 21 | **Combinations of options** | Not specifically addressed in the text reviewed. | Art. 274(6): decompose linear combinations and vanilla digital options. | ![EU only](https://img.shields.io/badge/EU%20only-0969da?style=flat-square) | Enter the components as separate trades. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 22 | **Several margin agreements in one netting set** | Sub-netting sets per margin agreement [CRE52.74]. | Art. 274(4): hypothetical sub-netting sets by MPOR; RC gross of collateral across all trades. | ![similar](https://img.shields.io/badge/similar-e3a008?style=flat-square) | Not implemented. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 23 | **One margin agreement over several netting sets** | Shared margin agreement rules in CRE52. | Art. 275(3) (RC) and Art. 278 (PFE as sum of unmargined PFEs). | ![similar](https://img.shields.io/badge/similar-e3a008?style=flat-square) | Not implemented. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 24 | **Proportional alternatives** | None in CRE52. | Simplified SA-CCR (Art. 281) if derivative business <= 10% of total assets and <= EUR 300m; OEM (Art. 282) if <= 5% and <= EUR 100m [Art. 273a]. | ![EU only](https://img.shields.io/badge/EU%20only-0969da?style=flat-square) | Not implemented. | - | ![verified](https://img.shields.io/badge/verified-2ea44f?style=flat-square) |
| 25 | **Collateral eligibility and haircuts** | Basel credit risk mitigation framework. | Art. 276 with the CRR collateral rules (e.g. Art. 223). | ![different](https://img.shields.io/badge/different-d73a49?style=flat-square) | Collateral is an input after haircuts. | - | ![cited](https://img.shields.io/badge/cited-e3a008?style=flat-square) |

> [!NOTE]
> **Not a difference:** zero EAD for sold options and the cap of sold credit protection at unpaid premia exist in **both** frameworks — Basel through FAQs under CRE52.1, the EU in Art. 274(5) and 274(7).


---

<table width="100%"><tr><td align="left"><a href="Regulatory-Sources">◀ Regulatory Sources</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="How-It-Works">How It Works ▶</a></td></tr></table>
