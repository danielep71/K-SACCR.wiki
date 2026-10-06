# 🧮 Worked Examples

![Basel examples: 5](https://img.shields.io/badge/Basel%20examples-5-1f3864?style=flat-square) ![EU scenarios: 5](https://img.shields.io/badge/EU%20scenarios-5-0969da?style=flat-square) ![rounding: none in intermediates](https://img.shields.io/badge/rounding-none%20in%20intermediates-6e7781?style=flat-square) ![units: thousands unless stated](https://img.shields.io/badge/units-thousands%20unless%20stated-6e7781?style=flat-square)

> [!NOTE]
> Values are produced by the engine with **unrounded intermediates**; they are shown rounded. Year fractions are *days / 365* from the reporting date 2026-09-30, so a 9-month leg entered as 274 days gives *M* = 0.7507 instead of 0.75 (Example 3).

**Contents** · [Ex. 1 IR](#-example-1--interest-rate-swaps-and-a-swaption) · [Ex. 2 Credit](#-example-2--credit-derivatives) · [Ex. 3 Commodities](#%EF%B8%8F-example-3--commodity-forwards) · [Ex. 4 Cross-asset](#-example-4--ir--credit-in-one-netting-set) · [Ex. 5 Margined](#%EF%B8%8F-example-5--margined-netting-set) · [A Art. 274(3)](#-scenario-a--article-2743-cap-with-posted-variation-margin) · [B Negative rate](#-scenario-b--receiver-swaption-with-a-negative-forward) · [C Negative commodity](#%EF%B8%8F-scenario-c--commodity-call-with-negative-prices) · [D Other risks](#-scenario-d--other-risks-category) · [E Swaption at 1 %](#-scenario-e--example-1-with-the-swaption-forward-at-1-)

---

## 💹 Example 1 · Interest-rate swaps and a swaption

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) ![source: CRE99 ex.1 / BCBS 279](https://img.shields.io/badge/source-CRE99%20ex.1%20%2F%20BCBS%20279-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; Netting set `BCBS-EX1`, unmargined, no collateral.

| Trade | Type | Ccy | Notional | Pay / receive | *S* | *E* | MtM |
|---|---|---|--:|---|--:|--:|--:|
| 1 | IRS | USD | 10,000 | pay fixed | 0 | 10 | 30 |
| 2 | IRS | USD | 10,000 | receive fixed | 0 | 4 | −20 |
| 3 | European swaption 1y→10y, bought receiver | EUR | 5,000 | — | 1 | 11 | 50 |

**① Supervisory duration and adjusted notional**

```math
SD_1 = \frac{1 - e^{-0.05\cdot 10}}{0.05} = 7.8694 \qquad d_1 = 78{,}694
```

| Trade | SD | *d* | δ | MF | Effective notional | Bucket |
|---|--:|--:|--:|--:|--:|:-:|
| 1 | 7.8694 | 78,694 | +1 | 1 | 78,694 | > 5y |
| 2 | 3.6254 | 36,254 | −1 | 1 | -36,254 | 1–5y |
| 3 | 7.4856 | 37,428 | -0.2694 | 1 | -10,083 | > 5y |

**② Swaption delta** — bought put on the swap rate, *P* = 6 %, *K* = 5 %, *T* = 1, σ = 50 %

```math
d_1 = \frac{\ln(0.06/0.05) + 0.5\cdot0.5^2\cdot1}{0.5} = 0.6146 \qquad \delta = -N(-d_1) = -0.2694
```

**③ Hedging sets**

```math
EN_{USD} = \sqrt{(-36{,}254)^2 + (78{,}694)^2 + 1.4\cdot(-36{,}254)(78{,}694)} = 59{,}270
```

| Hedging set | Effective notional | Add-on (0.5 %) |
|---|--:|--:|
| USD | 59,270 | 296.35 |
| EUR | 10,083 | 50.41 |
| **IR add-on** | | **346.76** |

**④ EAD** — *V* = 60 > 0, so multiplier = 1

```math
\mathrm{EAD} = 1.4\,(60 + 1 \cdot 346.76) = \mathbf{569.47} \quad (\text{published } 569)
```

---

## 🏢 Example 2 · Credit derivatives

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) ![source: CRE99 ex.2 / BCBS 279](https://img.shields.io/badge/source-CRE99%20ex.2%20%2F%20BCBS%20279-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; Netting set `BCBS-EX2`, unmargined.

| Trade | Reference | Rating | Tenor | Position | SF | ρ | Effective notional | Entity add-on |
|---|---|:-:|--:|---|--:|--:|--:|--:|
| 1 | Firm A | AA | 3y | protection bought | 0.38 % | 50 % | 27,858 | 105.86 |
| 2 | Firm B | BBB | 6y | protection sold | 0.54 % | 50 % | -51,836 | -279.92 |
| 3 | CDX.IG | IG index | 5y | protection bought | 0.38 % | 80 % | 44,240 | 168.11 |

**Single-factor aggregation**

```math
\mathrm{AddOn}^{CR} = \sqrt{\Big(\underbrace{\textstyle\sum \rho_k A_k}_{47.46}\Big)^2 + \underbrace{\textstyle\sum (1-\rho_k^2) A_k^2}_{(278.11)^2}} = 282.13
```

**Multiplier and EAD** — *V* = −20, no collateral → RC = 0

```math
\mathrm{multiplier} = 0.05 + 0.95\,e^{-20/(2\cdot0.95\cdot282.13)} = 0.9652 \qquad \mathrm{EAD} = 1.4 \cdot 0.9652 \cdot 282.13 = \mathbf{381.24}
```

Published: multiplier 0.965, EAD 381.

---

## 🛢️ Example 3 · Commodity forwards

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) ![source: CRE99 ex.3 / BCBS 279](https://img.shields.io/badge/source-CRE99%20ex.3%20%2F%20BCBS%20279-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; Netting set `BCBS-EX3`, unmargined.

| Trade | Underlying | Type | Position | Maturity | MF | Effective notional |
|---|---|---|---|--:|--:|--:|
| 1 | WTI | crude oil | long 10,000 | 9m (274 d) | 0.8664 | 8,664 |
| 2 | Brent | crude oil | short 20,000 | 2y | 1 | -20,000 |
| 3 | Silver | silver | long 10,000 | 5y | 1 | 10,000 |

WTI and Brent are one commodity type (*crude oil*) and offset fully; silver sits in the *metals* hedging set.

| Hedging set | Type | Net EN | Type add-on (18 %) | Hedging-set add-on |
|---|---|--:|--:|--:|
| Energy | crude oil | -11,336 | -2,040.44 | 2,040.44 |
| Metals | silver | 10,000 | 1,800.00 | 1,800.00 |

With a single type per hedging set, $`\sqrt{(\rho A)^2 + (1-\rho^2)A^2} = |A|`$.

```math
\mathrm{EAD} = 1.4\,(20 + 3{,}840.44) = \mathbf{5{,}404.62} \quad (\text{published } 5{,}406;\ \text{9m leg at exactly 0.75y})
```

---

## 🔗 Example 4 · IR + credit in one netting set

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) ![source: CRE99 ex.4 / BCBS 279](https://img.shields.io/badge/source-CRE99%20ex.4%20%2F%20BCBS%20279-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; All trades of Examples 1 and 2 in `BCBS-EX4`.

| Item | Value |
|---|--:|
| *V* = 30 − 20 + 50 + 20 − 40 + 0 | 40 |
| RC = max(40 − 0, 0) | **40** |
| AddOn IR + AddOn CR (no diversification across classes) | 346.76 + 282.13 = **628.89** |
| Multiplier (*V* > 0) | 1 |
| **EAD** = 1.4 (40 + 628.89) | **936.45** (published 936 from rounded add-ons) |

---

## 🛡️ Example 5 · Margined netting set

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) ![source: CRE99 ex.5 / BCBS 279](https://img.shields.io/badge/source-CRE99%20ex.5%20%2F%20BCBS%20279-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; Trades of Examples 1 and 3 in `BCBS-EX5` under a margin agreement.

| Term | Value |
|---|--:|
| Remargining | weekly (*N* = 5 BD) |
| MPOR = 10 + 5 − 1 | **14 BD** |
| TH / MTA | 0 / 5 |
| NICA (independent amount) | 150 |
| VM held | 50 |
| *V* = 60 + 20 | 80 |

**① Margined maturity factor** — applies to every trade

```math
MF^{(m)} = 1.5\sqrt{14/250} = 0.3550
```

**② Add-ons with MF⁽ᵐ⁾**

| Hedging set | Inputs | Add-on |
|---|---|--:|
| IR USD | *D*₂ = -12,869, *D*₃ = 27,934 → EN 21,039 | 105.19 |
| IR EUR | *D*₃ = -3,579 | 17.90 |
| CO energy | crude oil EN -3,550 × 18 % | 638.94 |
| CO metals | silver EN 3,550 × 18 % | 638.94 |
| **Aggregate** | | **1,400.96** |

**③ RC, multiplier, EAD** — *C* = 200

```math
\mathrm{RC} = \max(80 - 200,\; 0 + 5 - 150,\; 0) = 0 \qquad \mathrm{multiplier} = 0.05 + 0.95\,e^{-120/(1.9 \cdot 1{,}400.96)} = 0.9581
```

```math
\mathrm{EAD} = 1.4 \cdot 0.9581 \cdot 1{,}400.96 = \mathbf{1{,}879.21} \quad (\text{published } 1{,}879)
```

The unmargined cap (5,778.72) is far above, so it does not bind — and the same inputs under ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) (`CRR-EX5`) give the identical **1,879.21**.

---

## 🇪🇺 Scenario A · Article 274(3) cap with posted variation margin

![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) ![source: engineering scenario](https://img.shields.io/badge/source-engineering%20scenario-e3a008?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; Modelled on the illustration in the **rejected** EBA Q&A 2022_6354; the decisive rule is the **final** Q&A 2023_6962. Amounts in units (EUR).

| Input | Value |
|---|--:|
| Trade | 10y receiver IRS, notional 5,845,000,000 |
| CMV *V* | −1,100.0m |
| VM posted | 1,300.0m (entered as −1,300.0m) |
| NICA, TH, MTA | 0 |
| MPOR | 10 BD (daily) → MF⁽ᵐ⁾ = 0.3 |

**Add-ons:** *d* = 45,996.6m; unmargined add-on = 0.5 % × 45,996.6m = **230.0m**; margined add-on = 0.3 × 230.0m = **69.0m**.

**Margined EAD (both regimes)** — *V* − *C* = −1,100 − (−1,300) = +200m

```math
\mathrm{EAD}_{m} = 1.4\,(200 + 69.0) = 376.6\text{m}
```

| Cap calculation | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) |
|---|--:|--:|
| Collateral on the cap basis | VM + NICA = −1,300.0m | **NICA only = 0** |
| RC on the cap basis | max(−1,100 + 1,300, 0) = 200.0m | max(−1,100 − 0, 0) = **0** |
| Multiplier on the cap basis | 1 (*V* − *C* > 0) | 0.05 + 0.95 e^(−1,100 / (1.9 × 230.0)) = **0.1266** |
| Cap = 1.4 (RC + multiplier × 230.0m) | 602.0m | **40.8m** |
| **EAD = min(margined, cap)** | **376.6m** | **40.8m** ✂️ cap binds |

> [!IMPORTANT]
> Same portfolio, same collateral — the EU exposure is **9.2×** lower because posted VM is excluded from the cap calculation. The Q&A 2022_6354 illustration showed the same pattern (41m vs 378m, Basel comparator 602m).

---

## 📉 Scenario B · Receiver swaption with a negative forward

![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) ![source: hand calculation](https://img.shields.io/badge/source-hand%20calculation-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; `CRR-NEGIR`: bought receiver swaption 1y → 5y, *P* = −0.20 %, *K* = 0.10 %, σ = 50 %, *T* = 1.

```math
\lambda = \max(0.10\% - \min(-0.20\%,\,0.10\%),\,0) = \mathbf{0.30\%} \;\Rightarrow\; P+\lambda = 0.10\%,\; K+\lambda = 0.40\%
```

```math
d_1 = \frac{\ln(0.10/0.40) + 0.125}{0.5} = -2.5226 \qquad \delta = -N(-d_1) = -0.9942
```

| Step | Value |
|---|--:|
| SD (*S* = 1, *E* = 6) | 4.2082 |
| *d* = 10,000 × SD | 42,082 |
| Effective notional δ · *d* | -41,837 |
| Add-on 0.5 % | 209.19 |
| **EAD** = 1.4 (15 + 209.19) | **313.86** |

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) The same trade in `BCBS-NEGIR` **without** a λ input is rejected (*P* ≤ 0) and listed in `Checks` — under Basel the shift is a judgement the bank must enter.

---

## 🛢️ Scenario C · Commodity call with negative prices

![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) ![source: hand calculation](https://img.shields.io/badge/source-hand%20calculation-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; `CRR-NEGCO`: bought WTI call, *P* = −5, *K* = −4, σ = 70 %, *T* = 0.4986.

```math
\lambda = \max(-(1+0.1)\cdot\min(-5,-4),\,0) = \mathbf{5.5} \;\Rightarrow\; P+\lambda = 0.5,\; K+\lambda = 1.5
```

```math
d_1 = \frac{\ln(0.5/1.5) + 0.5\cdot0.7^2\cdot0.4986}{0.7\sqrt{0.4986}} = -1.9754 \qquad \delta = N(d_1) = 0.02411
```

Effective notional = δ × 10,000 × MF(0.7061) = 170.25 → add-on 18 % = 30.64 → **EAD = 1.4 (40 + 30.64) = 98.90**.

---

## 🌐 Scenario D · Other risks category

![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) ![source: hand calculation](https://img.shields.io/badge/source-hand%20calculation-6e7781?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; `CRR-OTHER`, Art. 280f.

| Trade | Primary risk driver | Position | Maturity | Effective notional |
|---|---|---|--:|--:|
| OT-1 | Longevity index X | long 10,000 | 2y | +10,000 |
| OT-2 | Longevity index X | short 4,000 | 3y | −4,000 |
| OT-3 | Cat-loss index Y | long 5,000 | 1.5y | +5,000 |

```math
\mathrm{AddOn}^{OT} = 8\% \cdot |10{,}000 - 4{,}000| + 8\% \cdot |5{,}000| = 480 + 400 = \mathbf{880} \qquad \mathrm{EAD} = 1.4 \cdot 880 = \mathbf{1{,}232}
```

![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) A longevity trade placed in a BCBS netting set is **rejected**: Basel has no *other* class, so it must be mapped to the class of its primary risk driver.

---

## 🔁 Scenario E · Example 1 with the swaption forward at 1 %

![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) ![source: derived · EBA RTS scenario as cited](https://img.shields.io/badge/source-derived%20%C2%B7%20EBA%20RTS%20scenario%20as%20cited-e3a008?style=flat-square) ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) &nbsp; Same trades as Example 1, swaption forward *P* = 1 % instead of 6 % (λ = 0 because min(*P*, *K*) ≥ 0.10 %).

```math
d_1 = \frac{\ln(0.01/0.05) + 0.125}{0.5} = -2.9689 \qquad \delta = -N(-d_1) = -0.9985
```

The deep in-the-money receiver now behaves like a swap: EUR effective notional 37,372 → EUR add-on 186.86; total IR add-on **483.21** and **EAD = 1.4 (60 + 483.21) = 760.49** — consistent with the cited ≈ 483 / ≈ 761.


---

<table width="100%"><tr><td align="left"><a href="How-It-Works">◀ How It Works</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="Test-Catalogue">Test Catalogue ▶</a></td></tr></table>
