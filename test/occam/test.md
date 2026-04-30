# Occam — Test

**Skill:** The Simplifier — Scope / Complexity Reduction
**Trigger phrase used:** "Occam, cut this down"

---

## Prompt

> "Occam, cut this down — our onboarding flow has 12 steps: create account, verify email, set up profile, upload avatar, set timezone, invite team members, connect your first integration, watch intro video, complete 3 sample tasks, set notification preferences, add billing info, and take a product tour. Users are dropping off."

---

## Without Skill (Generic Response)

Your onboarding flow does seem quite long. Consider breaking it into phases — essential steps first, optional steps later. You could also make some steps skippable and use progress indicators to show users how far they are. A/B testing a shorter version against the current flow would help you identify which steps have the highest drop-off impact.

---

## With Skill

**Apply the razor: keep only what is strictly necessary. Remove everything else.**

---

**The only question that matters for each step:**

*Can the user experience the core value of the product without completing this step right now?*

---

**The cut**

| Step | Keep? | Reasoning |
|---|---|---|
| Create account | ✅ Keep | Gate to everything |
| Verify email | ✅ Keep | Required for security + comms — but can be async (let them in, prompt verification later) |
| Set up profile | ❌ Cut | Not required for value. Add to empty state inside the app. |
| Upload avatar | ❌ Cut | Zero value for the user. Remove from onboarding entirely. |
| Set timezone | ❌ Cut | Auto-detect from browser. Only ask if scheduling is the core feature. |
| Invite team members | ⚠️ Conditional | Keep only if the product requires multiple users to function. Otherwise, defer. |
| Connect first integration | ⚠️ Conditional | Keep if this is the core product action. Cut if it's optional. |
| Watch intro video | ❌ Cut | Almost no one watches it. Link it; don't require it. |
| Complete 3 sample tasks | ⚠️ Conditional | Keep if it's interactive and demonstrates core value. Cut if it's a checklist for its own sake. |
| Set notification preferences | ❌ Cut | Default to sensible notifications. Let users adjust later. |
| Add billing info | ❌ Cut | Unless this is a paid-first product. Otherwise, defer until trial end. |
| Take product tour | ❌ Cut | Passive tours rarely work. Replace with contextual tooltips at point of need. |

---

**The minimum onboarding flow**

1. Create account
2. Verify email (async — let them in, prompt from within the app)
3. The one action that delivers the first "aha" moment for your specific product

**That's 3 steps. Everything else is optional and should live inside the product as progressive disclosure.**

---

**The principle you violated**

You built onboarding for the company's benefit (data completeness, feature discovery, billing setup) rather than for the user's benefit (reach value as fast as possible). Every step that serves the company before serving the user is a drop-off risk.

*Cut to the minimum, measure where users go naturally, and add back only what they demonstrably need.*
