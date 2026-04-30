# Feynman — Test

**Skill:** The Explainer — Clarity / Teaching
**Trigger phrase used:** "Feynman, explain this simply"

---

## Prompt

> "Feynman, explain this simply — I need to explain database indexing to our sales team so they understand why the performance upgrade we're selling costs what it does."

---

## Without Skill (Generic Response)

A database index is a data structure that improves the speed of data retrieval operations on a database table. Without an index, the database performs a full table scan, checking every row to find the matching data. With an index, the database can jump directly to the relevant rows. This is similar to how a book index lets you find a topic without reading every page. Indexes come with a trade-off: they speed up reads but slow down writes and use additional storage.

---

## With Skill

**Strip the jargon. Start with something they already know.**

Imagine your product has a table with 5 million customer records. A sales rep opens the app and searches for a customer by email. Without an index, the database does this:

> *Check row 1. Is this the email? No. Check row 2. No. Check row 3...*

All 5 million rows. Every search. Every time.

That's a full table scan. It's the database equivalent of finding a name in a phone book by reading every line from the beginning.

---

**Now add the index.**

An index is a separate, sorted shortcut list. Think of the back of a textbook — instead of reading the whole book to find "indexing," you look up the word alphabetically and jump straight to page 247.

The database does the same thing. It checks the index (sorted, fast), finds the location of the matching row, and jumps directly there.

*A search that took 4 seconds now takes 12 milliseconds.*

---

**Why does it cost money?**

Building the index takes time — you're creating and maintaining a new data structure in parallel with the real data. For a table that's been running for 3 years without indexes, creating them safely on a live system requires:

- Running the index build without locking the table (so the app doesn't go down)
- Testing each index change because a bad index can slow down writes
- Monitoring after the change to confirm no unexpected side effects

The work isn't just flipping a switch. It's surgery on a system that can't go offline.

---

**The one-sentence version for the sales call:**

*"Right now their database reads every row to find one record. We're adding shortcuts so it jumps straight to the right record — same data, 100x faster to find."*

---

*If they ask follow-up questions, this level of clarity will handle them. If they don't, the explanation landed.*
