# Maximal Load Delivery (MLD)

MLD finds the switching state and dispatch that maximizes served load (optionally weighted by
priority) after a disturbance, using PowerModelsONM.jl.

## Settings

| Field | Options |
|---|---|
| Formulation | `LPUBFDiagPowerModel`, `FBSUBFPowerModel`, `ACPUPowerModel` |
| Solver | HiGHS, Gurobi, Ipopt |
| Algorithm | Single-network MLD, Multi-network MLD |
| Voltage bounds | Lower/upper limits, per-unit |
| MIP gap / Time limit | Standard MIP solver controls |

## Selecting constraints

MLD exposes ONM's constraint set directly as toggles, so you can relax specific constraints
the same way you would in a raw ONM settings file — without hand-editing JSON:

| Constraint | Effect when enabled |
|---|---|
| `disable-radiality-constraint` | Allow non-radial (meshed) switching states |
| `disable-block-isolation-constraint` | Allow load blocks to be partially energized |
| `disable-grid-forming-inverter-constraint` | Relax grid-forming inverter requirements |
| `disable-microgrid-networking` | Disallow networking separate microgrids together |
| `disable-microgrid-expansion` | Disallow microgrid boundary expansion |
| `disable-current-limit-constraints` | Ignore conductor current limits |
| `disable-thermal-limit-constraints` | Ignore thermal limits |
| `disable-switch-close-action-limit` | Remove the cap on switch closing actions |
| `disable-storage-unbalance-constraint` | Ignore storage phase-unbalance limits |
| `enable-strictly-increasing-restoration-constraint` | Require monotonically increasing restored load over the horizon |

Leave all toggles off to run with ONM's full default constraint set.

!!! note "Single-network only"
    Constraint toggles currently apply to single-network MLD runs. Multi-network
    (time-series) runs use ONM's tuned reference settings for the bundled multinetwork
    feeders (IEEE 13-, 240-bus) unmodified, to avoid destabilizing that reference pipeline.

## Running and results

Click **Run MLD**. Results report the optimal switching state, served-load percentage, and
per-bus dispatch, and animate on the one-line diagram exactly like a power flow result.
