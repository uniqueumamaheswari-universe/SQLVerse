
# 🗄️🤖 SQL & GenAI Course
**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# 📋 Data Deficit Note

**Domain:** [the system or business area, e.g., Fleet Delivery Network]  
**Request ID:** [e.g., Request 11 — Executive Investment Report]  
**Stakeholder:** [e.g., Chief Investment Officer / Operations Lead]  
**Audit Date:** [YYYY-MM-DD]  
**Status:** DEFERRED (Pending Schema Evolution)  
**Resolved by:** [decision reference, recorded when the schema owner approves the evolution; change Status to RESOLVED once it is implemented and verified]  

> Use this Note only for a **data-model limitation**: a required attribute, state or detail, or a whole entity or process, is missing. If the data is sufficient but the business criterion is undefined, clarify the requirement instead. If the SQL is at fault, refine the query. Neither of those produces a Note.

---

## 1. 🎯 Business Requirement
> *State the stakeholder's request in plain business language before looking at SQL or table structures.*

**Requirement:** 

---

## 2. 🔍 Fact Mapping & Gap Analysis

| Business Requirement | Required Logic / Expression | Present in Current Schema? | Target Structure |
| :--- | :--- | :---: | :--- |
| **Filter / Scope (WHERE)** | | ✅ YES / ❌ NO | |
| **Calculation / Metric (SELECT)** | | ✅ YES / ❌ NO | |
| **Grouping / Dimension (GROUP BY)** | | ✅ YES / ❌ NO | |
| **Relationship / Join path (JOIN)** | | ✅ YES / ❌ NO | |
| **History / Point in time (as-of)** | | ✅ YES / ❌ NO | |

---

## 3. 🧠 Diagnosis & SQL Reality Check

- **SQL Capability:** [What can SQL successfully accomplish with the existing fields?]
- **Data Model Deficit:** [What physical table, column, or relationship is missing from the database?]
- **Kind of gap:**  [Schema Satellite: a required attribute, state or detail is missing from an existing entity | Core Case Study: an entire entity or process is missing, including a new structure that links existing entities]
- **The Integrity Mandate:** SQL cannot generate facts that do not exist in the physical schema. We do not fabricate dummy data, guess missing values, or write synthetic `WHERE` clauses.

---

## 4. 💡 Architectural Key Takeaway

> **Business first. Data model second. SQL third.**

**Insight:** 

---

## 5. 🚦 Decision & Immediate Action

- [ ] **DEFER REQUEST:** The analysis is paused. Tick once the stakeholder has been notified of the data model limitation.
- [ ] **SCHEMA EVOLUTION REQUEST:** Documented for review by the schema owner.

---

## 📝 Future Schema Evolution Spec 

* **Target Structure:** `[table, column or relationship]`
* **Missing Element:** `[attribute, relationship or entity]`
* **Business Justification:** `[Why this element is required]`
* **History:** `[Can past records be filled in, or will the new fact exist only from the change onward?]`
* **Schema Evolution:** **To be designed and implemented after sign-off from the schema owner (for example the DBA).**

---

### 🏛️ Closing Thought

> This template is a **professional-grade artifact**. It gives students a repeatable process for diagnosing data gaps, documenting limitations, and deferring requests with integrity.
>
> When the schema is eventually evolved, the Note becomes the first link in a **traceable chain**: the gap, the audit, the decision, the migration and the implemented state. The Note holds the first two. It cites the decision through **Resolved by**, and the later records stay in their own documents.
>
> The chain has five steps, in order:
>
> 1. **The gap**: the business request that could not be answered. Recorded in this Note.
> 2. **The audit**: the investigation that confirmed the gap. Recorded in this Note.
> 3. **The decision record**: the formal approval to evolve the schema. A separate document, cited in **Resolved by**.
> 4. **The migration**: the change to the schema itself. A separate artifact, referenced from the decision record.
> 5. **The implemented state**: the database after the change. It is verified before the Status changes to RESOLVED.
>
> **This is how data architects work.**

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Data Deficit Note Template**
