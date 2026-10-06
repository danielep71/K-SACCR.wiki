# 🧪 Test Catalogue

![catalogue: 28 / 28 pass](https://img.shields.io/badge/catalogue-28%20%2F%2028%20pass-2ea44f?style=for-the-badge) ![unit tests: 22 / 22 pass](https://img.shields.io/badge/unit%20tests-22%20%2F%2022%20pass-2ea44f?style=for-the-badge) ![twin check: 0 mismatches](https://img.shields.io/badge/twin%20check-0%20mismatches-2ea44f?style=for-the-badge)

> [!NOTE]
> Basel and EU expectations are kept **separate even where they coincide** (Example 5 is tested under both). Each test reads one output cell by netting-set / trade ID and column header, so tests survive layout changes.

## 🏷️ Source status

| Badge | Meaning | Typical tolerance |
|:-:|---|---|
| ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | Published Basel figure (CRE99 / BCBS 279), rounded | ±0.5 on thousands |
| ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | Derived directly from the legal text, reproducible by hand | 1e-9 |
| ![derived](https://img.shields.io/badge/derived-1b7c83?style=flat-square) | Expected value from the independent Python implementation of the same rules | relative 1e-9 |
| ![engineering](https://img.shields.io/badge/engineering-e3a008?style=flat-square) | Scenario after a non-authoritative source (rejected Q&A) | relative 1e-9 |

## 📋 Tests

| ID | Area | Description | Regime | Source | Reference · metric | Expected | Engine | Result |
|---|---|---|:-:|:-:|---|--:|--:|:-:|
| `T01` | Core - IR | Example 1: adjusted notional, 10y swap | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `EX1-T1` · Adjusted notional d | 78,694.00 | 78,693.87 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T02` | Core - IR | Example 1: supervisory delta, swaption | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `EX1-T3` · Supervisory delta | -0.2700 | -0.2694 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T03` | Core - IR | Example 1: IR add-on | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX1` · AddOn IR | 347.00 | 346.76 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T04` | Core - IR | Example 1: EAD | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX1` · EAD | 569.00 | 569.47 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T05` | Core - credit | Example 2: multiplier | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX2` · Multiplier | 0.9650 | 0.9652 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T06` | Core - credit | Example 2: EAD | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX2` · EAD | 381.00 | 381.24 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T07` | Core - commodity | Example 3: EAD | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX3` · EAD | 5,406.00 | 5,404.62 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T08` | Core - aggregation | Example 4: RC | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX4` · RC | 40.00 | 40.00 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T09` | Core - aggregation | Example 4: aggregate add-on (no diversification across classes) | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX4` · AddOn aggregate | 629.00 | 628.89 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T10` | Core - aggregation | Example 4: EAD | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX4` · EAD | 936.00 | 936.45 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T11` | Core - margined | Example 5: MPOR, weekly remargining | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX5` · MPOR (BD) | 14.00 | 14.00 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T12` | Core - margined | Example 5: aggregate add-on | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX5` · AddOn aggregate | 1,401.00 | 1,400.96 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T13` | Core - margined | Example 5: multiplier | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX5` · Multiplier | 0.9580 | 0.9581 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T14` | Core - margined | Example 5: EAD | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![official](https://img.shields.io/badge/official-1f3864?style=flat-square) | `BCBS-EX5` · EAD | 1,879.00 | 1,879.21 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T15` | EU - cap | Example 5 under CRR: Art. 274(3) cap not binding, same EAD | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![derived](https://img.shields.io/badge/derived-1b7c83?style=flat-square) | `CRR-EX5` · EAD | 1,879.00 | 1,879.21 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T16` | EU - cap | Posted VM: Basel cap keeps VM in C -> margined EAD (~377) | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![engineering](https://img.shields.io/badge/engineering-e3a008?style=flat-square) | `BCBS-VMCAP` · EAD | 376,592,788.35 | 376,592,788.35 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T17` | EU - cap | Posted VM: CRR cap excludes VM from NICA -> cap binds (~41) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![engineering](https://img.shields.io/badge/engineering-e3a008?style=flat-square) | `CRR-VMCAP` · EAD | 40,774,849.35 | 40,774,849.35 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T18` | EU - cap | Posted VM: cap applied flag | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![engineering](https://img.shields.io/badge/engineering-e3a008?style=flat-square) | `CRR-VMCAP` · Cap applied | Y | Y | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T19` | EU - options | Swaption forward 1%: EAD (lambda = 0) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![derived](https://img.shields.io/badge/derived-1b7c83?style=flat-square) | `CRR-EX1-1PCT` · EAD | 760.49 | 760.49 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T20` | EU - options | Negative forward: RTS lambda = 0.10% - min(P, K) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `NIR-C` · Lambda | 0.0030 | 0.0030 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T21` | EU - options | Negative forward: supervisory delta with shift | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![derived](https://img.shields.io/badge/derived-1b7c83?style=flat-square) | `NIR-C` · Supervisory delta | -0.9942 | -0.9942 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T22` | Basel - options | Negative forward without lambda under BCBS is rejected | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `NIR-B` · Status | EXCLUDED | EXCLUDED | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T23` | EU - options | Negative commodity price: lambda = -(1 + 0.1) x min(P, K) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `NCO-1` · Lambda | 5.5000 | 5.5000 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T24` | EU - other risks | Other risks add-on = 8% x (\|6,000\| + \|5,000\|) | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `CRR-OTHER` · AddOn OT | 880.00 | 880.00 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T25` | EU - other risks | Other risks EAD = 1.4 x 880 | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `CRR-OTHER` · EAD | 1,232.00 | 1,232.00 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T26` | Basel - other risks | Other-risks trade in a BCBS netting set is rejected | ![BCBS](https://img.shields.io/badge/BCBS-1f3864?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `OT-X` · Status | EXCLUDED | EXCLUDED | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T27` | EU - mapping | Climatic variable mapped to its own commodity hedging set | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `CL-1` · Hedging set | CO|CLIMATIC|STD | CO|CLIMATIC|STD | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |
| `T28` | EU - mapping | Credit quality step 2 -> SF 0.42% | ![CRR](https://img.shields.io/badge/CRR-0969da?style=flat-square) | ![hand calc](https://img.shields.io/badge/hand%20calc-2ea44f?style=flat-square) | `B03` · SF (effective) | 0.0042 | 0.0042 | ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) |

## ▶️ Running the tests

1. Click **▶ Run SA-CCR**.
2. Open `TestCatalogue`: the summary line must read **28 passed, 0 failed of 28**.
3. Open `Tests`: 22 unit tests of the `SACCR_*` functions recalculate automatically.

## ➕ Adding a test

| Column | Fill with |
|---|---|
| Reference | Netting-set ID (`Results`) or trade ID (`TradeCalc`) |
| Metric | Exact column header, e.g. `EAD`, `AddOn OT`, `Supervisory delta`, `Lambda`, `Status` |
| Expected | Published / hand value — never a value copied from the engine for an *official* test |
| Tolerance type | `abs`, `rel` or `text` |

## 🧭 Coverage roadmap

- [x] CRE99 portfolios 1–5
- [x] Art. 274(3) cap with posted VM (CRR vs Basel)
- [x] λ-shift for IR and commodity options; BCBS rejection without λ
- [x] Other risks; climatic hedging set; credit quality steps
- [ ] CRE99 margin-agreement / RC examples (segregated vs non-segregated IM)
- [ ] One-way CSA
- [ ] Several margin agreements in one netting set
- [ ] One margin agreement over several netting sets
- [ ] Unrated credit reference mapping (Art. 280c)


---

<table width="100%"><tr><td align="left"><a href="Worked-Examples">◀ Worked Examples</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="Open-Items-and-Limitations">Open Items & Limitations ▶</a></td></tr></table>
