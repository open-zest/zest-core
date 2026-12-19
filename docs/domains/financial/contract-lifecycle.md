# Contract Lifecycle

Linking physical movement to bank settlement across standard **Net 30/60 open-account terms** (~80% of EU industrial trade) requires bridging seven distinct schema families without conflating regulatory information, cargo title, and irrevocable payment finality[cite: 6, 8].

## End-to-End Milestone Lifecycle (M1–M7)

| Node | Corridor Milestone | Key Record / Validation Gate | Cash & Settlement Effect |
| :--- | :--- | :--- | :--- |
| **M1** | Order & Booking (`CASH_CLOCK_STARTED`) | EN 16931 PO/Invoice ref, eFTI booking, vLEI entity ID | Links container, order, and destination zone from day one |
| **M2** | Ship Loading & Title (`ON_BOARD_CONFIRMED`) | DCSA eBL 3.0 title separated from ICS2 & BAPLIE | Digital loading and title verified while vessel is at sea |
| **M3** | T-5 Pre-Arrival (`PRE_CLEARED_FOR_RAIL`) | eFTI + NCTS T1 customs + carrier release | ~3% holds split to hold lane without blocking mainline train |
| **M4** | Rail Handover & Hub 1 (`ON_CORRIDOR_RAIL`) | Wagon/EVN assignment & dynamic re-binding | Keeps container-to-order links intact across switches |
| **M5** | Border Check & Hub 2 (`BORDER_CLEARED`) | Cross-border eFTI & customs transit status | Zero/minimal border wait for pre-cleared traffic |
| **M6** | Dock Delivery Sign-Off (`DELIVERY_CONFIRMED`) | QES ePOD / eCMR with verified signer & hold flag | Instant empty-container return stop-clock aligns dock incentives |
| **M7** | Bank Approval & Payout (`PAID_AND_CLOSED`) | Short ref to bank gate; ISO 20022 SEPA Instant | <10s payout/SCF release (buyer still settles Net 30/60)[cite: 8, 9] |

## Structural Friction Points to Close Before Pilot

* **EN 16931 Physical Blind Spot:** Standard EU e-invoices lack structured fields for ISO 6346 container IDs, eFTI UILs, or MRNs—bind physical unit references in the Layer 2 operational record before financing release.
* **ISO 20022 Short Reference Limit:** Instant payment rails (`pacs.008`) carry max 140c unstructured / 35c `EndToEndId`—keep full shipping files at their source systems and transmit only a clean confirmation reference to the bank gate.
* **Four-Way Entity Silo:** Customs uses EORI, tax/eFTI uses VAT/EUID, rail uses RICS, and banks require LEI/IBAN (10.6% exact LEI match rate)—resolve via upfront vLEI / EUDI Wallet identity cross-walk[cite: 7].

---

* **Up:** [Domains Overview](../index.md)
* **Companion Page:** [Velocity of Money](velocity-of-money.md)
* **Standards Cross-Walk:** [Data Standards Glossary (End-to-End)](../regulatory-admin/data-standards-glossary.md)
