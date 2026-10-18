# 📚 Regulatory Sources

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Sources](https://img.shields.io/badge/Sources-CRR_%C2%B7_CRR--RTS_%C2%B7_CRE52_%C2%B7_CRE54_%C2%B7_CRE99-1f3a5f?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#source-register)
[![Hashes](https://img.shields.io/badge/Copies-SHA--256_registered-2ea44f?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/sources/README.md)
[![Evidence](https://img.shields.io/badge/Evidence-Published_%C2%B7_Illustrative-0969da?style=flat-square)](Validation-Approach)

</p>

> 📌 **Guide, not policy.** The [source register](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#source-register) and [docs/methodology/sources/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/sources/README.md) govern; where this page differs, the repository wins.

K-SACCR cites its rules from a fixed set of regulatory texts, each in a
recorded version, and keeps a copy of each checked version in the repository,
with its SHA-256 hash. This page lists those texts, what each is relied on for,
when it was checked, and what has deliberately not been checked.

**Release baseline: `v1.0.1`; source-register update: 2026-10-18.**
The tagged release contains six stored source files. The current `main`
collection contains eight, following the addition of the `CRR-CCP` extract
and the BCBS 279 PDF. Later documentary additions and clearing-coverage
analysis do not change the implementation or evidence of the tagged release.

A source register records what the methodology was checked against. It is not
a legal opinion, and citing a text does not validate the numbers the engine
produces from it; that is the job of the [test cases](Worked-Examples).

### ⚖️ Legal status and scope

- **CRR and delegated regulations:** binding EU legislation. The authentic
  acts are those published in the Official Journal; consolidated EUR-Lex
  texts are reference tools with no legal effect of their own.
- **Basel Framework and BCBS publications:** international prudential standards
  and supporting material, implemented through the relevant jurisdiction's
  rules; they do not override the EU CRR.
- **EBA Single Rulebook Q&As:** non-binding interpretations that support
  consistent application; they do not amend or replace the legislation.

The register below covers the sources formally recorded for the implementation
and its documented methodology/clearing analysis. It is not an exhaustive
bibliography of every SA-CCR-related rule or Q&A. Contextual references used
elsewhere in the wiki are identified separately below.

---

## 📚 Source register

Code, the traceability table and the test cases cite sources by these IDs.
Reference values may only be taken from a source in this register; a new source
gets a row before it is cited, and a later version of a text is a new row, not
an edit.

| ID | Source | Relied on for | Version / date | Checked |
| --- | --- | --- | --- | --- |
| `CRR` | Regulation (EU) No 575/2013, Part Three, Title II, Chapter 6, Section 3 (Articles 274–280f), as amended by Regulation (EU) 2019/876 and Regulation (EU) 2024/1623 ([official text](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:02013R0575-20260626)) | SA-CCR exposure value, replacement cost, PFE, add-ons | Consolidated text of 26.06.2026 (version 021.001), EUR-Lex | Articles 274(2)–(7), 275, 277, 277a, 278(3), 279a–279c, 280–280f and 285(2)–(5) on 2026-10-09; Article 278(1)–(2) on 2026-10-10 in the EUR-Lex PDF |
| `CRR-RTS` | Commission Delegated Regulation (EU) 2021/931, as amended by Delegated Regulation (EU) 2025/855 ([official text](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:02021R0931-20250525)) | Supervisory delta and lambda shift of interest-rate and commodity options | Consolidated text of 25.05.2025 (version 001.001), EUR-Lex | Article 5 on 2026-10-09. Articles 1–4 and 6 **not checked** (see below) |
| `EBA-QA-2023_6962` | EBA Single Rulebook Q&A 2023_6962 ([official text](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2023_6962)) | Collateral C in the cap on the exposure value of a margined netting set (CRR Art. 274(3)): NICA | Final, published 15/03/2024 | Answer checked 2026-10-10 |
| `BCBS` | Basel Framework, chapter CRE52, *Standardised approach to counterparty credit risk* ([official text](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/52/inforce/2023-01-01/published/2020-06-05)) | Basel SA-CCR | Effective 1 January 2023, last updated 5 June 2020 | Paragraph locators and the CRE52.72 table on 2026-10-09 |
| `CRE54` | Basel Framework, chapter CRE54, *Capital requirements for bank exposures to central counterparties* ([official text](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/54/inforce/2023-01-01/published/2020-03-27)) | Client-clearing MPOR and the wider clearing-coverage analysis. The workbook uses at least 5 days for a clearing member facing its client and a conservative 10-day floor for a BCBS client; see the interpretation below | Effective 1 January 2023, published 27 March 2020 | CRE54.8, CRE54.12 and CRE54.14 on 2026-10-16; CRE54.15–.17 on 2026-10-18; CRE54.1–.42 read for clearing coverage on 2026-10-18 |
| `CRR-CCP` | Regulation (EU) No 575/2013, Article 4(1)(88)–(91) and Part Three, Title II, Chapter 6, Section 9 (Articles 300–311) ([official text](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:02013R0575-20260626)) | Exposures to central counterparties, for the clearing coverage; nothing is calculated from it yet | Consolidated text of 26.06.2026 (version 021.001) | Articles 4(1)(88)–(91) and 300–311 on 2026-10-18 |
| `BCBS-279` | BCBS, *The standardised approach for measuring counterparty credit risk exposures* (2014) ([official text](https://www.bis.org/publ/bcbs279.htm)) | Background; Annex 4a worked examples (printed pages 22–30) | March 2014, revised April 2014 | Example 4 on 2026-10-09; stored copy registered 2026-10-18 |
| `CRE99` | Basel Framework, chapter CRE99, *Application guidance*: the SA-CCR worked examples ([official text](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/99/inforce/2023-01-01/published/2020-03-27)) | Published values of the `cre99-example-*` cases, in USD thousands; intermediate results unrounded, displayed results and final EAD rounded (CRE99.20); 250 business days a year (CRE99.28) | Effective 1 January 2023, published 27 March 2020 | The values used by Examples 1–5 on 2026-10-09 |

`CRE54` was registered on 2026-10-16 for the client-clearing MPOR review.
On 2026-10-18, `CRR-CCP` was added for the clearing-coverage analysis and a
stored copy of the already registered `BCBS-279` source was added. A source's
registration date, a copy's retrieval date and a rule's checking date describe
different events.

<details>
<summary>What each source is used for, in practice</summary>

<br>

| ID | Typical citation | Example |
| --- | --- | --- |
| `CRR` | `CRR.<article>[.<paragraph>]` | `CRR.275.1` for the unmargined RC; `CRR.280a` for the interest-rate add-on |
| `CRR-RTS` | `CRR-RTS.<article>` | `CRR-RTS.5` for the lambda shift (T20, T23) |
| `BCBS` | `CRE52.<paragraph>` | `CRE52.18` for the margined RC; `CRE52.57` for the interest-rate add-on |
| `CRE54` | `CRE54.<paragraph>` | `CRE54.12` for the clearing member's 5-day MPOR floor; `CRE54.15` for client protection and portability conditions |
| `CRR-CCP` | Source ID plus article and paragraph | `CRR-CCP`, Art. 304(3)(d), for the retained-VM scenario in the clearing coverage; not a current CCP calculation |
| `CRE99` | Example and paragraph | Example 5, CRE99.83 for the MPOR of 14 days (T11) |
| `EBA-QA-2023_6962` | The Q&A ID | The cap on exposure value, using NICA in the unmargined calculation, in `illustrative-posted-vm-cap.crr` (T17, T18) |
| `BCBS-279` | Annex 4a page | Example 4, page 29, alongside CRE99.77–.79 (T08–T10) |

</details>

---

## 🔎 The sources one by one

### 🇪🇺 CRR, consolidated text of 26.06.2026

The consolidated reference text of the CRR. It is a documentation tool with no
legal effect, as its first page states: the authentic legal acts are those
published in the Official Journal. K-SACCR's `CRR` regime follows it; where a
rule is the same as Basel, the code carries both identifiers. K-SACCR
implements SA-CCR under Articles 274–280f for the instruments and netting-set
structures in its documented support matrix, and relies on the definitions
(Article 272) and the margin period of risk (Article 285(2)–(5)). Article 273a
(conditions for the simplified methods), Article 281 (simplified SA-CCR) and
Article 282 (original exposure method) are in the extract as context only;
K-SACCR does not implement them. The copy in the repository is an
extract of the official consolidated PDF: page 1, pages 379–417 (Articles
271–282 and the start of 283) and pages 421–423 (Article 285 and the start of
286), cut without changing the pages.

### 🇪🇺 CRR-CCP, definitions and exposures to central counterparties

This entry uses the same consolidated CRR version as `CRR`, with a separate
extract: page 1, page 22 (including Article 4(1)(88)–(91)) and pages 441–449
(Articles 300–311). It was added on 2026-10-18 for
[CLEARING_COVERAGE.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/CLEARING_COVERAGE.md).

The coverage analysis distinguishes clearing members, clients, CCP-facing
netting sets and multi-level arrangements; QCCP status; trade exposures;
collateral protection; retained variation margin; and default-fund
contributions. This is documentary coverage and specification for subsequent
work. The source's inclusion does not mean that CCP trade exposures,
risk weights or default-fund capital are calculated in v1.0.1.

### 🇪🇺 CRR-RTS, Delegated Regulation (EU) 2021/931

The Commission delegated regulation adopting regulatory technical standards
under the CRR, based on EBA draft standards. As amended by Delegated Regulation
(EU) 2025/855, its Article 5
gives the supervisory delta of interest-rate and commodity options with a
lambda shift, so that negative rates and prices can be handled:
λ = max(0.10% − min(P, K), 0) for interest rate and
λ = max(−(1 + 0.1) × min(P, K), 0) for commodity, with option volatilities of
50% (interest rate), 70% (commodities other than electricity) and 150%
(electricity). P is the underlying spot or forward price, K the strike; rates
are expressed consistently as decimals. See
[Potential Future Exposure](Potential-Future-Exposure).

### 🇪🇺 EBA Q&A 2023_6962

A final EBA answer on CRR Article 274(3): when the exposure of a margined
netting set is capped at that of the same netting set without a margin
agreement, the replacement cost of the cap follows Article 275(1), and NICA in
that formula "does not include the variation margin posted or received". The
repository holds a Markdown transcription of the question, background and
final answer, with altered layout,
[EBA_QA_2023_6962.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/sources/EBA_QA_2023_6962.md).
The final answer is the EBA interpretation; the submitter's question and
background are not EBA conclusions. An EBA Q&A is non-binding and does not
replace the CRR. The earlier EBA question
2022_6354, rejected in 2022 without an answer, is not a source: the prototype's
posted-VM scenario came from it, and its expected values are only illustrative.
See [Replacement Cost and Collateral](Replacement-Cost-and-Collateral).

### 🌐 Basel CRE52

The Basel standard for SA-CCR, with its FAQs. The `BCBS` regime follows it.
Paragraph numbers were checked for EAD and alpha (.1), the cap (.2), RC (.10,
.18), PFE (.20), the multiplier (.22–.23), the aggregate add-on (.25),
supervisory duration (.34), adjusted notional (.35, .36), delta (.39, .40,
.41), basis and volatility (.46, .47, .73), maturity factor (.48–.49, .52–.53),
MPOR (.50, .51), interest rate (.56, .57), FX (.58, .59), credit (.60, .61,
.64), equity (.65, .66, .68), commodity (.69, .70) and the parameters (.72).

### 🌐 Basel CRE54

The Basel chapter on exposures to central counterparties. The engine uses it
for client-clearing MPOR floors. The methodology also relies on its wider
provisions for the clearing-coverage inventory: the register records
CRE54.1–.42 as read on 2026-10-18. This additional analysis is not an
implementation of all those rules.

CRE54.12 permits a clearing member to use an MPOR of **at least five days**
for its exposure to its client. For a bank as client, CRE54.14 extends the
CCP treatment to qualifying client exposures subject to CRE54.15. Its two
conditions concern:

1. **Protection of client transactions and collateral** against losses from
   the clearing member's default, its other clients' default and their joint
   default, including the required legal review and enforceability of the
   arrangements.
2. **Continuity/portability:** the arrangements make it highly likely that
   the offsetting transactions continue through the CCP following the
   clearing member's default, with client positions and collateral transferred
   as prescribed. A mere absence of a contractual prohibition on porting is
   insufficient.

CRE54.16 provides a 4% risk weight where only joint-default protection is
missing and the other conditions are met. CRE54.17 requires bilateral
capitalisation where the qualifying client treatment is unavailable. The
10-day minimum in CRE54.8(2) is stated for OTC trade exposures to CCPs.

**K-SACCR's BCBS client floor is a conservative interpretation.** CRE54.2
requires both parties to capitalise the clearing-member–client leg of an
exchange-traded derivative under a bilateral agreement as an OTC derivative;
its footnote also refers to CRE54.12. The latter expressly grants five days
to the clearing member, while CRE54.14–.17 address the client's treatment.
K-SACCR retains ten days for the client and five for the clearing member;
it does not present the ten-day choice as an unqualified rule for every
cleared product. The rationale and accepted decisions are in the
[clearing coverage](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/CLEARING_COVERAGE.md#decisions).

K-SACCR does not determine whether the client eligibility conditions are met
or calculate the associated risk weights. The user must establish the
arrangement. See [Margining and MPOR](Margining-and-MPOR),
[#358](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/358) and
[#359](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/359).

### 🌐 CRE99 and BCBS 279

CRE99 prints the five SA-CCR worked examples first published in Annex 4a of
BCBS 279 (2014). Their printed figures are the only `published` reference
values of v1.0.1 (T01–T14). Every published value is cited from CRE99. BCBS 279
is registered for background and for Example 4; its 37-page PDF (March 2014,
revised April 2014), from the
[BIS publication page](https://www.bis.org/publ/bcbs279.htm), is kept with the
other copies. It was supplied by the owner; the source README records that
a fresh BIS download for byte comparison was unavailable when it was added.
See [Worked Examples](Worked-Examples).

---

## 🔐 Copies and hashes

The repository keeps a copy of every checked version in
[docs/methodology/sources/](https://github.com/danielep71/VBA-SACCR-Toolkit/tree/main/docs/methodology/sources),
so a citation can be checked without searching for the right version. These are
documentation copies: the authentic EU texts are those in the Official Journal
of the European Union, and the authoritative Basel text is the one on bis.org.
The copies are not covered by the repository's licence; each stays under its
publisher's terms. The [BIS terms and conditions](https://www.bis.org/terms_conditions.htm)
allow BIS material to be downloaded and redistributed for non-commercial
purposes.

| File | Source ID | Version | Retrieved | SHA-256 |
| --- | --- | --- | --- | --- |
| `CRR_575-2013_consolidated_2026-06-26_extract.pdf` | `CRR` | 26.06.2026, version 021.001 | 2026-10-10 | `11471b9b93be3e2c7b485bfac84d220dfdb65fdc0f8ebb363446c5bc91dae78d` |
| `CRR-RTS_2021-931_consolidated_2025-05-25.pdf` | `CRR-RTS` | 25.05.2025, version 001.001 | 2026-10-10 | `f6a06f62b15f2bc261535cc6b269130955a2d0564b93b78e50eb81e674462f99` |
| `BCBS_CRE52_effective_2023-01-01.pdf` | `BCBS` | Effective 1 January 2023, last updated 5 June 2020 | 2026-10-10 | `6ce15b86f1c67692e16806ae76df6bd97c8f19820a72c7ceb7ddac78b509c111` |
| `BCBS_CRE99_effective_2023-01-01.pdf` | `CRE99` | Effective 1 January 2023, published 27 March 2020 | 2026-10-10 | `f0d86acfe451699d7c3d783822e2372b180798b3e4fdd7b4018524ba8a937855` |
| `BCBS_CRE54_effective_2023-01-01.pdf` | `CRE54` | Effective 1 January 2023, published 27 March 2020 | 2026-10-16 | `44d8c361e8d5d827d8ebcde630024f3b6ed0de6efdda09cb5f43e010e85895d4` |
| `CRR_575-2013_consolidated_2026-06-26_extract_CCP.pdf` | `CRR-CCP` | 26.06.2026, version 021.001 | 2026-10-18 | `73acdbba784b73e9a6c47f48008523340a5818124f3b7b6f1416de784191e047` |
| `BCBS_279_revised_2014-04.pdf` | `BCBS-279` | March 2014, revised April 2014 | 2026-10-18 | `5f17fea239b28bc4cf152b11d3c44284b8f2dcc5e6c034a9e2f38dad1ede0b0f` |
| `EBA_QA_2023_6962.md` | `EBA-QA-2023_6962` | Final, published 15/03/2024 | 2026-10-10 | `9eea2133a5ae404a80ef8c234b764d5c64db94b22059c0810fa618babfc37abb` |

Both CRR extracts were cut from the full consolidated PDF, whose own SHA-256 is
`6796302ed4213bcba4d4b9b17dc48aefcaf7ef586b875c30c8c71a7689288ecf` (895 pages).
The addresses each file was retrieved from are in the
[sources README](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/sources/README.md).

### ✅ Verifying a copy

Run this from the repository root (it works on Windows too) and compare the
output with the table:

```sh
python -c "import glob,hashlib;[print(hashlib.sha256(open(f,'rb').read()).hexdigest(),f) for f in sorted(glob.glob('docs/methodology/sources/*')) if not f.endswith('README.md')]"
```

**Verification on 2026-10-18:** all eight source files in the current `main`
collection were retrieved and their SHA-256 hashes recomputed; all eight
match the table above. The six source files in the `v1.0.1` tag have the same
Git blob identities as their corresponding files in that current collection.
The two additional stored files are the CCP extract and BCBS 279 PDF.

A matching hash verifies that the stored bytes match the registered copy;
it does not by itself establish regulatory interpretation, numerical
correctness or that a newer official version has not been published.

### 📏 Rules for the copies

- **Never edit or reformat a copy**, including `EBA_QA_2023_6962.md`: a changed
  byte breaks its registered hash.
- **Never replace a file.** A newer version is added next to the old one, with
  its own row in the table and in the register.
- **A fresh Basel chapter PDF may have a different hash.** Generated PDFs
  can contain download-time metadata. The registered hash identifies the
  archived file; compare the chapter version and substantive text when
  checking a fresh official download.

---

## 🏷️ Evidence labels

Every expected value in `tests/expected/` carries exactly one reference class
([TEST_CASES.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/TEST_CASES.md#reference-classes)).
Only the first two qualify as numerical-validation references under the
project's policy. Regression, boundary and rejection tests are evidence too,
that the software behaves as specified, but not that a figure is correct.

| Class | Meaning | In v1.0.1 |
| --- | --- | --- |
| **published** | Printed in a registered source, with an exact locator, compared within half a unit of the last printed digit | The 14 CRE99 values T01–T14, all Basel |
| **independent** | Computed outside K-SACCR's code from the cited rules, by a separate method, and reviewed by someone other than the author of the code under test | None: the project has one maintainer, who also wrote the code. Planned with a second source in [#100](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/100) |
| **illustrative** | Shows a format or a behaviour; not a validated SA-CCR figure | Every other value: T15–T28 and the uncatalogued cases, including every CRR value |

An illustrative value can come from an unreviewed hand calculation, from a
Python implementation that is not in the repository, or from the engine's own
contract (such as a status). It stays illustrative until an independent
derivation is committed and reviewed. A source check, such as the 18% factor
for climatic conditions checked against CRR Art. 280e(5), is not a numerical
validation either.

Checking the law and validating numbers are different things. The CRR
provisions K-SACCR applies have been checked against the registered sources;
CRR-specific numerical validation remains incomplete under the project's
evidence policy, because no `published` or `independent` CRR value exists yet.
The published CRE99 tests substantiate the Basel cases and the calculation
paths they exercise; they do not establish a comprehensive validation of the
Basel framework either.

---

## ⚠️ What is not checked

| Item | Status | Consequence |
| --- | --- | --- |
| `CRR-RTS` Articles 1–4 (primary risk driver and risk-category mapping) and 6 (long or short position) | Not checked | The engine does not apply them: the user maps each leg of a transaction to its risk category and direction ([#38](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/38)) |
| Collateral eligibility and haircuts (CRR Art. 276 and the CRR collateral rules, such as Art. 223; the Basel credit risk mitigation framework) | Cited, not checked: the Basel_vs_CRR sheet marks this row `CITED` | Collateral is an input after haircuts; eligibility is the user's |
| CRE52 provisions beyond the original locator list | Check the traceability table and clearing coverage for their individual status | The clearing analysis also cites settlement/reset provisions, including CRE52.31–.32 and .37(5). A rule ID `CRE52` without a paragraph indicates an unresolved locator, not that all other paragraphs are unchecked |
| BCBS 279 | Registered and copied; only Example 4 is checked | Every published value is cited from CRE99 |
| Fresh bis.org chapter-PDF downloads | May differ byte for byte because of generated metadata | Compare versions and substantive text; use the registered hash to verify the archived file |

---

## 🧭 Contextual references and remaining source coverage

The following references explain the wider framework. They are **not additional
implemented methods**, and are not new source IDs in the formal register.
The full [official CRR consolidated text](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:02013R0575-20260626)
contains provisions outside the stored SA-CCR and CCP extracts.

| Context | Reference | Boundary |
| --- | --- | --- |
| Eligibility for simplified methods | CRR Art. 273a–273b; methods in Art. 281–282 | Context only; simplified SA-CCR and OEM are not implemented in v1.0.1 |
| Legal recognition of netting | CRR Art. 295–298; Basel CRE52.7–.8 and definitions in CRE50 | The user establishes legal recognition. The stored CRR extracts do not cover Art. 295–298; CRE50 is not yet a registered archived source |
| Collateral recognition | CRR Art. 276 and applicable credit risk mitigation provisions; Basel credit risk mitigation framework, including CRE22 | Eligibility and haircut derivation are not implemented; the workbook takes collateral after haircuts. CRE22 is not yet a registered archived source |
| Leverage-ratio derivative exposure | CRR Art. 429c | A separate calculation context, not implemented; the article is outside the stored extracts |
| Output-floor transition | CRR Art. 92 and 465(4) | Context only, not implemented; these articles are outside the stored extracts |

References discussed in the overview are not evidence that the corresponding
calculation is supported. A future implementation must record its source,
exact version, relied-on provisions and checking status in the repository's
register before using it. This page records a fixed reference collection;
maintaining it also requires checking for amendments, updated Q&As and
changes to the Basel FAQs rather than relying on a retrieval date alone.

---

## 🔗 Related

- [SA-CCR Overview](SA-CCR-Overview) · [Regulatory Basis](Regulatory-Basis) · [Basel vs CRR](Basel-vs-CRR)
- [Worked Examples](Worked-Examples) · [Validation Approach](Validation-Approach) · [Test Catalogue](Test-Catalogue)
- Repository: [clearing coverage](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/CLEARING_COVERAGE.md) · [source register](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#source-register) · [sources README](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/sources/README.md) · [traceability](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#traceability)
