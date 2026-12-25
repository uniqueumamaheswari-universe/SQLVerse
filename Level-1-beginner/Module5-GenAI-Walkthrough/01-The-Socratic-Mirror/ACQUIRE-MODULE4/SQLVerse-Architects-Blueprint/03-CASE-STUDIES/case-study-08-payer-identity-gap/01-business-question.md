# 🗄️🤖 SQL & GenAI Course
**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

# Case Study 08: The Payer Identity Gap

## 01 — The Business Question

**Document Type:** Case Study, Contract Type A (Schema Evolution)
**Version:** 1.0
**Status:** DRAFT
**Domain:** FinVERSE
**Location:** `SQLVerse-Architects-Blueprint/03-CASE-STUDIES/case-study-08-payer-identity-gap/`
**Governing Standard:** `SQLVERSE-ARCH-FW-001`

*This case study stands on its own. It begins with a business request and uses the FinVERSE data as it stands today.*

> **Illustrative scenario.** Loan 8 and Lakshmi Rao are drawn from the FinVERSE dataset. Mohan Rao and the dispute about who made a payment are invented for this case study.

---

## 🎬 Step 01: The Business Pressure

> **Monday, 31 March 2025. 09:40. Credit Operations, FinVERSE.**

Jessica Lee is a Credit Officer. She has a phone in one hand and a loan file in the other.

The loan is loan 8: 600,000 at 9.5% over 36 months, approved on 2025-02-01. The file shows two payments of 16,000 against it. One was completed on 2025-03-01, by bank transfer. The other, dated tomorrow, is pending.

The monthly reminder for tomorrow's payment went out this morning, to Lakshmi Rao.

Lakshmi calls first. She wants to be sure March was credited. "I paid that," she says.

Forty minutes later a second call comes in. Mohan Rao says he is Lakshmi's co-borrower on the loan. He paid March, he says, from his own account, and he would like that recorded.

Jessica puts both calls on the same note. Then she asks her team lead a question.

"Who actually paid March?"

Nobody on the floor can say.

This is not the first time. Once a month, Credit Operations sends a reminder and a statement for each loan. For joint loans, the team has often been unable to say, with confidence, whose repayment it is looking at.

| Pressure | What it looks like on the floor |
|---|---|
| **Conflicting claims** | Two borrowers each say they paid. The team cannot say which is right. |
| **Statements say too little** | A borrower asks what *she* has paid. The team can only describe what the loan has received. |
| **Disputes take too long** | Each call is settled by hand, from emails and bank slips. |

---

## 🎯 Step 02: The Business Question

The Head of Credit Operations puts the request in one line.

> **"For every joint loan, show who is on it, and who made each payment."**

Three smaller questions sit inside it:

1. Who are the borrowers on a given loan?
2. For each payment that has been made, which borrower made it?
3. For each borrower, what is the total they have paid?

The third follows from the first two. If those are answered, it needs no separate source fact.

Jessica starts with the loan on her desk. If the team can answer it for loan 8, the same answer can be given for every other joint loan.

---

## 🧾 Step 03: The Required Fact

State the fact before looking for it.

| | |
|---|---|
| **The fact the business needs** | For each payment that has been made, **the person who made it**. A pending payment has no payer yet. |
| **Supporting fact** | For each loan, **every person who is a borrower on it**. |
| **What the facts must support** | Reminders to the right person, statements that match what each borrower has done, and a record that settles a dispute. |

These are two different facts. One is about a loan and the people on it. The other is about a payment. Answering one does not answer the other.

A word on terms. A **payment** is money received. An **instalment** is an amount that falls due on a schedule. This case study says "payment" for money received. File 02 checks what the rows of the current table actually mean.

---

## 📐 Step 04: The Required Grain

Every investigation in the Blueprint begins with one question.

> **"What does ONE row represent?"**

This is the Grain-First question. Its formal expression is **Invariant I, The Grain Invariant**, in [Part 3C-3, Invariants and Guardrail](../../02-GRAIN-FOUNDATIONS/03C-3-invariants-and-guardrail.md).

Apply it to what Credit Operations wants to see.

| The answer the business wants | One row of it is... | Kind |
|---|---|---|
| **Who is on the loan?** | One borrower on one loan | A fact to record |
| **Who made what?** | One payment, attributed to the person who made it. *(To be tested: can one payment have several payers?)* | A fact to record |
| **What has each borrower paid?** | One borrower on one loan, with the total paid | A result to produce, calculated from the facts above |

A reporting grain does not have to be the grain at which a fact is stored. The third row is calculated from the second.

Write the first one down in a sentence before reading on: *"One row is one borrower on one loan."* The investigation in the next files tests whether the data can produce rows of that meaning.

---

## 🧠 Hold This Question

Do not open the schema yet. Before you do, answer in your own words:

- Two people share a loan. What would you expect the data to say about the **loan**, about each **person**, and about each **payment**?
- If a payment arrives from one of them, where in your picture of the data does that fact live?
- Can one payment come from more than one borrower? What would you ask the business before deciding?

Keep your answers. File 02 asks you to compare them with what the current model records.

---

## 📋 What This File Does Not Do

- It does not examine the tables.
- It does not say whether the question can be answered.
- It does not propose a design.

Those belong to the files that follow, in order.

---

**Next:** [02, Current Schema Analysis](02-current-schema-analysis.md)
*The question is clear, and the grain is stated. What does the current model record about a loan, the people on it, and the payments made against it?*

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Case Studies | 08 — The Payer Identity Gap | 01 — The Business Question**