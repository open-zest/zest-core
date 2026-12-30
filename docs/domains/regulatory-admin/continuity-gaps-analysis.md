# Continuity, Gaps & Omissions — Boundary Seams & Temporal Drift

**Policy & Registry Baseline:** Regulation (EU) 2020/1056 (eFTI), Implementing Regulation (EU) 2024/1942, & DG MOVE *FTI004* Registry Architecture  
**Author:** James P. Reefe, Lead Architect — Project ZeST (`open-zest/zest-core`) *(See formal archived filing: [eFTI FTI004 Registry Annex](../../submissions/efti-fti004-registry-annex.md))*

---

## Executive Position

Enriching the eFTI registry of identifiers (**FTI004**) with takeover and delivery location metadata for road smart enforcement is a high-value step toward contactless verification ahead of the **9 July 2027** application milestone of Regulation (EU) 2020/1056.

However, indexing FTI004 exclusively around road vehicle registration numbers risks baking two structural blind spots into Europe’s digital freight backbone:

1. **A Modal Boundary Blind Spot:** In combined transport, a single ISO container or intermodal transport unit (ITU) moves across vessel, port terminal, rail wagon, and multiple drayage trucks. Adding four lightweight, **optional** intermodal fields while the **eFTI XML Schemas V1.0.0 Beta** remain open for amendment unlocks rail-port-road synchronization across the TEN-T network without adding compliance overhead for road-only SMEs.
2. **A Temporal Session Omission:** Statutory checks verify that a single-leg payload hash is intact, yet omit bounded **Container Trip Session** continuity (`BOUND` at origin seal &rarr; `UNBOUND` at final delivery, damage claim, or TTL quarantine) and time-bound lifecycle expiration (`TTL`) across modal handoffs.

---

## Proposed FTI004 Schema Extensions (Optional / Non-Breaking)

| Proposed FTI004 Field | Standard / Format | Gate Lookup Function | Intermodal Value Unlocked |
| :--- | :--- | :--- | :--- |
| `intermodalUnitId` | ISO 6346 (BIC) / EN 13044 (ILU) | Indexes the UIL by container/swap-body ID alongside truck plates. | Preserves continuous regulatory identity across maritime → rail → drayage transfers. |
| `transportModeChain` | UN/ECE Rec. 19 (`1, 2, 3, 8`) | Flags multimodal / Combined Transport operations at registry level. | Automated verification of Combined Transport road-leg exemptions without roadside stops. |
| `transferTerminalLocode` | UN/LOCODE (5-char + terminal) | Identifies the port or inland rail ramp where mode handoff occurs. | Correlates pre-arrival clearance with port and rail terminal windows. |
| `upstreamRefPointer` | DCSA 3.0 eBL / CIM-SMGS / MRN hash | Non-sensitive pointer linking maritime/customs pre-arrival data to the UIL. | Enables **Data-Precedes-Physical** release before vessel discharge or train assembly. |

---

## 1. Boundary Continuity: Standards Exist; The Seam Is the Bottleneck

Maritime stowage (`BAPLIE`/`COPRAR`, `VERMAS`, `IFTDGN`), customs pre-arrival (`ICS2 ENS`, `NCTS`), commercial title/release (`DCSA eBL`/`MLETR`, `UN/CEFACT CII`), and EU inland regulatory transport (`eFTI` for `eCIM`/`eCMNI`/`eCMR`/`eDGD`) already have defined standards anchored in **UN/CEFACT MMT-RDM**. Delays happen at the berth and gate seam when keys drop or upstream records revert to PDFs and paper—forcing manual re-keying that feeds preventable paperwork delays and missed rail batches. Pre-arrival FTI004 registration (`upstreamRefPointer` + `intermodalUnitId` + `transferTerminalLocode` + `transportModeChain`) binds those existing domains before discharge.

| Gate / Leg | Standard(s) | Paper-to-Digital Gap |
| :--- | :--- | :--- |
| **Pre-Berth Stowage & Hazmat** | `VERMAS`, `IFTDGN` / DCSA DGD, `BAPLIE`/`COPRAR` | Mostly digital; occasional manual DGD PDFs on feeder relays. |
| **Pre-Berth Customs & Title** | `ICS2` (EU UCC CDM), `DCSA eBL` / `MLETR`, `CII` | ~35%–40% paper B/Ls; PDF invoices/packing lists re-keyed by brokers. |
| **Berth / Gate Release** | `NCTS` T1 (`MRN`), `EMSWe`, PCS / `COREOR` | NCTS is digital; wet-ink health/origin certs or PDF DOs still stall release. |
| **Inland Corridor & Handoff** | `eFTI` (Reg. 2020/1056), `TAF/TAP TSI`, `CODECO`/`COARRI` | Voluntary eFTI until July 2027; paper CMRs/EIRs & missing berth-to-rail keys. |

---

## 2. Temporal Omission: Static Payload Hashes vs. Container Trip Sessions (`TTL`)

Even where upstream and inland schemas are fully digitized, current EU eFTI rules leave an unaddressed **temporal vulnerability** across multi-day intermodal journeys:

