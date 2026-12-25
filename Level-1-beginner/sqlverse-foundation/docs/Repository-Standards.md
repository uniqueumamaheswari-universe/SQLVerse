
# 🗄️🤖 SQL & GenAI Course
**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# 🗄️ SQLVerse Repository Standards

## 📌 Purpose

This document is the **authoritative reference** for the SQLVerse repository structure, naming conventions, and governance rules. It defines how the repository is organised, how files are named, how universes are classified, and how the repository evolves across levels.

**The Manifesto inspires. The Guide teaches. The README orients. The Standards preserve consistency.**

---

## 🧭 Repository Principles

The repository is organised around four principles:

| Principle | Meaning |
|-----------|---------|
| **Separation of Concerns** | Philosophy, learning assets, and reusable frameworks live in distinct folders. |
| **Single Source of Truth** | Every artifact lives in exactly one place — no duplication. |
| **Scalability** | The repository is designed to grow. |
| **Databases With Their Universe** | Baseline databases live in their universe folder under `flagship-universes/`. Everything about how a universe evolves, including the Level 1 resolved datasets, lives in `resources/data-models/universe-evolution/`. |

---

## 🏛️ Repository Architecture

### 📁 Folder Structure & Responsibilities

```
sqlverse-foundation/
│
├── README.md                           
│
├── core/                               → Foundational philosophy
├── resources/                          → What students use
├── projects/                           → Reusable frameworks (future)
├── docs/                               → Maintainer documentation
└── ...                                 → Designed to grow
```

| Folder | Purpose |
|--------|---------|
| **`core/`** | Foundational documents that explain the philosophy, principles, and evolution of SQLVerse |
| **`resources/`** | Learning assets: Blueprints, Schema Guides and Databases for each universe, and the records of how each universe evolves |
| **`projects/`** | Reusable templates and frameworks developed during ANALYZE and ARCHITECT phases |
| **`docs/`** | Maintainer documentation — including this document |
| **`...`** | Additional top‑level folders may be added as the SQLVerse evolves |

---

### `core/` — The Why

**Purpose:** Contains the foundational documents that define the SQLVerse identity, philosophy, and learning architecture.

| File | Purpose |
|------|---------|
| `SQLVERSE_BUSINESS_MULTIVERSE.md` | The Manifesto — the constitution of enterprise data judgment |
| `00-SQLVerse-Business-Suite-Guide.md` | The Introduction — the cinematic welcome to the SQLVerse |
| `cast/CAST_OF_CHARACTERS.md` | The canonical registry of recurring characters and data subjects |


**Future additions to `core/`:**
- Learning philosophy documents
- Pedagogical frameworks
- Design principles

