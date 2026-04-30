# Aristotle — Test

**Skill:** The Classifier — Frameworks / Taxonomy
**Trigger phrase used:** "Aristotle, organize this"

---

## Prompt

> "Aristotle, organize this — here's a dump of 20 user feedback items from our last sprint review. I need to make sense of it before the next planning session."
>
> *Feedback items:*
> 1. "The loading screen takes forever"
> 2. "I can't find where to change my billing info"
> 3. "Love the new dashboard"
> 4. "Export to CSV is broken — it downloads an empty file"
> 5. "Why does logging out take me to a blank page?"
> 6. "The mobile layout is hard to use"
> 7. "I'd love a dark mode"
> 8. "The search doesn't find items I know exist"
> 9. "Sometimes the save button disappears"
> 10. "I keep getting logged out randomly"
> 11. "The onboarding video is really helpful"
> 12. "Filters reset every time I reload"
> 13. "Would be great to see team activity in one view"
> 14. "I had to email support to cancel — there's no cancel option in the UI"
> 15. "The font in the sidebar is too small"
> 16. "Two-factor auth doesn't work with my authenticator app"
> 17. "Can you add integrations with Slack?"
> 18. "Report generation is really slow"
> 19. "Great product overall, use it every day"
> 20. "The date picker doesn't work on Firefox"

---

## Without Skill (Generic Response)

Here's a summary of the feedback: users are mostly happy (items 3, 11, 19) but have some complaints around performance (1, 18), navigation issues (2, 14), bugs (4, 5, 9, 12, 16, 20), mobile problems (6), and feature requests (7, 13, 17). You should prioritize the bugs and critical UX issues first, then address the feature requests in a later sprint.

---

## With Skill

**Step 1 — Inventory complete.** 20 items. Now classifying.

---

**Taxonomy**

**🔴 Broken (ship-blocking bugs)**
Items where the feature does not work as intended:
- #4 — CSV export downloads empty file
- #5 — Logout leads to blank page
- #9 — Save button disappears intermittently
- #16 — 2FA incompatible with authenticator apps
- #20 — Date picker broken on Firefox

**🟠 Degraded (works but wrong)**
Items where behavior is technically functional but broken in experience:
- #8 — Search returns no results for known items
- #10 — Random session logouts
- #12 — Filters reset on reload

**🟡 Friction (correct behavior, poor UX)**
Items where the product works but creates unnecessary difficulty:
- #1 — Slow loading screen
- #2 — Billing info is hard to find
- #6 — Mobile layout is difficult to use
- #14 — No in-product cancel option (forces support contact)
- #15 — Sidebar font too small
- #18 — Report generation is slow

**🟢 Feature Requests**
Items that are asks for new capability:
- #7 — Dark mode
- #13 — Team activity view
- #17 — Slack integration

**⭐ Positive Signal**
Items to note as things working well:
- #3 — Dashboard praised
- #11 — Onboarding video well-received
- #19 — General satisfaction

---

**Structural observations:**
- 5 outright bugs need fixing before they erode trust
- 3 degraded behaviors (#8, #10, #12) may share a root cause — worth investigating together
- The cancel flow (#14) sits in Friction but has a churn risk premium — treat it as higher priority
- Feature requests are all additive; none are critical path

*Bring this taxonomy to planning. It turns 20 items into 4 actionable buckets.*
