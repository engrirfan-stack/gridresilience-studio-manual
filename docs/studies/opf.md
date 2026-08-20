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

## Running and results

Click **Run OPF**. Results include the optimized dispatch, voltage profile, and objective
value, and — like every study here — animate directly on the shared one-line diagram.
