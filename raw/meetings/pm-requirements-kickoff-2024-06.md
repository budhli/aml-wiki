# PM Requirements Kickoff — June 2024
**Attendees:** Priya (PM), Marcus (ML), Sarah (Compliance Ops), Legal (brief appearance)

---

**Priya:** We need to define what the new system actually does differently. Let's go capability by capability.

**Sarah:** From ops perspective: I need explainability. Right now when an investigator asks why an alert fired, we say "rule X matched." With ML we need to be able to say what drove the score. Regulators ask this in exams.

**Marcus:** That's XAI — explainable AI. SHAP values or attention weights depending on the model architecture. Doable but needs to be designed in from day one, not bolted on.

**Priya:** What about the false positive rate? You mentioned 65% last time.

**Sarah:** Actually closer to 68% now. If we can get to under 30% that would transform the ops team's workload. We have 12 investigators doing manual review.

**Marcus:** Graph neural networks should get us there. The structural patterns are much richer than what rules can capture. But we need historical labeled data — past alerts with investigator decisions.

**Sarah:** We have 3 years of that in the case management system. I can get you a data extract.

**Priya:** Legal, anything on the new system?

**Legal:** SAR filing needs an audit trail. Every score, every model version that touched the decision, has to be logged. Model governance policy is being written now — assume you'll need model versioning built in.

**Priya:** Okay. So new capabilities: GNN-based scoring, XAI for investigators, beneficial ownership graph, model versioning + audit trail, SAR narrative assistance. That's the new system.
