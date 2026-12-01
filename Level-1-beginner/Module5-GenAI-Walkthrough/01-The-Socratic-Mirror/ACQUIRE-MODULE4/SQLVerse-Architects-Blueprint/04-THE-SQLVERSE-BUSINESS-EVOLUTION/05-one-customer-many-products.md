
# 🗄️🤖 SQL & GenAI Course

**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

*Continues from [04, The Customer Passport](04-the-customer-passport.md). One identity now stands behind every product a person holds; this chapter asks what the business can know and offer once it can see them.*

---
# One Customer, Many Products

> **Day 31. 11:00. The corner booth. A fourth chair.**

Raj has invited someone new. Simon is the CFO of a consultancy firm, a friend of Raj's wife, and he has been asked for one thing: to be the person who does not trust the numbers yet.

"I'm told you can now count people," Simon says, sitting down. "Show me."

Arjun, the CTO, turns the whiteboard around.

---

## Predict

> **Before you read on:** Part 3 of Relational Mathematics showed three customers and three products as nine pairs, and said each customer appears three times. If a business wanted to find its cross-selling opportunities, which of those pairs would it look at: the ones that exist, or the ones that do not?

---

## The grid

You draw it from the Passports, not from the three companies' records. Three verified people, five product lines. *Illustrative.*

| | Demat | Term insurance | Vehicle insurance | Health insurance | Savings account |
|---|---|---|---|---|---|
| **PP-000412** (the 1984 Kavitha) | held | held | held | · | · |
| **PP-000413** (the 1991 Kavitha) | · | · | · | held | · |
| **PP-000520** (Shazia, a new savings customer) | · | · | · | · | held |

"Fifteen boxes," Simon says. "Five filled."

"Fifteen possible pairings," you say. "Five real ones. Ten that are not."

Geetha leans in. "You have seen this grid before."

You have. It is the nine-pair example from Part 3, §4, grown up. Three customers and three products made nine pairs, and a sentence said the repetition would matter again. Then the customers were an illustrative set. Now they are three verified people, and the products come from three different companies and from FinVERSE's own core.

```mermaid
flowchart LR
    A["Space of possibility<br/>3 people × 5 products<br/>15 pairings"] --> B["Held<br/>5 pairings<br/>this is reality"]
    A --> C["Not held<br/>10 pairings<br/>these are the candidates"]
```

---

## The attempt: count the customers

Simon takes the marker. "How many customers does the enterprise have?"

You join the people list to the holdings, one row per pairing that exists.

| passport | holds |
|---|---|
| PP-000412 | Demat |
| PP-000412 | Term insurance |
| PP-000412 | Vehicle insurance |
| PP-000413 | Health insurance |
| PP-000520 | Savings account |

"Five rows," Simon says. "Five customers."

"Five holdings," you say. "Three people."

He looks at the first three rows. "She is counted three times."

"Once per product. A join gives each person one row for every pairing she is in. The row count counts pairings. To count people, you have to ask for each person once."

Geetha says it the way a bank would. "Five holdings is what the query returned. Three people is what the business needs. That gap is the whole meeting."

You add one more distinction, because it will matter later. "A holding here is a person paired with a product line. Behind it sits one or more source records, the actual policies and accounts. Gopal Das, with a truck policy and a bike policy is still one pairing with Vehicle insurance. Pairings, records and people are three different things to count."

There are two different associations in play. The Passport link connects a source record to a person. A holding connects a person to a product line, and it follows from those links. Chapter 04's link is the first. The grid shows the second.

Simon writes two numbers: **5 holdings, 3 people.** He underlines neither.

---

## The two roles

Simon is not finished. He has been reading the sample.

"One more thing. Suppose someone is a customer in her own right, and is also named as the nominee on someone else's policy. Or a joint applicant on a loan her husband took. Is she two customers?"

Arjun answers before you do. "She is one person with two roles."

"Where do you record the role?"

