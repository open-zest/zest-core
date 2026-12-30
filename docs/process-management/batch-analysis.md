# Batch Analysis & Discrete-Event Simulation (SimPy): The 50-Box Train Paradox

In discrete-batch logistics, linking 45 to 55 intermodal units (`80–100 TEU`) onto a single `740 m` European block train creates a coupled reliability equation: if an entire train consist cannot depart—or gets held at an external customs/traction border—until every loaded unit clears paperwork, **batch First-Time-Through (`FTT`) yield** collapses exponentially as batch size grows.

---

## 1. Coupled Batch Yield vs. Pre-Gated Consist Assembly

When unvalidated containers are loaded onto rail flatcars *before* customs (`ICS2` / `NCTS T1`), transport (`e-CIM` / `eFTI`), and commercial (`eBL` / `EN 16931`) invariants reconcile, consist reliability follows $Y_{\text{train}} = p^N$ (assuming independent unit document readiness $p$ across $N = 50$ intermodal units):

* **At $p = 95\%$ unit accuracy:** $0.95^{50} \approx 7.7\%$ probability that all 50 boxes clear without a single paperwork hold.
* **At $p = 98\%$ unit accuracy:** $0.98^{50} \approx 36.4\%$ clean-consist probability—meaning nearly two-thirds of trains still encounter at least one exception unit.
* **Two Expensive Failure Modes on European Rail:**
  * **Intra-EU Port/Ramp Crane Set-Out:** Identifying a held box after wagon loading typically forces a terminal RMG crane dig-out (or shunting cut) plus emergency long-haul truck recovery—often adding **~€1,500–€3,000+ per rescued box** (illustrative spot-drayage and re-handling penalty range, varying by corridor distance) and eroding thin intermodal rail margins on the remaining consist.
  * **External Border / Non-Schengen Whole-Train Shunt:** On multi-regime border crossings (such as Ukraine/Moldova/Black Sea feeder interfaces or non-EU transit corridors), a single discrepant manifest, `MRN`, or phytosanitary/provenance reference (`TRACES` / `CBAM`) can shunt an entire rake onto an inspection siding, risking its scheduled main-line `TAF-TSI` path.

**The ZeST Batch-Decoupling Rule:** Decouple *document batch validation* from *physical wagon loading*. Units passing the stateless `T-5` to `T-24h` **`Green` pre-validation gate** (keyed to a bounded **[Temporal Container Cycle ID](../temporal-data/index.md)**) earn a physical wagon slot assignment, pushing effective consist departure readiness toward steady-state Run-at-Rate reliability while isolating `Red/Yellow` units upstream.

---

## 2. SimPy Discrete-Event Simulation Modules (`solvers/`)

To quantify the operational impact of *Data-Precedes-Physical* manifest synchronization, Project Open ZeST models container movement from vessel discharge through yard staging to single-stack rail departure using **Python 3.11** and **SimPy**:

* **`dwell_sim.py` (Terminal Dwell Model):** Simulates container arrival, customs/regulatory clearance latency, yard stacking, and release gating under both legacy arrival-triggered clearance and `T-5` pre-arrival handshakes.
* **`zone_stow.py` (Zone-Block Stowage Heuristic):** Models vessel bay/zone grouping so pre-cleared containers discharge in rail-corridor sequence, minimizing unproductive LIFO yard shuffles.
* **`milkrun_sim.py` (Inland Rail Milk-Run Model):** Models European single-stack intermodal rail departures, passing-siding capacity, and the downstream cascade when missed clearance causes cargo to miss its assigned rail slot.

---

## 3. Modeled Benchmark Results (1,500-Box Corridor Baseline)

*(Figures below reflect deterministic `zest-core` SimPy baseline runs modeling an illustrative 98% pre-validated express stream; real-world terminal gains vary by crane density, rail-track geometry, and customs inspection rates.)*

| Metric | Legacy Arrival-Triggered Flow | ZeST Pre-Arrival (`T-5` Handshake) | Modeled Operational Impact |
| :--- | :--- | :--- | :--- |
| **Mean Container Dwell** | **57.39 hours** | **4.43 hours** | **92.3% reduction** in modeled transition dwell |
| **Unproductive Yard Re-Handles** | High (reactive LIFO dig-outs) | **0 modeled re-handles** (pre-cleared zones) | Direct quay-to-rail transfer for pre-cleared express stream |
| **10% Port Capacity Deficit Stress Test** | Queues compound nonlinearly; rail slots missed | Throughput stabilized via pre-sequenced release | Recovers effective virtual capacity without civil concrete |

### Reproducing the Benchmarks

All simulations are deterministic, unit-tested, and open source under Apache 2.0:

```bash
# Run validation tests
pytest

# Launch the interactive Streamlit digital twin
streamlit run app.py
```

---

## 4. Interactive Sandboxes & Corridor Simulators

* **Companion Bottleneck Discipline:** [Theory of Constraints (ToC) — 740m Sidings & Port of Constanța Case Study](theory-of-constraints.md)
* **[Launch Ship-to-Rail Two-Speed Terminal Sandbox](../exhibits/zest_two_speed_terminal_sandbox.html)** — Adjust `T-5` pre-arrival readiness (`0%` to `97%`) and toggle `Random Vessel Stow` vs. `Origin Zone-Block Stow` across a simulated 1,500-container vessel call feeding 6 TEN-T dry-port block-train rakes.

### 168-Hour Interactive Corridor Simulator

<iframe src="../../assets/simulators/zest_corridor_sim.html" width="100%" height="780" style="border: 1px solid #cbd5e1; border-radius: 8px; background: #ffffff;"></iframe>

<p><a href="../../assets/simulators/zest_corridor_sim.html" target="_blank" rel="noopener"><strong>Open Full-Screen 168-Hour Corridor Simulator &rarr;</strong></a></p>
