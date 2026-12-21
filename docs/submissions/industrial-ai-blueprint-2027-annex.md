# EU Industrial AI Blueprint (2027) — Technical Evidence Annex

**Pre-Arrival Data Gating & Intermodal Corridor-to-Bank Evidence Pack**
* **Consultation Deadline:** 22 January 2027
* **Primary Anchor:** Reg. (EU) 2020/1056 (eFTI) — 9 July 2027
* **Scope:** Transport (2), Governance (8), A–D

> **Executive Synthesis:** Automation cannot compensate for unstabilized cross-border freight data. Pre-checking document integrity prior to submission and binding physical asset identifiers (ISO 6346, EVN, ENI) across existing maritime, customs, regulatory, and financial schemas isolates ~3% customs/exception holds without stalling mainline flows. Across European corridor models, shifting from post-arrival paper handling to pre-arrival T-5 data gating reduces port/rail dwell, unlocks virtual yard capacity without new civil CapEx, and accelerates working-capital velocity when linked to bank-controlled instant settlement.

---

## 1. Metric Reconciliation Across Survey Claims & Corridor Models

| Metric / Parameter | Consultation Narrative | Technical Exhibit / Model Figure | Scope & Reconciliation Basis |
| :--- | :--- | :--- | :--- |
| **Bad-Data Fallout / Virtual Capacity** | ~10–15% virtual capacity gain via fallout elimination | 18% manifest defect/rework rate; +32% peak yard capacity (+908 TEU slots freed) | 10–15% is a conservative network-wide planning floor; 18% defect / +32% yard peak reflects the Rotterdam 2,800 TEU ULCV batch simulation. |
| **Exception / Hold Isolation** | Isolate incomplete records to structured queues | ~3% customs holds or bad-order railcars split off mainline consist | Subset of total defects representing physical/customs holds that otherwise block 740m/750m block trains under static 1:1 foreign keys. |
| **Port-to-Rail Dwell Compression** | Compress terminal dwell variance | 57.4h → 4.4h (-92.3%, FCL baseline); 66.5h → 10.1h (-56.4h, 2,800 TEU batch) | Single-container direct quay-to-rail transfer vs. full 2,800 TEU vessel discharge batch with 8h rail block departures. |
| **Rail-vs.-OTR Breakeven Distance** | Expand intermodal rail competitiveness | >1,600 km / 550 km → 480 km (batch) or 195 km (corridor target) | Dependent on corridor linehaul speed (70 km/h), border wait elimination, and end-haul drayage distance. |
| **Working Capital & Settlement** | ~30 days → <10 days invoice-to-settlement cycle | €217.8M freed (4,840 TEU-days); <10s SEPA Instant payout post-bank approval | <10 days reflects end-to-end financed WIP cycle compression; <10s (e.g., 6.2s) measures payment rail finality after bank approval on clean delivery. |

---

## 2. Corridor Telemetry & 168-Hour Discrete-Batch Benchmarks

Evaluating corridor performance requires separating line-haul velocity from terminal and border dwell so optimization models target physical and administrative bottlenecks rather than blended averages:

* **Transit Velocity:** `Next_Gate_IN - Previous_Gate_OUT` (measures active line-haul movement across rail, barge, or road legs).
* **Terminal / Border Dwell:** `Gate_OUT - Gate_IN` (isolates port discharge wait, customs hold queues, and cross-border locomotive/crew swaps).
* **July 9, 2027 eFTI Outlier Handling:** Where a transit Member State misses uniform eFTI acceptance, unprotected flows revert to paper fallback; pre-validated digital records isolate the outlier leg without stalling compliant corridor traffic.

| Rotterdam Showcase Input / KPI (2,800 TEU Batch) | Legacy Paper SOP | T-5 Pre-Arrival Sync | Net Operational Delta |
| :--- | :--- | :--- | :--- |
| **Rail Dwell Time (Hours)** | 66.5 h | 10.1 h | -56.4 h (-84.8%) |
| **450 km End-to-End Time (Rail + Drayage)** | 75.9 h (~76 h) | 19.5 h (~20 h) | -56.4 h (OTR: 17.9 h) |
| **72-Hour Yard Clearance Rate** | 69% | 100% | +31 percentage points |
| **Rail + End-Haul Breakeven Distance** | >1,600 km | 480 km | -1,120+ km shift |
| **Working Capital Freed (@ €45,000 / TEU)** | Baseline WIP locked | 4,840 TEU-days freed | €217.8M unlocked |

---

## 3. Non-Breaking eFTI & UN/CEFACT MMT-RDM Integration Matrix

