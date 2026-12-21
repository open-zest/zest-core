# Stacked Process Flows

Intermodal freight does not move as a single line—it runs as three synchronized process layers. A missing field, unverified party, or customs hold in an upper layer translates directly into physical terminal dwell and working-capital drag below.

![Three Synchronized Process Streams](../assets/diagrams/zest_three_streams.svg)

---

## Layer Alignment Across Synch Points

At each corridor handoff ([Synch Points](synch-points.md)), all three layers advance together through **Inputs**, **Transaction**, and **Output** states:

| Stacked Layer | Inputs (`T-5` Pre-Arrival) | Transaction (Corridor Execution) | Output (Delivery & Resolution) |
| :--- | :--- | :--- | :--- |
| **1. Financial Flow** | Contract let, credit terms & trade-finance commitment (`M1`) | In-transit WIP inventory & demurrage/detention exposure (`M2–M5`) | Verified dock receipt triggers `EN 16931` / `ISO 20022` settlement (`M6–M7`) |
| **2. Data / Regulatory** | Crystallized `eBL`, `ICS2`, `NCTS MRN` & `eFTI UIL` pointers (`M1–M2`) | Dynamic asset binding (`BOUND` + `TTL`) across rail/road gates; `uhOh` holds isolated (`M3–M5`) | `UNBOUND` state & `eIDAS 2.0` Verified Trade Event (`VTE`) attestation (`M6`) |
| **3. Physical Flow** | Container stuffing, `ISO 6346` seal & origin zone-block stowage (`M1–M2`) | Direct quay-to-rail transfer & scheduled TEN-T block-train transit (`M3–M5`) | Dry-port handover, last-mile drayage & consignee unloading (`M5–M6`) |

*(Note: Inside the [4-Track Corridor VSM](../exhibits/zest_corridor_vsm.html), the **Data / Regulatory** layer expands into separate **Logistical Data** and **Regulatory / Customs** tracks so operational planning lag and statutory holds can be measured independently.)*

---

## Interactive Stacked-Flow Exhibits

* **[4-Track Corridor VSM (Forkable Template)](../exhibits/zest_corridor_vsm.html)** — Value-Add vs. Wait ratios across Logistical Data, Regulatory/Customs, Financial, and Physical tracks.
* **[13-Lane EU TEN-T & VTE Corridor Swimlane](../exhibits/zest_eu_tent_vte_corridor.html)** — End-to-end actor handoffs across milestones `M1–M7`.
* **[Financial WIP & Instant Settlement Swimlane](../exhibits/zest_vte_financial_wip_expanded-v2.html)** — Working-capital mirror linking dock attestation to Dock-to-Bank release.
* **[4-Phase Swimlane Process Evolution](../exhibits/swimlane-process-evolution.html)** — Maturity progression from legacy rail breakeven down to origin pre-sorted cut-through.
* **[DigitalTrade4.EU Intermodal Decoupling Brief](../exhibits/zest_digitaltrade4eu_brief.html)** — Split-stack boundary between mode-agnostic container tokens and road enforcement.

---

## Explore Each Layer in the Domains

* **Financial Layer:** [Velocity of Money](../domains/financial/velocity-of-money.md) · [Contract Lifecycle](../domains/financial/contract-lifecycle.md)
* **Data / Regulatory Layer:** [EU Mandates & Data Definitions](../domains/data/definition.md) · [Data Standards Glossary](../domains/regulatory-admin/data-standards-glossary.md) · [Continuity, Gaps & Omissions](../domains/regulatory-admin/continuity-gaps-analysis.md) · [Data Token Flow](../domains/data/process-flow.md)
* **Physical Layer:** [Seaports](../domains/geography/seaports.md) · [TEN-T Corridors](../domains/geography/tent-corridors.md) · [Dry Ports](../domains/geography/dry-ports.md) · [4-Phase Corridor Evolution](../domains/physical-internet/process-flow.md)

---

* **Up:** [Home](../index.md)
* **Next:** [Synch Points](synch-points.md)
* **Toolkit:** [Process Management](../process-management/index.md)
