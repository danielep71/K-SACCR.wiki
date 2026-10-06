# ⚙️ How It Works

![engine: M_Engine.bas](https://img.shields.io/badge/engine-M__Engine.bas-1f3864?style=flat-square) ![functions: SACCR_* UDFs](https://img.shields.io/badge/functions-SACCR__%2A%20UDFs-1b7c83?style=flat-square) ![lookups: Collection-based](https://img.shields.io/badge/lookups-Collection--based-6e7781?style=flat-square) ![verification: Python twin · 0 mismatches](https://img.shields.io/badge/verification-Python%20twin%20%C2%B7%200%20mismatches-2ea44f?style=flat-square)

## 🔗 Calculation pipeline

```mermaid
flowchart TB
    subgraph TL["🔹 Trade level"]
        direction LR
        T["📥 Trade row"] --> MAP["Risk-category<br/>mapping"] --> AN["Adjusted<br/>notional d"] --> DL["Supervisory<br/>delta δ"] --> MF["Maturity<br/>factor MF"] --> EN["Effective notional<br/>δ · d · MF"]
    end
    subgraph NL["🔷 Netting-set level"]
        direction LR
        HS["Hedging-set<br/>aggregation"] --> AC["Asset-class<br/>add-ons"] --> PFE["Multiplier<br/>& PFE"] --> EAD["EAD"] --> CAP["Regime-specific<br/>cap"]
        RC["Replacement<br/>cost"] --> EAD
    end
    TL ==> NL
```

## 🧮 Formulas

**Exposure at default** — per netting set

```math
\mathrm{EAD} = \alpha\,(\mathrm{RC} + \mathrm{PFE}), \qquad \mathrm{PFE} = \mathrm{multiplier}\cdot \sum_{a} \mathrm{AddOn}_a
```

**Replacement cost** — unmargined / margined

```math
\mathrm{RC} = \max(V - C,\,0) \qquad\qquad \mathrm{RC} = \max(V - C,\; TH + MTA - NICA,\; 0), \quad C = VM + NICA
```

**Multiplier** — floor 5 %

```math
\mathrm{multiplier} = \min\!\left(1;\; 0.05 + 0.95\,\exp\!\frac{V - C}{2 \cdot 0.95 \cdot \mathrm{AddOn}}\right)
```

**Trade level** — supervisory duration for IR and credit

```math
d = \mathrm{Notional} \cdot SD, \qquad SD = \max\!\left(\frac{e^{-0.05 S} - e^{-0.05 E}}{0.05},\; \frac{10}{250}\right)
```

**Maturity factor** — unmargined / margined

```math
MF = \sqrt{\min(\max(M, 10/250),\,1)} \qquad\qquad MF = 1.5\,\sqrt{\mathrm{MPOR}/250}
```

**MPOR** — floors (BD)

| Situation | Floor |
|---|--:|
| Bilateral, daily margining | 10 |
| More than 5,000 trades or illiquid collateral | 20 |
| Client clearing (configurable) | 5 |
| Remargining every *N* days | floor + *N* − 1 |
| Margin disputes | × 2 |

## 🧺 Aggregation by asset class

| Class | Hedging set | Add-on |
|---|---|---|
| 💹 **IR** | per currency; buckets on *E*: < 1y · 1–5y · > 5y | $`SF\sqrt{D_1^2+D_2^2+D_3^2+1.4D_1D_2+1.4D_2D_3+0.6D_1D_3}`$, SF 0.5 % |
| 💱 **FX** | per currency pair | $`SF \cdot \lvert\sum EN\rvert`$, SF 4 % |
| 🏢 **CR / EQ** | one per class; entity add-ons $`A_k = SF_k \cdot EN_k`$ | $`\sqrt{(\sum \rho_k A_k)^2 + \sum (1-\rho_k^2) A_k^2}`$ |
| 🛢️ **CO** | energy · metals · agricultural · other (+ climatic, CRR) | same single-factor formula, ρ = 40 % |
| 🌐 **OT** (CRR) | per primary risk driver | $`8\% \cdot \lvert\sum EN\rvert`$ |

Basis transactions use SF × 0.5 and volatility transactions SF × 5, each in its own hedging set.

## 🔀 The regime layer

The regime is resolved **per netting set** (default on `Params`, override on `NettingSets`). It is applied only at the points below — the `SACCR_*` formula functions stay regime-neutral.

| Decision point | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) |
|---|---|---|
| Margined-EAD cap collateral | C = VM + NICA | C = NICA (Q&A 2023_6962) |
| Asset class `OT` | rejected | 8 % add-on |
| Supervisory-table rows | rows tagged `BOTH` / `BCBS` | rows tagged `BOTH` / `CRR` (e.g. `CO_CLIMATIC`, `OT`) |
| Option λ (IR, CO) | trade input | RTS formula |

