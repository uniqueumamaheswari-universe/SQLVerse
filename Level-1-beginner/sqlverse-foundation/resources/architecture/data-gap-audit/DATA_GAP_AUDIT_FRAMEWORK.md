
# 🗄️🤖 SQL & GenAI Course
**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# Data Gap Audit Framework

**Architectural Knowledge Artifact**  
**Version:** 1.0  
**Status:** FROZEN

---

## 📋 Purpose

The **Data Gap Audit** is a professional practice for diagnosing when a business request cannot be answered honestly using the current data model. It provides a repeatable framework for documenting limitations, deferring requests without fabricating data, and identifying schema evolution opportunities.

**The SQLVerse Mandate:**  
**Business first. Data model second. SQL third.**

---

## 🔍 What Is a Data Gap Audit?

A Data Gap Audit is a **structured investigation** that answers three questions:

| Question | What It Reveals |
|----------|-----------------|
| **What does the business need to know?** | The stakeholder's requirement. |
| **What facts are required to answer it?** | The fields, attributes, or relationships needed. |
| **Are those facts present in the current data model?** | Whether the schema supports the analysis. |

If the required facts are **missing from the data model**, the audit produces a **Data Deficit Note** and defers the request for future schema evolution. If the facts **are present** but the **business criterion is undefined or disputed**, the audit ends in a clarified requirement instead, and no Note is written.

---

## 🧠 When to Perform a Data Gap Audit

| Scenario | Why |
|----------|-----|
| **A business request cannot be answered with existing data.** | To diagnose whether the limitation is in the SQL, the requirement or the data model. |
| **The stakeholder asks for a metric that does not exist in the schema.** | To identify the missing field and document the gap. |
| **You suspect the request is "operationally complete" but "analytically insufficient."** | To distinguish between what the schema was designed for and what it cannot yet support. |
| **Before proposing a schema migration or evolution.** | To document the business case for the change. |

---

## 🏛️ Classification: the Three Kinds of Limitation

| Limitation Type | Diagnosis | Fix |
| --- | --- | --- |
| **SQL Limitation** | The required facts are present and the criterion is clear. The query logic is flawed, or the SQL syntax is incomplete. | Refine the SQL query. |
| **Requirement Limitation** | The facts are present, but the business criterion is undefined or disputed. Different readings give different answers. | Agree the definition with the stakeholder and record it. No schema change. |
| **Data-Model Limitation** | A required attribute, state or detail, or a whole entity or process, does not exist in the database. No query can produce the answer. | Evolve the schema (for example, add a column, a table or a relationship). |

**Key Insight:**  
> A data-model limitation is **not a failure**. It is a **design insight** that the schema must evolve to meet new business requirements. 
>
> A requirement limitation is **not a data gap**. No query and no schema change can settle a definition the business has not agreed.

The Architectural Gap Framework classifies a data-model limitation further, as a **Schema Satellite** (a required attribute, state or detail is missing) or a **Core Case Study** (an entire entity or process is missing). A requirement limitation is what the Framework calls a **Requirement Satellite**. The Note records which of the first two applies.

---

## 📋 The Audit Methodology

### Step 1: Capture the Business Requirement

Document the stakeholder's request in their own language. Do not translate it into SQL yet.

> **Example:** *"Calculate the average delivery delay for high-priority parcels in the North Region."*

### Step 2: Identify the Required Facts

List the fields, attributes, or relationships needed to answer the request.

> **Example:** `estimated_delivery_time` is required, alongside `actual_delivery_time`, to calculate the delay.

### Step 3: Inspect the Data Model

Check whether the required facts exist in the current schema.

> **Example:** `estimated_delivery_time` is missing from the `deliveries` table.

If every required fact is present, check the definition. Can the stakeholder state the criterion precisely, and do all stakeholders agree on it? If not, the limitation is in the requirement. Clarify it with the stakeholder and write no Note.

### Step 4: Write the Data Deficit Note

If facts are missing, document the gap using the **Data Deficit Note Template**.

### Step 5: Decide the Path Forward

