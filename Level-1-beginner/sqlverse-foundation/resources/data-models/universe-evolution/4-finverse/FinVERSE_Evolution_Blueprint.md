
# 🗄️🤖 SQL & GenAI Course

**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# FinVERSE Evolution Blueprint

*SQLVERSE-ARCH-EVOL-FV-001 · Version 1.0 · Frozen. Companion updates are listed in section 14. Merge order (D3) stays provisional by design.*

| Field | Value |
| --- | --- |
| **Domain** | FinVERSE (`4-finverse`) |
| **Audience** | Maintainers and Level 2 authors |
| **Location** | `sqlverse-foundation/resources/data-models/universe-evolution/4-finverse/FinVERSE_Evolution_Blueprint.md` |
| **Governing standard** | `SQLVERSE-ARCH-FW-001` |

## 1. Purpose and scope

This blueprint fixes the business direction of FinVERSE across Levels 1, 2 and 3: the identity of each level, the growth mechanism behind each stream, the order of work, and the home of every known weakness.

**It locks:** level identities, growth mechanisms, dependency order, weakness governance, and decisions FV-01 to FV-22.

**It leaves open:** table names, column definitions, key layouts, payment-split mechanics and partnership interface contracts. Each is settled by its governing case study, its ADR and the Foundation specification.

## 2. Philosophy

- The schemas of the four universes are imperfect by design. Their limitations are the evidence from which learners build judgement.
- Level 1 data is never silently repaired. A data defect is corrected only by a numbered patch (v1.0.x) that changes values only: no table, column, key or constraint. The original build is preserved beside it. The flagship baseline databases are never modified. The patch and the resolutions are built only in the evolution folder.
- Folder 3 diagnoses and resolves gaps. Approved decisions are logged in the Architectural Decision Ledger and handed off to `sqlverse-foundation`.
- The Foundation assembles approved handoffs into the Level 1 resolved dataset, stored in `level1-resolved-datasets/`. Module 4 consumes it, and Level 2 inherits it. Only Folder 3 outcomes enter it. Folder 04 contributes requirements to Level 2, never data.

> **Core invariant.** Level 2 never inherits an unaddressed weakness of Level 1. Every known limitation is resolved by a Folder 3 case study, governed by a Level 2 ADR, or logged as an accepted residual.

## 3. Progression at a glance

| Level | Identity | Growth mechanisms | Responsibility |
| --- | --- | --- | --- |
| **Level 1** | Understand the enterprise | Existing core | Explore the ten-table core, expose what its model cannot represent, and approve the repairs |
| **Level 2** | Integrate and build | Acquisition; organic phase 1 | Start from the approved Level 1 state, reconcile three acquired divisions under one identity bridge, launch the FinVERSE Debit card, record partner-issued Prepaid and Credit cards with their issuer, and make additive changes |
| **Level 3** | Innovate and extend | Organic phase 2; partnership | Build the FinVERSE Credit Card and wealth capabilities, and integrate partners without giving up customer ownership |

These Level identities describe how the business evolves. They are not the SQL curriculum: each Level's SQL skills are taught on the evolved universe.

## 4. Staged card evolution

The Level 1 dataset records Debit, Credit and Prepaid cards. It does not record who issued them.

1. **Narrative lock.** In the FinVERSE story, every Level 1 card is partner-issued. FinVERSE records and presents those relationships without acting as issuer.
2. **Issuer identity.** The Level 1 data has no issuer. Recording issuer identity, so partner-issued and FinVERSE-issued instruments stay distinguishable, is a Level 2 requirement (ADR-FV-L2-02).
3. **Change of role.** The roadmap introduces no new card categories. It moves FinVERSE from serving partner-issued cards to issuing its own Debit card and, in Level 3, its own Credit card. Prepaid cards stay partner-issued: the partner approves their limits, and FinVERSE records and presents them.

