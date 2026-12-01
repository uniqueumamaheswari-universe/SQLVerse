
# 🗄️🤖 SQL & GenAI Course

**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

*Continues from [03, One Person, Many Records](03-one-person-many-records.md). This chapter asks what shape a link must have so that proving it changes nothing it points to.*

---

# The Customer Passport

> **Day 24. 14:00. The corner booth, a whiteboard borrowed from the kitchen.**

The held queue is down to eleven cases. They are not the Menon records. Those are settled: the scanned RoadSure form carried a date of birth matching the 1984 Kavitha, and `RS-77120` was linked. The eleven are other people in the sample, still waiting for evidence. Raj has stopped asking how many people there are and started asking the next question, the one he asked at the end of the last meeting.

"If we link them," he says, "what does the customer see?"

Geetha answers first, as a banker would. "One customer. One relationship. One statement."

"One table," Raj says. "One row per person. Everyone from the three companies poured into it. Clean. Seamless."

Arjun, the CTO, does not look up from the whiteboard. "Let's try it."

---

## Predict

> **Before you read on:** Suppose all three companies' records are poured into one table, one row per person. Kavitha has three records with three spellings of her name. Which spelling goes in the row? And what happens to the other two?

---

## The attempt: one table

You build the table on the whiteboard, as quickly as Raj described it.

| person | name | date of birth | mobile |
|---|---|---|---|
| 1 | Kavitha R. Menon | 12-Mar-1984 | 98400 11122 |
| 2 | Kavitha Menon | 03-Aug-1991 | 90030 55871 |

Two rows, two people. Raj nods. It looks like the answer.

"Now ask what each company needs," Arjun says. "Meridian's statement goes out under MAM-20417."

"That key is not in the table," Geetha says.

"Exactly. Meridian still looks up MAM-20417. Lifeline still looks up LL/T/0093381. RoadSure still looks up RS-77120. We have built a table that cannot tell any of them which record belongs to which person."

"We can keep the old keys as columns."

"One column per company. Three today, four next year, five the year after. That is a table that grows every time the business does."

You add the worst case yourself, because it is your job to.

"Last week's wrong merge. Suppose we had built this table from that mistaken link. The combined row would hold one spelling, one date of birth, one mobile, and the other woman's details would be gone from our consolidated view. To undo it, we would need the original records, and the table gives us no way back to them."

Nobody speaks for a moment.

"That is what *seamless* costs," Arjun says. "It is a word for the press release. The work is in what you keep."

---

## The idea

Arjun wipes the whiteboard and starts again, differently.

"Think about a passport," he says. "It does not replace your birth certificate, or your bank record, or your driving licence. Each of those is still held by whoever issued it, under its own number. The passport is one more thing: a number that says *these records are the same person*. It travels with you. It leaves the originals exactly where they are."

He draws two boxes.

```
  The companies keep their own records, untouched        The people

  Meridian   MAM-20417  ────────────────────┐
                                             ├──►  PP-000412  (the 1984 woman)
  Lifeline   LL/T/0093381 ───────────────────┤
                                             │
  RoadSure   RS-77120  ──────────────────────┘

  Lifeline   LL/H/0044120 ──────────────────────►  PP-000413  (the 1991 woman)
```

"Two things only," he says. "A list of people. And a list of *links*, one for each source record, saying which person it belongs to. The records do not move. The links do all the work."

"I have seen a small version of this problem," he adds. "My brother Ravi runs three shops under one roof. His customers pay in cash, give a phone number only for the loyalty card, and sometimes use a family member's. Three tills. No shared key. He never solved it. He just stopped asking."

Raj looks at the whiteboard for a long time. "So the Passport is the link."

"The Passport is the person's number. The link is how a record earns it."

---

## The two lists

You write them out, because the shape matters more than the names. *Illustrative.*

**People: one row per person.**

| passport | the person |
|---|---|
| PP-000412 | The 1984 Kavitha Menon |
| PP-000413 | The 1991 Kavitha Menon |

**Links: one row per source record.**

| company | source key | passport | decided by | evidence | outcome |
|---|---|---|---|---|---|
| Meridian | MAM-20417 | PP-000412 | Strong rule | Same birth date and mobile | Same person |
| Lifeline | LL/T/0093381 | PP-000412 | Strong rule | Same birth date and mobile | Same person |
| RoadSure | RS-77120 | PP-000412 | Strong rule, after the scanned form | Birth date and mobile | Same person |
| Lifeline | LL/H/0044120 | PP-000413 | Strong rule | Contradictory birth year and mobile | Different person |

> The table shows the state once verification and issuance are complete. The strong rule had already worked out which records belong together.

"Count the rows in each," Arjun says.

"Two people. Four links."

"And what is one row of the second table?"

You answer slowly, because it is the answer that matters. "One source record. Not a person. Not a policy. One thing one company wrote down, and the claim we make about it."

"That is its grain," Arjun says. "People, one row each. Links, one row per record. Different questions, different tables."

---

## What the link is not

Geetha is already testing it.

"Undo the wrong merge."

"Delete the one link row that attached the 1991 policy to the 1984 woman," Arjun says. "Add one that attaches it to her own number. Nothing else changes. Both women's records are exactly as the company wrote them."

"And a record we cannot place?"

"It has no confirmed link. It stays in the held queue. It is still a record. It is just not claimed yet."

"And the next company we buy?"

"New rows in the second table. The first table does not change shape."

Raj turns to you. "Which of these properties is the clever one?"

"None of them," you say. "They all follow from one rule. The link is a separate fact, and a separate fact gets its own row."

---

## The golden key

Arjun puts the marker down and says it plainly.

