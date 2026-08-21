# Optimal Power Flow (OPF)

The OPF workspace opens as a full-width document tab (rather than the narrow side drawer used
by other studies) since it has the most configuration surface, organized into sections.

## Overview

- **Study mode**: snapshot OPF or multi-period OPF (uses time-series and intertemporal device
  data)
- **Network formulation**: `ACPUPowerModel`, `ACRUPowerModel`, `IVRUPowerModel`,
  `LPUBFDiagPowerModel`

## Objective

Choose the optimization objective:

- Standard operating cost
- Minimize losses
- Voltage regulation
- DER/BESS dispatch

Generator costs, DER limits, BESS limits, load priorities, and controllable-device data are
all read from the shared component properties on your circuit — there's no separate cost
model to maintain.

## Network Constraints

Voltage lower/upper limits (per-unit) are set explicitly here. Thermal, ampacity,
transformer, capacitor, switching, radiality, DER, and BESS constraints are enabled
automatically based on what's actually present in the model and the selected formulation.

## Solver

| Field | Options |
|---|---|
| Solver | Ipopt, HiGHS, Gurobi |
| Time limit | Seconds |
| MIP gap | Fractional gap, for MIP-capable formulations |

!!! note "Solver licensing stays local"
    Whichever solver you select must be installed and licensed in your local environment.
    Gurobi licensing is never stored in the project file.

## System model

The worked example below uses the [IEEE 13-bus test feeder](../index.md), solved with the
`LPUBFDiagPowerModel` formulation and HiGHS.

## Running and results

Click **Run OPF**. Results include the optimized dispatch, voltage profile, and objective
value, and — like every study here — animate directly on the shared one-line diagram.

## Worked example

| Metric | Value |
|---|---|
| Termination status | OPTIMAL |
| Solve time | 0.017 s |
| Formulation | `LPUBFDiagPowerModel` |
| Solver | HiGHS |

!!! warning "Known limitation with this formulation"
    On this pipeline, `LPUBFDiagPowerModel` solves and terminates `OPTIMAL` correctly, but its
    per-unit voltage and physical-kW result fields aren't fully populated in the exported
    summary for this feeder — the objective and dispatch solve correctly, but voltage-profile
    and loss reporting for this specific formulation needs a fix before it's trustworthy for
    presentation here. For a fully populated voltage/loss/loading result on this same feeder,
    see the [Power Flow worked examples](power-flow.md#worked-examples), or use `ACPUPowerModel`
    with the Ipopt solver, which we also tested and traced to a convergence issue on this
    particular feeder rather than a reporting gap.

We're tracking both issues; this manual will be updated with a fully populated OPF result once
they're fixed.
