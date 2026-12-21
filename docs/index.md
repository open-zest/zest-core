# Project Open ZeST — European Union Intermodal Freight

An open-source (Apache 2.0) systems engineering advocacy and reference architecture for **European Union Intermodal Freight**.

![Project ZeST: Holistic EU Intermodal System View](assets/diagrams/zest_holistic_system_view.svg)

---

## Core Principle: Data Precedes Physical Movement

European rail corridors and marine terminals rarely stall for lack of steel or crane lift alone—they stall when physical containers outrun the commercial, customs, and rail-consist records required to release them. When consignment data arrives late, fragmented, or bound only to a single road vehicle rather than the `ISO 6346` container, prime seaport yards devolve into 3D administrative waiting rooms, block-train cutoffs slip, and cargo defaults back onto congested highways.

Before committing multi-year civil CapEx to new concrete, cranes, or yard expansions, Project Open ZeST stabilizes the three synchronization layers that govern corridor velocity:

1. **Upstream Information & Statutory Crystallization (`T-5` Pre-Arrival):** Mature schemas already exist across maritime title (`DCSA eBL`), customs transit (`ICS2` / `NCTS T1`), federated regulatory inspection (`EU eFTI` ahead of the **9 July 2027** Member State acceptance milestone), and rail telematics (`TAF-TSI` / `e-CIM`). Binding their primary pointers five days before vessel berthing shifts setup work off the physical quay.
2. **Deterministic Gate Triage (Decoupling Clean Flow from Exceptions):** Rather than holding an entire vessel discharge or 45-wagon rake hostage to a ~2–3% paperwork discrepancy tail, deterministic state gates route pre-validated containers directly from quay to siding-matched block trains while isolating incomplete or disputed units (`uhOh` holds) into off-line resolution lanes.
3. **Working-Capital Pull (Dock-to-Bank Velocity):** Pairing physical handover with `eIDAS 2.0` Verified Trade Events (`VTE`), `EN 16931` e-invoicing, and `ISO 20022` / `SEPA Instant` settlement compresses balance-sheet WIP lock and avoids preventable demurrage and detention—creating commercial pull for voluntary digital adoption across Western European mega-hubs and fast-growing Central & Eastern European / Three Seas gateways alike.

In the 1,500-container `zest-core` discrete-event simulation baseline, enforcing pre-arrival synchronization and exception isolation compresses modeled seaport transition dwell from `57.4` hours to `4.4` hours and unlocks roughly `10–15%` effective virtual capacity prior to new civil construction.

---

## How This Blueprint Is Organized

Use the left navigation panel (or the **Next** links at the bottom of each page) to step through the architecture in linear sequence:

* **[Conceptual Model](conceptual-model/index.md):** Maps how the stacked *Financial*, *Data & Regulatory*, and *Physical* streams lock together across *Inputs*, *Transaction*, and *Output* synchronization gates.
* **[Domains](domains/index.md):** Grounds the model in Europe's operating reality—**Geography** (Seaports, TEN-T Corridors, Dry Ports & CEE/3SI parity), **Self-Management** (EU institutions and seven pre-competitive industry coalitions), **Data & Regulatory** (enacted EU mandates, parcel-to-box eCommerce flows, and `FTI004` cross-mode identifiers), **Financial** (working-capital velocity and contract risk), and **Physical Internet** (4-phase breakeven compression).
* **[Primer](primer/index.md) & [Process Management](process-management/index.md):** Translates manufacturing process controls—**Value Stream Mapping (VSM)**, **13-Lane Swimlanes**, **SMED**, **Load Balancing**, **Theory of Constraints** siding batching, and interactive **SimPy / 168-Hour Corridor Simulators**—directly onto TEN-T freight corridors.
* **[Submissions](submissions/index.md) & [LinkedIn Series](series/index.md):** Archives formal European Commission consultation annexes (`eFTI FTI004` and the `2027 EU Industrial AI Blueprint`) alongside the public executive commentary series.