You think of Part 4. "On the pairing. Rahul Rao was the primary applicant on his own loan and a joint applicant on Divya's. The role was never a property of Rahul. It was a property of the pairing between Rahul and that loan."

You draw it, using the people from Part 4.

```mermaid
flowchart LR
    R["Rahul Rao<br/>one person, one row"]
    D["Divya Rao<br/>one person, one row"]
    L1["LOAN-490"]
    L2["LOAN-503"]
    R -->|"primary applicant"| L1
    R -->|"joint applicant"| L2
    D -->|"primary applicant"| L2
```

"One person, two arrows, two different roles," Simon says. "And the loan has two people on it, each with her own role."

"A person is one row. A role is a fact about a link."

He nods slowly. It is the first agreement he has offered.

The nominee case works the same way. The nominee relationship belongs to a person and a particular policy. It is a different kind of pairing from a joint application, but the rule is the same: the role lives on the link, not on the person.

---

## The space of possibility, and the candidates

Raj has been waiting. "Now the thing I came for. What could we offer her?"

You go back to the grid.

"Fifteen pairings. Five are held. Ten are not."

> **Candidates = all possible pairings − the pairings that are held**

Simon reads it twice. "That is a difference."

"It is Part 2, applied to pairs. The grid is the space of possibility. The held pairs are the part that became real. The candidates are what is left."

"And where do the holdings come from?" Raj asks.

 "From the records and the Passport links together. Each source record is linked to one person, and each record is a policy or account in one product line. If a person has at least one linked record in a product line, she holds that product. Browsing a product creates no record, so it creates no holding."

Arjun adds the part nobody asked for. "The grid is fifteen because we chose five products. Suppose we add Mutual Funds from Meridian. Three people times six products is eighteen. Three new possible pairings, none of them held yet."

"And the people?" Simon asks.

"That depends on how the business grows. If FinVERSE builds a new product itself, the grid gains a column, and a few new customers arrive one at a time. If it acquires a company, it can gain both: new products and a whole population of new people at once. Both enlarge the space. They do not enlarge it the same way."

---

## Choosing offers without making a fool of yourself

Geetha taps the ten candidates.

"Possible is not the same as sensible. Offer a vehicle policy to someone who owns no vehicle and you have made a fool of us."

"So the difference gives us candidates," Raj says. "Not offers."

"Candidates are what the data says is *not held*," you say. "Whether to offer one is a second question, and the business answers it from facts it can see." You write the two checks the team agrees on. *Illustrative.*

| Check | Question | Example |
|---|---|---|
| **A needed fact is missing** | Does the product depend on a fact the record does not carry? | A vehicle offer depends on a vehicle. Nothing on record shows one for PP-000413 or PP-000520. That is not proof they have none, so the team asks rather than assumes. |
| **An undecided record may already be hers** | Could a record still in the held queue already be this holding? | One of the eleven held cases is a Lifeline health policy in another name that shares PP-000412's mobile and has no birth date. It may be hers. Until it is resolved, offering her Health risks the duplicate offer from chapter 03. |

Run the two checks over the ten candidates.

| Passport | Candidates | Held back | Left to consider |
|---|---|---|---|
| PP-000412 | Health, Savings | Health (an undecided record may already be hers) | Savings |
| PP-000413 | Demat, Term, Vehicle, Savings | Vehicle (a needed fact is missing: ask first) | Demat, Term, Savings |
| PP-000520 | Demat, Term, Vehicle, Health | Vehicle (a needed fact is missing: ask first) | Demat, Term, Health |

"Ten candidates, three held back, seven to consider," Simon says.

"Seven worth a conversation," you say. "Not seven offers. A person who has just opened a savings account may not want four more products this week. That is judgement, and it belongs to people, not to the query."

```mermaid
flowchart LR
    A["Space of possibility<br/>15 pairings"] -->|"remove the held"| B["Candidates<br/>10"]
    B -->|"hold back where a fact is missing<br/>or a record is undecided"| C["Worth considering<br/>7"]
    C -->|"business judgement"| D["Offers actually made"]
```

