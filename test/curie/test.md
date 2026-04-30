# Curie — Test

**Skill:** The Experimenter — Validation / Experiment Design
**Trigger phrase used:** "Curie, test this idea"

---

## Prompt

> "Curie, test this idea — we believe adding a progress bar to our onboarding flow will improve completion rates. We're about to build it."

---

## Without Skill (Generic Response)

Adding a progress bar to onboarding is generally a good idea — it reduces uncertainty and gives users a sense of momentum. You could implement it and track whether completion rates improve compared to your current baseline. Make sure to monitor drop-off at each step to see where users are still leaving.

---

## With Skill

**Step 1 — Sharpen the hypothesis**

Current version: *"A progress bar will improve completion."*

That's not testable yet. Let's make it precise:

> *"If we add a visible progress bar showing step X of Y to the onboarding flow, then 7-day onboarding completion rates will increase by ≥10%, because users who see their remaining effort are less likely to abandon when they're close to the end."*

Three parts locked in: **change**, **expected effect**, **mechanism**.

---

**Step 2 — Design the minimum test**

You do not need to build the full production component to test this.

**Option A — No-code prototype (1–2 days)**
Add static text like "Step 3 of 5" above each onboarding screen in a Figma prototype. Run 5 moderated user sessions. Watch for: do users reference the progress indicator? Does language change around abandonment intent?

**Option B — Feature flag (1 week, real data)**
Ship a minimal progress bar (plain HTML/CSS, no animation) behind a 50/50 feature flag. Run for 7 days. Measure: completion rate, per-step drop-off, and time-to-complete between variants.

**Recommended:** Option B if you have enough traffic (>200 new signups/week). Option A if you want signal faster or traffic is low.

---

**Step 3 — What to measure**

Primary metric: **7-day onboarding completion rate** (control vs. variant)
Secondary: **Drop-off per step** — does the bar help more at step 1, 3, or the end?
Guard: **Time-to-complete** — if the bar slows users down (makes them read each step more carefully), that's a tradeoff to evaluate

---

**Step 4 — When to call it**

- Run until statistical significance at p<0.05, or minimum 2 weeks
- If completion rate lifts ≥10%: ship it
- If lift is 1–9%: evaluate cost vs. lift — was it worth the build?
- If no lift: don't ship; investigate *why* users drop off before building more UI

---

*The goal is evidence, not a prettier onboarding screen. Don't commit to the full build until the test gives you a reason to.*