---
**Split-view of core/**

```text
core/
├── SQLVERSE_BUSINESS_MULTIVERSE.md
├── 00-SQLVerse-Business-Suite-Guide.md
├── cast/
│   └── CAST_OF_CHARACTERS.md
... (future)
     ├── learning-philosophy.md
     ├── pedagogical-frameworks.md
     └── design-principles.md
```
---

### `resources/` — The What

**Purpose:** Contains everything required to *use* a universe. This is the canonical source of truth for all learning assets.

#### Data Models

```text
resources/
└── data-models/
    ├── flagship-universes/
    │   ├── 1-e-store/
    │   │   ├── level1_estore_apply.db
    │   │   ├── E-Store_Blueprint.md
    │   │   └── E-Store_Schema.md
    │   ├── 2-hospital-planet/
    │   │   ├── hospital_planet.db
    │   │   ├── Hospital_Planet_Blueprint.md
    │   │   └── Hospital_Planet_Schema.md
    │   ├── 3-real-estate-planet/
    │   │   ├── real_estate_planet.db
    │   │   ├── Real_Estate_Planet_Blueprint.md
    │   │   └── Real_Estate_Planet_Schema.md
    │   └── 4-finverse/
    │       ├── finverse.db
    │       ├── FinVERSE_Blueprint.md
    │       ├── FinVERSE_Schema.md
    │       └── satellites/
    │           ├── L3-credit-cards/
    │           ├── L3-fraud-detection/
    │           ├── L3-portfolio-management/
    │           └── L3-international-transfers/
    │
    ├── mini-universes/
    │   ├── L1-airlines-management/
    │   ├── L2-hotel-management/
    │   ├── L2-asset-management/
    │   ├── L2-individual-insurance/
    │   ├── L2-vehicle-insurance/
    │   └── L3-manufacturing/
    │
    └── universe-evolution/
        ├── README.md
        ├── HANDOFF_PROCEDURE.md
        ├── templates/
        │   ├── HANDOFF_TEMPLATE.md
        │   ├── EVOLUTION_RECORD_TEMPLATE.md
        │   ├── EVOLUTION_BLUEPRINT_TEMPLATE.md
        │   ├── REBUILD_TEMPLATE.md
        │   └── BASELINE_CORRECTIONS_TEMPLATE.md
        │
        ├── level1-resolved-datasets/
        │   ├── README.md
        │   ├── estore_level1_resolved_v1.2.db
        │   ├── hospital_planet_level1_resolved_v1.1.db
        │   ├── real_estate_planet_level1_resolved_v1.2.db
        │   └── finverse_level1_resolved_v1.2.db
        │
        ├── 1-e-store/
        │   ├── E-Store_Evolution_Blueprint.md
        │   ├── E-Store_Evolution_Record.md
        │   ├── BASELINE_CORRECTIONS.md
        │   ├── REBUILD.md
        │   ├── baseline/
        │   ├── handoffs/
        │   │   ├── CS-01_price-freeze/
        │   │   └── CS-02_order-status-gap/
        │   └── requirements/
        │
        ├── 2-hospital-planet/
        │   ├── Hospital_Planet_Evolution_Blueprint.md
        │   ├── Hospital_Planet_Evolution_Record.md
        │   ├── BASELINE_CORRECTIONS.md
        │   ├── REBUILD.md
        │   ├── baseline/
        │   ├── handoffs/
        │   │   └── CS-05_inpatient-blackhole/
        │   └── requirements/
        │
        ├── 3-real-estate-planet/
        │   ├── Real_Estate_Planet_Evolution_Blueprint.md
        │   ├── Real_Estate_Planet_Evolution_Record.md
        │   ├── BASELINE_CORRECTIONS.md
        │   ├── REBUILD.md
        │   ├── baseline/
        │   ├── handoffs/
        │   │   ├── CS-03_valuation-gap/
        │   │   └── CS-04_time-to-sale-gap/
        │   └── requirements/
        │
        └── 4-finverse/
            ├── FinVERSE_Evolution_Blueprint.md
            ├── FinVERSE_Evolution_Record.md
            ├── BASELINE_CORRECTIONS.md
            ├── REBUILD.md
            ├── baseline/
            │   ├── finverse_v1.0.sql
            │   └── finverse_v1.0.1.sql
            ├── handoffs/
            │   ├── CS-06_liquidity-illusion/
            │   ├── CS-07_risk-ticket-ambiguity/
            │   └── CS-08_payer-identity-gap/
            └── requirements/
                └── F04_business-evolution.md
```
The `L2-asset-management`, `L2-individual-insurance` and `L2-vehicle-insurance` folders are illustrative names. Level 2 confirms the final names when it builds the acquired worlds.

| Folder | Purpose |
|--------|---------|
| **`flagship-universes/`** | The four core universes — E‑Store, Hospital Planet, Real Estate Planet, FinVERSE |
| **`mini-universes/`** | Specialised domains introduced in ACCELERATE, Level 2 and Level 3 |
| **`universe-evolution/`** | Every universe's evolution strategy, handoffs, and resolved datasets |

#### The `universe-evolution/` folder

**Location:** `resources/data-models/universe-evolution/`, shown in the tree above.

**Purpose:** Everything about how a flagship universe changes after its baseline, in one place. The flagship folders are never modified: ACCELERATE Modules 2 and 3 use the original databases there. Module 4 and Level 2 use the Level 1 resolved datasets here.

**Rules**

1. Lessons link only to `level1-resolved-datasets/`, and keep no copies.
2. Only the final Level 1 version per universe is stored. Earlier versions are rebuilt from `REBUILD.md`.
3. `handoffs/` receives Folder 3 resolutions only. Business Evolution requirements go in `requirements/` and never change a version.
4. A handoff package cites its ADR in the Architectural Decision Ledger and never restates the decision.
5. Everything except `level1-resolved-datasets/` is maintainer-only. Student-facing files may name the folder but never link to or quote its contents.
6. Level 2 and later databases are stored in sibling folders and never replace the Level 1 resolved datasets.

#### Universe Folder Structure

Each universe folder contains three artifacts:

```
{number}-{universe-name}/
│
├── {Universe}_Blueprint.md     -- The business story
├── {Universe}_Schema.md        -- The architecture and evolution
└── {universe}.db               -- The working database
```

**Example:**

```
2-hospital-planet/
│
├── Hospital_Planet_Blueprint.md
├── Hospital_Planet_Schema.md
└── hospital_planet.db
```
Evolution records, rebuild scripts and resolved datasets never live in a universe folder. The flagship folders are never modified.

---
#### Architecture Frameworks

```text
resources/architecture/
├── data-gap-audit/
│   ├── DATA_GAP_AUDIT_FRAMEWORK.md
│   └── DATA_DEFICIT_NOTE_TEMPLATE.md
├── architectural-gap-framework/
│   └── SQLVERSE_ARCHITECTURAL_GAP_FRAMEWORK.md
└── analytical-framework-for-business-data-evolution/
    ├── 01-FRAMEWORK/
    │   └── SQLVERSE-ARCH-FW-001.md
    └── 02-PATTERNS/
        └── GRAIN/
            └── STRUCTURED_GRAIN_ANALYSIS_PATTERN.md
```

| Folder | Purpose |
|--------|---------|
| **`data-gap-audit/`** | Professional practice for diagnosing whether a request is blocked by the SQL, by an undefined requirement or by the data model, and for documenting data-model gaps |
| **`architectural-gap-framework/`** | Diagnostic system for classifying a gap as a schema gap, a requirement ambiguity or a missing entity |
| **`analytical-framework-for-business-data-evolution/`** | The SQLVerse Investigative Framework (FW-001) and its reusable analytical patterns |

**Purpose:** Contains architectural knowledge artifacts that apply across all business universes. These are **domain‑invariant practices**—frameworks, audit templates, and professional methodologies that students use to diagnose data gaps, evaluate schema completeness, and make professional decisions.

| File | Purpose |
|------|---------|
| `DATA_GAP_AUDIT_FRAMEWORK.md` | The methodology—what, when, why, and how to perform a Data Gap Audit |
| `DATA_DEFICIT_NOTE_TEMPLATE.md` | A reusable template for documenting data gaps and deferring requests professionally |

**Note:** These artifacts are **domain‑invariant**. They apply to E‑Store, Hospital Planet, Real Estate Planet, FinVERSE, and any future universe—including mini‑universes and satellites.

---

### `projects/` — The How

**Purpose:** Contains reusable templates and frameworks developed during the **ANALYZE** and **ARCHITECT** phases.

| Folder | Purpose |
|--------|---------|
| `frameworks/` | Reusable analytical frameworks |
| `templates/` | Query templates, report templates, documentation templates |
| `patterns/` | Design patterns and architectural blueprints |

**Note:** `projects/` folder  will be populated as the ANALYZE and ARCHITECT phases are developed.

```
projects/
└── (future)
    ├── frameworks/
    ├── templates/
    └── patterns/
```

---

### `docs/` — Maintainer Documentation

**Purpose:** Contains documentation for repository maintainers, including standards, governance, and evolution strategies.

```
docs/
└── Repository-Standards.md
... (future)
   ├── CONTRIBUTING.md
   └── RELEASE-NOTES.md
```

---
### `...` — Designed to Grow

Additional top-level folders may be added as the SQLVerse evolves:

```
Future top-level folders (not yet created):
   ├── skill-tree/
   ├── characters/ — SQLVerse character scenarios. The registry itself lives in core/cast/
   └── templates/
```

---
### 📂 The Repository: A Panoramic View

The following tree shows the complete structure of the SQLVerse repository, including all current and future additions.

```text
sqlverse-foundation/
│
├── README.md
│
├── core/
│   ├── SQLVERSE_BUSINESS_MULTIVERSE.md
│   ├── 00-SQLVerse-Business-Suite-Guide.md
│   │
│   └── cast/
│       └── CAST_OF_CHARACTERS.md
│
├── resources/
│   ├── data-models/
│   │   ├── flagship-universes/
│   │   │   ├── 1-e-store/
│   │   │   │   └── ...
│   │   │   ├── 2-hospital-planet/
│   │   │   │   └── ...
│   │   │   ├── 3-real-estate-planet/
│   │   │   │   └── ...
│   │   │   └── 4-finverse/
│   │   │       ├── ...
│   │   │       └── satellites/
│   │   │           ├── L3-fraud-detection/
│   │   │           ├── L3-credit-cards/
│   │   │           ├── L3-portfolio-management/
│   │   │           └── L3-international-transfers/
│   │   │
│   │   ├── mini-universes/
│   │   │   ├── L1-airlines-management/
│   │   │   ├── L2-hotel-management/
│   │   │   ├── L2-asset-management/
│   │   │   ├── L2-individual-insurance/
│   │   │   ├── L2-vehicle-insurance/
│   │   │   └── L3-manufacturing/
│   │   │
│   │   └── universe-evolution/
│   │       ├── README.md
│   │       ├── HANDOFF_PROCEDURE.md
│   │       ├── templates/
│   │       ├── level1-resolved-datasets/
│   │       ├── 1-e-store/
│   │       ├── 2-hospital-planet/
│   │       ├── 3-real-estate-planet/
│   │       └── 4-finverse/
│   │
│   └── architecture/
│       ├── data-gap-audit/
│       │   ├── DATA_GAP_AUDIT_FRAMEWORK.md
│       │   └── DATA_DEFICIT_NOTE_TEMPLATE.md
│       │
│       ├── architectural-gap-framework/
│       │   └── SQLVERSE_ARCHITECTURAL_GAP_FRAMEWORK.md
│       │
│       └── analytical-framework-for-business-data-evolution/
│           ├── 01-FRAMEWORK/
│           │   └── SQLVERSE-ARCH-FW-001.md
│           └── 02-PATTERNS/
│               └── GRAIN/
│                   └── STRUCTURED_GRAIN_ANALYSIS_PATTERN.md
│
├── projects/
│   └── (future)
│
└── docs/
    └── Repository-Standards.md
```
---

## 🌌 Universe Classification

### 🏛️ Flagship Universe

A **Flagship Universe** is a core business domain that spans the entire learning journey. It has its own business identity, blueprint, schema, database, walkthroughs, and case studies. It is designed to evolve across Levels 1, 2, and 3.

**Examples:**
- E‑Store
- Hospital Planet
- Real Estate Planet
- FinVERSE

**Key Mental Model:** Core world. Spans all levels. Complete identity.

---

### 🛰️ Satellite

A **Satellite** is an extension of a Flagship Universe. It cannot exist independently because its entities, relationships, and business rules depend on the flagship. It deepens domain knowledge without creating a new world. A change that only extends existing core tables is a core evolution, recorded in `universe-evolution/`, not a satellite.

**Examples:**
- Fraud Detection → Extends **FinVERSE**
- Insurance Claims → Extends **Hospital Planet**
- Mortgage Processing → Extends **Real Estate Planet**

**Key Mental Model:** Same world, deeper layers.

**Sentence:** *"A Satellite extends a Flagship Universe."*

---

### 🪐 Mini-Universe

A **Mini-Universe** is a completely independent business world. It has its own business vocabulary, stakeholders, workflows, schema, and database. It can be studied without knowing any flagship universe. A Mini-Universe that a flagship acquires keeps its folder. The integration is recorded in the acquiring flagship's evolution folder, and the acquired world's artifacts are never copied.

**Examples:**
- Airline Management
- Hotel Management
- Manufacturing
- Logistics
- Insurance

**Key Mental Model:** New world, same logic.

**Sentence:** *"A Mini-Universe stands on its own."*

---
### 🔍 Case-Study Classification

Two vocabularies describe a case study, and both apply.

- The **Architectural Gap Framework** classifies the case study as a Schema Satellite, a Requirement Satellite or a Core Case Study. The case-study map uses this classification.
- **FW-001 Section 4** names the gap itself with one of six gap classes. Each case's file 03 sets its primary forensic gap.

In a case-study classification, Satellite classifies a case study. It is not the repository satellite defined above, which is a folder. FW-001 Section 4 shows how the two vocabularies relate.

---

## 🏷️ Naming Conventions

| Type | Location | Naming Pattern | Example |
|------|----------|----------------|---------|
| **Flagship Universe** | `flagship-universes/` | `{number}-{name}` | `1-e-store` |
| **Satellite** | `flagship-universes/{number}-{name}/satellites/` | `L{level}-{name}` | `L3-fraud-detection` |
| **Mini-Universe** | `mini-universes/` | `L{level}-{name}` | `L1-airlines-management` |

### Folder Naming

| Type | Pattern | Example |
|------|---------|---------|
| Flagship Universe | `{number}-{universe-name}` | `1-e-store` |
| Satellite | `L{level}-{domain-name}` | `L3-fraud-detection` |
| Mini-Universe | `L{level}-{domain-name}` | `L1-airlines-management` |

### File Naming

| Type | Pattern | Example |
|---|---|---|
| Blueprint | `{Universe}_Blueprint.md` | `Hospital_Planet_Blueprint.md` |
| Schema Guide | `{Universe}_Schema.md` | `Hospital_Planet_Schema.md` |
| Database | `{universe}.db` | `hospital_planet.db` |
| Baseline script | `{db-stem}_v{version}.sql` | `finverse_v1.0.1.sql` |
| Resolved dataset | `{universe}_level{L}_resolved_v{version}.db` | `finverse_level1_resolved_v1.2.db` |
| Evolution Blueprint | `{Universe}_Evolution_Blueprint.md` | `FinVERSE_Evolution_Blueprint.md` |
| Evolution Record | `{Universe}_Evolution_Record.md` | `FinVERSE_Evolution_Record.md` |

`{db-stem}` is the database file name without .db. E-Store keeps its ACQUIRE name `level1_estore_apply.db`, so its resolved dataset is `estore_level1_resolved_v1.2.db`.

---
## 🔖 Foundation Versioning Standard

This standard applies to every universe database, baseline or resolved.

| Version | Meaning | Table definitions |
|---|---|---|
| `v{L}.0` | The first build of Level L. `v1.0` is the original baseline. | Original, or the first migration of the Level |
| `v{L}.{N}` | Each approved schema-changing resolution inside Level L, in merge order | Changes |
| `v{L}.{N}.{x}` | A data-defect patch of that version | Identical: values only |
| No version | A requirement case (Contract B), or Business Evolution requirements | Unchanged |

**Rules**

1. The major number is the Level. The minor number follows the merge order inside the Level.
2. A patch changes values only: never a table, column, key or constraint. The original build is preserved.
3. The flagship databases are never modified. A patch is applied only when a resolved dataset is built.
4. Each version rebuilds from its predecessor plus the migration, and is verified by logical checksum before it merges.
5. Where two cases change one table, the merge order is recorded in the Evolution Record.
6. The same rule applies to every universe.

Example: FinVERSE runs v1.0, v1.0.1, then v1.1 and v1.2 (Cases 06 and 08, in merge order), then v2.0 when Level 2 begins. Hospital Planet's Inpatient Blackhole is v1.1, flagged structural.

---

## 🔢 Flagship Numbering Convention

| Number | Universe | Why |
|--------|----------|-----|
| **1** | E-Store | Familiar operational thinking — students already understand customers, products, orders |
| **2** | Hospital Planet | Empathetic thinking — richer relationships, ethical context, critical workflows |
| **3** | Real Estate Planet | Emotional + analytical thinking — ambiguity, branching workflows, complex decisions |
| **4** | FinVERSE | Enterprise analytical thinking — precision, governance, systems thinking |

**The numbers encode the pedagogical progression.**

| Transition | Complexity Shift |
|------------|------------------|
| 1 → 2 | More entities, richer relationships, ethical context |
| 2 → 3 | More tables, branching workflows, ambiguous outcomes |
| 3 → 4 | Enterprise‑scale systems, regulatory constraints, precision demands |

---

## Domain Ownership Principle


Every artifact — Blueprint, Schema Guide, Database, Walkthrough, Case Study, Satellite, or Mini‑Universe — belongs to:

**Exactly one and only one parent business domain.**

**Artifacts are never duplicated** across multiple universes.

- When a capability **extends** an existing universe, it becomes a **Satellite.**
- When it introduces a **new business domain**, it becomes a **Mini‑Universe.**

---

## 🗺️ Universe Classification Decision Flow

Use this walkthrough to determine exactly where a new domain belongs in the SQLVerse repository.

---

**Start here:**

> *"I want to add a new domain."*

**Ask yourself:**

> *"Does this domain depend on, extend, or directly enhance an existing Flagship Universe?"*

---

### ✅ YES — It is a **Satellite**

If the domain requires the parent flagship's core entities, shares its business logic, or is a natural vertical expansion of that world, it is a **Satellite**.

**Examples:**
- Fraud Detection → Extends **FinVERSE**
- Insurance Claims → Extends **Hospital Planet**
- Mortgage Processing → Extends **Real Estate Planet**

**Action:**
Place it inside the parent Flagship's `satellites/` folder:

```
flagship-universes/4-finverse/
    └── satellites/
        └── L3-fraud-detection/
```

**Naming Rule:** Use `L{level}-{domain-name}` (e.g., `L3-fraud-detection`).

---

### ❌ NO — It is a **Mini-Universe**

If the domain is a completely independent business world with no structural dependency on any flagship, it is a **Mini-Universe**.

**Examples:**
- Airline Management → No relationship with E‑Store, Hospital, Real Estate, or FinVERSE
- Hotel Management → Standalone hospitality ecosystem
- Manufacturing → Independent production domain

**Action:**
Place it directly under `mini-universes/`:

```
mini-universes/
    └── L1-airlines-management/
```

**Naming Rule:** Use `L{level}-{domain-name}` (e.g., `L1-airlines-management`).

---

## 📝 Quick Reference Guide

| If you want to add... | It is a... | Place it here... |
|-----------------------|------------|------------------|
| Credit Cards (extends FinVERSE) | 🛰️ **Satellite** | `flagship-universes/4-finverse/satellites/` |
| Pharmacy Management (extends Hospital Planet) | 🛰️ **Satellite** | `flagship-universes/2-hospital-planet/satellites/` |
| Airline Management | 🪐 **Mini-Universe** | `mini-universes/` |
| Hotel Management | 🪐 **Mini-Universe** | `mini-universes/` |
| Fraud Detection (extends FinVERSE) | 🛰️ **Satellite** | `flagship-universes/4-finverse/satellites/` |
| Logistics | 🪐 **Mini-Universe** | `mini-universes/` |
| International Transfers (extends FinVERSE) | 🛰️ **Satellite** | `flagship-universes/4-finverse/satellites/` |
| A change to existing core tables | **A core evolution (an ADR), not a satellite** | `universe-evolution/` |

---

## 🤝 Contribution Guidelines

Even if only one person contributes, the rules are documented to ensure consistency:

1. **New domains** follow the Decision Flow to determine placement.
2. **Satellites** live inside their Flagship parent's `satellites/` folder.
3. **Mini‑Universes** live in `mini-universes/`.
4. **File names** follow the established naming standards.
5. **Versioning** follows the Foundation Versioning Standard.
6. **New top‑level folders** are added to the `...` list and documented here.
7. **Evolution records** follow the handoff procedure. Databases other than resolved datasets are never stored under `universe-evolution/`.

---
## 🚀 Repository Evolution Strategy

The SQLVerse repository is designed to evolve alongside the learner.

| Level | What Changes | Examples |
|-------|--------------|----------|
| **Level 1** | Core artifacts are established — Blueprint, Schema Guide, and Database for each flagship universe. Approved case-study resolutions are assembled into Level 1 resolved datasets. | E‑Store, Hospital Planet, Real Estate Planet, FinVERSE |
| **Level 2** | Starts from the Level 1 resolved datasets. Acquired worlds are integrated, own products are developed, additive changes are made. | Three acquired worlds integrated and an own Debit card added to FinVERSE; Insurance Claims added to Hospital Planet |
| **Level 3** | Enterprise‑scale extensions. Advanced analytical frameworks. Portfolio risk modelling, predictive analytics, and complex system governance. | Credit Cards, Fraud Detection, International Transfers and Portfolio Management added to FinVERSE; Predictive Patient Outcomes added to Hospital Planet |

---

## 🚀 Future Expansion Strategy

The repository is designed to grow. The `...` at the top‑level signals that new folders can be added without restructuring:

- `skill-tree/` — The Skill‑Tree database and extraction workflows
- `characters/` — SQLVerse characters (Arjun, Geetha, Raj, etc.) and their scenarios. The registry itself lives in `core/cast/`.
- `templates/` — Project templates, report templates, query templates

When a new top‑level folder is added, only this document needs to be updated — the Manifesto, the Guide, and the README remain stable.

---

## 🏛️ Summary Table

| Type | Core Concept | Relationship | Schema | Lifecycle | Location | Naming | Example |
|------|--------------|--------------|--------|-----------|----------|--------|---------|
| **Flagship Universe** | Core business world | Spans all levels | Complete, own schema | Entire course | `flagship-universes/` | `{number}-{name}` | `1-e-store` |
| **Satellite** | Domain expansion of a flagship | Lives inside flagship | Extends flagship schema | Introduced when the parent Flagship Universe expands. | `flagship-universes/{number}-{name}/satellites/` | `L{level}-{name}` | `L3-fraud-detection` |
| **Mini-Universe** | Independent business world | Standalone | Own schema | Introduced for specialised concepts | `mini-universes/` | `L{level}-{name}` | `L1-airlines-management` |

---
*This document is the **authoritative reference** for **repository organisation** and should be **updated** whenever the **repository structure evolves.***

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Repository Standards | Level 1 | Foundation**