Raj looks at the last box. "That one is not a query."

"No. Everything to its left is data. The last step is a decision."

---

## Business synergy: from possibility to value

Simon taps the last box again.

"You have shown me what we could offer. What I still don't see is why three companies together are worth more than three companies apart."

"A deal does not create that," Geetha says. "It only makes it possible. The value comes from how the businesses work together afterwards."

"Then show me one," Simon says.

You put four plays on the whiteboard. *Illustrative.* Each is a small expression over the holdings.

| Play | The idea | A signal, not proof | What the business must still know | As a set expression |
|---|---|---|---|---|
| **1. The person** | A woman like Divya Rao holds a home loan. Offer her term insurance. If she already holds a policy, review whether its cover still suits her loan. | A loan being repaid suggests regular income. It does not prove it. | Whether she already holds cover, and whether it suits her | Her loan holding, minus her term holding |
| **2. The cohort** | The same idea for every loan holder. For those who already hold term cover, offer a review instead. | As above | The size of cover against the loan | Loan holders − Term holders, and separately Loan holders ∩ Term holders |
| **3. The bundle** | For someone who has shown interest in a vehicle, offer a vehicle loan and vehicle insurance together, fast-tracked (say, three days) at a lower price, because her identity is already established. Product checks still apply. | Interest, not the absence of a vehicle | That she actually wants one. Her interest is a separate fact from any holding | People with no vehicle holding ∩ People who showed interest |
| **4. The first bundle** | For a verified person who holds only one product, offer Savings and Demat together at an attractive price. | One product so far | Whether she wants either | The people who hold exactly one product, as in Part 2, §3.10 |

"Play 3 is the careful one," Geetha says. "Absence of a vehicle is not a reason to sell her one. Her interest is."

"And Play 4 only works for people we have verified," you say. "A person without a Passport is not on the list yet."

Simon reads down the last column. "Each play is a difference or an intersection."

"Every one. The mathematics finds the people. The business facts decide who is worth asking."

Raj names what the plays are for:

**Lower cost:** Identity is established once, not again for every product, where the product allows it.

**New value:** A bundle did not exist before. 

**Better marketing:** One list replaces three. 

"If it works, a better return," concludes Raj.

"If it works," Simon says. "I will want to see it measured."

"So will we," Geetha says.

Arjun adds the boundary. "The Passport makes each of these *possible*. It does not make any of them *work*. That takes strategy, product and operations. Each product keeps its own checks and eligibility rules."

---

## The lens

This is the mathematics, and you have met all of it. Each idea is doing a different job in this chapter.

