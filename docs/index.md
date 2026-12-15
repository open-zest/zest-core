# Project ZeST: Intermodal Corridor Control & Synchronization Manual

**Reference Architecture for European Intermodal Freight — Process Stabilization First, Architected CapEx Downstream.**

<object type="image/svg+xml" data="assets/diagrams/zest_holistic_system_view.svg" style="width:100%; max-width:1120px; height:auto; display:block; margin: 1rem auto;">
  <img src="assets/diagrams/zest_holistic_system_view.svg" alt="Project ZeST Holistic EU Intermodal System View">
</object>

**Start Here:** [Engineering Control Manual](#1-control-thesis-regulatory-baseline-20262027) · [Zero-CapEx Blueprint & Execution Roadmap](architecture/zero-capex-blueprint.md) · [168-Hour Corridor Simulator](simulator.md) · [TEN-T & VTE Corridor Swimlane](exhibits/zest_eu_tent_vte_corridor.html)

---

## 1. Control Thesis & Regulatory Baseline (2026–2027)

European intermodal freight suffers from a **synchronization deficit**, not an immediate shortage of rail track or terminal concrete. Physical intermodal loading units (ILUs) accumulate unproductive dwell because consignment, customs, and slot states are resolved reactively at physical gates rather than upstream of movement.

In 2026, paper manifests and unlinked PDF workflows are commercially non-viable. European practitioners have an immediate execution window anchored by binding regulatory milestones:

* **9 July 2027 — Regulation (EU) 2020/1056 (eFTI):** Full mandatory acceptance of electronic freight transport information by EU Member State authorities via certified eFTI platforms and gateways, governed by **Commission Implementing Regulation (EU) 2025/2243** (functional/technical specifications) and **Regulation (EU) 2024/1942** (common data sets).
* **In Force — Telematics Applications TSI (Commission Implementing Regulation (EU) 2026/253):** Establishes harmonized rail and multimodal terminal telematics data exchange, including electronic consignment notes (`eCN`) aligned with eFTI data structures.
* **Engineering Rule — Process First, Concrete Downstream:** Process control (upstream data gating, exception isolation, batch multiplexing) requires near-zero CapEx and yields immediate dwell compression. Civil CapEx—dry-port placement, siding extensions, crane additions—belongs *downstream* as an architected response to proven corridor flow parameters rather than a patch for uncoordinated handoffs.

[Launch 168-Hour Corridor Simulator](simulator.md)
[Inspect Zero-CapEx Blueprint](architecture/zero-capex-blueprint.md)
[Data-Before-Physical Spec](architecture/data-precedes-physical.md)

---

## 2. System Boundary: Three Decoupled Planes

Treating `eFTI` as an end-to-end operational control system causes architectural failure. Project ZeST enforces strict separation of concerns across three planes:

| Plane | Scope & Governance | Primary Standards & Mechanisms | What It Does **Not** Do |
| :--- | :--- | :--- | :--- |
| **1. B2A Regulatory Inspection Plane** | Business-to-Authority compliance verification upon inspection request | Regulation (EU) 2020/1056 (`eFTI`), Reg. (EU) 2025/2243, Unique Identification Link (UIL / QR) | Does not execute customs clearance, terminal slot assignment, or commercial payment |
| **2. B2B Operational State-Machine Plane** | Multi-party physical & data orchestration across sea, rail, dry port, and road | `Data-Before-Physical` FSM, `ICS2` / `NCTS`, `Telematics TSI` (Reg. 2026/253), `e-CIM` / `eCMR`, `ISO 6346` / `ILU` | Does not replace internal ERP/TOS databases; standardizes inter-organizational handoff gates |
| **3. Commercial & Settlement Plane** | Title control, verified custody transfer, and working-capital release | `DCSA eBL` / `MLETR`, cryptographic `ePOD` / Verified Trade Events (`VTE`), `Peppol` e-Invoicing, `ISO 20022` | Does not move physical cargo; triggers financial release upon uncontested physical milestones |

---

## 3. Core Control Rules & Gate Guardrails

### 3.1 Data-Before-Physical & Temporal Binding (`t`)
Every operational and regulatory query evaluates state at an explicit timestamp `t`:

1. **Upstream Readiness Gate (`T-5` / Pre-Arrival):** Consignment, equipment, weight (`VGM`), and regulatory payloads must validate *before* the physical unit reaches a port gate, border checkpoint, or train consist cutoff.
2. **Explicit Lifecycle Binding:** An equipment identifier (`ISO 6346` BIC code or `ILU-Code`) is never treated as a permanent shipment key. Associations transition explicitly through `BOUND` (at stuffing/seal) → `IN_TRANSIT` (indexed by `leg_sequence`) → `UNBOUND` (upon verified POD with explicit `valid_until` / TTL) so container reuse never leaks stale consignment state.
3. **Anti-Hostage Pool Segmentation:** Units are classified prior to physical handoff into **Great / AOK** (validated, cleared for automated flow) and **uhOh** (missing data, weight/seal discrepancy, or customs hold). Exception units route automatically to a dedicated hold/rework spur so one non-compliant container never delays a 750 m block train or blocks a terminal crane cycle.

![Data-Before-Physical State Gate](assets/diagrams/zest_state_gate.svg)

### 3.2 Four-Question Gate Guardrails
Every inter-organizational handoff (M1–M7) is governed by four deterministic parameters:

1. **Pre-Condition:** Exact data and clearance states required before physical entry or lift.
2. **Expected Event:** Canonical message/telemetry signal confirming transition completion.
3. **SLA Timeout:** Maximum elapsed time allowed before flagging a stalled transition.
4. **Automated Fallback:** Deterministic rerouting of timed-out or failed units to the `uhOh` exception queue without halting compliant batch flow.

---

## 4. Border & Gate Friction Economics (CEE & Network Load Balance)

Border and terminal gate queues are an economic tax created by serial, paper-bound verification at physical choke points.

* **Asymmetric Impact on Central & Eastern Europe (CEE):** Inconsistent cross-border rail handover rules, legacy inspection workflows, and rolling-stock dwell ("warehouses on wheels") disproportionately penalize CEE and Three Seas corridors—widening rail-vs.-road breakeven distances and locking up equipment capacity.
* **Network-Level Levers (*Series 1*):** Stabilizing border and terminal gates enables the macro corridor shifts analyzed in [Series 1: Europe's Intermodal Reset](series/index.md):
  * **Load-Balancing Europe:** Shifting volume off saturated North Sea mega-hubs onto balanced TEN-T rail and challenger port spines.
  * **Maritime Wave Absorption (Return to Suez):** Buffering schedule variance from deep-sea routing shifts via upstream pre-clearance rather than port yard stacking.
  * **Corridor-by-Corridor Rollout:** Deploying identical state-gate logic one seaport-to-hinterland spine at a time rather than waiting for pan-European consensus.

---

## 5. Iterative Continuous Improvement Engine (PDCA)

Because no single executive controls every legal entity along an intermodal corridor, practitioners advance through bounded **Plan → Do → Check → Act (PDCA)** cycles:

1. **Plan (Empirical Baseline):** Reconstruct handoff timestamps from existing TMS/TOS logs to separate pure transit time from inter-organizational queue dwell.
2. **Do (Segmented Express Lane):** Partition compliant pre-cleared shipments into a **Digital Express** flow while isolating exceptions into a **Hold / Rework** lane.
3. **Check (Control-Limit Verification):** Track dwell distributions, departure reliability, and working-capital turn against statistical control limits rather than misleading averages.
4. **Act (Standardize & Replicate):** Push top exception root causes back into upstream origin validation and replicate the calibrated corridor template to the next TEN-T spine.

---

## 6. Practitioner Execution Sequence (`Precursor → Action Item → Payoff`)

| Sequence Step | Precursor | Action Item | Payoff (What It Buys the Practitioner) |
| :--- | :--- | :--- | :--- |
| **1. Data & Regulatory Spine** | Structured internal booking/equipment records (`ISO 6346` / `ILU`); `eFTI` scoped strictly to B2A inspection | Enforce `Data-Before-Physical` (`T-5`) gates via lightweight COTS connectors; enforce `BOUND` → `UNBOUND` TTL & `leg_sequence`; isolate `uhOh` exceptions | Eliminates dual-process re-keying; removes paper border/gate stops ahead of **9 July 2027**; prevents single-box train/stack hostage delays |
| **2. Port, Border & Rail Operations** | Step 1 pre-arrival gates active; corridor dwell separated from transit time | Gate physical entry/consist assembly on verified data; eliminate cross-border & **CEE** dwell; load-balance corridors & Suez waves; optimize batch sizing & multiplexing (`Mux`, **[Series 2](series/index.md)**); place dry ports to engineer rail-vs.-road breakeven | Compresses port/border dwell; expands virtual yard capacity without civil CapEx; lowers rail-vs.-truck breakeven distance |
| **3. Trade Finance & Settlement** | Digital title/consignment continuity (`DCSA eBL` / `MLETR`, `e-CIM` / `eCMR`, `eCN`) + verifiable dock `ePOD` / `VTE` | Audit logistics vendors on container velocity (`ICS2` / `EMSW` / `eFTI`, digital continuity, fast `ePOD`, `Peppol` + `ISO 20022`); bind working-capital release to uncontested `VTE` milestones | Accelerates working-capital turnover; shortens dock-to-cash settlement; cuts demurrage, detention, and billing disputes |
| **4. Iterative PDCA Scaling & CapEx** | Segmented pilot live with empirical handoff timestamps and control limits | Run continuous PDCA reviews on exception tails; scale corridor-by-corridor across TEN-T; allocate downstream dry-port/terminal CapEx using proven flow data | Compounding corridor throughput and reliability with low upfront risk and evidence-backed CapEx allocation |

---

## 7. Field Manual Index

* **[168-Hour Corridor Simulator](simulator.md):** Discrete-event model testing dwell compression, virtual yard capacity, rail-vs.-road breakeven, and working-capital velocity.
* **[Architecture & Data-Before-Physical Spec](architecture/index.md):** Finite state machine transitions, canonical identifiers, and B2A vs. B2B interface boundaries.
* **[TEN-T Maps & 3SI Parity](maps/index.md):** European corridor topology, breakeven curves, and CEE/Three Seas parity analysis.
* **[Methodology (SimPy DES)](methodology/index.md):** Stochastic arrival variance, queue modeling, and multi-organization process control stack.
* **[Policy & EU eFTI (`FTI004`)](policy/index.md):** Technical regulatory submissions on intermodal identifiers and smart enforcement.
* **[Series 1: Europe's Intermodal Reset](series/index.md):** Completed 7-part analysis covering data timing, Suez routing shifts, value stream mapping, error-proofing, working capital, CEE/Three Seas parity, and corridors as assembly lines. *(Series 2: Discrete Batch Process Management — placeholder in development.)*

---

## Guided Path Through the System View

* **Path A — Regulation as Enabler (`9 July 2027` eFTI & `2026/253` TSI):** Start in [Policy & EU eFTI](policy/index.md) and [Section 2: Three Decoupled Planes](#2-system-boundary-three-decoupled-planes) to separate statutory B2A inspection from operational orchestration.
* **Path B — Working Capital Velocity (`VTE` & `<10s` Settlement):** Open the [VTE Financial WIP Map](exhibits/zest_vte_financial_wip.html) and [Step 3 of the Execution Sequence](#6-practitioner-execution-sequence-precursor-action-item-payoff) to see how verified physical events cut capital dwell and accelerate cash release.
* **Path C — Systems & Batch Operations (`Data-Before-Physical`, `uhOh` Isolation & `Mux`):** Read the [Zero-CapEx Blueprint](architecture/zero-capex-blueprint.md), [Data-Before-Physical Spec](architecture/data-precedes-physical.md), and [Series 1 & Series 2](series/index.md) for gate rules, exception isolation, and discrete batch flow.
* **Path D — Whole-EU Network & Rationalized CapEx:** Run the [168-Hour Corridor Simulator](simulator.md) and inspect [TEN-T Maps & 3SI Parity](maps/index.md) to test dwell compression, rail-vs.-road breakeven shifts, and downstream CapEx trade-offs across the EU network.