* **Per-Vehicle Resets vs. Trip Session Continuity:** Shippers load and seal a container for one continuous voyage—from origin stuffing (`BOUND`) until the session terminates (`DELIVERED & EIR LOGGED`, `DAMAGED`, or `LOST` / quarantined). By scoping eFTI identifiers around single-vehicle consignment movements, state continuity resets at every quay-to-rail and dry-port-to-drayage switch unless anchored to a persistent container trip token.
* **Valid Hash, Stale Operational State:** Cryptographic hash verification through an eFTI Gate confirms a static dataset has not been tampered with since filing—it does **not** confirm that time-bound operational assertions remain valid hours or days later when a 740-meter block train closes its consist (e.g., live `DCSA eBL` surrender / carrier commercial release, `NCTS T1` transit window, reefer/veterinary `TRACES` validity, or `ADR`/`RID` hazmat siding clearance).
* **Deterministic Holds Over AI Interpolation:** When a payload-specific Time-to-Live (`TTL`) window or custody heartbeat expires between legs, software must not guess or interpolate synthetic ETAs. Project Open ZeST enforces deterministic pre-arrival state gates that divert expired-TTL or incomplete units into off-line resolution buffers (`uhOh` lanes) before physical discharge.

* **Interactive Proof:** [Explore Payload TTL Decay & Container Trip Sessions (`BOUND` &rarr; `UNBOUND`) &rarr;](../../temporal-data/index.md)

---

## Case Study: Port of Constanța & the Black Sea / Orient–East-Med Corridor

Strong marginal returns on an intermodal, session-aware FTI004 registry appear at high-growth Eastern European gateways where physical rail infrastructure cannot expand fast enough to absorb geopolitical and Middle Corridor volume shifts:

* **Volume Surge:** As the largest port on the Black Sea, Constanța has absorbed record throughput (exceeding 92.5 million tonnes and 776,590 TEUs in recent peak years) across Black Sea transit, Middle Corridor flows, and the emerging Rail-2-Sea axis.
* **Physical Rail Constraints:** Across Romania’s CFR network, average freight train speeds have hovered near 15.9 km/h with extensive rolling-stock modernization still underway. Along the broader TEN-T Orient/East-Med corridor, roughly half of rail sections still restrict 740-meter freight trains and over 85% lack operational ETCS.
* **The "Warehouses on Wheels" Trap:** When consignment and regulatory data arrive fragmented, stale, or physically with the carrier, containers dwell on port sidings awaiting manual clearance. Rail operators face strict slot restrictions to avoid turning trains into mobile storage, pushing missed rail volume onto congested road arteries.
* **The Digital Lever:** Registering container-level FTI004 pointers with active `TTL` validation prior to vessel berthing (`T-5` / pre-gate) allows Member State Gates to complete risk-targeting before discharge, enabling terminals to transfer cleared units directly from quay to rail without yard re-handling.

---

## Open-Source Simulation Evidence

Discrete-event terminal and rail-corridor simulations in [`open-zest/zest-core`](https://github.com/open-zest/zest-core) test *Data-Precedes-Physical* synchronization under realistic port-rail constraints:

* **57.39 h → 4.43 h** simulated mean container dwell (1,500-box corridor baseline vs. `T-5` pre-arrival handshake).
* **0 modeled yard re-handles** on clean express cohorts via zone-sequenced quay-to-rail transfer once clearance precedes physical discharge.
* **Vendor-neutral architecture** built in Python, Pydantic v2, and SimPy, aligned with DCSA 3.0 eBL and eFTI XML V1.0.0 Beta.

## Interactive Standards & Schema Crosswalks

* **[Container Trip Session & Payload TTL Tracker](../../temporal-data/index.md)** — Interactive payload lifecycle model contrasting persistent `ISO 6346` trip sessions against single-vehicle eFTI resets (`Valid Hash, Stale State`).
* **[eFTI & UN/CEFACT MMT-RDM Data Integration Matrix](../../exhibits/zest_efti_mmt_rdm_matrix.html)** — Four-layer alignment mapping EU eFTI (Reg. 2020/1056 & 2024/1942), FTI004 Registry extensions, UN/CEFACT MMT-RDM semantics, and GEFEG.FX subset governance across Milestones M1–M7.
* **[Verified Trade Events (VTE) & Financial Settlement Schema Matrix](corridor-bank-schema-crosswalk.md)** — Cross-reference of Layer 2 VTE attestations, eIDAS 2.0 / MLETR compliance, and ISO 20022 settlement triggers.
* **[Decoupling Intermodal Container Flow from Road Enforcement (DigitalTrade4.EU Technical Brief)](../../exhibits/zest_digitaltrade4eu_brief.html)** — Split-stack architecture separating mode-agnostic container bindings (`eFTI448` / ISO 6346, `MRN`/`UIL`, `BOUND`/`UNBOUND` + TTL) from road-specific compliance.

---

## Bottleneck & Continuity Diagnostic Exhibit

* **VTE Diagnostic:** [Open Interactive Diagnostic](../../exhibits/zest_vte_diagnostic.html)

---

## 2027 Enforcement Triage & Pre-Validation Tooling Audit

For the chronological breakdown of all 18 statutory 2027 EU milestones—and why isolated single-file syntax validators leave a cross-document pre-validation blind spot ahead of July–September 2027—see **[2027 Mandates & Pre-Check Gap](2027-mandates-and-precheck-gap.md)**.
