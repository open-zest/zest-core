---
hide:
  - toc
---

# Conceptual Model — 3 Concurrent Flows & Working Capital Velocity

Intermodal freight runs as **three concurrent process streams**—**Financial**, **Data**, and **Physical**—coupled across vertical synchronization points. Toggle between the **Reactive Baseline (`SOP-INT-000`)** and **Prechecked Architecture (`SOP-ZEST-001`)**, or click any node in the corridor below to inspect its schema and privacy boundary:

<iframe src="../exhibits/zest_three_concurrent_flows.html" class="zest-exhibit-frame" height="1040"></iframe>

* **[Open Full-Screen 3 Concurrent Flows Exhibit (`ZEST-ARCH-01`)](../exhibits/zest_three_concurrent_flows.html)** *(includes standalone SVG & 2x Retina PNG export)*

---

## Drill Into Each Concurrent Layer

* **1. Financial Stream:** [Contract Lifecycle & Working Capital Velocity](../domains/financial/lifecycle-velocity.md)
* **2. Data & Temporal Stream:** [Financial WIP, Error-Proofing & VTE (View 2)](../domains/data/data-lifecycle-vte.md) · [Token Flow & Standards End-to-End](../domains/data/process-flow.md) · [Public Authoritative Standards Proposal](../domains/data/public-standards-proposal.md) · [Temporal Data (Container Trips)](../temporal-data/index.md)
* **3. Physical Stream:** [EU TEN-T & VTE Baseline](../domains/physical-internet/process-flow.md) · [4-Phase Corridor Evolution](../domains/physical-internet/corridor-evolution.md) · [Seaports](../domains/geography/seaports.md) · [TEN-T Corridors](../domains/geography/tent-corridors.md) · [Dry Ports](../domains/geography/dry-ports.md)

---

<a id="synch-points"></a>
## Synch Points — Deterministic State Gates & Corridor Delta

At **Inputs** (`M1–M2`), **Transaction** (`M3–M5`), and **Output** (`M6–M7`), deterministic state gates verify readiness before releasing physical equipment or cash—isolating the ~2–3% exception tail (`uhOh` holds) into off-line buffers so mainline block trains depart on schedule and transition dwell compresses from `57.4h` to `4.4h`:

![Data-Before-Physical State Gate](../assets/diagrams/zest_state_gate.svg)

### Modeled Corridor Scenario Delta

Comparing the 1,500-container `zest-core` reactive baseline against segmented pre-validated express lanes (`T-5` gating + off-line exception buffers) shows modeled seaport transition dwell compressing from `57.4h` to `4.4h`, unlocking virtual yard capacity and compressing rail-vs-road breakeven distance prior to new civil CapEx:

![Corridor Performance Delta](../assets/diagrams/zest_scenario_delta.svg)
