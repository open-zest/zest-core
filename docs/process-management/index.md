# Pillar 3: Systems & Batch Operations

Process control, `Data-Before-Physical` gates, `uhOh` exception isolation, and discrete batch / `Mux` flow across corridor handoffs.

* **[Series 1 & Series 2 Hub](../series/index.md):** *Europe's Intermodal Reset* (Parts 1–7) and *Series 2: Discrete Batch Process Management*.
* **[Zero-CapEx Blueprint](../conceptual-model/synch-points.md):** State-gate, synchronized-stream, and scenario-delta blueprints.
* **[Data-Before-Physical Spec](../primer/index.md):** `BOUND`/`UNBOUND` state transitions, TTLs, and `uhOh` exception isolation.
* **[Discrete-Event Methodology](batch-analysis.md):** SimPy simulation and multi-actor process control methods.

---

## Interactive Value Stream Map & Swimlane Exhibits

Start with the **4-Track Corridor VSM** to compare active work against waiting and tied-up cash across `M1–M7` (or edit the JSON presets for your own corridor), then open the companion swimlanes for step-by-step roles, data links, and cash release:

1. **[4-Track Corridor VSM (Forkable Template)](../exhibits/zest_eu_tent_vte_corridor.html)** — Four stacked tracks (*Logistical Data*, *Regulatory / Customs*, *Financial Flow*, *Physical Movement*) with Value-Add vs. Wait ratios and editable presets.
2. **[EU Corridor & Delivery Proof Swimlane](../exhibits/zest_eu_tent_vte_corridor.html)** — 13-lane end-to-end operational, customs (`eFTI`), and bank payout flow across `M1–M7`.
3. **[Financial Flow & Cash Release Swimlane](../exhibits/zest_vte_financial_wip.html)** — Synchronized view showing how cutting port/border wait and verifying dock sign-off unlocks `<10s` payout or early financing.
4. **[12-Swimlane Process Evolution](../exhibits/swimlane-process-evolution.html)** — Four-phase progression from legacy rail breakeven down to direct transfer.
5. **[Gap & Bottleneck Diagnostic Map](../exhibits/zest_vte_diagnostic.html)** — First-cut feasibility map highlighting record-linking gaps and bank approval bottlenecks.
6. **[Digital Standards Cross-Walk Matrix](../exhibits/zest_vte_schema_matrix.html)** — Field-level alignment across maritime, customs, `eFTI`, rail/road, e-invoicing, and instant payment rails.

--

---

* **Interactive Tool:** [168-Hour Corridor Simulator](batch-analysis.md#168-hour-interactive-corridor-simulator)
