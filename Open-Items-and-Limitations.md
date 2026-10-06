# 🚧 Open Items & Limitations

![open verifications: 5](https://img.shields.io/badge/open%20verifications-5-e3a008?style=flat-square) ![not implemented: 8](https://img.shields.io/badge/not%20implemented-8-6e7781?style=flat-square)

## 🔎 Verification backlog

| Priority | Item | Current treatment | To close |
|:-:|---|---|---|
| ![high](https://img.shields.io/badge/high-d73a49?style=flat-square) | **CRR Art. 280e supervisory factor for climatic conditions** | 18 % placeholder, flagged red on `Params` | Read the value as text in the EUR-Lex consolidated CRR |
| ![medium](https://img.shields.io/badge/medium-e3a008?style=flat-square) | Art. 280c rule for **unrated** reference names | user picks the CQS | Confirm wording; optionally automate |
| ![medium](https://img.shields.io/badge/medium-e3a008?style=flat-square) | Art. 277a wording for the **other-risks hedging set** | one hedging set per primary risk driver | Confirm wording |
| ![low](https://img.shields.io/badge/low-6e7781?style=flat-square) | Art. 280a text | assumed identical to CRE52.57 | Re-read |
| ![low](https://img.shields.io/badge/low-6e7781?style=flat-square) | Basel posted-VM wording (CRE52.2) and inflation FAQ | from the review note | Re-read in CRE52 FAQs |

> [!CAUTION]
> Until the climatic-conditions factor is confirmed, results of netting sets with `CLIMATIC` trades are **indicative only**. Only the mapping (own hedging set) is tested.

## ⛔ Not implemented

| | Area | Reference |
|:-:|---|---|
| ✖️ | Simplified SA-CCR and Original Exposure Method | CRR Art. 273a, 281, 282 |
| ✖️ | Collateral haircuts and eligibility | CRR Art. 276, 223 — enter collateral after haircuts |
| ✖️ | Several margin agreements in one netting set | CRR Art. 274(4) · CRE52.74 |
| ✖️ | One margin agreement over several netting sets | CRR Art. 275(3), 278 |
| ✖️ | Automatic risk-driver identification | Del. Reg. (EU) 2021/931 |
| ✖️ | Zero EAD for sold options, cap at unpaid premia | CRR Art. 274(5), 274(7) |
| ✖️ | Decomposition of option combinations | CRR Art. 274(6) |
| ✖️ | SFTs, CVA, RWA | out of scope |

## 📐 Engine conventions to keep in mind

| | Convention |
|:-:|---|
| 📅 | Year fractions = calendar days / 365; MPOR and floors in business days / 250. The CRR refers to the relevant business-day convention. |
| 💶 | All amounts converted to the reporting currency with the FX table on `Params`. |
| 🛡️ | VM and NICA are netting-set totals; + held / − posted. |
| 🧾 | Excluded trades never stop a run — check `Checks` after each calculation. |

## 🗺️ Roadmap

- [ ] Confirm Art. 280e climatic factor and remove the placeholder flag
- [ ] CRE99 margin-agreement test series
- [ ] Multiple margin agreements / shared margin agreement
- [ ] Simplified SA-CCR and OEM with Art. 273a eligibility test
- [ ] Collateral haircut module (CRR Art. 223)


---

<table width="100%"><tr><td align="left"><a href="Test-Catalogue">◀ Test Catalogue</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"></td></tr></table>
