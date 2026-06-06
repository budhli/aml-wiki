# Architecture Sync — March 2024
**Attendees:** David (Arch), Priya (PM), James (Engineering), Sarah (Compliance Ops)

---

**Priya:** Can someone walk me through how the layering detection actually works? The docs just say "fan-out/fan-in patterns."

**David:** Right, so it's a graph traversal. We build a directed transaction graph per 30-day window. If a node fans out to more than 3 intermediaries and the funds reconverge within 5 hops, that's a layering flag. The threshold — 3 intermediaries, 5 hops — those are in the config but we've never really tuned them scientifically. They were set in 2019.

**James:** There's also a minimum transaction amount filter. Below $500 we skip the graph traversal entirely, it's a performance optimization we added in 2021. That's not documented anywhere.

**Priya:** So we could be missing layering patterns in small-value transactions?

**David:** Theoretically yes. In practice compliance said they didn't care about sub-$500 at the time.

**Sarah:** We're getting a lot of false positives on the round-trip rule. Probably 40% of our HIGH alerts are round-trips that turn out to be internal treasury movements.

**David:** Yeah the round-trip rule doesn't understand intra-company relationships. It was never built to. We'd need a beneficial ownership layer to fix that.

**Priya:** Is that in scope for the migration?

**David:** It should be. It's a major gap.
