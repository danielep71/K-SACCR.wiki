# ⏱️ Margining and MPOR

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Rules](https://img.shields.io/badge/Rules-CRE52.48--.53_%C2%B7_CRE54_%C2%B7_CRR_279c_%C2%B7_285-1f3a5f?style=flat-square)](Regulatory-Sources)
[![MPOR](https://img.shields.io/badge/MPOR-F_%2B_N_%E2%88%92_1-6f42c1?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#assumptions-and-scope)
[![Evidence](https://img.shields.io/badge/Evidence-T11_published_%C2%B7_floors_illustrative-0969da?style=flat-square)](Worked-Examples)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) (the decisions on client clearing and MPOR combinations, and the traceability rows for CRE52.50–.53 and CRR Art. 279c, 285) governs; where this page differs, the repository wins.

The maturity factor scales each trade's contribution to the PFE to the time
over which its exposure can grow: the remaining maturity, up to one year, for
an unmargined trade, and the margin period of risk (MPOR) for a margined one.
This page gives both factors, every MPOR floor the engine applies, how
remargining, disputes and large or illiquid netting sets change the MPOR, and
where the engine's choice is a recorded decision.

**Status at `v1.0.1`:** version 1.0.1, released on 2026-10-18
([GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.1)).

---

## 🧮 Maturity factor

### Unmargined trades

$$
\mathrm{MF} = \sqrt{\min\big(\max(M,\; 10/250),\; 1\big)}
$$

M is the trade's remaining maturity in years, floored at 10 business days and
capped at one year (CRE52.48–.49; CRR Art. 279c(1)(a)). In the workbook, M is
the maturity date, or else the end date, or else the option expiry, in years of
`DaysPerYear` (365) from the reporting date; the floor is `MinMaturityBD` (10)
over `BusinessDaysPerYear` (250).

| M | 10 business days (0.04 years) or less | 3 months | 6 months | 9 months | 1 year or more |
| --- | --- | --- | --- | --- | --- |
| MF | 0.2 (floor 10/250) | 0.5 | 0.707107 | 0.866025 | 1 |

### Margined trades

$$
\mathrm{MF} = \frac{3}{2}\sqrt{\frac{\mathrm{MPOR}}{250}}
$$

MPOR in business days (CRE52.52–.53; CRR Art. 279c(1)(b)). Every trade in a
margined netting set takes the same factor, shown on TradeCalc as
`MF margined` next to `MF unmargined`, which the [cap](Replacement-Cost-and-Collateral)
still uses.

| MPOR (business days) | 5 | 10 | 14 | 20 | 24 | 28 |
| --- | --- | --- | --- | --- | --- | --- |
| MF | 0.212132 | 0.3 | 0.354965 | 0.424264 | 0.464758 | 0.501996 |

Both factors run through `SACCR_MaturityFactor`, also a
[worksheet function](Worksheet-Functions). The unmargined factor is exercised by
CRE99 Example 3 (T07, a 9-month trade); the margined one by Example 5 (T14).

---

## ⏱️ Margin period of risk

The engine works out the MPOR of each margined netting set in four steps
(`CORE_Engine.LoadNettingSets`):

1. **Floor F** from the client clearing role and the regime (table below).
2. **Large or illiquid:** if the flag is `Y`, F = max(F, 20).
3. **Remargining:** MPOR = F + N − 1, with N the remargining period in business
   days.
4. **Disputes:** if the flag is `Y`, the result is doubled.

$$
\mathrm{MPOR} = F + N - 1, \qquad \mathrm{MPOR}_{\mathrm{disputes}} = 2\,(F + N - 1)
$$

An MPOR override, if entered, replaces the result only when it is not below
it; a lower override is ignored with a warning on Checks. MPOR is shown on
Results for margined netting sets only.

### 🏛️ Floors

| Netting set | Client clearing role | `CRR` | `BCBS` | Locators |
| --- | --- | --- | --- | --- |
| Bilateral | `N` | 10 | 10 | CRR Art. 285(2)(b); CRE52.50(1) |
| Clearing member facing its client | `CM` | **5** | **5** | CRR Art. 279c(1)(b); CRE54.12 |
| Client facing its clearing member | `CLIENT` | **5** | **10** | CRR Art. 279c(1)(b); CRE54.14–.17, CRE54.8(2) |
| More than 5,000 trades, illiquid collateral or a hard-to-replace OTC derivative | any, flag `Y` | 20 | 20 | CRR Art. 285(3); CRE52.51(1)–(2) |

The floors are the Params values `MPORFloorBilateral` (10),
`MPORFloorCleared` (5) and `MPORFloorLarge` (20); any other value makes the
run [`WHAT-IF`](Regulatory-Basis).

**Client clearing** ([#39](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/39)).
The CRR tells an institution "acting either as the client or as the clearing
member" to replace the 10-day minimum with five business days
(Art. 279c(1)(b)). Basel gives five days only to the clearing member facing its
client (CRE54.12). A client facing its clearing member takes the clearing
member's treatment towards a CCP only if the two conditions of CRE54.15 are
met (CRE54.14); that treatment's minimum MPOR of ten days is stated for OTC
derivatives (CRE54.8(2)); CRE54.16 changes only the risk weight, to 4%, when
just the protection against a joint default of the clearing member and another
client is missing. If CRE54.14 to CRE54.16 are not met, the exposure is a
bilateral trade (CRE54.17), with the bilateral floors of CRE52.50. A Basel
`CLIENT` netting set therefore keeps 10 days, with an
`INFO` line on Checks. This is one of the eight recorded
[regime differences](Basel-vs-CRR). Whether the arrangement is eligible is the
user's to check.

### 🔁 Remargining period N

| Input | Treatment |
| --- | --- |
| Blank | N = 1, daily remargining |
| 0 | Raised to 1 with a warning |
| A whole number from 1 to 10,000 | Used as entered |
| Negative, not whole, above 10,000 or unreadable | The netting set is `INVALID` |

Basel prints the floor for non-daily remargining as nine business days plus the
remargining period (CRE52.50(2)), which is F + N − 1 with F = 10; the CRR
prints F + N − 1 (Art. 285(5)). For daily remargining, N = 1 and MPOR = F.

### ⚖️ Margin disputes: a recorded decision

The texts double different things when there have been more than two margin
call disputes over the previous two quarters, each lasting longer than the
MPOR:

| Text | What is doubled | Weekly remargining (N = 5), F = 10 |
| --- | --- | --- |
| Basel, CRE52.51(3) | "the applicable supervisory floor", which for non-daily remargining is 9 + N (CRE52.50(2)): 2 × (F + N − 1) | 28 |
| CRR, Art. 285(4)–(5) | The period of paragraphs 2 and 3, F, to which paragraph 5 then adds N − 1: 2F + N − 1 | 24 |
| **Engine, both regimes** | **2 × (F + N − 1)** | **28** |

The engine applies the Basel rule in both regimes. It meets every reading of
the CRR, whose Article 285(4) says "at least double", and is **higher than the
CRR minimum when remargining is not daily** (N > 1); with daily remargining the
two coincide. Recorded (#39) in the methodology's
[MPOR combinations](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#assumptions-and-scope).
The input-validation case `netting-set-mpor-disputes-weekly` (CRR, N = 5)
expects 28 days.

### 🧱 Large or illiquid netting sets

The 20-day floor applies to a netting set with more than 5,000 trades at any
point in the previous quarter, or with illiquid collateral or an OTC derivative
that cannot easily be replaced (CRR Art. 285(3); CRE52.51(1)–(2)). The engine
uses 20 + N − 1 in both regimes: CRR Art. 285(3) and (5) give this directly;
CRE52.51 sets 20 days without saying whether N − 1 is added, and adding it is
not lower than either reading (same decision, #39). The case
`netting-set-mpor-large-weekly-bcbs` (N = 5) expects 24 days.

**The flag is the user's.** The workbook sees only today's trades, not the
previous quarter's count or the liquidity of the collateral, so it never sets
the flag. A margined netting set with **more than 5,000 economic trades** and
the flag `N` stays `VALID` with a warning on Checks asking the user to set the
flag if the netting set had more than 5,000 trades in the previous quarter
(case `netting-set-over-5000-trades`).

### 📋 MPOR in practice

| Netting set | F | N | Flags | MPOR | Covered by |
| --- | --- | --- | --- | --- | --- |
| Bilateral, daily | 10 | 1 | — | 10 | Derivation of fixture `illustrative-posted-vm-cap` |
| Bilateral, weekly | 10 | 5 | — | **14** | CRE99 Example 5, CRE99.83: **T11, published** |
| Clearing member, daily, either regime | 5 | 1 | — | 5 | `netting-set-clearing-member-crr`, `-bcbs` |
| Client, daily, CRR | 5 | 1 | — | 5 | `netting-set-clearing-client-crr` |
| Client, daily, Basel | 10 | 1 | — | 10 | `netting-set-clearing-client-bcbs` |
| Bilateral, weekly, CRR | 10 | 5 | Disputes | 28 | `netting-set-mpor-disputes-weekly` |
| Bilateral, weekly, Basel | 20 | 5 | Large or illiquid | 24 | `netting-set-mpor-large-weekly-bcbs` |
| Clearing member, flagged large | max(5, 20) = 20 | 1 | Large or illiquid | 20 | Engine rule; no dedicated case |

Every case except T11 is illustrative.

---

## 🧪 CRE99 Example 5

The only published margined example: the trades of Examples 1 and 3 under a
margin agreement with **weekly** remargining, threshold 0, MTA 5, independent
amount 150 and total collateral 200, of which 50 is VM (USD thousands,
CRE99.80–.81). CRE99.83 gives MPOR = 9 + 5 = **14** business days, the
engine's 10 + 5 − 1. With MF = 1.5 × sqrt(14 / 250) = 0.354965 for every trade,
CRE99 prints an aggregate add-on of 1,401, a multiplier of 0.958 and an EAD of
**1,879** (T12–T14). The cap does not bind: under CRR the same inputs give the
same EAD (T15, illustrative). Details are on [Worked Examples](Worked-Examples).

---

## ✅ Evidence

| Rule | Status |
| --- | --- |
| MPOR with remargining, F + N − 1 (CRE52.50) | Basel validated by T11; CRR not validated |
| Margined maturity factor (CRE52.52; CRR Art. 279c(1)(b)) | Basel exercised by T14; CRR not validated |
| Unmargined maturity factor (CRE52.48; CRR Art. 279c(1)(a)) | Basel exercised by T07; CRR not validated |
| Client-clearing floors, disputes, large or illiquid (CRE52.51; CRE54; CRR Art. 279c(1), 285(3)–(5)) | Not validated: illustrative `TEST_InputValidation` cases only |

---

## 🔗 Related

- [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) · [Potential Future Exposure](Potential-Future-Exposure) · [Basel vs CRR](Basel-vs-CRR)
- [SA-CCR Overview](SA-CCR-Overview) · [Regulatory Basis](Regulatory-Basis) · [Worked Examples](Worked-Examples)
- [Inputs](Inputs) · [Outputs and Statuses](Outputs-and-Statuses) · [Troubleshooting](Troubleshooting)
