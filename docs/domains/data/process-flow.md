# Data Token Flow

In the Project Open ZeST architecture, an intermodal container does not advance across a physical gate on promises of paperwork to follow. Physical routing is governed by a lightweight, verifiable **state token** that precedes the box across milestones `M1–M7`.

---

## Container Binding & State Machine

Decoupling intermodal unit identity (`ISO 6346`) from temporary haulage assets (vessel, rail wagon, road tractor) allows the data token to persist seamlessly across mode changes:

1. **`CRYSTALLIZED (T-5)`:** Commercial (`eBL`), customs (`ICS2` / `NCTS MRN`), and eFTI (`UIL`) pointers pass automated schema and consistency checks prior to vessel arrival (`M1–M2`).
2. **`BOUND (TTL Active)`:** At transshipment (`M3` quay-to-rail or `M5` dry-port-to-dray), the verified container token binds dynamically to the active wagon consist or tractor plate with an explicit Time-to-Live (`TTL`) window.
3. **`EXCEPTION / uhOh (Isolated)`:** Any expired `TTL`, broken seal telemetry, or customs revocation immediately routes the unit out of the high-speed lane into an off-line exception track—protecting mainstream corridor cadence.
4. **`UNBOUND & SETTLED`:** Verified consignee dock acceptance (`M6`) unbinds the transport carrier, generates a Verified Trade Event (`VTE`), and triggers `EN 16931` / `ISO 20022` working-capital settlement (`M7`).

---

## Guardrail: Deterministic Validation Over AI Guessing

AI wrappers may assist shippers in normalizing messy legacy PDFs *upstream* of `M1`, but corridor state gates enforce deterministic cryptographic and schema checks—never probabilistic inference on missing statutory data.

---

* **Up:** [Domains Overview](../index.md)
* **Next:** [4-Phase Corridor Evolution](../physical-internet/process-flow.md)
* **Token Spec:** [Primer — Data-Precedes-Physical Architecture](../../primer/index.md)
* **Standards Cross-Walk:** [Data Standards Glossary (End-to-End)](../regulatory-admin/data-standards-glossary.md)
* **Financial WIP Swimlane:** [Expanded VTE Financial WIP Exhibit](../../exhibits/zest_vte_financial_wip_expanded-v2.html)
* **Split-Stack Brief:** [DigitalTrade4.EU Intermodal Decoupling Brief](../../exhibits/zest_digitaltrade4eu_brief.html)