| Idea | Where you met it | What it does here |
|---|---|---|
| **Cartesian product** | [Relational Mathematics, Part 3, §4, Cartesian Product](../01-RELATIONAL-MATHEMATICS/03-tuples-relations.md#4-cartesian-product) | The grid is the space of possibility: every person paired with every product. |
| **Association** | [Relational Mathematics, Part 4, §7, Association](../01-RELATIONAL-MATHEMATICS/04-associations.md#7-association--relationship) | Holdings are person–product pairings that follow from the Passport links. A role belongs to the pairing. |
| **Difference** | [Relational Mathematics, Part 2, §3.4, Difference](../01-RELATIONAL-MATHEMATICS/02-set-operations.md#34-difference) | Candidates are the possible pairings minus the held ones. |
| **Exactly one** | [Relational Mathematics, Part 2, §3.10, The Business Investigation](../01-RELATIONAL-MATHEMATICS/02-set-operations.md#310-the-business-investigation) | Play 4: the people who hold exactly one product, composed from union, intersection and difference. |
| **Bag** | [Relational Mathematics, Part 5, §8.2, Widening the lens](../01-RELATIONAL-MATHEMATICS/05-bags.md#82-widening-the-lens) | Five rows and three people are the same lesson as rows against distinct values. |
| **Grain** | [Grain Foundations, Part 1, Grain Basics](../02-GRAIN-FOUNDATIONS/01-grain-basics.md#01--grain-basics) | After the join, one row is one holding, not one person and not one source record. |

One boundary matters. The difference is exact only if the possible pairings and the held pairings come from the same universe of people and products. A candidate is a fact about data. An offer is a decision about people.

**That is the fifth thing this folder shows. The nine-pair example in Part 3 was this cross-sell all along. Possibility is the grid, reality is what the customers hold, and what the business could offer lies between, filtered by judgement.**

---

## The decision

| | |
|---|---|
| **Decision 1** | Count people from the people list. Count source records from the records. Count holdings as person–product pairings derived from the links. Never answer a customer question from a joined table without saying which is being counted. |
| **What it costs** | Every report names its grain, and a single headline number is no longer enough. |
| **What it buys** | A person is counted once however many products she holds, and a role belongs to the pairing. |
| **Decision 2** | Treat candidates as data and offers as decisions. Hold a candidate back when a needed fact is missing or an undecided record may already be hers, and leave the final choice to people. |
| **What it costs** | Fewer offers than the grid suggests, and a person has to review the rest. |
| **What it buys** | No offer for a product she cannot use or may already hold. The business is not made a fool of by its own query. |
| **Decision 3** | Treat every play as a hypothesis. Look for a signal of interest, not only an absence, and measure the result before extending it. |
| **What it costs** | Slower rollout and more measurement. |
| **What it buys** | Offers that follow what a person wants, and a measured result for each play. |

Simon caps the marker.

"I came to doubt the numbers," he says. "I still doubt them. But I can see what each one is counting, and that is more than I expected."

Raj does not say what he decides. He says only: "Three companies, one number per person, and a grid that can grow. If it is all true, the enterprise is not what it was last month."

"What is it?"

He looks at the whiteboard for a while. "I want to know what we would be able to see in a year. About how it all came to be."

---

### 💎 DESIGNER'S PERIGON

*Where the mathematics becomes the choice.*

Synergy is not what a deal gives you. It is what the businesses can do together, and that has to be built and measured.

The Passport lets the enterprise recognise one person across three companies. It does not tell the enterprise what that person wants. And it cannot see anyone who has not yet walked through the door. Every play above works inside the verified population, using known holdings to find gaps. Relying on that population alone caps growth.

Cross-selling grows the relationship with the people the enterprise already knows. Reaching new people grows the customer universe itself. There are three groups, and they are not the same:

| Group | Who they are | How the enterprise reaches them |
|---|---|---|
| **Existing customers** | Verified people with a Passport | The plays above |
| **Known prospects** | People whose interest has been seen but who are not yet customers | A follow-up on the interest they showed |
| **New prospects** | People outside everything the enterprise knows | Marketing campaigns |

Two mechanisms widen the horizon.

- **Campaigns for new prospects.** Offers designed for different groups of people, such as different stages of life and different budgets, so that a stranger's first product is one that fits. Income alone does not decide suitability. A campaign needs a real need, an eligibility check and the person's consent.
- **Referrals.** A customer from one of the acquired companies who introduces a friend or relative is a bridge to a new household. The reward is credited to the referrer's Passport only when the person she introduced has been verified and has actually bought a product. A click or an enquiry earns nothing, for the same reason browsing a product creates no link. A referral scheme also keeps acquired customers aware of every product the enterprise adds, instead of staying inside the one they first bought.

**The enterprise must grow beyond the people it already knows.**

Four questions to keep:

- Which of the four plays would you try first, and what would you measure?
- Which would you refuse, and why?
- Which needs a fact the records do not yet carry, and what would you need to know to ask for it?
- What offer, or what referral reward, would bring in a household that holds no Passport today?

---

**Next:** [06, What the Database Remembers](06-what-the-database-remembers.md)
*The grid, the links and the Passport are in place. What does the enterprise now hold about how it got here?*

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Business Evolution | 05 — One Customer, Many Products**