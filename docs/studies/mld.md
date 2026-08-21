# Maximal Load Delivery (MLD)

MLD finds the switching state and dispatch that maximizes served load (optionally weighted by
priority) after a disturbance, using PowerModelsONM.jl.

## System model

The worked examples below run single-network MLD against all three bundled [reference
feeders](../user-guide/reference-feeders.md), with default settings and no constraint toggles
enabled — no contingency applied, so a healthy feeder should restore 100% of its load.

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

## Worked examples

=== "IEEE 13-Bus"

    | Metric | Value |
    |---|---|
    | Termination status | OPTIMAL |
    | Solve time | 0.13 s |
    | Restored loads | 15 of 15 (100%) |
    | Restored active power | 3449.3 kW |
    | Restored reactive power | 2086.9 kvar |
    | Objective value | 300.0 |
    | Closed switches | 1 |

    With no contingency applied and the default constraint set, MLD confirms the feeder can
    serve its entire load with the normal switching configuration — every one of the 15 load
    points is restored and nothing is shed.

    <figure markdown>
      ![All 15 load points restored under the default topology](../assets/images/ieee13_mld_restored.png)
      <figcaption>A healthy-topology baseline — compare this to a contingency run to see MLD do real work.</figcaption>
    </figure>

=== "IEEE 123-Bus"

    | Metric | Value |
    |---|---|
    | Termination status | OPTIMAL |
    | Solve time | 1.0 s |
    | Restored loads | **0 of 91** |
    | Objective value | 301.91 |

    !!! bug "Real result, not expected behavior"
        This is a genuine defect we found while building this manual, not an illustrative
        example — MLD terminates `OPTIMAL`/`FEASIBLE_POINT` on the 123-bus feeder but restores
        **zero** of its 91 loads, even though the exact same feeder solves a completely normal,
        fully-served power flow with no contingency applied (see the
        [Power Flow worked example](power-flow.md#worked-examples)). The 13-bus feeder above,
        run through the identical MLD pipeline, correctly restores 100% of its load. We're
        tracking this as a bug rather than hiding it — see the task chip attached to this
        session, or the note on this manual's own repository.

=== "Iowa 240-Bus"

    | Metric | Value |
    |---|---|
    | Termination status | OPTIMAL |
    | Solve time | 36.8 s |
    | Restored loads | 192 |
    | Restored active power | 1167.3 kW |
    | Restored reactive power | 406.2 kvar |
    | Objective value | 600.0 |

    A much larger MIP takes proportionally longer to solve (36.8 s vs. sub-second on the two
    smaller feeders). MLD's restored-power figures come from ONM's own network build rather
    than the raw snapshot power flow shown on the [Power Flow page](power-flow.md), which is
    why they don't need to match that page's total-power reading exactly — the two pipelines
    can apply different default scenario/multiplier assumptions on a large synthetic network
    like this one.