| Proposed Pointer | UN/CEFACT MMT-RDM Anchor | Format / Cardinality | Operational Function & B2A Preservation |
| :--- | :--- | :--- | :--- |
| `intermodalUnitId` | `Logistics_TransportEquipment.Identification` | ISO 6346 / ILU (1:N & N:1 safe) | Decouples physical container lifted by cranes from regulatory consignment UIL; handles LCL consolidation and split shipments. |
| `transportModeChain` | `Logistics_TransportMovement.Mode.Code` | UN/ECE Rec. 19 array, e.g. `["1","2","3"]` | Signals downstream eFTI Gates at T-5 that a unit is booked on rail rather than local road gate-out; ignored by road-only platforms. |
| `transferTerminalLocode` | `Logistics_Location.Identification` | UN/LOCODE + sub-code (e.g. `NLRTM-MV2`) | Identifies the exact modal-change node handing state from maritime/eFTI to rail e-CIM and TAF/TAP TSI telematics. |
| `upstreamRefPointer` | `ReferencedDocument.IssuerAssignedID` | URI / SHA-256 ref (Lineage link) | Zero-knowledge pointer verifying upstream customs/safety clearance (NCTS MRN, B/L) without duplicating commercial pricing fields. |

---

## 4. Field-Level Schema Cross-Walk (7 Mandated Families)

| Dimension | Maritime & Title (DCSA eBL 3.0) | EU Customs (ICS2 / NCTS) | EU Regulatory (eFTI / MMT-RDM) | Rail & Road (TAF-TSI / e-CMR) | Invoice (EN 16931) | Layer 2 VTE (W3C VC / vLEI) | Bank Rail (pacs.008) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary ID** | `transportDocumentReference` | MRN (18-char) + LRN | UIL (Gate + Platform + UUID) | Unique TrainID / `eCMR_UUID` | BT-1 Invoice ID | `vte_id` (URN / UUID) | `PmtId/UETR` + `EndToEndId` |
| **Physical Asset ID** | `equipmentReference` (ISO 6346) | `containerIdNumber` | `usedTransportEquipment.ID` | WagonNumber (EVN) + ILU/Plate | **MISSING** (No ISO 6346 field) | `assetRef` (ISO 6346 + EVN) | **MISSING** (No equip. slot) |
| **Cross-Schema Join Key** | `carrierBookingReference` | UCR (optional), Prev. Doc. | `associatedTransportDocument.ID` | `CustomerRef` (unvalidated text) | BT-13 PO Ref, BT-16 Despatch | `recordGroup` Fingerprint | `RfrdDocInf/Nb/Ustrd` (140c) |
| **Entity / Party ID** | `partyName` optional code | EORI | National VAT ID / EUID | 4-digit RICS / Text + VAT | BT-31 / BT-48 VAT + Reg# | vLEI + EUDI Wallet Cross-Walk | BICFI + IBAN + optional LEI |
| **Location Taxonomy** | 5-char UN/LOCODE | 8-char Customs Office Code | UN/LOCODE / NUTS / Geo | UIC Station / PLC / BIC Geofence | BG-15 Street Postal Address | Canonical Node Equiv. Hash | Debtor/Creditor Postal Address |
| **Title & Release Effect** | Negotiable Holder (`isToOrder`) | Customs Release Only | NONE (B2A/B2B Regulatory Info) | Carriage Custody / Disposal Only | Assignable Receivable Claim | Explicit 3-Gate Separation Flags | `pacs.002` ACSC Legal Finality |
| **Exception / Revocation** | `amendmentRequest` VOID | CC514C / IE514 Invalidation | Audit-logged Ver. (Reg. 2025/2243) | TrainRunning Interrupted / POD | BT-3 381 Credit Note | BitstringStatusList (Active/Revoked) | `camt.056` / `pacs.004` |

---

## 5. Six Pre-Pilot Structural Friction Points & Error-Proofing

