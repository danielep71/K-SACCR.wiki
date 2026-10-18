# 📊 Potential Future Exposure

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Rules](https://img.shields.io/badge/Rules-CRE52.20--.72_%C2%B7_CRR_278--280f_%C2%B7_CRR--RTS_5-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Asset classes](https://img.shields.io/badge/Asset_classes-IR_%C2%B7_FX_%C2%B7_CR_%C2%B7_EQ_%C2%B7_CO_%C2%B7_OT_(CRR)-6f42c1?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#parameters)
[![Evidence](https://img.shields.io/badge/Evidence-T01--T05%2C_T09%2C_T12--T13_published-0969da?style=flat-square)](Worked-Examples)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) (supervisory parameters, support matrix and traceability) governs; where this page differs, the repository wins.

The potential future exposure (PFE) is the add-on part of the EAD: a
supervisory estimate of how far the exposure of a netting set could grow. This
page follows it from the multiplier down to each trade, then back up through
buckets, hedging sets and asset classes, with every supervisory parameter the
engine uses.

**Status at `v1.0.1`:** version 1.0.1, released on 2026-10-18
([GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.1)).
Parameter values as checked on 2026-10-09 and built into the parameter set
`CRE52-CRR-2026-10-09`.

---

## 🧮 PFE, multiplier and aggregate add-on

$$
\mathrm{PFE} = \mathrm{multiplier} \times \mathrm{AddOn}^{\mathrm{aggregate}}, \qquad \mathrm{AddOn}^{\mathrm{aggregate}} = \sum_{a} \mathrm{AddOn}^{(a)}
$$

$$
\mathrm{multiplier} = \min\left(1,\; F + (1 - F)\exp\left(\frac{V - C}{2\,(1 - F)\,\mathrm{AddOn}^{\mathrm{aggregate}}}\right)\right), \qquad F = 0.05
$$

| Point | Rule |
| --- | --- |
| Floor F | 5% (`MultiplierFloor`; CRE52.23; CRR Art. 278(3)) |
| V − C ≥ 0 | multiplier = 1 |
| Aggregate add-on of 0 | multiplier = 1 |
| C | VM + NICA, the same C as the RC; on the cap basis NICA only. The CRR prints z = CMV − NICA (Art. 275(1) netting sets) and CMV − VM − NICA (Art. 275(2)) |
| Aggregation | The asset-class add-ons are added with no diversification across classes (CRE52.25; CRR Art. 278(1), which counts the risk categories to which at least one trade is mapped) |

Published checks: Example 2, V − C = −20 thousand, multiplier **0.965** (T05);
Example 5, V − C = −120 thousand, multiplier **0.958** (T13); Example 4,
aggregate add-on **629** thousand (T09); Example 5, **1,401** thousand (T12).

The add-on levels and the multiplier curve, plotted from the formula above;
the replacement cost on the left is explained on
[Replacement Cost and Collateral](Replacement-Cost-and-Collateral) (select it
to open the full-size version):

[![Replacement cost and potential future exposure: on an illustrative value path, RC = V - C at default when it exceeds TH + MTA - NICA, and the PFE is the rise over the MPOR; the add-on is aggregated from trade to hedging set, asset class and netting set; the multiplier falls from 1 towards its 5% floor as collateral exceeds the value of the trades](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_RC_PFE.png)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/SACCR_RC_PFE.svg)

---

## 🧱 From trade to effective notional

Each trade contributes its **effective notional** (CRR: *risk position*,
Art. 279):

$$
D = \delta \times d \times \mathrm{MF}
$$

with δ the supervisory delta, d the adjusted notional and MF the maturity
factor. TradeCalc shows all three, the effective notional on both bases and a
stand-alone add-on (SF × |D|) per trade.

### 📏 Adjusted notional d

| Asset class | d | Locator |
| --- | --- | --- |
| Interest rate, credit | Notional × supervisory duration SD | CRE52.34; CRR Art. 279b(1)(a) |
| Foreign exchange | Notional of one leg, converted to the reporting currency: the foreign-currency leg, or the larger leg when both are foreign. The user chooses the leg; the engine checks that its currency is one of the pair's | CRE52.35; CRR Art. 279b(1)(b) |
| Equity, commodity | Notional as entered: the price of one unit times the number of units, or the contractual notional | CRE52.36; CRR Art. 279b(1)(c) |
| Other risks (CRR) | Notional as entered; the CRR leaves the method to the institution among those above | CRR Art. 279b(1)(d) |

$$
\mathrm{SD} = \max\left(\frac{e^{-0.05\,S} - e^{-0.05\,E}}{0.05},\; \frac{10}{250}\right)
$$

S and E are the start and end of the period the trade references, in years from
the reporting date (S = 0 once the trade has started). For an option on an
interest-rate or credit instrument, S and E are those of the underlying: a
swaption's S is its exercise date (the earliest for a Bermudan), and such an
option without a start date is rejected rather than read as S = 0
([#40](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/40)). R = 5% and
the 10-business-day floor (`SDFloorBD`) are the CRR and Basel values. Published
check: Example 1's 10-year swap, d = **78,694** thousand USD (T01).

Amortising, leveraged, multi-exchange and resetting trades are entered with one
notional and one maturity per row, as described in the
[support matrix](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#support-matrix)
(CRE52.37; CRR Art. 279b(2), 279c(2)).

### 📐 Supervisory delta δ

| Instrument | δ | Locator |
| --- | --- | --- |
| `Linear` (swaps, forwards, futures, CDS) | +1 long, −1 short in the primary risk factor | CRE52.39; CRR Art. 279a(1)(c) |
| `Option` (European, American, Bermudan at the latest exercise date, Asian on the current average) | Bought call +N(d), sold call −N(d), bought put −N(−d), sold put +N(−d) | CRE52.40; CRR Art. 279a(1)(a); `CRR-RTS` Art. 5 |
| `CDO` (tranches, nth-to-default) | +15 / ((1 + 14A)(1 + 14D)) if protection is bought, negative if sold; nth-to-default as A = (n − 1)/k, D = n/k | CRE52.41; CRR Art. 279a(1)(b) |

$$
d = \frac{\ln\big((P + \lambda)/(K + \lambda)\big) + \tfrac{1}{2}\sigma^2 T}{\sigma\sqrt{T}}
$$

P is the underlying price, K the strike, T the time to the latest exercise date
in years, σ the supervisory option volatility and λ the shift:

| Regime | Interest-rate and commodity options | Other options |
| --- | --- | --- |
| `CRR` | λ computed per option (`CRR-RTS` Art. 5(2)): **max(0.10% − min(P, K), 0)** for interest rate, **max(−(1 + 0.1) × min(P, K), 0)** for commodity. An entered λ that differs is ignored with a warning | λ as entered, 0 if blank |
| `BCBS` | λ as entered, 0 if blank: CRE52.40 leaves it to the bank's judgement | λ as entered, 0 if blank |

A trade with P + λ ≤ 0 or K + λ ≤ 0 is rejected, which is how a Basel option on
a negative forward without an entered λ is treated (T22). Option checks: an
option needs a price, a strike and an expiry after the reporting date and not
after its maturity. An FX option must be entered in market quote order (EUR,
GBP, AUD, NZD, USD, CAD, CHF, JPY, then other currencies alphabetically), since a
call on one order and the economically identical put on the other give
different deltas (CRE52.59 FAQ1). Published check: the bought receiver
swaption of Example 1, δ = **−0.2694** (T02).

### ⏱️ Maturity factor MF

Unmargined: sqrt(min(max(M, 10/250), 1)). Margined: 1.5 × sqrt(MPOR / 250).
Both are on [Margining and MPOR](Margining-and-MPOR).

---

## 🏷️ Supervisory parameters

The Params factor table holds 26 rows, each with a key, factor, correlation,
option volatility, commodity hedging set and regimes; a credit, equity or
commodity trade selects its row by asset class and sub-class (for example
`CR_BBB`); interest rate, FX and other risks have one row each.

| Asset class | Sub-class (key) | SF | Correlation ρ | Option volatility σ | Locators |
| --- | --- | --- | --- | --- | --- |
| Interest rate | `IR` | 0.50% | buckets 0.7, 0.7, 0.3 | 50% | CRE52.72; CRR Art. 280a(2)–(3); `CRR-RTS` Art. 5(3) |
| Foreign exchange | `FX` | 4.0% | — | 15% | CRE52.72; CRR Art. 280b(2), 279a Table 1 |
| Credit, single name | `AAA`, `AA` / `CQS1` | 0.38% | 50% | 100% | CRE52.72; CRR Art. 280c(5) Table 3 |
| | `A` / `CQS2` | 0.42% | 50% | 100% | |
| | `BBB` / `CQS3` | 0.54% | 50% | 100% | |
| | `BB` / `CQS4` | 1.06% | 50% | 100% | |
| | `B` / `CQS5` | 1.6% | 50% | 100% | |
| | `CCC` / `CQS6` | 6.0% | 50% | 100% | |
| Credit, index | `IG_INDEX`; `SG_INDEX` | 0.38%; 1.06% | 80% | 80% | CRE52.72; CRR Art. 280c(5) Table 4 |
| Equity | `SINGLE`; `INDEX` | 32%; 20% | 50%; 80% | 120%; 75% | CRE52.72; CRR Art. 280d(3)–(4) |
| Commodity, electricity | `ELECTRICITY` | 40% | 40% | 150% | CRE52.72; CRR Art. 280e(4)–(5) |
| Commodity, other | `OIL_GAS`, `METALS`, `AGRICULTURAL`, `OTHER` | 18% | 40% | 70% | CRE52.72; CRR Art. 280e(4)–(5) |
| Commodity, climatic conditions (CRR only) | `CLIMATIC` | 18% | 40% | 70% | CRR Art. 277a(1)(e)(v), 280e(5) |
| Other risks (CRR only) | `OT` | 8% | — | 150% | CRR Art. 280f(2), 279a Table 1 |

- **Credit scales.** Basel prints ratings, the CRR credit quality steps; the
  factors are the same on both scales. An unrated name is entered as `CQS3`
  (0.54%), `CQS5` (1.6%) where CRR Art. 128 applies, or the step mapped from
  an internal rating (Art. 280c(5)(a)); there is no unrated sub-class.
- **One sub-class per reference.** A credit or equity entity, or a commodity,
  given two different sub-classes by two trades of the same netting set makes
  that netting set `INVALID`, so the result cannot depend on row order
  ([#37](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/37)).
- **Basis and volatility** multiply the factor by `BasisFactor` 0.5 and
  `VolatilityFactor` 5 (CRE52.46–.47; CRR Art. 280).

![Supervisory-factor table on the Params sheet](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_Params_Supervisory.png)

---

## 🔁 Hedging sets and aggregation

| Asset class | Hedging set | Bucket within it | Hedging-set add-on | Engine key, e.g. |
| --- | --- | --- | --- | --- |
| Interest rate | Per currency; inflation (`EUR-INFL`) its own | Maturity bucket by E | SF × EN, EN across buckets (below) | `IR\|EUR\|STD` |
| FX | Per currency pair, alphabetical | The pair | SF × \|Σ D\| | `FX\|EUR/USD\|STD` |
| Credit | One | Entity (risk factor) | Single-factor formula | `CR\|STD` |
| Equity | One | Entity (risk factor) | Single-factor formula | `EQ\|STD` |
| Commodity | Energy, metals, agricultural, other; climatic conditions under CRR | Commodity type (risk factor) | Single-factor formula | `CO\|ENERGY\|STD` |
| Other risks (CRR) | Per identical primary risk driver (risk factor) | The driver | SF × \|Σ D\| | `OT\|LONGEVITY INDEX X\|STD` |

The asset-class add-on is the sum of its hedging-set add-ons. Locators: IR
CRE52.56–.57, CRR Art. 280a; FX CRE52.58–.59, Art. 280b; credit CRE52.60–.64,
Art. 280c; equity CRE52.65–.68, Art. 280d; commodity CRE52.69–.70, Art. 280e;
other risks Art. 277a(1)(f), 280f; hedging sets CRE52.45, Art. 277a.

### 💹 Interest rate

Trades are bucketed by the end date E of the period they reference:

| Bucket | `CRR` (Art. 280a(3), Table 2) | `BCBS` (CRE52.57(3)) |
| --- | --- | --- |
| 1 (`<1Y`) | E ≤ 1 year | E < 1 year |
| 2 (`1-5Y`) | 1 < E ≤ 5 years | 1 ≤ E ≤ 5 years |
| 3 (`>5Y`) | E > 5 years | E > 5 years |

An end date of exactly one year is in bucket 1 under CRR and bucket 2 under
Basel ([#191](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/191)).
With D1, D2, D3 the sums of the effective notionals in each bucket:

$$
\mathrm{EN} = \sqrt{D_1^2 + D_2^2 + D_3^2 + 1.4\,D_1 D_2 + 1.4\,D_2 D_3 + 0.6\,D_1 D_3}
$$

The cross terms are 2 × the bucket correlations 0.7, 0.7 and 0.3
(`IRCorrBucket12`, `23`, `13`). Under Basel only, the bank may instead use the
sum of absolute bucket values, EN = |D1| + |D2| + |D3| (CRE52.57(5)), by setting
`IRBucketOffset` to FALSE; the CRR prints only the formula with offsets
(Art. 280a(3)), so a CRR netting set with interest-rate trades is then
`INVALID`. Published check: Example 1, interest-rate add-on **347** thousand
(T03). The same inputs with the sum of absolutes give 625,153.16 USD
(`illustrative-ir-sum-of-absolutes.bcbs`, illustrative).

### 💱 Foreign exchange

One hedging set per currency pair, written in alphabetical order: EUR/USD and
USD/EUR are the same hedging set, and a pair entered the other way round has
its delta sign reversed, so a long USD/EUR forward offsets a long EUR/USD
forward of the same notional. Both currencies need an FX rate on Params.
Within the hedging set the effective notionals are netted:
AddOn = 4% × |Σ D|.

### 🏦 Credit and equity

All credit trades form one hedging set, and all equity trades another. Within
each, the trades on one entity (the risk factor or reference) are added into an
entity add-on, and the entity add-ons are combined through one common factor:

$$
A_k = \mathrm{SF}_k \times \sum_{i \in k} D_i, \qquad \mathrm{AddOn} = \sqrt{\Big(\sum_k \rho_k A_k\Big)^2 + \sum_k \big(1 - \rho_k^2\big) A_k^2}
$$

ρ is 50% for a single name and 80% for an index. The same formula is the
worksheet function `SACCR_FactorAggregation`. Published check: the credit
trades of Example 2 lead to the EAD of **381** thousand (T06), so the credit
aggregation is exercised under Basel.

### 🛢️ Commodity

Commodity trades go to one of four hedging sets by the factor-table row of their
sub-class: energy (`ELECTRICITY`, `OIL_GAS`), metals, agricultural and other;
under CRR, `CLIMATIC` forms a fifth hedging set of its own
(Art. 277a(1)(e)(v)). Within each hedging set the trades are bucketed by
commodity type, which is the risk factor as entered, combined with the
single-factor formula above with ρ = 40%, and the hedging-set add-ons are added.
The fixture of CRE99 Example 3 enters WTI and Brent with one risk factor,
`CRUDE OIL`, as one commodity type. Published check: Example 3, EAD **5,406** thousand (T07).

### 🌀 Other risks (CRR only)

Trades whose primary risk driver fits no other class are mapped to the
other-risks category (CRR Art. 277(1)(f)). They share a hedging set only when
the risk factor is identical (Art. 277a(1)(f)), and AddOn = 8% × |Σ D|
(Art. 280f). Under Basel such a trade is rejected (T26). Illustrative check: a
longevity swap of 10,000, an offsetting one of 4,000 on the same index and a
catastrophe-loss swap of 5,000 give 8% × (|10,000 − 4,000| + |5,000|) =
**880** (T24) and an EAD of 1.4 × 880 = **1,232** (T25).

### 🧷 Basis and volatility transactions

| Nature | Hedging set | Factor | Locator |
| --- | --- | --- | --- |
| `Basis` (the difference between two risk factors in one currency) | Its own hedging set per label within the asset class, such as `IR\|EUR\|BASIS:<label>` | SF × 0.5 | CRE52.46, .73; CRR Art. 277a(2)(b), 280 |
| `Volatility` (variance and volatility swaps, options on volatility) | Its own hedging sets per label, built as the class's standard hedging sets (CRE52.45) | SF × 5 | CRE52.47, .73; CRR Art. 277a(2)(a), 280 |

The label is the user's: the CRR groups basis trades only when the pair of risk
drivers is identical and positively correlated (Art. 277a(2)). Neither rule has
a value test: a relation test checks that a basis swap adds half the add-on of
a standard swap.

---

## 🧩 Economic trades split into legs

A transaction with more than one material risk driver is mapped to each risk
category it depends on (CRR Art. 277(3), mandatory; CRE52.28 where the
supervisor requires it), and an option combination is split into its options
(CRR Art. 274(6); CRE52.42(4), CRE52.43). K-SACCR takes such a transaction as
**legs**: rows sharing an `Economic trade ID`
([#38](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/38)).

| Rule | If broken |
| --- | --- |
| Exactly one leg is the MtM leg (`MtM leg = Y`) and carries the trade's market value; every other leg holds 0, so V counts it once | Every leg of the trade is rejected |
| All legs are in one netting set | Every leg is rejected |
| Two legs in the same asset class must both be options: a linear product such as a swap may not be split | Every leg is rejected |

Each leg has its own risk attributes, delta, maturity factor and add-on. The
mapping itself is the user's: `CRR-RTS` Articles 1–4 and 6 are not applied or
checked. Illustrative check (`legs-two-risk-categories`, CRR): an equity
forward leg of 10,000 (MtM 30, the MtM leg) and an FX forward leg of 10,000
(MtM 0) give RC 30, an equity add-on of 32% × 10,000 = **3,200**, an FX add-on
of 4% × 10,000 = **400** and EAD = 1.4 × (30 + 3,600) = **5,082**. Digital
options are not supported: option legs are calculated as an ordinary
combination ([#120](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/120)).

---

## ✅ Evidence

| Rule | Basel | CRR |
| --- | --- | --- |
| Supervisory duration, adjusted notional (CRE52.34) | Validated, T01 | Not validated |
| Option delta (CRE52.40) | Validated, T02 | Not validated; lambda shift illustrative (T20–T23) |
| Interest rate, formula with offsets (CRE52.57) | Validated, T03 | Not validated |
| Multiplier (CRE52.23); aggregate add-on (CRE52.25) | Validated, T05, T13; T09, T12 | Not validated |
| Credit, commodity aggregation; CRE52.72 factors used by the examples | Exercised | Not validated |
| FX, equity, CDO delta, basis, volatility, sum of absolutes | Not validated | Not validated |
| Climatic conditions, other risks | — | Not validated (T24–T27, illustrative) |

---

## 🔗 Related

- [SA-CCR Overview](SA-CCR-Overview) · [Margining and MPOR](Margining-and-MPOR) · [Replacement Cost and Collateral](Replacement-Cost-and-Collateral)
- [Basel vs CRR](Basel-vs-CRR) · [Worked Examples](Worked-Examples) · [Regulatory Basis](Regulatory-Basis)
- [Inputs](Inputs) · [How It Works](How-It-Works) · [Worksheet Functions](Worksheet-Functions)
