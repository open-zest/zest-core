# Load Balance (Heijunka): Smoothing Vessel Waves Against Rail Takt

Unleveled container arrivals (*Mura*) whipsaw European intermodal infrastructure: 18,000–24,000 TEU vessel calls dump multi-thousand-box surges onto North Range megaport aprons in 36-hour bursts, starving and then flooding fixed-capacity inland rail sidings while leaving Southern, Adriatic, Black Sea, and Baltic gateways unevenly utilized. Project Open ZeST applies production leveling (**Heijunka**) at both terminal and corridor scales.

---

## 1. Micro Terminal Leveling: Matching Vessel Surge to Daily Rail Takt

An electrified single-stack European rail terminal operates on a fixed daily **takt time** governed by siding length (`740 m` TEN-T target, typically `45–55` wagons / `80–100 TEU` per consist), crane cycle rate, and main-line slot windows. When 100% of discharged boxes enter a single unsegmented customs/commercial queue, paperwork variance causes trains to depart either under-utilized (carrying air) or delayed behind last-minute crane set-outs.

Using **[SMED `T-5` pre-arrival setup](smed.md)**, terminals segment vessel discharge upstream into three leveled flow lanes before the ship reaches berth:

1. **Stream A — Pre-Validated Express ("Green / Clean Doc"):** Units whose customs, transport (`eFTI`), and commercial (`eBL` / `EN 16931`) invariants reconcile prior to arrival bypass deep storage stacks and meter directly into scheduled block-train departure slots at predictable takt intervals.
2. **Stream B — Scheduled Commercial Buffer (Dry-Port Pull):** Boxes with known deferred delivery windows move via planned off-peak shuttles to inland dry ports rather than consuming high-cost seaside quay aprons.
3. **Stream C — Exception Quarantine ("Red-Yellow / `uhOh`"):** Units flagged with missing `MRN`/`TRACES` tokens, mass drift, or unpaid commercial holds divert immediately into an isolated exception buffer—preventing single-box administrative fallout from stalling main-line rail consists (see **[Batch Analysis](batch-analysis.md)**).

---

## 2. Macro Corridor Leveling: Multi-Gateway Catchment Parity

When port-to-rail transition drag and cross-border re-keying friction drop via pre-validated digital handoffs, freight distribution levels naturally across Europe's perimeter gateways:

* **Challenger-Port & CEE/3SI Catchment Expansion:** Compressing seaside rail-handoff dwell from multi-day stacks toward same-shift shuttle turns expands the inland competitive catchment of Adriatic, Aegean, Black Sea, and Baltic gateways (such as Trieste, Koper, Rijeka, Piraeus, **Port of Constanța**, and Gdańsk) into Central and Eastern Europe—unlocking **~10%–15% modeled virtual network capacity** across existing TEN-T corridors without waiting on multi-year North Sea civil expansion.
* **Rail-vs-Road Breakeven Compression:** In `zest-core` corridor value-stream comparisons, stripping out multi-day terminal administrative dwell lowers modeled intermodal rail breakeven distance from roughly **550–750 km toward ~195–250 km** (depending on corridor access charges and drayage radius), making high-frequency regional dry-port shuttles commercially viable.

---

## Related Exhibits & Toolkits

* **External Setup Mechanics:** [SMED — Virtual Terminals Beat Pouring Concrete](smed.md)
* **Interactive Sandbox:** [Two-Speed Terminal (TST) Simulation](../sims/two-speed-terminal.md)
* **End-to-End Corridor Timing:** [Corridor Value Stream Map (VSM)](vsm.md) & [4-Phase Corridor Evolution](../domains/physical-internet/corridor-evolution.md)
