# Project Open ZeST — European Union Intermodal Freight

An open-source (Apache 2.0) systems engineering advocacy and reference architecture for **European Union Intermodal Freight**.

![Project ZeST: Holistic EU Intermodal System View](assets/diagrams/zest_holistic_system_view.svg)

---

## Core Principle: Data Precedes Physical Movement

European rail corridors and marine terminals rarely stall for lack of steel or crane lift alone—they stall when physical containers outrun the commercial, customs, and rail-consist records required to release them. When consignment data arrives late, fragmented, or bound only to a single road vehicle rather than a bounded `ISO 6346` **Container Trip Session**, prime seaport yards devolve into 3D administrative waiting rooms, block-train cutoffs slip, and cargo defaults back onto congested highways.

Before committing multi-year civil CapEx to new concrete, cranes, or yard expansions, Project Open ZeST stabilizes the three synchronization layers that govern corridor velocity:

1. **Upstream Information & Statutory Crystallization (`T-5` Pre-Arrival):** Mature schemas already exist across maritime title (`DCSA eBL`), customs transit (`ICS2` / `NCTS T1`), federated regulatory inspection (`EU eFTI` ahead of the **9 July 2027** Member State acceptance milestone), and rail telematics (`TAF-TSI` / `e-CIM`). Binding their primary pointers five days before vessel berthing shifts setup work off the physical quay.
2. **Deterministic Gate Triage (Decoupling Clean Flow from Exceptions):** Rather than holding an entire vessel discharge or 45-wagon rake hostage to a ~2–3% paperwork discrepancy tail, deterministic state gates route pre-validated containers directly from quay to siding-matched block trains while isolating incomplete or expired-TTL units (`uhOh` holds) into off-line resolution lanes.
3. **Working-Capital Pull (Dock-to-Bank Velocity):** Pairing physical handover with `eIDAS 2.0` Verified Trade Events (`VTE`), `EN 16931` e-invoicing, and `ISO 20022` / `SEPA Instant` settlement compresses balance-sheet WIP lock and avoids preventable demurrage and detention—creating commercial pull across Western European mega-hubs and Central & Eastern European / Three Seas gateways alike.

In the 1,500-container `zest-core` discrete-event simulation baseline, enforcing pre-arrival synchronization and exception isolation compresses modeled seaport transition dwell from `57.4` hours to `4.4` hours and unlocks roughly `10–15%` effective virtual capacity prior to new civil construction.

---

## Concise Blueprint Walkthrough

Use the left navigation panel (or the **Next** links at the bottom of each page) to step through the architecture:

* **[Conceptual Model & 3 Concurrent Flows](conceptual-model/index.md):** How the stacked *Financial*, *Data & Regulatory*, and *Physical* streams synchronize across deterministic state gates.
* **[Corridor Baseline](domains/physical-internet/process-flow.md) & [4-Phase Evolution](domains/physical-internet/corridor-evolution.md):** Moderate-granularity EU TEN-T & VTE baseline and phased corridor migration.
* **[Financial Lifecycle](domains/financial/lifecycle-velocity.md), [Data Lifecycle](domains/data/data-lifecycle-vte.md) & [Temporal Trip Sessions](temporal-data/index.md):** End-to-end contract velocity, stateless public pre-validation, and why payload `TTL` decay across container trip sessions is a critical eFTI blind spot.
* **[Physical Internet Geography](domains/geography/seaports.md) & [Interactive Simulators](sims/corridor-168h-sim.md):** Self-managing seaports, TEN-T load-balancing maps, dry ports, the 168-Hour Corridor Sim, Two-Speed Terminal, and 4-Track VSM.
* **[Regulatory Tailwinds](domains/data/definition.md), [Self-Management](domains/self-management/existing-orgs.md) & [EU Submissions](submissions/index.md):** Enacted mandates, continuity gaps, industry coalitions, and formal European Commission annexes (`FTI004` & `2027 Industrial AI Blueprint`).