| Card | Level 1 | Level 2 | Level 3 |
| --- | --- | --- | --- |
| **Debit** | Partner-issued | FinVERSE-issued (organic) | Continues |
| **Prepaid** | Partner-issued | Partner-issued, limits approved by the partner | Unchanged |
| **Credit** | Partner-issued | Partner-issued | FinVERSE-issued (organic) |

 
## 5. End-to-end flow

```mermaid
flowchart TB
    subgraph L1["LEVEL 1: Understand"]
        B["Baseline v1.0<br/>flagship-universes, never modified"]
        CS["Folder 3 case studies<br/>06 payment composition<br/>07 high-risk rule<br/>08 loan participation and payer"]
        F4["Folder 04 story<br/>requirements only, no schema"]
        B --> CS
        CS -.->|"reading order only"| F4
    end
    LED["ADR Ledger<br/>approved decisions"]
    FND["sqlverse-foundation<br/>Folder 3 handoffs and Level 1 resolved datasets"]
    subgraph L2["LEVEL 2: Integrate and build"]
        INH["Starts from the approved Level 1 state"]
        A2["Acquisition: three divisions"]
        P2["Passport: people, links, source register"]
        O2["Organic phase 1: Debit card"]
        R2["Additive: loan type, card issuer"]
        INH --> A2
        A2 --> P2
        INH --> O2
        INH --> R2
    end
    subgraph L3["LEVEL 3: Innovate and extend"]
        O3["Organic phase 2: Credit Card, round-up investing, HNI portfolios"]
        PT3["Partnership: international transfer, fraud detection"]
    end
    CS --> LED
    LED --> FND
    F4 -->|"requirements, no data"| INH
    FND --> INH
    O2 --> O3
    A2 --> O3
    P2 --> PT3
```

**Five governing flow rules**

1. Case studies diagnose. The Foundation holds the approved result. Level 2 starts from it.
2. Folder 04 is read after the case studies. It is not an investigation stage, and it contributes requirements to Level 2, never data or schema.
3. The customer sees one FinVERSE brand. Origin and legacy keys (`MAM-…`, `LL/…`, `RS-…`) live in the source register.
4. Level 1 stays imperfect. The flagship baseline databases are never modified. Patches and resolutions are built in the evolution folder.
5. No forward spoilers. Student-facing files never reveal Level 2 or Level 3 designs.

## 6. Level 1: investigation and requirements

### 6.1 Folder 3: FinVERSE case studies

| Case | Gap class (FW-001 Section 4) | Classification (Architectural Gap Framework) | What the investigation finds | Approved handoff |
| --- | --- | --- | --- | --- |
| **06 The Liquidity Illusion** | `GRAIN_GAP` or `ATTRIBUTE_GAP` | Schema Satellite | `loan_payments` records one lumped amount, so cash collected cannot be told from recognised revenue | Payment composition (Contract A) |
| **07 The Risk-Ticket Ambiguity** | `REQUIREMENT_GAP` | Requirement Satellite | The data holds a risk score and a ticket status, but 'high risk' has no business criterion | Approved business rule, no DDL (Contract B) |
| **08 The Payer Identity Gap** | `RELATIONSHIP_GAP` | Core Case Study *(provisional)* | A loan can name one borrower, and a payment names no payer | Multi-party loan participation and payer attribution (Contract A) |


Case 08 decides who may be a party to a loan (customers only, or also people who are not customers); whether the payer must be a party to the loan; whether one payment can have several payers; and the table names and roles that follow. Its contract comes from the Charter amendment that authorises it. Payer attribution and payment composition stay independent concerns (FV-03).

The primary forensic gap and the decision type are set in each case's file 03 and ADR (FW-001 Sections 4 and 6).

### 6.2 Folder 04: business requirements

Folder 04 emits no DDL. It states the requirements Level 2 must satisfy. They are recorded in the Foundation as requirements, separate from the Folder 3 handoffs, and they never change the resolved Level 1 dataset.

