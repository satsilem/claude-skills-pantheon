# Descartes — Test

**Skill:** The Doubter — Assumptions / Audit
**Trigger phrase used:** "Descartes, first principles"

---

## Prompt

> "Descartes, first principles — our data pipeline runs nightly batch jobs because that's how we've always done it. We're now getting complaints that the dashboard data is stale. Should we move to real-time?"

---

## Without Skill (Generic Response)

If users are experiencing stale data, moving to a real-time or near-real-time pipeline is probably the right call. Tools like Kafka or Spark Streaming can help you get there. You'll want to assess the engineering cost and whether your infrastructure can handle the increased load before committing.

---

## With Skill

**Step 1 — State the current frame**

*Problem:* Dashboard data feels stale.
*Current approach:* Nightly batch jobs.
*Stated solution:* Move to real-time processing.

Before we build anything: where did "nightly batch" come from, and does the stated solution actually fix the real problem?

---

**Step 2 — Strip the assumptions**

| Assumption | Source | Survives scrutiny? |
|---|---|---|
| "Real-time is the fix for stale data" | Stated by team | Not yet — depends on *why* data feels stale |
| "Nightly batch is the problem" | Assumed | Nightly may be fine if the data *read* layer is wrong |
| "Users need live data" | Implied by complaints | Do they? What decisions require live data? |
| "Moving to real-time is the only option" | Default framing | No — lower-cost options exist (hourly batch, read cache invalidation) |
| "This is an infrastructure problem" | Assumed | May be a caching or UI problem instead |

---

**Step 3 — Rebuild from what's actually true**

What do we know for certain?

1. Users are complaining that what they see doesn't match what they expect.
2. The pipeline runs once a night.
3. We don't yet know when users are actually looking at the dashboard.

What questions would change the answer?

- **When do users typically open the dashboard?** If 90% open it at 9am and the job finishes at 4am, the data is 5 hours old but 7-hour freshness might be fine.
- **What changed recently?** Users may have accepted nightly batches before — something may have triggered the new expectation.
- **What decisions are users making from this data?** If they're making daily decisions, hourly batches may be sufficient. Real-time matters only if users act on data within minutes.
- **Is it actually the pipeline, or the cache?** A stale cache layer on the read side can make data appear older than it is.

---

**What actually needs to be built?**

Don't know yet. The right answer could be:
- Real-time streaming (if decisions require <5 min latency — expensive)
- Hourly batch (if decisions are daily — cheap)
- Cache invalidation fix (if it's a read layer problem — very cheap)
- A UI timestamp ("last updated: 6 hours ago") to set expectations — practically free

*The inherited answer was "nightly batch." The reflex answer was "go real-time." Neither was examined. Answer the three questions above first.*
