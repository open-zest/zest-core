# EU Mandates & Data Definition

European intermodal freight already operates under converging digital mandates, yet most implementations treat compliance as separate document filings at each mode boundary. Project Open ZeST defines **one canonical upstream data state** that satisfies statutory checkpoints without re-keying.

---

## Core EU Mandate Stack Across the Corridor

| Mandate / Framework | Operational Scope | ZeST Architectural Role |
|---|---|---|
| **ICS2 & EMSWe** | Pre-loading / maritime single-window entry | Anchors `T-5` pre-arrival cargo and vessel call crystallization (`M1–M2`) |
| **NCTS Phase 5 & UCC** | Customs transit (`T1`/`MRN`) across borders | Locks transit bond pointers before quay discharge (`M2–M3`) |
| **EU eFTI (Reg. 2020/1056)** | B2A digital freight transport information (enforcement milestone July 2027) | Mode-agnostic `UIL` / `FTI004` pointer carried across rail, barge, and road (`M3–M6`) |
| **TAF-TSI & ERA RINF** | Rail telematics, pathing, and siding parameters | Matches block-train consist geometry to physical route constraints (`M3–M5`) |
| **eIDAS 2.0, ViDA & ISO 20022** | Verifiable attestations, e-invoicing (`EN 16931`), and instant settlement | Binds physical handover (`M6`) to automated Dock-to-Bank payout (`M7`) |

---

## Canonical Intermodal Payload (`openmanifest.v1` + `FTI004`)

Rather than replacing domain schemas (DCSA, UN/CEFACT MMT-RDM, TAF-TSI), the ZeST data definition links four minimum cross-mode identifiers into an immutable pointer chain:

1. **`intermodalUnitId` (ISO 6346 / BIC):** Physical equipment identity decoupled from the pulling tractor or wagon.
2. **`transportModeChain`:** Planned modal sequence (e.g., Maritime → Rail → Last-Mile Dray) enabling corridor-level green-lane pre-clearance.
3. **`transferTerminalLocode` (UN/LOCODE):** Explicit transshipment synchronization nodes (seaport quay-to-rail, inland dry port).
4. **`upstreamRefPointer` (`MRN` / `UIL` / `eBL`):** Cryptographic reference linking customs and title state to physical custody events.

---

* **Up:** [Domains Overview](../index.md)
* **Next:** [eCommerce](ecommerce.md)
* **End-to-End Standards Cross-Walk:** [Data Standards Glossary (End-to-End)](../regulatory-admin/data-standards-glossary.md)
* **Schema Gap Analysis:** [Continuity, Gaps & Omissions](../regulatory-admin/continuity-gaps-analysis.md)