| Folder 04 element | Requirement established | Handed to Level 2 |
| --- | --- | --- |
| **The Customer Passport** | Verified personhood across divisions without merging or overwriting source records; every identity decision kept with its rule, evidence and date | People and links model, and append-only decision history |
| **Three acquired companies** | Meridian, Lifeline and RoadSure join FinVERSE keeping legacy keys and product-specific rules | Product-line and key-integration requirements |
| **The source register** | Old name, new name and original keys kept side by side | Source-lineage convention |
| **Growth-mode boundaries** | Organic build, acquisition and partnership agreement are different things | Card roadmap and partnership boundary rules |
| **Loan and insurance bundles** | Loan product classification is needed | Basis for ADR-FV-L2-01 |

### 6.3 Known weaknesses register (FV-13)

| Known Level 1 weakness | Home | Treatment |
| --- | --- | --- |
| Lumped payment amount | Case 06 | Inherited repair |
| 'High risk' undefined | Case 07 | Inherited approved rule, no DDL |
| One borrower per loan, no payer on a payment | Case 08 | Inherited repair |
| A joint account holds one customer | ADR-FV-L2-03 | Its own account-participation requirement, separate from Case 08. Case 08's design is not assumed to apply. |
| No loan type | ADR-FV-L2-01 | Additive Level 2 change: Home, Vehicle, Personal |
| No card issuer | ADR-FV-L2-02 | Additive Level 2 change |
| Stored outstanding balance | Accepted residual | Documented; reconciliation rules are Level 2 or later work |
| Loan 10 is Pending but carries an approval date | Accepted residual | Kept as a data-hygiene example |
| Every transaction is type Payment; no CHECK constraints | ADR-FV-L2-04 | Level 2's first migration (v2.0). A schema change. |
| A name shared by a customer and an employee | Accepted residual | Deliberate; documented in the cast registry |

## 7. Level 2: integrate and build

**Starting point.** Level 2 starts from the Foundation's Level 1 resolved dataset and the approved rule from Case 07. The repairs from Cases 06 and 08 are inputs, not Level 2 work.

### Workstream A: acquisition and identity (inorganic growth)

| Pre-acquisition company | FinVERSE division | Product lines | What arrives |
| --- | --- | --- | --- |
| **Meridian** | FinVERSE Asset Management | Demat, Mutual Funds, Portfolio Management | Investment accounts and portfolio holdings |
| **Lifeline** | FinVERSE Individual Insurance | Term, Health, Accident | Individual policy records (`LL/…`) |
| **RoadSure** | FinVERSE Vehicle Insurance | Cars, Trucks, Two-wheelers | Vehicle policy records (`RS-…`) |

- Preserve source records, legacy keys and each division's own checks.
- Implement the Passport requirement (people and links) and the source register beside the existing customer structure.
- Keep Passport issuance and its evidence distinct from KYC status and product checks. Acquired records remain source records until FinVERSE verifies the person, and a Passport is issued only after verification (FV-12).
- The company and division names are working names. This document follows the cast registry if they change.

### Workstream B: organic cards, phase 1

  - FinVERSE designs and issues its own Debit card.
  - Prepaid cards stay partner-issued, with limits approved by the partner. FinVERSE records and presents them.
  - Credit cards stay partner-issued in Level 2.
  - Issuer identity is recorded so every card shows who issued it, without altering card history (ADR-FV-L2-02).

### Workstream C: additive changes

  - **Loan type:** Home, Vehicle, Personal (ADR-FV-L2-01). The need comes from the Folder 04 loan and insurance bundles.
  - **Card issuer:** shared with Workstream B (ADR-FV-L2-02).
  - **Joint-account participation:** ADR-FV-L2-03, separate from Case 08.
  - **Constraints and sample variety:** ADR-FV-L2-04, Level 2's first migration (v2.0). No new tables or columns. CHECK constraints only where values can be enumerated from the baseline. Sample variety only if Module 4 needs it. Accepted residuals are untouched. The logical checksum of the schema before and after goes in the Evolution Record.

### Workstream D: inherited rule

- The approved high-risk criterion from Case 07 applies in Level 2 reporting. It needs no DDL.

