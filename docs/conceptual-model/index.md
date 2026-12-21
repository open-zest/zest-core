# Conceptual Model — Stacked Process Flows & Synch Points

Intermodal freight runs as **three stacked process streams** coupled across vertical synchronization points. A missing field, unverified party, or customs hold in an upper stream translates into terminal dwell and working-capital drag below.

![Three Synchronized Process Streams](../assets/diagrams/zest_three_streams.svg)

*(Note: Inside the [4-Track Corridor VSM](../exhibits/zest_corridor_vsm.html), the middle **Data & Regulatory** stream expands into separate **Logistical Data** and **Regulatory / Customs** tracks so operational planning lag and statutory holds can be measured independently.)*

---

## Explore Each Stream in the Domains

* **1. Financial Stream:** [Velocity of Money](../domains/financial/velocity-of-money.md) · [Contract Lifecycle](../domains/financial/contract-lifecycle.md)
* **2. Data & Regulatory Stream:** [EU Mandates & Data Definitions](../domains/data/definition.md) · [Data Standards Glossary](../domains/regulatory-admin/data-standards-glossary.md) · [Continuity, Gaps & Omissions](../domains/regulatory-admin/continuity-gaps-analysis.md) · [Data Token Flow](../domains/data/process-flow.md)
* **3. Physical Stream:** [Seaports](../domains/geography/seaports.md) · [TEN-T Corridors](../domains/geography/tent-corridors.md) · [Dry Ports](../domains/geography/dry-ports.md) · [4-Phase Corridor Evolution](../domains/physical-internet/process-flow.md)

---

## Synch Points

At **Inputs** (`M1–M2`), **Transaction** (`M3–M5`), and **Output** (`M6–M7`), deterministic state gates verify readiness before releasing physical equipment or cash—routing incomplete or disputed records (`uhOh` holds) into off-line exception buffers so mainline rakes depart on schedule:

![Data-Before-Physical State Gate](../assets/diagrams/zest_state_gate.svg)

### Modeled Corridor Performance Delta

In the 1,500-container `zest-core` discrete-event simulation baseline, enforcing `T-5` pre-arrival gating and exception isolation compresses modeled seaport transition dwell from `57.4` hours to `4.4` hours prior to new civil CapEx:

![Corridor Performance Delta](../assets/diagrams/zest_scenario_delta.svg)

---

## Interactive Conceptual Exhibits

* **[4-Track Corridor VSM (Forkable Template)](../exhibits/zest_corridor_vsm.html)**
* **[Two-Speed Terminal (TST) Ship-to-Rail Sandbox](../exhibits/zest_two_speed_terminal_sandbox.html)**
* **[13-Lane EU TEN-T & VTE Corridor Swimlane](../exhibits/zest_eu_tent_vte_corridor.html)**
* **[Expanded VTE Financial WIP Swimlane](../exhibits/zest_vte_financial_wip_expanded-v2.html)**
* **[DigitalTrade4.EU Intermodal Decoupling Brief](../exhibits/zest_digitaltrade4eu_brief.html)**

---

* **Up:** [Home](../index.md)
* **Next:** [Domains Overview](../domains/index.md)
* **Toolkit:** [Process Management](../process-management/index.md)
