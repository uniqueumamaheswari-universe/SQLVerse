
# 🗄️🤖 SQL & GenAI Course

**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# Architectural Decision Ledger

*SQLVERSE-ARCH-LEDGER-001 · Level 1, Module 4 · The only decision authority for the Blueprint’s case-study resolutions.*

| Field | Value |
| --- | --- |
| **Location** | `SQLVerse-Architects-Blueprint/decisions/ARCHITECTURAL_DECISION_LEDGER.md` |
| **Governing standard** | `SQLVERSE-ARCH-FW-001`, Section 6 |
| **Charter** | Blueprint Charter, Structural Hand-Off Principles 3 and 4 |

Case progress is Open until the case's decision is taken. It then shows that decision's status.

## 1. Purpose and authority

This Ledger records every approved resolution of a case-study investigation. It is the only place where a decision is stated. The Foundation’s handoff packages and Evolution Records cite an entry by its ID and never restate it (Charter, Principle 4).

The Ledger holds decisions only. It holds no migration text and no build status. Each entry records its Target Version as provisional. The final version is assigned in the Foundation’s Evolution Record when the migration merges.

## 2. How to read it

- Read an entry after you finish its case study, never before. An entry states the answer.
- For each case you log your own decision in your own Ledger, using the entry format in section 5. This repository Ledger holds the course’s reference decisions.
- Decisions of later levels are recorded in that level’s own ledger, not here.

## 3. Identifiers, status, decision types and gap classes

**Identifiers.** `ADR-<universe>-<case>`. The universe code is ES (E-Store), HP (Hospital), RE (Real Estate) or FV (FinVERSE). The case number is the Charter’s case number. A further decision made inside a case takes a letter: `ADR-FV-08a`.

**Status.** FW-001 Section 6 defines three: `APPROVED`, `REJECTED` and `SUPERSEDED`. An entry exists only once a decision has been taken. The progress of a case is tracked in the register, not in an entry.

**Decision types.** One of the seven in FW-001 Section 6: `ATTRIBUTE_EVOLUTION`, `ENTITY_EVOLUTION`, `RELATIONSHIP_EVOLUTION`, `GRAIN_RESTRUCTURING`, `REQUIREMENT_CLARIFICATION`, `DERIVATION` or `REJECT_UNSUPPORTED`.

**Gap classes.** One of the six in FW-001 Section 4: `ATTRIBUTE_GAP`, `ENTITY_GAP`, `RELATIONSHIP_GAP`, `TEMPORAL_GAP`, `GRAIN_GAP` or `REQUIREMENT_GAP`. An entry names the primary forensic gap.

**Classification.** The Architectural Gap Framework classifies each case as a Schema Satellite, a Requirement Satellite or a Core Case Study. The register records it once the case is approved.

## 4. Register

All eight cases are open. Case folders are linked when each case is frozen (Charter, Rule 6).

| ID | Universe | Case | Contract | Classification | Case progress |
| --- | --- | --- | --- | --- | --- |
| ADR-ES-01 | E-Store | 01 The Price Freeze | A | set on approval | Open |
| ADR-ES-02 | E-Store | 02 The Order Status Gap | A | set on approval | Open |
| ADR-RE-03 | Real Estate | 03 The Valuation Gap | A | set on approval | Open |
| ADR-RE-04 | Real Estate | 04 The Time-to-Sale Gap | A | set on approval | Open |
| ADR-HP-05 | Hospital | 05 The Inpatient Blackhole | A | set on approval | Open |
| ADR-FV-06 | FinVERSE | 06 The Liquidity Illusion | A | set on approval | Open |
| ADR-FV-07 | FinVERSE | 07 The Risk-Ticket Ambiguity | B | set on approval | Open |
| ADR-FV-08 | FinVERSE | 08 The Payer Identity Gap | A | set on approval | Open |

## 5. Entry format

Every entry uses the contract in FW-001 Section 6. The fields and their order do not change.

```markdown
### ADR-<universe>-<case>: <title>
- **Status:** APPROVED | REJECTED | SUPERSEDED
- **Domain Universe:** E-Store | Real Estate | Hospital | FinVERSE
- **Decision Type:** one of the seven types in FW-001 Section 6
- **Baseline Version:** v1.0
- **Target Version:** provisional, for example v1.1 | N/A for Rule Clarifications
- **Observed Failure:** the operational or financial breakdown
- **Root Cause & Gap:** the primary gap class from FW-001 Section 4
- **Decision Rationale:** why this path, and what it costs
- **Foundation Artifact:** path to the migration script or the approved business rule
```

## 6. Entries

No entry is approved yet. Entries are appended below this heading, in case order, as each case is approved.

## 7. Rules

1. **One entry per case.** A second decision inside a case takes a letter suffix and its own entry.
2. **Append-only.** An approved entry is edited only to correct a typographical error or to mark it `SUPERSEDED`. A new decision is a new entry, and its Decision Rationale names the entry it supersedes.
3. **Decisions only.** An entry holds no migration text and no build status. Target Version is provisional until the merge.
4. **Contract B.** The Decision Type is `REQUIREMENT_CLARIFICATION`, or `DERIVATION` where the rule is a view. Target Version is N/A, and the Foundation Artifact is the approved business rule.
5. **Rejected proposals.** An entry with Status `REJECTED` records the reason in its Decision Rationale. Its Foundation Artifact is none.
6. **Shared tables.** Where two approved cases change the same table, the Ledger records each decision on its own. The merge order is recorded in the universe’s Evolution Record (Charter, Principle 5).
7. **Evidence.** An entry cites the case files that support it (files 03 to 05) once they are frozen. Until then the case is named in words.
8. **Later levels.** A decision that belongs to Level 2 or Level 3 is never recorded here. It enters the ledger of its own level when it is taken.

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Decision Ledger | Level 1, Module 4**

**`SQLVERSE-ARCH-LEDGER-001` · Append-only · Decisions only**
