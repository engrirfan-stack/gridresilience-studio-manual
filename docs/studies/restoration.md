# Block/Sectionalizing Restoration (BSR)

The Restoration workspace plans switching and dispatch to restore service over a time
horizon after an outage, rather than a single snapshot.

## System model

A typical restoration study on the [IEEE 13-bus test feeder](../index.md) starts from a
contingency such as line 671–692 (the normally-closed tie switch shown dashed in the one-line
diagram) opening unexpectedly, isolating the 692/675 lateral. The [MLD](mld.md) worked example
shows what a healthy-topology solve looks like on this same feeder — restoration solves the
harder version of that problem: which switches to operate, and in what order over the
horizon, to get as much load back as the remaining topology allows.

## Settings

| Field | Options |
|---|---|
| Method | Full-horizon BSR, Rolling-horizon BSR, Robust restoration, AI Restoration |
| Horizon steps | Total planning horizon |
| Rolling window | Steps considered per re-optimization (rolling-horizon only) |
| Commit steps | Steps committed before the next re-optimization (rolling-horizon only) |
| Uncertainty | Deterministic, scenario-based, or robust |
| Solver | Gurobi, HiGHS |

## Choosing a method

- **Full-horizon BSR** solves the whole restoration horizon at once — most accurate, most
  computationally expensive.
- **Rolling-horizon BSR** re-optimizes a shorter window repeatedly, committing only the first
  few steps each time — scales to longer horizons at the cost of some optimality.
- **Robust restoration** hedges against worst-case uncertainty in load or damage assessment
  rather than optimizing a single deterministic scenario.
- **AI Restoration** — see [AI Restoration](ai-restoration.md) for what makes this option
  distinct from the optimization-based methods above.

## Uncertainty-aware runs

When **Uncertainty** is set to scenario-based or robust, restoration draws on scenarios built
in the [Scenario Generator](../user-guide/circuit-modeling.md#scenario-generator) — build
your contingency/demand scenario set there first.

## Running and results

Click **Run Restoration**. The app writes a restoration manifest tied to your current model;
native execution uses the installed BSR or AI Restoration adapter. Results include the
restoration timeline (which loads/blocks come back online at each step) and the switching
sequence used to get there — for example, a horizon-6 run might report the 692/675 lateral
re-energized by an alternate switching path at step 2, with the remaining feeder unaffected
throughout, or, for a more severe contingency, a partial restoration with specific loads
left shed for the full horizon because no feasible switching path reaches them.
