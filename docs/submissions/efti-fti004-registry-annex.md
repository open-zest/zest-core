# EU eFTI Registry of Identifiers (`FTI004`) — Technical Annex

* **Initiative:** European Commission Call for Evidence — Introduction of new identifiers in the eFTI registry of identifiers (`FTI004`)
* **Legal Basis:** `Reg. (EU) 2020/1056` & `Impl. Reg. (EU) 2024/1942`
* **Submitted:** November 2026 — James P. Reefe, Lead Architect, Project Open ZeST
* **Printable Standalone Brief:** [Open Print-Ready HTML Annex (`zest_efti_fti004_annex.html`)](../exhibits/zest_efti_fti004_annex.html)

> **Executive Thesis:** Enriching `FTI004` with takeover and delivery locations for road smart enforcement is a welcome improvement. Adding four lightweight, *optional* intermodal fields while the **eFTI XML Schemas V1.0.0 Beta** remain open for amendment resolves a structural road-centric blind spot—unlocking rail-port-road synchronization across the TEN-T network ahead of the 9 July 2027 compliance date at negligible marginal cost.

---

## 1. Regulatory Context & The Intermodal Blind Spot

Under `Regulation (EU) 2020/1056`, `Delegated Regulation (EU) 2024/2024` (Common Data Set), `Implementing Regulation (EU) 2024/1942` (`eFTI` Gate & `FTI004` authority access), and `Implementing Regulation (EU) 2025/2243` (`eFTI` platform functional requirements), the European Commission is establishing Europe's federated digital freight backbone.

In combined transport, a single ISO container or intermodal transport unit (`ITU`) moves across vessel, port terminal, rail wagon, and multiple drayage trucks. When the `FTI004` registry indexes Unique Identifying Links (`UILs`) primarily by road vehicle registration plates, visibility breaks at the exact handoff points where European freight loses the most time: port gates, inland rail ramps, and cross-border marshalling yards.

---

## 2. Proposed `FTI004` Schema Extensions (Optional / Non-Breaking)

To impose no extra reporting burden on road-only SMEs, all four proposed fields are specified as **optional** elements in the `eFTI` XML Schemas V1.0.0 Beta (Semantic and Normalized variants):

| Proposed `FTI004` Field | Standard / Format | Gate Lookup Function | Intermodal Value Unlocked |
| :--- | :--- | :--- | :--- |
| `intermodalUnitId` | `ISO 6346` (BIC) / `EN 13044` (ILU) | Indexes the `UIL` by container or swap-body ID alongside truck registration plates. | Maintains continuous regulatory identity across maritime → rail → drayage transfers. |
| `transportModeChain` | UN/ECE Rec. 19 Mode Codes (`1, 2, 3, 8`) | Flags multimodal / Combined Transport operations at registry level. | Supports automated verification of Combined Transport road-leg exemptions without roadside stops. |
| `transferTerminalLocode` | `UN/LOCODE` (5-char + terminal code) | Identifies the port or inland rail ramp where mode handoff occurs. | Allows national Gates to correlate pre-arrival clearance with port and rail terminal windows. |
| `upstreamRefPointer` | `DCSA 3.0 eBL` / `CIM-SMGS` / `MRN` hash | Non-sensitive pointer linking maritime/customs pre-arrival data to the `eFTI UIL`. | Enables **Data-Precedes-Physical** release prior to vessel berthing or train assembly. |

---

## 3. Case Study: Port of Constanța & the Black Sea / Orient–East-Med Corridor

Western European mega-hubs are not the only testbed for `eFTI`. High marginal returns on an intermodal `FTI004` registry emerge at fast-growing Eastern European gateways where physical rail infrastructure cannot expand fast enough to absorb geopolitical and Middle Corridor volume shifts:

* **Volume Surge:** As the largest port on the Black Sea, Constanța has absorbed record throughput (exceeding 92.5 million tonnes and 776,590 TEUs in recent peak years) driven by Black Sea transit, Middle Corridor flows, and the emerging Rail-2-Sea axis.
* **Physical Rail Bottlenecks:** Across Romania's CFR network, average freight train speeds have hovered near `15.9 km/h` with rolling-stock and track modernization underway. Along the broader TEN-T Orient/East-Med corridor, roughly half of rail sections still restrict 740-meter freight trains and over 85% lack operational ETCS.
* **The "Warehouses on Wheels" Trap:** When regulatory, customs, and commercial consignment data arrive fragmented—or physically with the carrier—containers dwell on port sidings awaiting manual clearance. Rail operators enforce strict slot restrictions to prevent trains from stalling as mobile storage, pushing delayed cargo back onto congested road arteries.
* **The Digital Lever:** Registering container-level `FTI004` pointers prior to vessel berthing (`T-5` / pre-gate) allows Member State Gates to complete risk-targeting before discharge, freeing terminals to transfer cleared units directly from quay to rail without yard re-handling.

---

## 4. Open-Source Simulation Evidence (`open-zest/zest-core`)

`zest-core` provides open-source Python / Pydantic v2 manifest models and SimPy discrete-event terminal simulations testing *Data-Precedes-Physical* synchronization under modeled port-rail constraints (including a 10% physical port capacity deficit across a 1,500-container Rotterdam corridor run):

| Modeled Metric | Simulation Benchmark | Architectural Implication |
| :--- | :--- | :--- |
| **57.39 h → 4.43 h** | Mean simulated container transition dwell (`1,500`-box baseline vs. `T-5` pre-arrival handshake) | Compresses terminal buffer wait without waiting on multi-year civil CapEx. |
| **Direct Quay-to-Rail** | Zone-sequenced transfer once regulatory clearance precedes physical discharge | Strips unproductive 3D yard re-handles from pre-validated cohorts. |
| **Vendor-Neutral** | Open Apache 2.0 alignment with `DCSA 3.0 eBL`, `eFTI` XML V1.0.0 Beta, and `EU ViDA` reuse | Zero proprietary platform lock-in across ports, rail operators, and national authorities. |

---

## 5. Summary Recommendation to DG MOVE

Physical rail upgrades along the Orient/East-Med and Baltic–Adriatic corridors require multi-year capital works. Adding optional intermodal identifiers (`intermodalUnitId`, `transportModeChain`, `transferTerminalLocode`, and `upstreamRefPointer`) to `FTI004` requires a minor, non-breaking update to the V1.0.0 Beta schema prior to final adoption—turning `eFTI` from a roadside paper-replacement tool into a digital velocity engine for European rail and combined transport.