"The Passport is issued once, after we verify the person. It belongs to her, not to the product or the company she came through. Every product that follows grows under the same number."

Raj raises an eyebrow. "Any product?"

"Any product. A savings account, a loan, a Demat account, a vehicle policy, whatever we add next. Born inside the platform or arriving through an acquisition, the route differs. The standard does not."

You test it with two people. Illustrative.

**Walkthrough A: Shazia, who starts inside FinVERSE.**
She opens a savings account. We verify her, and PP-000520 is issued. Months later she buys term insurance, and the new policy is attached to PP-000520. Later she opens a Demat account, and that is attached to the same number. No matching was needed at any step. Each product is one more link under one identity.

```mermaid
flowchart LR
    A1["Savings Account<br/>(first product)"] -->|verify and issue| PP1(("PP-000520<br/>Shazia"))
    PP1 -->|link| A2["Term Insurance<br/>(later)"]
    PP1 -->|link| A3["Demat Account<br/>(later)"]
```

**Walkthrough B: Kavitha, who arrives with her records.**
She already holds policies at three companies. Her records stay exactly as written. She completes FinVERSE's own verification, which does not simply inherit what the companies once checked. PP-000412 is issued at that moment, and the strong rule's identification — which records belong together — is now recorded as links against her passport. When she later looks at a savings account, she walks in with that number. No second profile is created for her.

```mermaid
flowchart LR
    B1["MAM-20417<br/>Meridian"] -->|link| PP2(("PP-000412<br/>Kavitha"))
    B2["LL/T/0093381<br/>Lifeline"] -->|link| PP2
    B3["RS-77120<br/>RoadSure"] -->|link| PP2
    PP2 -.->|not yet held| B4["Savings Account<br/>(not yet held)"]
```

"Two doors," Raj says.

"One key," Arjun says. "A golden one. She carries it. Every product is a room, and the one key opens all of them."

Geetha adds the caution. "A number that identifies her is not the proof that she is her. How she shows it is a different question, and not one for this table."

"Agreed," Arjun says. "The Passport says who. It does not say prove it."

Underneath, the customer's one key is two lists: people, and links. She sees one number. The schema uses two tables. That is what makes the one number work.

One more distinction, for the next meeting. Holding a product is not the same as being able to see it. A person may browse a product and not own it. Only the products she actually holds appear as links.

---

## The lens

This is the mathematics, and you have met it before.

In [Relational Mathematics, Part 4, §7, Association](../01-RELATIONAL-MATHEMATICS/04-associations.md#7-association--relationship), an association was a relation: a subset of a Cartesian product, holding only the pairings the business had decided were real. The customer and the loan were never merged. A third thing, the pairing, recorded that they belonged together, and it had its own grain.

The Passport is the same structure, one level up.

- The two sets are **records** and **people**.
- The link table is the relation: `R ⊆ Records × People`.
- Among the confirmed links, a record belongs to **at most one** person, and a person may have **many** records. In the shape of Part 4, that is one-to-many, from person to records.
- Each link row is identified by the pair of company and source key. Two companies could issue the same key, so the company belongs in the identity. That is the **composite key** idea from the same section.
- A passport number in a link must exist in the list of people. That is the **foreign key**, stated as a subset: every passport used must be a passport that exists.

You do not need a new idea. You need an old one, applied to a new pair of sets.

The grain, from [Grain Foundations, Part 1, Grain Basics](../02-GRAIN-FOUNDATIONS/01-grain-basics.md#grain-basics), tells you why the design is safe. One row of the people table means one person. One row of the link table means one source record and the claim about it. A query that counts the first table counts people. A query that counts the second counts records. Neither can be mistaken for the other, because their rows mean different things.

**That is the fourth thing this folder shows. The Customer Passport is not a merged customer. It is an association between source records and one identity, and every source record keeps its own.**

---

## The decision

| | |
|---|---|
| **Decision 1** | Do not merge. Keep every company's records exactly as written, and record the identity as a separate link, one row per source record, with the rule and the evidence that made it. |
| **What it costs** | Two lists to maintain instead of one, and every customer question passes through the link. |
| **What it buys** | A wrong merge is one incorrect link removed and the correct one established. A late document is one new link. A new company is more rows. Nothing any company holds is ever overwritten. |
| **Decision 2** | Issue one Passport to every person, at any product, after FinVERSE verifies them. Acquired customers meet the same standard. |
| **What it costs** | Verification has to be done again for some people the acquired companies already checked, and a customer waits for it. |
| **What it buys** | One identity rule for every entry route. No customer is invisible to the enterprise, and every product relationship feeds the same number. |

> Two groups will hold a Passport, under one rule. People already inside the three companies get theirs through the resolution work you have seen. New customers get theirs when FinVERSE has verified them, at whatever product they first open. The route differs. The standard does not.

Geetha writes one word on the whiteboard, under Raj's earlier *seamless*, and does not cross it out.

**Engineered.**

---

> **Day 24. 17:40. The same booth.**

Raj has the whiteboard photographed and does not say what he thinks.

"The customer sees one number," he says at last. "The companies keep what they have. And I can ask who is whose."

"She can ask too," Arjun says. "It is her number. Whichever door she enters, she is recognised, and the number is issued when we have verified her."

"Then here is what I want to know." Raj taps the second box on the board. "One person, one passport, three companies. What do I do with that? What can I offer her that I could not offer when she was three strangers?"

---

**Next:** [05, One Customer, Many Products](05-one-customer-many-products.md)
*One identity now stands behind every product a person holds. What does the business know about what she holds, and what could it offer?*

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Business Evolution | 04 — The Customer Passport**