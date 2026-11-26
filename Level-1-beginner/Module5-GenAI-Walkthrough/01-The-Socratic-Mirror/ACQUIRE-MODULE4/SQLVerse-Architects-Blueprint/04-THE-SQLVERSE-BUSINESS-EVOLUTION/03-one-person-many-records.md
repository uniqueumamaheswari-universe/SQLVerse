
# 🗄️🤖 SQL & GenAI Course

**🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost**

---

*Continues from [02, Three Independent Worlds](02-three-independent-worlds.md). The three rooms cannot be added, only counted. This chapter opens the evidence columns to see which records belong to the same person.*

---

# One Person, Many Records

> **Day 3. 10:00. A meeting room with no window.**

The data stewards have sent the extracts the deal team asked for: every record that carries a name, a date of birth or a phone number. It is still a sample, a few hundred rows each, not the whole book.

Geetha has brought a printout. Arjun, the CTO, has brought a laptop and a rule he repeats twice before anyone sits: nothing is written back to any company's data. You are working on copies.

Raj has brought only the question. *How many people?*

---

## Predict

> **Before you read on:** Take the four records below. Would you say they are one person, two people, three or four? What would you want to see before you were willing to say?

---

## The four records

Here is everything the three companies wrote down about the name Menon. *Illustrative.*

| Company | Key | Name as written | Date of birth | Mobile | Email |
|---|---|---|---|---|---|
| Meridian | MAM-20417 | K. R. Menon | 1984-03-12 | 98400 11122 | (blank) |
| Lifeline | LL/T/0093381 | Kavitha Menon | 12-Mar-1984 | 98400 11122 | kavitha.m@mailbox.example |
| Lifeline | LL/H/0044120 | Kavitha Menon | 03-Aug-1991 | 90030 55871 | kmenon91@mailbox.example |
| RoadSure | RS-77120 | Kavita R. Menon | (blank) | 98400 11122 | (blank) |

Four records. Three spellings of the first name. Two date formats. Three blank cells across the date and email columns.

"Start with what is easy," Arjun says. "Same key?"

"No. Four different keys."

"Same name?"

Geetha reads down the column. "Nearly. Not exactly."

"Then a straight match finds nothing. Every rule that says *equal* fails here."

---

## The attempt: count them the quick way

You try the two obvious counts.

**By record:** four rows, four records. That is `⊎`. It counts every appearance.

**By name:** `Kavitha Menon` appears twice at Lifeline. `K. R. Menon` and `Kavita R. Menon` appear once each. Three distinct strings.

Neither number is the number of people. Four counts records. Three counts spellings. The real answer is something the rows do not say.

---

## The evidence

Arjun turns the laptop around. He has lined the records up by what each company actually wrote.

| Question | Meridian vs Lifeline T | Meridian vs RoadSure | Lifeline T vs RoadSure | Lifeline T vs Lifeline H |
|---|---|---|---|---|
| Same date of birth? | Yes, once the formats agree | Not known | Not known | **No** (1984 against 1991) |
| Same mobile? | **Yes** | **Yes** | **Yes** | No |
| Name close? | Yes | Yes | Yes | Same string |

"The first pair agrees on birth date and phone," Arjun says. "Different company, different key, different spelling. That is strong."

"And the RoadSure record?"

"The phone matches both. The birth date is blank. Phones are shared in families. I would not call it yet."

"And the Lifeline pair?"

Geetha looks up. "Same name, same company, different birth year, different phone."

"The strongest *textual* match in the room," Arjun says, "and the one I would trust least."

So the evidence already says something. There are **at least two people** in this room, the 1984 woman and the 1991 woman. There are **at most three**, if the RoadSure record is someone else. The count is somewhere between two and three, and everything depends on one record.

---

## The rule

The team writes a rule, because a count that changes with the analyst is not a count. It has three outcomes, not two.

| If the evidence is... | Then the pair is... | Action |
|---|---|---|
| Strong: same birth date **and** same mobile | **Same person** | Link the records |
| Contradictory: different birth year, different mobile | **Different people** | Keep them apart |
| Thin: a name and one matching field, or a missing field | **Undecided** | Hold for review |

