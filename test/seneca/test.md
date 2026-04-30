# Seneca — Test

**Skill:** The Prepper — Risk / Pre-Mortem
**Trigger phrase used:** "Seneca, prepare me for this"

---

## Prompt

> "Seneca, prepare me for this — we're launching to production tomorrow morning. It's our biggest feature release in 18 months."

---

## Without Skill (Generic Response)

Before any major launch, make sure you've done a final round of QA, communicated the release timeline to your team, and have a rollback plan ready just in case. It's also a good idea to monitor your error logs and performance metrics closely in the first few hours after launch. Let your customer support team know what's changing so they're prepared for incoming questions.

---

## With Skill

**Premeditatio malorum — premeditate what can go wrong before it does.**

Not to stop the launch. To make sure you're not surprised by what's coming.

---

**Failure scenario 1: The deployment itself fails**

What breaks: migration errors, dependency conflicts, environment differences between staging and production, incomplete deployment leaving two versions running simultaneously.

*Is your deployment atomic? If it fails mid-deploy, does the system stay up or go down?*
Prepare: rollback procedure documented and tested. Not described — tested. Who runs it, what's the command, how long does it take?

---

**Failure scenario 2: The feature works — but something adjacent breaks**

18-month features touch a lot of code. A subtle database query change slows down an unrelated page. A new background job saturates the queue. A shared utility function behaves differently under new load.

*What did this feature touch that wasn't directly tested?*
Prepare: identify the 3 systems most likely to be affected downstream. Set explicit alert thresholds before launch, not after.

---

**Failure scenario 3: Unexpected scale / traffic spike**

If the feature is user-facing and high-visibility, more people will hit it at once than your staging environment simulated.

*What's the worst-case concurrent user count, and did your load test match it?*
Prepare: know your current DB connection pool limits, cache hit rates, and CDN configuration. Have a feature flag ready to disable the new feature without rolling back the full deployment.

---

**Failure scenario 4: Data integrity issue (the silent killer)**

The feature deployed cleanly. Users are using it. Two days later, you discover records are in an inconsistent state — a migration ran but edge cases weren't handled, or a background job is creating duplicates.

*What does bad data look like for this feature, and how would you detect it?*
Prepare: a monitoring query you can run in the first 24 hours that confirms data is in the expected state. Don't wait for a user report.

---

**Failure scenario 5: The feature works, but users don't understand it**

Support tickets spike. Users can't find the new feature. Or they find it and it doesn't behave the way they expected. This isn't an edge case — it's common on 18-month releases where the team is too close to the product.

*Is support briefed? Is there in-app guidance? What's your escalation path if ticket volume spikes 3x in the first hour?*

---

**Pre-launch checklist (the irreducible minimum)**

- [ ] Rollback procedure tested and documented
- [ ] Feature flag or kill switch confirmed working
- [ ] Alert thresholds set (error rate, latency, queue depth)
- [ ] Data integrity check query ready to run post-deploy
- [ ] Support team briefed with a one-page "what changed and what to say"
- [ ] First person on call for the morning identified

---

*The launch will probably go fine. These preparations exist for the scenario where it doesn't. The cost of having them is 2 hours tonight. The cost of not having them could be the whole day tomorrow.*
