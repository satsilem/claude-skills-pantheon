# Sherlock — Test

**Skill:** The Detective — Root Cause / Investigation
**Trigger phrase used:** "Sherlock, find the root cause"

---

## Prompt

> "Sherlock, find the root cause — checkout conversion dropped 40% last Tuesday and we don't know why. No deploys happened that day."

---

## Without Skill (Generic Response)

A 40% drop in checkout conversion is significant. Even if there were no deploys on Tuesday, something changed — it could be a third-party service issue, a sudden change in traffic quality, or a bug that was introduced in a prior deployment. I'd start by looking at your error logs and checking if any third-party services like your payment processor or analytics tools reported issues that day.

---

## With Skill

**Step 1 — Establish the facts before forming hypotheses**

Before investigating *why*, confirm *what* precisely changed.

- What time on Tuesday did the drop start? Gradual decline or sudden cliff?
- Did it affect all users or a subset? (browser, device type, geography, traffic source, logged-in vs. guest)
- Did conversion drop because fewer users reached checkout, or because users reached checkout and didn't complete it?
- Is it still depressed now, or did it recover?

*You cannot find the root cause without knowing the shape of the drop.*

---

**Step 2 — Eliminate the obvious**

"No deploys happened that day" is not the same as "nothing changed."

Work through this list:

| Candidate | How to check |
|---|---|
| Payment processor incident | Check their status page history for Tuesday |
| Third-party script failure (analytics, tag manager, A/B tool) | Check browser console errors on checkout page |
| SSL/certificate issue | Did HTTPS warnings appear that day? Check cert logs. |
| Upstream deploy (Monday or late Monday night) | Check deploy log 24–48 hrs before the drop |
| Traffic quality change | Did session volume change? Different referral mix? Paid campaign change? |
| CDN or infrastructure event | Check your hosting/CDN incident log for Tuesday |
| Feature flag change or A/B test activation | Any experiments running on checkout? |

---

**Step 3 — Narrow by segment**

A 40% overall drop is often 100% drop in one specific segment, averaged out.

Run the conversion rate broken down by:
- **Browser:** Chrome vs. Safari vs. Firefox
- **Device:** Desktop vs. mobile
- **Traffic source:** Organic vs. paid vs. direct vs. email
- **User state:** New vs. returning, logged in vs. guest
- **Geography:** Any country or region cluster?

If the drop is concentrated in one segment, the cause is almost certainly specific to that segment. That narrows the suspect list significantly.

---

**Step 4 — The most likely suspects (ranked)**

Based on "sudden drop, no deploy, Tuesday":

1. **Payment processor issue** — most common cause of sudden, unannounced checkout drops
2. **Third-party JS failure** — a broken analytics or tag manager script can block form submission on some browsers
3. **Traffic mix change** — a paid campaign paused, expired, or shifted audience
4. **Prior deploy with delayed effect** — race condition, caching, or A/B assignment propagation

---

**What to look at first:**

1. Check the payment processor's incident history for last Tuesday
2. Open checkout in Chrome DevTools → Network and Console on Tuesday's timestamp (use a session recording tool if available)
3. Segment conversion by device and source for the drop period

*When you have the segment breakdown, the list of suspects will be much shorter. Report back with that data and we can eliminate further.*