1. **M:N Cardinality Break on Splits:** Static 1:1 foreign keys fail when ~3% customs holds or bad-order wagons split 1 PO across multiple invoices, K customs MRNs, or 45-wagon / 90-box block trains. *Resolution:* SHA-256 `recordGroup` Fingerprint graph linking.
2. **Four-Way Entity Silo (10.6% Exact Match):** Customs uses EORI, tax/eFTI uses VAT/EUID, rail uses RICS, and banks require LEI/IBAN (confirming BIS Project Insight's 10.6% exact LEI match rate). *Resolution:* Upfront vLEI / EUDI Wallet identity cross-walk prior to dispatch.
3. **EN 16931 Physical Blind Spot:** Standard EU e-invoices lack structured fields for ISO 6346 container IDs, eFTI UILs, or MRNs. *Resolution:* Bind physical unit references in the Layer 2 operational record before financing release.
4. **Operational Sign-Off Incentive Asymmetry:** Yard clerks and dock workers carry zero stake in exporter working capital. *Resolution:* Pair handheld QES ePOD sign-off with an instant Empty-Container Return Stop-Clock to align dock and carrier incentives.
5. **Governed AI Input Threshold (g_i^TE > 0.23):** Feeding incomplete or disputed shipment records into automated checks amplifies rework. *Resolution:* Disable generative inference on missing mandatory fields; isolate held/damaged units to structured exception queues before downstream execution.
6. **Short Payment Reference & Bank Approval Gate:** Instant payment rails carry only short references (max 140c unstructured / 35c `EndToEndId`). *Resolution:* Keep full shipping files at their source systems and transmit only a clean confirmation reference to the bank gate.

---

## 6. Split-Stack Architecture & Mode-Agnostic Primitives

* **Primitive 1 — Persistent Cargo Anchor:** ISO 6346 / ILU Container ID remains constant across vessel, rail, barge, and truck legs.
* **Primitive 2 — Explicit Trip Lifecycle:** `PLANNED → IN_TRANSIT → DELIVERED` with explicit error closure (`EXCEPTION_TERMINATED`) so reused containers do not inherit stale MRNs or UILs.
* **Primitive 3 — Time-Bounded Asset Binding (TTL):** Every `BOUND` / `UNBOUND` event carries a finite lease (12–24h quay buffer; scheduled transit window; delivery slot). Timeouts automatically trigger an `ORPHANED` alert before demurrage compounds and degrade verification state to unconfirmed rather than silently remaining active.

```json
{
  "container_id": "MSCU1234567",
  "customs_mrn_chain": ["26NL00012345678901"],
  "trip_uil": "eu-efti-uil-987654",
  "trip_state": "IN_TRANSIT",
  "action": "BOUND",
  "asset_mode": "RAIL_WAGON",
  "asset_id": "318845521234",
  "parent_service_id": "TRAIN-RFC-NSM-482",
  "location_locode": "NLRTM",
  "expires_at_utc": "2026-11-26T06:00:00Z"
}
```

---

## 7. End-to-End Milestones (M1–M7): Operational to Financial Flow

| Node | Corridor Milestone | Source Records & Validation Gate | Before → After Operational / Cash Effect |
| :--- | :--- | :--- | :--- |
| **M1** | **Order & Booking** (`CASH_CLOCK_STARTED`) | `EN 16931` PO/Invoice ref, `eFTI` booking, `vLEI` entity ID linked upfront. | Siloed booking/box IDs → Linked container, order, and destination zone from day one. |
| **M2** | **Ship Loading & Title** (`ON_BOARD_CONFIRMED`) | `DCSA eBL 3.0` title separated from `ICS2` security & `BAPLIE` stowage plan. | Paper/PDF holds → Digital loading and title verified while vessel is at sea. |
| **M3** | **T-5 Pre-Arrival Clearance** (`PRE_CLEARED_FOR_RAIL`) | `eFTI` + `NCTS T1` customs + carrier release; ~3% holds split to hold lane. | ~57.4h post-arrival wait → ~4.4h direct transfer; rare holds do not block train. |
| **M4** | **Rail Handover & Hub 1** (`ON_CORRIDOR_RAIL`) | Wagon/`EVN` assignment records & dynamic re-binding on switches. | Yard re-sorting & broken links → Scheduled train blocks & synced arrival tracking. |
| **M5** | **Border Check & Hub 2** (`BORDER_CLEARED`) | Cross-border `eFTI` & customs transit status verified prior to border. | Trains parked for paper checks → Smooth digital clearance with minimal/zero wait. |
| **M6** | **Dock Delivery Sign-Off** (`DELIVERY_CONFIRMED`) | QES `ePOD`/`eCMR` with verified signer; damage/shortage hold flag. | Paper receipt lag → Instant empty-container return stop-clock & clean trigger. |
| **M7** | **Bank Approval & Payout** (`PAID_AND_CLOSED`) | Short ref to bank compliance/credit gate; `ISO 20022` `SEPA Instant`. | Weeks of manual checks → <10s payout/SCF release (buyer still settles Net 30/60). |

---

## 8. Governance, Fast Certification & Pre-Pilot Guardrails

* **Human Agency & Deterministic Guardrails:** Separating probabilistic message translation from rule-based execution keeps dispatchers, customs clerks, and terminal operators in command of true exceptions rather than re-keying PDFs.
* **Reusable COTS Certification:** Certify the outer deterministic interface (schema validation, audit logging, non-inferential fallback, human escalation) once for COTS `eFTI`-compliant SaaS + bounded AI middleware so assurance transfers across TEN-T corridors without national recertification.
* **Off-Peak Pooled Compute:** Asynchronous, interruptible freight workloads (pre-submission validation, regulatory diffing, corridor simulation sweeps) fit off-peak European compute capacity (including EuroHPC AI Factories).
* **Phase 1 Pilot Guardrails:**
    1. Single-buyer door-to-dock FCL baseline before multi-buyer LCL deconsolidation;
    2. Open-account Net 30/60 via SCF discounting rather than forcing early buyer cash debit;
    3. Open governance choice for Layer 2 reliance liability (`eIDAS 2.0` QTSP, Port PCS / `eFTI` B2B extension, or regulated bank trade utility).