Step 5 applies when Step 3 has found a data-model limitation. If every required fact is present, the limitation lies in the SQL or in the requirement: refine the query, or clarify the requirement, and write no Note.

| Option | When to Choose |
|--------|----------------|
| **Defer the Request** | Required facts are missing. Document the gap and return when schema evolves. |
| **Propose Schema Evolution** | The gap is critical and business‑justified. Plan the migration. |

Deferral is the immediate response. A schema-evolution proposal may follow it, so the options are not exclusive. When you propose an evolution, say whether past records can be filled in or the new fact will exist only from the change onward.

When the schema owner approves the evolution, record the decision reference in the Note's **Resolved by** field. Change its Status to RESOLVED once the evolution is implemented and verified.

---
## 🗺️ The Audit at a Glance

The five steps describe the audit in sequence. The two diagrams show it as a flow. The first leads to the audit's two checks and the three outcomes that follow. The second follows a deferred request to its resolution.

**The audit’s two checks**

The audit turns on two checks: are the required facts present, and is the business criterion defined? The answers lead to three outcomes.

```mermaid
flowchart TD
    A["Business request received<br/>from a stakeholder"]
    B["Step 1: Capture the requirement"]
    C["Step 2: Identify the required facts"]
    D["Step 3: Inspect the data model"]
    E{"Are all the required facts<br/>present in the schema?"}
    F{"Is the business criterion<br/>defined and agreed?"}
    G["SQL limitation<br/>Refine the query"]
    H["Answer the request<br/>from existing data"]
    R["Requirement limitation<br/>Clarify the requirement<br/>No Note, no schema change"]
    M["Data-model limitation"]
    N["Step 4: Write the Data Deficit Note"]
    O["Defer the request<br/>stakeholder notified"]

    A --> B --> C --> D --> E
    E -->|"YES"| F
    F -->|"YES"| G --> H
    F -->|"NO"| R
    E -->|"NO"| M --> N --> O

    style A fill:#e3f2fd,stroke:#1565c0
    style E fill:#fff8e1,stroke:#f9a825,stroke-width:3px
    style F fill:#fff8e1,stroke:#f9a825,stroke-width:3px
    style G fill:#e8f5e9,stroke:#2e7d32
    style H fill:#e8f5e9,stroke:#2e7d32
    style R fill:#e3f2fd,stroke:#1565c0
    style M fill:#ffebee,stroke:#c62828
    style N fill:#fff3e0,stroke:#ef6c00
```

**After the deferral: whether to propose an evolution, and its resolution**

Once a request is deferred, one further question decides whether the gap becomes an evolution proposal — and if it does, the Note is not resolved until the evolution is implemented and verified.

```mermaid
flowchart TD
    J["Request deferred<br/>stakeholder notified"]
    K{"Is the gap critical<br/>and business-justified?"}

    K -->|"YES"| L["Step 5 — Propose a schema evolution"]
    K -->|"NO"| M["Remain deferred.<br/>The gap is documented."]

    L --> N["Schema owner approves<br/>record the decision reference"]
    N --> O["Evolution implemented<br/>the schema has changed"]
    O --> P["Verification passed<br/>the Note is marked RESOLVED"]

    style J fill:#ffebee,stroke:#c62828
    style K fill:#fff8e1,stroke:#f9a825,stroke-width:2px
    style L fill:#f3e5f5,stroke:#6a1b9a
    style M fill:#ffebee,stroke:#c62828
    style P fill:#e8f5e9,stroke:#2e7d32
```

The first diagram leads to the audit's two checks and its three outcomes: refine the query, clarify the requirement, or defer for a data-model limitation. The second follows a deferred request: whether the gap is worth an evolution proposal, and the milestones from approval to RESOLVED.

---

## 🧭 The Data Deficit Note

The Data Deficit Note is the structured artifact that documents why a business request cannot be answered. Use the **Data Deficit Note Template**, listed under Related Resources, and complete every section.

---

## 📋 Example Case Study: Fleet Delivery Network

### 1. The Business Requirement

> *"Calculate the average delivery delay (in minutes) for high-priority parcels in the North Region to evaluate driver incentive payouts."*

