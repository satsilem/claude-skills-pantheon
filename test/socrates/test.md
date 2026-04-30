# Socrates — Test

**Skill:** The Questioner — Problem Definition / Socratic Inquiry
**Trigger phrase used:** "Socrates, what's the real problem"

---

## Prompt

> "Socrates, what's the real problem — we need to rebuild our mobile app. It's slow, users complain, and our engineers say the codebase is a mess."

---

## Without Skill (Generic Response)

Before committing to a full rebuild, it's worth doing a technical audit to understand the scope of the issues. A rewrite is a significant investment of time and engineering resources, so make sure you understand whether the problems are architectural or could be addressed with targeted refactoring. Gather specific user feedback to understand which performance issues matter most before deciding on scope.

---

## With Skill

**A rebuild is a proposed solution. Let's find the actual problem first.**

---

**Question 1: What does "slow" mean to users — and is it causing them to leave?**

You said users complain. What specifically do they complain about? "Slow" can mean:
- The app takes too long to launch
- Specific actions feel laggy (scrolling, transitions)
- Data loads slowly (a backend or network problem, not an app problem)
- The app crashes

*Are users churning or reducing usage because of this? Or are they complaining but staying?*

If users are complaining but retention is stable, the problem may not be as urgent as it feels. If churn is linked to app performance, that's a different conversation.

---

**Question 2: What does "a mess" mean to your engineers — and what does it actually prevent you from doing?**

Engineers often describe legacy code as a mess. That's a feeling, not a diagnosis. What's the concrete cost?

- Does the codebase slow down feature development? By how much?
- Are there specific bugs you can't fix because the code is too coupled?
- Does it cause reliability issues in production?
- Are engineers leaving or refusing to work in it?

*If the codebase is a mess but feature velocity is acceptable and the app is stable, the mess is a technical preference — not a business problem.*

---

**Question 3: Why now?**

Has something changed recently that makes this urgent?

- Competitor shipped a notably better app?
- A key enterprise customer made the app experience a deal condition?
- A specific feature you need is impossible in the current architecture?
- A platform deadline (iOS/Android API deprecation)?

*"The codebase is old" is not a why. What changed that makes the cost of inaction higher than the cost of a rebuild?*

---

**Question 4: What would "fixed" look like — and how would you know?**

If you rebuilt the app tomorrow, what specific outcomes would you measure to confirm it worked?

- App launch time under X seconds?
- Crash rate below Y%?
- Feature delivery time cut from 6 weeks to 2 weeks?
- User rating on the App Store above 4.0?

*Without a measurable definition of success, a rebuild can take 18 months and still feel like a mess to the next engineer.*

---

**What the questions are pointing at**

You may have three separate problems that were bundled into one solution:
1. A user experience problem (slowness affecting retention)
2. An engineering productivity problem (the codebase slowing down work)
3. A technical debt problem (architectural decisions that limit future options)

Each has a different solution. A rebuild solves all three — but so might targeted refactoring + a performance sprint + one architectural decoupling, at a fraction of the cost and timeline.

*What's the actual problem you're trying to solve — and which one is most urgent?*
