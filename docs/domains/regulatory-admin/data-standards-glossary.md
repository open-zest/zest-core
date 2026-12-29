# Data Standards Glossary (End-to-End)

Most of the digital standards needed across maritime, customs, and EU inland freight already exist around **UN/CEFACT MMT-RDM**. Containers stall at the port-to-rail boundary not because a schema is missing, but because **relational keys drop at the seam** and upstream records revert to PDFs or paper originals—forcing manual re-keying that drives preventable paperwork delays (~15%–20% of shipment delays).

---

## 1. End-to-End Standards Cross-Walk

| Stage | Domain / Layer | Core Standards & Artifacts | Primary Role | Common Seam / Re-Keying Break |
| :--- | :--- | :--- | :--- | :--- |
| **1. Title & Credit** | Commercial & Financial | **DCSA eBL**, **MLETR**, **e-COO**, **UN/CEFACT CII**, **MBL / HBL** | Establishes transferable title, commercial invoice, and origin before physical departure. | Paper originals or PDF bills of lading stall digital release prior to berthing. |
| **2. Pre-Arrival & Stowage** | Maritime & Terminal Ops | **BAPLIE**, **COPRAR**, **VERMAS (VGM)**, **IFTDGN / DGD**, **EMSWe** | Declares stowage plan, container discharge list, verified gross mass, and dangerous goods. | Terminal systems receive stowage data without binding it to inland rail/barge identifiers. |
| **3. Customs & Transit** | Border & Pre-Clearance | **ICS2 ENS**, **NCTS Phase 5/6 (MRN)**, **TSD** | Pre-arrival safety/security filing, customs transit guarantee, and temporary storage declaration. | Transit MRN and release status aren't auto-passed to the rail/barge operator at the gate. |
| **4. Port-to-Rail Seam** | **FTI004 Binding Layer** | `intermodalUnitId`, `transportModeChain`, `transferTerminalLocode`, `upstreamRefPointer` | Optional intermodal pointers registered before berthing to bind maritime, customs, and inland datasets. | Missing pointers cause manual re-keying and missed fixed rail batch cut-offs under Merchant Haulage. |
| **5. Inland Corridor** | EU Regulatory Transport | **eFTI (EU 2020/1056)**: **eCIM**, **eCMNI**, **eCMR**, **eDGD**, **EIR**, **Empty Depot Nomination** | Mode-specific consignment notes, equipment interchange receipt, and hazmat declarations. | Mode switches (sea → rail → road) trigger duplicate entry across carrier and terminal portals. |
| **6. Settlement & Provenance** | Instant Settlement | **Peppol**, **ISO 20022**, **VTE (Verified Trade Events)**, **CAN-DGSI-145-1** | Automated invoicing, payment clearing, and verifiable event/custody lineage. | Unverified exceptions trigger demurrage, dead-freight fees, and extended working-capital lockup. |

---

## 2. Why the Bill Lands Under Merchant Haulage

When a vessel delay, release hold, or re-keying error causes a container to miss a fixed rail batch cut-off under **Merchant Haulage**, the cost rarely stays where the slip started:

* **Missed rail slot:** Dead-freight or cancellation fees typically fall on the merchant or forwarder.
* **Port dwell:** Container demurrage ticks once post-discharge free time expires while waiting for the next train batch.
* **Balance sheet:** Working capital stays tied up longer—or shifts into emergency spot trucking.

Registering optional **FTI004** intermodal pointers before vessel berthing lets existing maritime, customs, and inland datasets bind before discharge, so **data precedes physical movement** ahead of the **9 July 2027** eFTI enforcement milestone.

---

## 3. Related Exhibits & Cross-Links

* **Standards Matrices:**
  * [eFTI / MMT-RDM Matrix](../../exhibits/zest_efti_mmt_rdm_matrix.html)
  * [VTE Schema Matrix](../../exhibits/zest_vte_schema_matrix.html)
  * [VTE Diagnostic](../../exhibits/zest_vte_diagnostic.html)
* **Architecture & Gaps:**
  * [Continuity, Gaps & Omissions](continuity-gaps-analysis.md)
  * [Data Definition](../data/definition.md)
  * [Contract Lifecycle & Working Capital Velocity](../financial/lifecycle-velocity.md)
  * [Physical Internet — Process Flow](../physical-internet/process-flow.md)
