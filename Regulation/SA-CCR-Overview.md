# 📐 SA-CCR Overview

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Regimes](https://img.shields.io/badge/Regimes-CRR_%C2%B7_Basel_CRE52-1f3a5f?style=flat-square)](Basel-vs-CRR)
[![Scope](https://img.shields.io/badge/Scope-Full_SA--CCR-0969da?style=flat-square)](Regulatory-Basis)
[![Release](https://img.shields.io/badge/Release-1.0.1-2ea44f?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.1)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) governs; where this page differs, the repository wins.

This page explains what the standardised approach for counterparty credit risk
(SA-CCR) measures, how its parts fit together and how K-SACCR applies the EU
and Basel versions of it. The formulas are on the pages linked below; the
regulatory sources and their versions are on
[Regulatory Sources](Regulatory-Sources).

**Status at `v1.0.1`:** version 1.0.1 was released on 2026-10-18; see the
[GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.1).

---

## 🧭 What SA-CCR is

SA-CCR is the standardised, non-modelled method that banks use to measure the
**exposure at default (EAD)** of their derivative netting sets for counterparty
credit risk. It does not need an internal exposure model: it combines the
current exposure with a supervisory estimate of how far the exposure could grow,
using supervisory factors, correlations and option volatilities that the
regulation prints.

| Text | Where SA-CCR is | Role in K-SACCR |
| --- | --- | --- |
| Basel Framework, chapter **CRE52** | *Standardised approach to counterparty credit risk*, effective 1 January 2023 | Regime `BCBS`, supported per netting set |
| EU **CRR**, Regulation (EU) No 575/2013 | Part Three, Title II, Chapter 6, Section 3 (Articles 274–280f), as amended by Regulations (EU) 2019/876 and 2024/1623 | Regime `CRR`, the **baseline** and default |
| Delegated Regulation (EU) **2021/931**, as amended by (EU) 2025/855 | Supervisory delta and lambda shift of interest-rate and commodity options (Article 5) | Applied to `CRR` netting sets |

SA-CCR gives an exposure value. It is not a capital calculation: the EAD is an
input to the wider prudential framework, and risk-weighted assets and CVA are
outside K-SACCR's first release (see [Regulatory Basis](Regulatory-Basis)).

---

## 🕸️ Where SA-CCR is used

The EAD of a netting set is not only the input of the counterparty credit risk
capital. The EU CRR takes the same risk-based SA-CCR exposure value into CCP
exposures, large exposures and CVA risk, and recalculates SA-CCR with its own
adjustments for the leverage ratio and the output floor (dashed in the
picture).

![Where SA-CCR is used in the EU CRR: counterparty credit risk, exposures to CCPs, large exposures and CVA risk take the risk-based exposure value; the leverage ratio and the output floor recalculate SA-CCR with their own adjustments; with the K-SACCR milestone or scope of each](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_uses_in_CRR.png)

| Use | CRR | Since | How the SA-CCR value enters | K-SACCR |
| --- | --- | --- | --- | --- |
| Counterparty credit risk | Art. 107 | CRR2, 28 June 2021 | Exposure value times the counterparty's risk weight under the standardised approach | RWA planned in v1.10.0 |
| Exposures to CCPs | Art. 301–311 | CRR2, 28 June 2021 | Trade exposures to a CCP are measured with the Chapter 6 methods | Planned in v1.0.2 |
| Large exposures | Art. 390 | CRR2, 28 June 2021 | Derivatives enter at a standardised Chapter 6 exposure value; the internal model method is not used | Out of scope |
| Leverage ratio | Art. 429c | CRR2, 28 June 2021 | SA-CCR with RC net of eligible cash variation margin only and a PFE multiplier of 1, except for client trades cleared through a QCCP | Out of scope |
| CVA risk | Art. 382–386 | CRR2; CRR3, 1 January 2025 | The CRR2 standardised method and the CRR3 basic approach (BA-CVA) take the netting set's exposure value; the standardised approach (SA-CVA) does not | Planned in v1.9.0 |
| Output floor | Art. 92(3), 465 | CRR3, 1 January 2025 | Risk-weighted assets may not fall below 72.5% of the standardised amount, phased in from 50% in 2025; until 31 December 2029, contracts whose un-floored exposure value comes from the internal model method may use α = 1 in SA-CCR for the floor | Out of scope |

Institutions with a small derivative business may use the simplified SA-CCR
or the original exposure method instead (Art. 273a), planned in v1.5.0 and
v1.6.0. K-SACCR calculates only the exposure value at the centre of the
picture; the picture is an orientation, not a source. The leverage ratio
keeps α = 1.4 and sets the PFE multiplier to 1, while the α = 1 of
Art. 465(4) applies only to the output floor: both are separate calculations
from the risk-based SA-CCR. The sources are recorded in
[docs/assets/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/README.md#saccr-uses-in-crr).

---

## 🧮 The exposure formula

Both texts calculate the exposure of a netting set in the same way
(CRE52.1; CRR Art. 274(2)):

$$
\mathrm{EAD} = \alpha \times (\mathrm{RC} + \mathrm{PFE}), \qquad \alpha = 1.4
$$

$$
\mathrm{PFE} = \mathrm{multiplier} \times \mathrm{AddOn}^{\mathrm{aggregate}}
$$

| Term | Meaning | Page |
| --- | --- | --- |
| **RC**, replacement cost | What the bank would lose if the counterparty defaulted today and the trades had to be replaced, after collateral; for a margined netting set, also the largest exposure the margin agreement lets build up without a call | [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) |
| **PFE**, potential future exposure | A supervisory estimate of how much the exposure could grow before the trades are closed out or replaced | [Potential Future Exposure](Potential-Future-Exposure) |
| **multiplier** | Reduces the PFE, down to a floor of 5%, when the netting set is out of the money or over-collateralised (CRE52.23; CRR Art. 278(3)) | [Potential Future Exposure](Potential-Future-Exposure) |
| **AddOn aggregate** | The sum of the asset-class add-ons, with no diversification across classes (CRE52.25; CRR Art. 278(1)) | [Potential Future Exposure](Potential-Future-Exposure) |
| **α** | 1.4 in both texts; the workbook lets a netting set override it only for what-if runs | [Regulatory Basis](Regulatory-Basis) |

The PFE of a margined netting set uses a maturity factor driven by the margin
period of risk instead of the trades' remaining maturity; that is on
[Margining and MPOR](Margining-and-MPOR).

Every input of the formula, down to the trade (select it to open the
full-size version):

[![What the exposure value is made of: EAD = alpha x (RC + PFE); RC = max(V - C, TH + MTA - NICA when margined, 0), never negative; PFE from the multiplier and the aggregate add-on, built from supervisory factors, correlations and effective notionals D = delta x d x MF with their trade-level inputs](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_EAD_tree.png)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/SACCR_EAD_tree.svg)

---

## 🧱 Netting sets

Every SA-CCR figure is calculated **per netting set**: the trades with one
counterparty that a netting agreement lets the bank settle as one net amount.
The NettingSets sheet has one row per netting set, and the workbook takes the
netting sets as entered: it has no input for the legal recognition of a netting
agreement.

| Kind | Definition | How K-SACCR treats it |
| --- | --- | --- |
| **Unmargined** | No margin agreement under which the counterparty posts variation margin. Under Basel this includes a one-way agreement where only the bank posts (CRE52.2) | `Margined = N`; RC from V and C; maturity factor from each trade's remaining maturity |
| **Margined** | A margin agreement under which the counterparty posts variation margin. Under the CRR any margin agreement, one-way included (Art. 272(7), (7a)) | `Margined = Y`; RC also covers threshold and MTA; maturity factor from the MPOR; EAD capped at the unmargined EAD of the same netting set |
| **Not supported** | Several margin agreements in one netting set, or one agreement over several netting sets (CRE52.74–.75; CRR Art. 274(4), 275(3)) | Declared as `MIXED` or `SHARED`; the netting set is rejected |

Every Results row has a status: only a `VALID` netting set has figures. A
netting set with a rejected trade is `INCOMPLETE` and its EAD is withheld
rather than calculated on part of the portfolio; see
[Outputs and Statuses](Outputs-and-Statuses).

---

## 🧩 Building blocks

The calculation runs from trade to netting set. Each step is visible on a
sheet of the workbook, so a difference in EAD can be traced to the step that
caused it.

```text
Trade        adjusted notional d  x  supervisory delta  x  maturity factor MF
             = effective notional (CRR: "risk position", Art. 279)          -> TradeCalc
Bucket       sum of effective notionals per IR maturity bucket,
             credit or equity entity, or commodity type                     -> Buckets
Hedging set  add-on = supervisory factor x combined effective notional      -> HedgingSets
Asset class  sum (IR, FX, other risks) or single-factor aggregation
             (credit, equity, commodity) of the hedging-set add-ons
Netting set  aggregate add-on, multiplier, PFE, RC, EAD, cap                -> Results
```

The same path as a picture: each trade is assigned top-down to its netting
set, asset class and hedging set, then the figures are aggregated bottom-up to
the exposure value (select it to open the full-size version):

[![How SA-CCR aggregates a netting set: each trade is assigned to its netting set, asset class and hedging set; its effective notional is netted within the hedging set, multiplied by the supervisory factor and aggregated into asset-class add-ons, the aggregate add-on, the PFE and EAD = 1.4 x (RC + PFE)](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_aggregation.png)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/SACCR_aggregation.svg)

| Block | What it does | Where defined |
| --- | --- | --- |
| Adjusted notional d | Notional times supervisory duration for interest rate and credit; the notional for FX, equity, commodity and other risks | CRE52.34–.36; CRR Art. 279b |
| Supervisory delta δ | +1 or −1 for linear trades; a Black-Scholes delta for options; a tranche formula for CDO tranches | CRE52.38–.41; CRR Art. 279a; `CRR-RTS` Art. 5 |
| Maturity factor MF | sqrt(min(M, 1 year)) with a 10-day floor if unmargined; 1.5 x sqrt(MPOR / 250) if margined | CRE52.48–.53; CRR Art. 279c |
| Supervisory factor SF | The volatility of the asset class, from 0.38% (top-rated credit) to 40% (electricity) | CRE52.72; CRR Art. 280a–280f |
| Hedging sets | Groups of trades that may offset: same currency, same pair, all credit, all equity, a commodity group | CRE52.45; CRR Art. 277a |
| Correlations | Between interest-rate maturity buckets, and between entities or commodity types and their common factor | CRE52.57, .61, .66, .70; CRR Art. 280a–280e |
| Multiplier | Recognises negative value and excess collateral, floor 5% | CRE52.23; CRR Art. 278(3) |
| Cap | A margined netting set's EAD is at most its EAD without margin | CRE52.2; CRR Art. 274(3) |

---

## ⚖️ How CRR and Basel relate

The Basel Framework is the international standard agreed by the Basel
Committee; the CRR is the EU regulation that implements it, with an EU
delegated regulation for the option delta. The two texts agree on almost every
formula and parameter, but not on all of them.

- **CRR is the baseline.** The Params sheet sets the regime, `CRR` by default,
  and each netting set can override it with `BCBS`
  ([#8](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/8)).
- **One implementation where the texts agree.** The engine has one code path
  per rule, tagged with both rule identifiers, such as `CRE52.10` and
  `CRR.275.1`.
- **Every difference is recorded first.** A difference changes a result only
  after it has been compared in both texts and recorded in the methodology's
  [regime differences](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#regime-differences);
  eight are recorded, listed on [Basel vs CRR](Basel-vs-CRR).
- **Every result names its regime.** Results has a total per regime,
  `TOTAL CRR` and `TOTAL BCBS`, and never adds a CRR and a Basel EAD together:
  for the same portfolio they are alternatives, not parts.

The recorded differences are other risks (CRR only), the climatic-conditions
commodity hedging set (CRR only), the credit-quality-step scale for credit
factors, the lambda shift of interest-rate and commodity options, the sum of
absolute interest-rate bucket values (Basel only), the boundary of interest-rate
maturity bucket 1, the MPOR floor of a client facing its clearing member, and
variation margin posted under a one-way agreement. The cap of a margined
netting set is **not** a difference: both texts use NICA as the collateral of
the cap.

---

## 🗺️ The calculation on one page

The EAD reference card collects the formulas and supervisory parameters as
K-SACCR implements them: netting-set exposure, trade-level inputs, asset-class
parameters and aggregation, with the points where CRR and Basel differ. Select
it to open the full-size version.

[![SA-CCR EAD calculation reference card](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_EAD_reference.svg)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/SACCR_EAD_reference.svg)

The card summarises the methodology and is not a source. It gives S, E, M and
T in years of 365 days, the default of the `DaysPerYear` parameter; its values
were checked against the methodology's parameter table on 2026-10-15
([docs/assets/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/README.md#ead-reference-card)).
The workbook shows the same card as a picture at the foot of its README sheet
([#283](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/283)).

---

## 🏷️ What K-SACCR does and does not do

| Does | Does not |
| --- | --- |
| Calculate the full SA-CCR EAD of each netting set under CRR or Basel CRE52 | Price trades or source market data: values, prices, FX rates and collateral after haircuts are inputs |
| Show every trade, bucket, hedging-set and netting-set quantity | Calculate risk-weighted assets, CVA, CCP default-fund exposures or securities financing transactions |
| Reject inputs it cannot calculate correctly, and withhold the EAD of the affected netting set | Calculate the simplified SA-CCR or the original exposure method (CRR Art. 281, 282) |
| Classify every run as `REGULATORY` or `WHAT-IF` against the parameter set `CRE52-CRR-2026-10-09` | Decide eligibility, legal enforceability or the mapping of complex trades to risk drivers; those are the user's |
| Reconcile its figures with a bank's own, per netting set and per trade leg | Certify a bank's figures or replace a regulatory approval |

---

## ✅ What has been validated

Under the evidence policy of v1.0.0 and v1.0.1
([#44](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/44)), only the
values printed in the Basel worked examples of CRE99, tests T01–T14, count as
validation. They are Basel examples, so **CRR rules are implemented but not
numerically validated** in v1.0.1. Every other case is illustrative: it shows a
behaviour and validates nothing. A cross-check against a second source is
planned in [#100](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/100).
See [Worked Examples](Worked-Examples) and
[Validation Approach](Validation-Approach).

---

## 🧭 Where to go next

| If you want to | Read |
| --- | --- |
| Know which official texts, in which versions, the methodology was checked against | [Regulatory Sources](Regulatory-Sources) |
| Know the regimes, the scope of v1.0.1, the parameter set and what is validated | [Regulatory Basis](Regulatory-Basis) |
| Understand RC, collateral, VM, NICA, threshold, MTA and the cap | [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) |
| Understand the margin period of risk and the maturity factor | [Margining and MPOR](Margining-and-MPOR) |
| Follow the add-ons asset class by asset class | [Potential Future Exposure](Potential-Future-Exposure) |
| See every point where CRR and Basel give different numbers | [Basel vs CRR](Basel-vs-CRR) |
| Reproduce the CRE99 examples and the illustrative cases | [Worked Examples](Worked-Examples) |
| Enter a portfolio | [Getting Started](Getting-Started), [Inputs](Inputs) |
| Read the results and their statuses | [Outputs and Statuses](Outputs-and-Statuses) |
| Compare the results with a bank's own figures | [Reconciliation and Evidence](Reconciliation-and-Evidence) |

---

## 🔗 Related

- [Regulatory Sources](Regulatory-Sources) · [Regulatory Basis](Regulatory-Basis) · [Basel vs CRR](Basel-vs-CRR)
- [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) · [Margining and MPOR](Margining-and-MPOR) · [Potential Future Exposure](Potential-Future-Exposure)
- [Worked Examples](Worked-Examples) · [How It Works](How-It-Works) · [Home](Home)
- Repository: [methodology](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) · [EAD reference card](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/SACCR_EAD_reference.svg)
