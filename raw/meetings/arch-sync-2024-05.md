# Architecture Sync — May 2024
**Attendees:** David (Arch), Priya (PM), Marcus (ML Engineer, new)

---

**Priya:** Marcus, welcome. David is transitioning out in 90 days. We're trying to capture everything before then.

**Marcus:** Happy to be here. I've been looking at the codebase. The transaction_graph_generator is doing a lot of heavy lifting — it's not just generating test data, it has the actual pattern logic baked in. Is that intentional?

**David:** Yes and no. Originally AMLSim was our test harness. Over time the detection logic sort of... migrated into it. The production system references the same pattern definitions. It wasn't a great architectural decision but it happened organically.

**Marcus:** So the simulation and the detection share pattern definitions?

**David:** The schema.json files define the typologies. The simulator uses them to generate synthetic transactions, and the detector uses them to flag real ones. Same source of truth.

**Priya:** That's not written down anywhere.

**David:** No. I know. That's why you should talk to me now.

**Marcus:** What about the scoring model? The docs mention LOW/MEDIUM/HIGH but I can't find the scoring logic.

**David:** It's in conf.json — each rule type has a base weight. Composite scoring is additive with a cap at HIGH. There's no ML, it's all rule weights. The weights haven't been tuned since 2020.

**Priya:** So the migration is really three things: replace the rules with ML, add beneficial ownership, and separate the simulator from the detector.

**David:** That's exactly right. And rebuild the alert UI — the current one is a 2017 React app that nobody likes.