| Evolution | Origin | Level 2 outcome |
| --- | --- | --- |
| Asset Management, Individual Insurance, Vehicle Insurance | Acquisition | Three integrated divisions |
| Customer Passport and source register | Folder 04 requirement | Identity bridge across divisions |
| FinVERSE Debit card | Organic | FinVERSE-owned product; Prepaid and Credit stay partner-issued |
| Loan type, card issuer, joint-account participation, constraints | Level 2 ADRs | Additive changes and the first Level 2 migration |
| Payment composition, loan participation and payer attribution, high-risk rule | Cases 06, 08, 07 | Inherited, not rebuilt |

## 8. Level 3: innovate and extend

### Stream 1: organic innovation, phase 2

- **FinVERSE Credit Card.** FinVERSE issues its own credit card, with its own credit decision, limits and billing, alongside partner-issued credit cards. The issuer distinction is preserved.
- **Round-up investing.** Investment orders built on the Level 2 asset-management structures.
- **Customised HNI portfolios.** The Portfolio Management that Meridian brings in Level 2 is extended into real estate, commodities and private equity. Detailed models are designed when the Level 3 requirements are written.

### Stream 2: international money transfer (partnership)

- A cross-border service operated with an external partner under a data-sharing agreement.
- Customer masters stay separate. Only consented transfer orders, quotes and compliance information cross.

### Stream 3: shared fraud detection (partnership)

- Level 1 already carries in-house fraud flags and a fraud analyst role. Level 3 adds partner risk signals to them.
- Final customer and account decisions stay inside FinVERSE.

**Partnership note.** Level 3 will likely need a reusable partnership interface. Its design is the natural subject of a Level 3 case study. Partner customers stay separate (FV-15).

## 9. Growth modes at a glance

|  | Organic | Acquisition | Partnership |
| --- | --- | --- | --- |
| **Level 1** | None | None | None |
| **Level 2** | Debit card | Three divisions | None |
| **Level 3** | Credit Card, round-up investing, HNI portfolios | None | International transfer, fraud detection |

## 10. Schema evolution register

Names below denote capabilities. Physical table and column names are fixed only in `sqlverse-foundation` after the governing case study and ADR complete.

| Capability | Level | Origin | Purpose |
| --- | --- | --- | --- |
| Payment composition | Level 1 approval, inherited by Level 2 | Case 06 | Separate cash collected from recognised revenue |
| Approved high-risk rule | Level 1 approval, inherited by Level 2 | Case 07 | Standard risk reporting without schema change |
| Multi-party loan participation and payer attribution | Level 1 approval, inherited by Level 2 | Case 08 | Identify every party to a loan and who paid |
| Loan type | Level 2 | ADR-FV-L2-01 | Loan-category analysis and bundles |
| Card issuer distinction and FinVERSE Debit card | Level 2 | Organic, ADR-FV-L2-02 | Partner-issued and FinVERSE-issued cards side by side |
| Customer Passport and source register | Level 2 | Folder 04 | Unify verified personhood across divisions |
| Passport issuance and verification evidence | Level 2 | Folder 04 | Audit trail of identity decisions |
| Investment accounts and portfolio holdings | Level 2 | Acquisition (Meridian) | Demat, Mutual Funds, Portfolio Management |
| Individual and vehicle insurance policy records | Level 2 | Acquisition (Lifeline, RoadSure) | Term, Health, Accident; Cars, Trucks, Two-wheelers |
| Joint-account participation | Level 2 | ADR-FV-L2-03 | Identify every holder of a joint account, separate from loan participation |
| Constraints and sample variety | Level 2 | ADR-FV-L2-04 | First Level 2 migration (v2.0); no new tables or columns |
| FinVERSE Credit Card | Level 3 | Organic | Proprietary credit |
| Round-up investing and HNI asset classes | Level 3 | Organic | Micro-investing and customised wealth |
| Partnership interface for transfers and fraud | Level 3 | Partnership | Governed exchange without merging populations |

## 11. Versioning, merge order and decisions

Versioning follows the Foundation Versioning Standard in the Repository Standards. The major number follows the Level. This section applies it to FinVERSE.

