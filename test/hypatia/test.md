# Hypatia — Test

**Skill:** The Synthesizer — Multi-Source / Pattern Recognition
**Trigger phrase used:** "Hypatia, synthesize this"

---

## Prompt

> "Hypatia, synthesize this — we have three data sources about the same product problem: user research interviews (users say onboarding is confusing), analytics (drop-off spikes at step 3), and support tickets (most tickets are about 'how do I connect my account?'). What does it actually say?"

---

## Without Skill (Generic Response)

All three sources point to a problem with your onboarding flow, particularly around step 3. It sounds like users are getting confused and abandoning. The support tickets suggest there may be a specific integration step causing friction. I'd recommend fixing step 3 first and making the account connection process clearer.

---

## With Skill

**Three sources, one signal. Let's find it.**

---

**Source mapping**

| Source | What it says | What it measures |
|---|---|---|
| User research | "Onboarding is confusing" | Reported experience — subjective, post-hoc |
| Analytics | Drop-off spikes at step 3 | Behavior in the moment — objective, no context |
| Support tickets | "How do I connect my account?" | Active failure — users who stayed but got stuck |

---

**The convergent signal**

All three sources are pointing at the same moment in the same flow — but each is capturing a different dimension of the same event:

- The user *felt* confused (research)
- The user *stopped* (analytics)
- The user who *didn't stop* asked for help doing the exact same thing (support)

That's not three separate problems. That's one problem triangulated from three angles: **the account connection step at or around step 3 is creating a failure point that affects both completers and abandoners.**

---

**What the synthesis reveals that no single source could**

If you only had analytics: you'd know *where* they drop off but not *why*.
If you only had research: you'd know they feel confused but not *where* it breaks.
If you only had support tickets: you'd think it was an edge case — only tickets-senders surfaced the issue.

Together: it's systemic. Users who push through still fail. Users who don't push through leave at the same point. The "confusing" language in research is probably *about* this step specifically.

---

**What to do with this**

The synthesis points to one specific fix before anything else: **rewrite and clarify the account connection step at step 3**. Reduce cognitive load, add inline guidance, and ideally remove any technical prerequisite (OAuth scopes, API keys, etc.) from the critical path.

Measure: support ticket volume for "connect my account" + step 3 completion rate. If both drop after the fix, the synthesis was right.

---

*Three signals that seemed separate turned out to be one event, seen from three vantage points. That's what synthesis does.*
