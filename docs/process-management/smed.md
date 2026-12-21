# Single-Minute Exchange of Die (SMED)

In manufacturing, **SMED** separates *internal setup* (work that forces the machine to stop) from *external setup* (preparation completed while the line keeps running). At an intermodal seaport or border railhead, the "die change" is the modal handover from vessel to block train.

---

## Converting Internal Dwell into External `T-5` Preparation

Legacy terminals treat almost every administrative and planning step as *internal setup*—starting the clock only after the container hits the asphalt stack (`50+` hours mean dwell). Project Open ZeST shifts setup outside the physical window:

| Handover Task | Legacy (Internal — Vessel at Berth) | ZeST SMED (External — `T-5` Pre-Arrival) |
|---|---|---|
| **Customs & Security** | Resolve `ICS2` / `NCTS T1` holds in the 3D yard stack | Lock `MRN` and `eFTI` `UIL` pointers 5 days pre-berth |
| **Rail Wagon Allocation** | Assign flatcars after discharge tally | Pre-allocate `TAF-TSI` wagon slots & twistlock configs to clean boxes |
| **Exception Handling** | Hold entire consignment batch for 2% dirty records | Divert `uhOh` boxes at discharge; release 98% clean stream immediately |
| **Stowage & Discharge** | Random inland mix requiring multi-tier yard shuffling | Origin zone-block stowage aligned to hinterland dry-port rakes |

---

## Operational Payoff

In the 1,500-container `zest-core` discrete-event baseline, externalizing data setup and routing pre-validated units through a dedicated express stream compresses mean seaport transition dwell from **57.4 hours to 4.4 hours** without adding quay cranes or yard acreage.

---

* **Up:** [Toolkit Overview](index.md)
* **Next:** [Load Balance](load-balance.md)
* **Interactive Testbed:** [Two-Speed Terminal Sandbox](../exhibits/zest_two_speed_terminal_sandbox.html)
* **Series Reference:** [S1 Part 4 — Corridor Error-Proofing](../series/s01/04-corridor-error-proofing.md)
