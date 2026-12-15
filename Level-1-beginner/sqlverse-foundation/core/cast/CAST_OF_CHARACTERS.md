
# 🗄️🤖 SQL & GenAI Course
**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# SQLVerse Cast of Characters

## Canonical Reference

**Document Type:** Canonical Entity & Data Subject Registry
**Version:** 1.0
**Status:** DRAFT
**Location:** `sqlverse-foundation/core/cast/`
**Scope:** ACQUIRE · BLUEPRINT · ACCELERATE

---

## 1. Purpose

This registry is the single source of truth for the canonical identities of people who recur, or have an established identity, across Level 1. It separates principal characters, data subjects and supporting roles, so each person's identity stays the same in every learning environment.

- **ACQUIRE:** where the cast first appears, in Module 4.
- **BLUEPRINT:** where the cast appears in the business narrative of `04-THE-SQLVERSE-BUSINESS-EVOLUTION/`.
- **ACCELERATE:** where the cast appears in `04-Interactive-Simulations/`.

**Governing rules**

1. **Identity is fixed; role is local.** A character's canonical identity does not change between areas. Only their *role in a particular story* may differ, and that is recorded in a separate column.
2. **Narrative stays where it is told.** This registry records identity, domain and appearances. Story arcs stay in the Blueprint. Interactive mechanics stay in ACCELERATE.
3. **Illustrative business context:** Fictional business names, scenarios and figures are educational examples, not claims about real organisations or transactions.
4.  **A canonical person:** A canonical person is created once. Their identity stays stable. Their roles, appearances and records may change.

---

## 2. Decision-Makers and Domain Leads

| Name | Canonical identity | Domain | What they care about |
|---|---|---|---|
| **Raj** | CFO and investor | Library and Tourism Planet | Margins and return. Applies a threshold before committing; answers Buy, Don't Buy or Renegotiate. |
| **Geetha** | CEO of a bank | Banking Planet | Strategy and risk. Identifies high-value customers and risk signals across domains. |
| **Arjun** (the CTO) | CTO | Intelligent Transportation Planet | Structure, auditability, extensibility. Asks what changes when something new arrives. |
| **Ravi** | Owner of Brew Haven, Slice Squad and Daily Mart | Mall quick commerce | Unified customer view across three businesses with no common key. Arjun's brother. |
| **Annie** | CEO of Celebrate India | Event management | Margin leakage, partnerships, matching customers across vendors. Geetha's friend. |
| **Simon** | CFO of a consultancy firm | Startup Hub Expo | Turning messy emails into structured records; whether a venture was profitable and worth repeating. Friend of Raj's wife. |

### Role in Blueprint Folder 04

| Name | Role in the Folder 04 story | Appears in |
|---|---|---|
| **Raj** | Proposer of the investment; carries the "should we back this?" question | 01 to 05 |
| **Geetha** | Prospective investor; asks who owns the customer and how many real customers there are | 01 to 04 |
| **Arjun** (the CTO) | Prospective investor with technical judgement; asks about identity, audit and extensibility | 01 to 04, 06 |
| **Ravi** | Parallel example of identity without a key (phone, cash, family cards). Mentioned by Arjun as his brother's unsolved problem. | 04 |
| **Simon** | A fourth voice who asks how to count a person who plays two roles | 05 |
| **Annie** | Strategic partner in the closing teaser; her offer with FinVERSE leaves both firms independent | 06 |

*Folder 04 is in progress. Chapters 01 to 05 drafted; 06 pending.*

---

## 3. Data Subjects

People who appear in the SQLVerse as subjects of data rather than as decision-makers. Two kinds.

### 3a. In the dataset — people who appear as rows