## 🗃️ Workbook map

```mermaid
flowchart LR
    subgraph IN["📥 Inputs"]
        P[Params] --- N[NettingSets] --- TR[Trades]
    end
    subgraph OUT["📤 Outputs"]
        R[Results] --- H[HedgingSets] --- B[Buckets] --- TC[TradeCalc] --- CK[Checks]
    end
    subgraph QA["🧪 Assurance"]
        CAT[TestCatalogue] --- UT[Tests] --- BV[Basel_vs_CRR]
    end
    IN -- "▶ Run SA-CCR" --> OUT --> QA
```

| Sheet | Purpose |
|---|---|
| `Params` | Reporting date and currency, regime, constants, supervisory table (with `Regimes` column), FX rates |
| `NettingSets` | Margin terms, MPOR drivers, collateral, alpha / regime overrides |
| `Trades` | Trade population |
| `Results` | RC, add-ons by class, multiplier, PFE, EAD margined / cap / final, cap basis |
| `HedgingSets` · `Buckets` | Effective notionals and add-ons per hedging set, bucket, entity and commodity type |
| `TradeCalc` | Every trade-level intermediate, λ, regime and messages |
| `Checks` | Errors (trade excluded), warnings, information |

## 🧩 VBA modules

| Module | Responsibility |
|---|---|
| `M_Main` | Button macros: `RunSACCR`, `ValidateInputs`, `ClearOutputs`, `RunSACCR_Silent` |
| `M_Engine` | Loads inputs, regime resolution, trade processing, aggregation, netting-set results, writers |
| `M_Formulas` | Public worksheet functions: `SACCR_SupervisoryDuration`, `SACCR_MaturityFactor`, `SACCR_OptionDelta`, `SACCR_LambdaCRR`, `SACCR_CDODelta`, `SACCR_IREffectiveNotional`, `SACCR_FactorAggregation`, `SACCR_Multiplier`, `SACCR_ReplacementCost`, `SACCR_NormCDF` |
| `M_Config` | Sheet names, column positions, parameter codes |
| `M_Util` | Type-safe conversions, keyed lookups, sheet helpers |

## 🔬 How the engine is verified

```mermaid
flowchart LR
    S["CRR / CRE52 text"] --> V["VBA engine"]
    S --> PY["Independent Python<br/>implementation"]
    V -- "LibreOffice headless run" --> CMP{"cell-by-cell<br/>comparison 1e-9"}
    PY --> CMP
    PUB["Published & hand-calculated<br/>reference values"] --> CAT["TestCatalogue<br/>28 tests"]
    V --> CAT
```

1. **Twin implementation** — Results, HedgingSets, Buckets and TradeCalc are compared cell by cell: **0 mismatches** on the base data and on a parameter-change scenario.
2. **Reference catalogue** — 28 tests against published, hand-calculated or derived values ([Test Catalogue](Test-Catalogue)).
3. **Static VBA scans** — reserved identifiers, duplicate declarations, bracketed multi-argument `Sub` calls, single-line `If … ReDim` (constructs some interpreters accept but Excel rejects).


---

<table width="100%"><tr><td align="left"><a href="Basel-vs-CRR">◀ Basel vs CRR</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="Worked-Examples">Worked Examples ▶</a></td></tr></table>