**FinVERSE lineage:** v1.0 (the flagship database, never modified), then v1.0.1 (a values-only defect patch, built only in the evolution lineage), then v1.1 and v1.2 (Cases 06 and 08, in the merge order recorded in the Evolution Record; provisionally 06 first). Case 07 records an approved rule and no version. The patch changes no value that Cases 06 to 08 rely on, and the Evolution Record verifies this, so the case studies investigate flagship v1.0 as it is. Only the final Level 1 version is stored, in `level1-resolved-datasets/`. Earlier versions are rebuilt from the baseline, the patch and the migrations, and verified by logical checksum. Level 2 and later databases are stored in sibling folders and never replace it. Level 2 begins at v2.0, with ADR-FV-L2-04 as its first migration.

**Merge order.** Cases 06 and 08 both change `loan_payments`. The provisional order is 06 then 08, because 06 changes what a payment row records while 08 changes whom it belongs to. The order is a recorded decision (FV-18), confirmed when Case 08's ADR is approved.

The Ledger records each Target Version as provisional. The Evolution Record assigns the final version at merge.

**Decisions**

| ID | Decision | Status |
| --- | --- | --- |
| **D1** | The major version follows the Level. Hospital Planet's Inpatient Blackhole is v1.1, flagged structural. | Decided |
| **D2** | Joint-account participation is a separate requirement, ADR-FV-L2-03. | Decided |
| **D3** | Merge order of Cases 06 and 08 is 06 then 08. | Provisional; confirmed when Case 08's migration exists (FV-18) | 

## 12. Sequencing

**Level 1 gate, before Level 2 starts**

1. Cases 06 and 08: migrations approved, packaged, merged and verified.
2. Case 07: rule recorded, and its validation query passes on baseline data.
3. The resolved dataset rebuilds from flagship v1.0 plus the patch and the migrations, in merge order. The rebuilt baseline matches flagship v1.0 first, and the logical checksum of the final dump matches `REBUILD.md`.

**Level 2 order**

| Priority | Work item | Why here |
| --- | --- | --- |
| 1 | Write the four Level 2 ADRs (L2-01 to L2-04) and apply L2-04 first | Constraints settle the base before anything is built on it |
| 2 | Customer Passport, source register, acquired divisions | Connects the three companies' records to verified people |
| 3 | Asset Management structures | Investment accounts and holdings for the Meridian division |
| 4 | Insurance policy records | Lifeline and RoadSure records under the same identity |
| 5 | FinVERSE Debit card | FinVERSE-owned issuance, without breaking card history |
| 6 | Level 2 validation | Cross-division queries, grain integrity, boundary rules |

**Level 3.** The Credit Card depends on the card issuer distinction and a mature lending model. Round-up investing depends on the investment structures. Partnerships depend on agreed boundaries.

## 13. Governing decisions

