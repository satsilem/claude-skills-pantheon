# Mead — Test

**Skill:** The Cultural Interpreter — Stakeholder Alignment / Buy-in
**Trigger phrase used:** "Mead, stakeholder alignment"

---

## Prompt

> "Mead, stakeholder alignment — I need engineering, product, and finance to approve a new data infrastructure project. Engineering is excited. Product is neutral. Finance keeps asking about ROI but I don't have hard numbers yet."

---

## Without Skill (Generic Response)

To get cross-functional buy-in, you'll need to tailor your message to each audience. Engineers care about technical quality and tooling. Product managers care about how it affects roadmap and user outcomes. Finance cares about cost and return on investment. Build an ROI model if you can, and frame the project in terms of what each stakeholder group values most.

---

## With Skill

**Step 1 — Map who actually makes this decision**

Three groups, three different relationships to this project:

| Stakeholder | Current stance | What they control | What they fear |
|---|---|---|---|
| Engineering | Excited | Technical execution + resourcing | Being blocked, having to maintain bad infrastructure indefinitely |
| Product | Neutral | Roadmap priority + sprint allocation | Roadmap disruption, losing quarters to infra work |
| Finance | Skeptical | Budget approval | Spending on something with unclear return |

**Who can block?** Finance can kill it at budget approval. Product can delay it by not giving up roadmap space. Engineering can't block it — they want it.

**Who says yes last?** Finance. Align them last, but understand them first.

---

**Step 2 — Understand why Finance keeps asking about ROI**

"We don't have hard numbers" isn't the problem. The problem is Finance doesn't have a framework to say yes without numbers — saying yes to an ambiguous spend is a career risk for them.

Two options when you don't have ROI data:

1. **Build a cost-of-inaction model instead.** What does the current infrastructure cost in engineering hours per month? Incident frequency? Data delays that affect product decisions? You don't need projected revenue uplift — you need current cost made visible. "We spend ~20 engineer-hours/month on workarounds for the current system. At full loaded cost, that's $X/year. The new infrastructure eliminates most of that."

2. **Reframe as risk reduction, not ROI.** Finance approves insurance without ROI projections. Frame the project as reducing a specific operational risk — data pipeline failures, compliance gaps, scaling limits — and give it a plausible downside cost.

---

**Step 3 — Handle Product's neutrality**

Neutral isn't safe — neutral means Product hasn't felt the pain yet, which means they'll deprioritize when the next product request comes in.

The goal: convert Product from neutral to active sponsor.

How: Find the one product metric that the current data infrastructure is slowing down. Is the analytics dashboard unreliable? Are product decisions delayed because data is stale? Is a feature blocked because the infrastructure can't support it? Give Product a specific, near-term win that the new infrastructure enables — one they already want.

---

**Step 4 — Sequence the alignment**

1. **Engineering first (already done):** They become your technical credibility — bring one of them into the Finance conversation.
2. **Product next:** Get one concrete product win on the table that requires this infrastructure. Even if it's speculative, it gives Product a reason to sponsor.
3. **Finance last:** Come with cost-of-inaction numbers + the product win Engineering and Product have backed. You're no longer asking Finance to trust an abstract ROI. You're asking them to fund something two other departments have already committed to.

---

*The goal isn't to convince Finance with better data. It's to make it harder for Finance to be the lone blocker. Get Engineering and Product aligned first, and Finance's calculus changes.*
