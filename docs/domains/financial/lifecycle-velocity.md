---
hide:
  - toc
---

# Financial Lifecycle — Contract Milestones & Working Capital Velocity

Digital synchronization turns intermodal freight into industrial eCommerce. Every shipment pairs two assets—the **Container** and its **Verified Data Token**. When verified milestones precede physical movement across standard **Net 30/60 open-account terms** (representing the bulk of EU industrial trade), terminal dwell compresses, demurrage stop-clocks fire at empty return, and bank-gated supply-chain settlement typically clears in seconds once approved.

---

## Contract Lifecycle & Working Capital Velocity Diagram (M1–M7)

<iframe src="../../../exhibits/zest_financial_contract_velocity.html" class="zest-exhibit-frame" height="760"></iframe>

* **[Open Full-Screen Contract Lifecycle & Working Capital Velocity Diagram](../../exhibits/zest_financial_contract_velocity.html)**

---

## End-to-End Milestone Ledger (M1–M7)

*Note: Settlement timings and dwell deltas below reflect modeled cohort assumptions (`T-5` pre-arrival synchronization + bank gate approval on clean delivery).*

| Node | Corridor Milestone | Key Record / Validation Gate | Cash & Settlement Effect |
| :--- | :--- | :--- | :--- |
| **M1** | Order & Booking (`CASH_CLOCK_STARTED`) | `EN 16931` PO/Invoice ref, eFTI booking, `vLEI` entity ID | Links container, order, and destination zone from day one |
| **M2** | Ship Loading & Title (`ON_BOARD_CONFIRMED`) | `DCSA eBL 3.0` title separated from `ICS2` & `BAPLIE` | Digital loading and title verified while vessel is at sea |
| **M3** | `T-5` Pre-Arrival (`PRE_CLEARED_FOR_RAIL`) | `eFTI` + `NCTS T1` customs + carrier release | ~2–3% holds split to exception lane without blocking mainline train |
| **M4** | Rail Handover & Hub 1 (`ON_CORRIDOR_RAIL`) | Wagon/`EVN` assignment & dynamic re-binding | Keeps container-to-order links intact across traction switches |
| **M5** | Border Check & Hub 2 (`BORDER_CLEARED`) | Cross-border `eFTI` UIL & customs transit status | Minimal border wait for pre-cleared traffic |
| **M6** | Dock Delivery Sign-Off (`DELIVERY_CONFIRMED`) | `QES` ePOD / `eCMR` with verified signer & `EIR` stop-clock | Empty-container return stop-clock aligns dock incentives |
| **M7** | Bank Approval & Payout (`PAID_AND_CLOSED`) | 35-char VTE ref to bank gate; `ISO 20022` `SEPA Instant` | Rapid SCF/payout release (buyer still settles Net 30/60) |

---

* **Detailed VTE & Error-Proofing Swimlane ("View 2"):** [Data Lifecycle & eCommerce — View 2 Architecture](../data/data-lifecycle-vte.md)
* **Interactive Batch Test:** [168-Hour Corridor Simulator](../../sims/corridor-168h-sim.md)