| ID | Decision |
| --- | --- |
| **FV-01** | Level 1 stays the original, intentionally imperfect baseline. The flagship baseline databases are never modified: Modules 2 and 3 and the case studies use them as they are. Defect patches and resolutions are built only in the evolution folder, and every patch is documented. |
| **FV-02** | Folder 3 investigations and approved decisions precede Level 2. |
| **FV-03** | Payer attribution (Case 08) and payment composition (Case 06) are independent concerns and are never collapsed into one. |
| **FV-04** | Level 2 inherits the approved state from the Level 1 resolved datasets in the Foundation's universe-evolution folder. |
| **FV-05** | Acquired businesses keep source identity, legacy keys and domain rules through integration. |
| **FV-06** | In the story, all Level 1 cards are partner-issued. FinVERSE issues its own Debit card in Level 2. Prepaid cards stay partner-issued, with limits approved by the partner. |
| **FV-07** | FinVERSE issues its own Credit Card in Level 3, with the issuer distinction preserved. |
| **FV-08** | Loan type (Home, Vehicle, Personal) is an additive Level 2 ADR. |
| **FV-09** | Investment accounts and holdings arrive in Level 2 with Asset Management. Round-up investing and HNI asset classes arrive in Level 3. |
| **FV-10** | International transfer and fraud detection are partnership-led Level 3 capabilities. |
| **FV-11** | Partner-issued and FinVERSE-issued products stay distinguishable in the data, while the customer sees one FinVERSE brand. |
| **FV-12** | Identity recognition, login authentication, KYC status, product eligibility and business approvals stay separate concepts. |
| **FV-13** | Every known Level 1 weakness has a home: a case study, a Level 2 ADR, or an accepted residual. |
| **FV-14** | The Passport requirement is inherited from Folder 04. Its physical arrangement is settled in the Foundation specification. |
| **FV-15** | In a partnership, partner customers stay separate. The interface is designed in Level 3. |
| **FV-16** | Evolution blueprints lock direction, boundaries and sequence, never uninvestigated tables or columns. |
| **FV-17** | This document is maintainer-only. No student-facing file cites it. |
| **FV-18** | Where two cases change the same table, the merge order and any conflict resolution are recorded decisions. |
| **FV-19** | Versions follow the Foundation Versioning Standard in the Repository Standards. The major number follows the Level. |
| **FV-20** | The Foundation records receipt and implementation of an approved decision. It never restates the decision or keeps a competing ledger. |
| **FV-21** | Folder 04 contributes requirements to Level 2. It never contributes data or schema to the Level 1 resolved dataset. |
| **FV-22** | The Level 1 resolved datasets are a permanent, stable state. Level 2 and later databases are stored in sibling folders and never replace them. |


## 14. Synchronisation checklist

On locking, align the companion documents.

- **Repository Standards:** add `universe-evolution/` under `resources/data-models/`, with `level1-resolved-datasets/` and the resolved-dataset file naming; add the Foundation Versioning Standard; move the satellite targets for credit cards and fraud detection from Level 2 to Level 3.
- **Architectural Decision Ledger:** register ADR-ES-01 to ADR-FV-08, the eight case-study decisions, in the FW-001 Section 6 format. The planned ADR-FV-L2-01 to ADR-FV-L2-04 are held in the FinVERSE Evolution Record and enter the Level 2 ledger when decided.
- **FW-001:** v1.1, covering resolved-dataset storage, the lineage diagram, the SUPERSEDED status and the provisional Target Version.
- **Manifesto:** replace the FinVERSE evolution line with a general statement that later levels bring new businesses, in-house products and partnerships; change "at Level 2 or Level 3" to "in later levels"; in the growth-path table, say source keys are preserved and rename the third path a strategic agreement; delete the repository-location bullets that list folders that do not exist. The Manifesto is student-facing, so it names no Level 2 or Level 3 design.
- **FinVERSE Blueprint:** align the Level 2 and Level 3 placement; correct the Wealth Management note, which assumes every customer was onboarded by FinVERSE; place SME Banking in this roadmap or remove it; replace the case-study list.
- **FinVERSE Schema Guide:** move `fraud_signals` to Level 3; move the investment tables to Level 2; fix the Level 3 Demat step in the customer walkthrough.
- **Cast registry:** add the dataset-name rules (story characters are not dataset rows).
- **Blueprint Charter:** v1.2, covering Case 08, the handoff package, and the merge-order and requirements principles.
- **ACCELERATE:** Modules 2 and 3 need no change, because the flagship databases are untouched. Module 4 lessons link only to `level1-resolved-datasets/`.


## 15. The meaning of FinVERSE's evolution

**Level 1** teaches the learner to understand a business, and to recognise when its data model cannot represent reality.

**Level 2** teaches the learner to integrate and build: reconciling acquired divisions, inheriting repaired foundations, and launching the enterprise's first own products.

**Level 3** teaches the learner to innovate and extend: building advanced products and designing governed interfaces with independent partners.

That is a progression in architectural responsibility, not only in SQL complexity.

**FinVERSE grows as a business. The learner grows as an architect.**

---
*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Foundation | Universe Evolution | FinVERSE Evolution Blueprint**