Applied to the room: Meridian and Lifeline Term are linked. The 1991 policy is kept apart. RoadSure waits in the held queue, because its birth date is blank.

By lunch the first draft of the count is done: two people, one record on hold.

---

## When it goes wrong, twice

Over the following fortnight, two things have to be written in the log.

**The wrong merge.**
To shrink the held queue, someone loosens the rule: *same surname plus same city*. The city is on the policy address, not in the table above. It links `Kavitha Menon` (the 1991 health policy) to the 1984 Kavitha. Both live in the same city, and the surname is common.

For a week the health policy sits on the wrong woman's record. Nothing in any table looks broken. The cost shows up as something small and human: a renewal reminder sent to someone it was not meant for.

**The missed merge.**
`RS-77120` stays in the held queue, as the rule says it should. Ten days later nobody has looked at it. The RoadSure record remains separate in the enterprise's customer view, and the enterprise offers her a product she already holds.

Then a scanned renewal form arrives from RoadSure. It carries a date of birth: 12-Mar-1984. The strong rule would have linked the record at once, had the date been there.

|                  | Wrong merge                         | Missed merge                                                             |
| ---------------- | ----------------------------------- | ------------------------------------------------------------------------ |
| **What happened**    | Two people became one               | One person's records remained unlinked                                   |
| **How it was found** | A reminder reached the wrong person | A duplicate offer, then the scanned form                                 |
| **The count**        | Too low                             | Could be too high                                                        |
| **Cause**            | A rule looser than the evidence     | A rule stricter than the evidence available, and a held case that waited |

---
## The lens

This is the mathematics, working.

Each company is a set of records. The people are not in any of the three sets. They are a set the team has to **construct**, by deciding which records belong together.

That is an **association**. In [Relational Mathematics, Part 5, §8.3, Two Bags, Three Operations](../01-RELATIONAL-MATHEMATICS/05-bags.md#83--two-bags-three-operations), a relation was a subset of a Cartesian product, and a pairing became real only when the business decided it was. Here the pairs are *record, person*. Most possible pairs are false. The team is choosing the true ones.

The two failures have exact names:

- A **wrong merge** puts a pair into the relation that should not be there.
- A **missed merge** leaves out a pair that should be there.

And the count is the difference between `⊎` and `∪`, from [Relational Mathematics, Part 5, §8.3, Two Bags, Three Operations](../01-RELATIONAL-MATHEMATICS/05-bags.md). Records are a bag. People are a set. Turning one into the other is not a `DISTINCT`. Applied to the name, `DISTINCT` would have returned three. The real step is a *judgement*, supported by evidence, applied rule by rule.

**That is the third thing this folder shows. "How many customers?" is not a query. It is an association that someone has to build, and the count is only as good as the pairs.**

---

## The decision

| | |
|---|---|
| **Decision** | Link only on strong evidence. Hold thin cases for review, and review them on a schedule. Record, for every link, which rule made it. |
| **What it costs** | A visible queue of undecided pairs, and a person count with an honest range, not one number. |
| **What it buys** | When a link is wrong, the team can find out why and undo it. When late evidence arrives, a held case becomes a link without rebuilding the count. |

Geetha writes the range on the napkin from chapter 02 and underlines it.

"So the answer to *how many people*," she says, "is a number and a promise."

"A range, and a record of how we got there," Arjun says. "I would back that."

Raj does not say whether he would back the deal. He asks one more thing.

"If we link them," he says, "what does the customer see?"

---

**Next:** [04, The Customer Passport](04-the-customer-passport.md)
*Two records can be shown to be one person, and the proof has to live somewhere. What is the shape of a link that leaves every original record untouched?*

---

*Part of our mission for 🎯 Quality Education for Anyone, Anywhere, Anytime — 💫 with Comfort, Convenience at no Cost.*

**SQLVerse | Architecture | Business Evolution | 03 — One Person, Many Records**