### 2. The Current Data Model (`deliveries`)

```sql
CREATE TABLE deliveries (
    delivery_id         INTEGER PRIMARY KEY,
    parcel_code         TEXT NOT NULL,
    driver_id           INTEGER NOT NULL,
    region              TEXT NOT NULL,       -- e.g., 'North', 'South'
    priority_level      TEXT NOT NULL,       -- e.g., 'Standard', 'High'
    delivery_status     TEXT NOT NULL,       -- e.g., 'PENDING', 'DELIVERED'
    actual_delivery_time TEXT NOT NULL       -- ISO timestamp 'YYYY-MM-DD HH:MM:SS'
);
```

### 3. The Gap Audit & Fact Mapping

| Business Requirement | Required Logic / Expression | Present in Current Schema? | Target Structure |
|----------------------|----------------------------|-------------------|---------------|
| Location Filter | `WHERE region = 'North'` | ✅ YES | `region` |
| Priority Filter | `WHERE priority_level = 'High'` | ✅ YES | `priority_level` |
| Calculate Delay | `actual_delivery_time - estimated_delivery_time` | ❌ NO | Missing `estimated_delivery_time` |

### 4. Diagnosis & SQL Reality Check

- **SQL Capability:** SQL can easily filter `WHERE region = 'North' AND priority_level = 'High'`.

- **Database Limitation:** Because the schema tracks *when* the item was delivered (`actual_delivery_time`), but **not** *when it was promised* (`estimated_delivery_time`), calculating a "delay" is physically impossible.

- **The Trap Avoided:** The analyst refrains from guessing average trip durations or writing fake `WHERE` conditions.

### 5. Resolution & Action Plan

1. **Draft a Data Deficit Note** to notify the Operations Lead.

2. **Defer the SLA analysis** until the data model evolves.

3. **Raise a schema-evolution request** for the missing `estimated_delivery_time` attribute.

> **The mechanics of evolving the schema—writing the `ALTER TABLE` migration and backfilling historical data—are carefully planned and implemented by the schema owner (for example the DBA) without corrupting historical reads.**

**The Framework teaches the audit.**

**Evolving the schema is a separate discipline, covered after the audit.**

---

## ⏱️ When in the Work an Audit Happens

| Scenario | When to Use |
|----------|-------------|
| **A stakeholder request cannot be answered** | Immediately |
| **You suspect a schema limitation** | During requirements analysis |
| **Before proposing a schema migration** | During impact analysis |

---

## 🏛️ The Data Gap Audit as a Professional Practice

| Aspect | Why It Matters |
|--------|----------------|
| **Integrity** | You do not invent data or fabricate answers to satisfy a request. |
| **Transparency** | You communicate limitations clearly to stakeholders. |
| **Traceability** | You document gaps for future schema evolution. |
| **Scalability** | The audit framework applies across every business universe. |

---

## 📋 Why This Is a Signature SQLVerse Artifact

The Data Gap Audit:

- **Reinforces** the SQLVerse Mandate: *"Business first. Data model second. SQL third."*
- **Develops** the student's professional judgment—not just SQL fluency.
- **Provides** a repeatable framework that applies across E‑Store, Hospital Planet, Real Estate Planet, FinVERSE, and beyond.

---

## 🧭 Related Resources

| Resource | Location |
|----------|----------|
| Data Deficit Note Template | `sqlverse-foundation/resources/architecture/data-gap-audit/DATA_DEFICIT_NOTE_TEMPLATE.md` |
| Repository Standards | `sqlverse-foundation/docs/Repository-Standards.md` |
| Architectural Gap Framework | `sqlverse-foundation/resources/architecture/architectural-gap-framework/SQLVERSE_ARCHITECTURAL_GAP_FRAMEWORK.md` |

---

## 🏛️ Closing Thought

> The Data Gap Audit is **domain‑invariant**.
>
> It works on Real Estate. It works on Airlines. It works on Logistics.
>
> The business vocabulary changes. The skeletal pattern remains invariant.

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Data Gap Audit Framework**