| Name | Where | Why they matter | Status |
|---|---|---|---|
| **Meera Nair** | FinVERSE (`LOAN-501`) | Her ten payments show bag multiplicity and why a careless `DISTINCT` changes a total. See [Relational Mathematics, Part 5, §8.0, The Payments Question](../../../Module5-GenAI-Walkthrough/01-The-Socratic-Mirror/ACQUIRE-MODULE4/SQLVerse-Architects-Blueprint/01-RELATIONAL-MATHEMATICS/05-bags.md#80-the-payments-question). | Frozen |
| **Arjun Sharma** | FinVERSE (`CUST-702`) | A customer with three loans; shows 1:N association and join multiplicity. See [Relational Mathematics, Part 4, §7, Association](../../../Module5-GenAI-Walkthrough/01-The-Socratic-Mirror/ACQUIRE-MODULE4/SQLVerse-Architects-Blueprint/01-RELATIONAL-MATHEMATICS/04-associations.md#7-association--relationship). | Frozen |
| **Kavitha Menon (born 1984)** | Meridian, Lifeline (term), RoadSure; PP-000412 | The person whose three records are linked | Planted in 02, recognised in 03, linked in 04 |
| **Kavitha Menon (born 1991)** | Lifeline (health); PP-000413 | A different person who shares a name. The year is only a disambiguator. | Same |
| **Shazia** | New savings customer; PP-000520 | Walkthrough customer in 04, grid row in 05 | Drafted |

### 3b. In the narrative — people who appear in stories but not (yet) in records

| Name | Where | Why they matter | Status |
|---|---|---|---|
| **Rahul Rao** | FinVERSE — Part 4 §7; Folder 04 chapter 05 | The joint applicant in Part 4's association walkthrough. In Folder 04, his two roles on two loans show that a role belongs to the pairing, not the person. Not a row in the dataset. | Frozen (narrative) |
| **Divya Rao** | FinVERSE — Part 4 §7; Folder 04 chapter 05 | Rahul's spouse and co-applicant in Part 4. In Folder 04, her home loan is the example of a signal (not proof) that justifies offering term insurance. Not a row in the dataset. | Frozen (narrative) |

---

## 4. Working company names

The names below are **working company names** and may change before Folder 04 is frozen.

| Company name | Stands for |
|---|---|
| **Meridian** | The asset management company |
| **Lifeline** | The individual insurance company |
| **RoadSure** | The vehicle insurance company |

---

## 5. Supporting Roles (Folder 04 Only)

These are minor characters who appear only in Folder 04. Each is a data steward inside one of the three acquired companies, and each is the voice of that company's world when the integration work begins.

| Name | Company | Role | Why they matter |
|------|---------|------|-----------------|
| **Dhanya Krishnan** | Meridian | Data steward | Holds Meridian's portfolio records, Demat account keys, and fund transaction histories. Speaks for the asset-management world — what a customer *is* in Meridian's records. |
| **Balaji Iyer** | Lifeline | Data steward | Holds Lifeline's policy records and Term / Health / Accident coverage. Speaks for the individual-insurance world — how a policy-holder is identified and tracked. |
| **Farid Khan** | RoadSure | Data steward | Holds RoadSure's vehicle policies, registration records. Speaks for the vehicle-insurance world — where a customer is often a vehicle as much as a person. |

---
## 6. Canonical Constructs

Recurring objects that are not people but are canonical to the SQLVerse. Each appears across multiple areas and is referenced by name.

### The Customer Passport

| Aspect | Detail |
|--------|--------|
| **What it is** | One identity per person across the FinVERSE business universe. The customer carries one number. Its structure has two parts: the people, and the links that connect source records to people. It identifies a person; it is not a login credential or proof of identity. |
| **Who it serves** | Every customer, whether arriving through acquisition or fresh. Records are first matched by evidence. The Passport is issued after FinVERSE verifies the person. |
| **When it is issued** | After FinVERSE verifies the person. Never before. Verification is not inherited from a source company. |
| **At what product** | Any product — the first product the person opens, whatever it is. Not core products only. |
| **Trust** | There is no provisional Passport. Before FinVERSE verifies a person, there are source records and no Passport. |
| **What it is not** | A merged customer record. A source record is never overwritten. The Passport is a link — the claim that a record belongs to a person — not a replacement for the record. |
| **Where it appears** | Folder 04, chapter 04 (its introduction). Level 2 (its implementation). |
| **Attribution** | "Golden key" — Arjun's phrase, not the narrator's. Used once in chapter 04. |

---

## 7. Disambiguation Rules

1. **Arjun the CTO and Arjun Sharma the customer are different people.** Write "Arjun, the CTO" at first mention in any story scene. Use the full name for the customer.
2. **Ravi, Rahul Rao, and Rahul Verma are three different people.** Ravi owns the mall quick-commerce businesses. Rahul Rao is the joint applicant in Part 4's narrative and Divya Rao's spouse. Rahul Verma is customer 3 in the FinVERSE dataset. None of the three is the same person as any other.
3. **Pre-merger records belong to their own world.** Before integration, a person's records in each company belong to that company only.
4. **Companies keep their own names until the acquisition closes.** Only afterwards do they become FinVERSE units.
5. A shared name, phone number, address or other single attribute does not establish that two records belong to one person.

---

## 8. Maintenance

- A canonical person is created once, in this registry, before they appear in two areas.
- New data subjects are added when a name recurs in a second chapter or area.
- A local role is recorded in a "Role in" table, never by editing identity.
- "Appears in" lists only drafted chapters. Plans stay in the role description.
- A name collision is resolved here first, then in the files.
- Passport numbers are illustrative.

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Foundation | Cast of Characters | Level 1**