---
hide:
  - toc
---

# Temporal Data — Container Trip Sessions & Payload TTL Decay

A shipper or Beneficial Cargo Owner (BCO) does not ship disconnected road and rail paperwork legs—they load an `ISO 6346` container, seal it, and launch **one continuous Container Trip Session** that remains open until the box reaches an authoritative terminal state: **Delivered**, **Damaged**, or **Lost**.

---

## Why Temporal Drift Is an Immediate EU eFTI Vulnerability

Ahead of the **9 July 2027** EU eFTI authority-acceptance milestone, statutory digital mandates remain split across modal and temporal boundaries:

* **Per-Vehicle Leg Resets vs. Trip Continuity:** eFTI structures platform records around a single-vehicle consignment movement, while maritime formalities (`EMSWe`), commercial title (`DCSA eBL`), and customs transit (`ICS2` / `NCTS T1`) operate in adjacent silos.
* **Valid Hash, Stale State:** A static cryptographic payload hash filed days before arrival proves a record was not altered—it does **not** prove that time-bound operational assertions (carrier commercial release, veterinary/phytosanitary clearance, reefer power telemetry, or hazmat siding slots) remain valid when a 740-meter block train closes its consist.
* **Deterministic Holds Over AI Inference:** When custody heartbeats or statutory `TTL` timers expire mid-corridor, Project Open ZeST triggers an immediate pre-arrival hold (`uhOh` off-line buffer) rather than allowing control-tower AI to interpolate synthetic ETAs.

---

## Interactive Exhibit: Container Trip Session (`BOUND` &rarr; `UNBOUND`) by Payload

Select a **Payload Profile**, toggle between **Project ZeST Trip Sessions** and the **Fragmented eFTI Baseline**, and test all three **Session Closure States**:

<iframe src="../exhibits/zest_temporal_container_trip.html" width="100%" height="940" style="border: 1px solid #cbd5e1; border-radius: 8px; background: #ffffff;"></iframe>

* **[Open Full-Screen Container Trip Session Exhibit](../exhibits/zest_temporal_container_trip.html)**
* **Related Architecture:** [Data Token Flow](../domains/data/process-flow.md) · [Continuity, Gaps & Omissions](../domains/regulatory-admin/continuity-gaps-analysis.md) · [eFTI FTI004 Registry Annex](../submissions/efti-fti004-registry-annex.md)
