# Power Flow

Switch to the **Power Flow** workspace tab on your circuit's canvas to open the settings
drawer.

## Settings

| Field | Options |
|---|---|
| Engine | OpenDSS snapshot, PowerModelsDistribution |
| Mode | Single snapshot, or time-series (requires attached `LoadShape`s) |
| Formulation | `ACPUPowerModel`, `ACRUPowerModel`, `IVRUPowerModel`, `LPUBFDiagPowerModel` |
| Solver | Ipopt, HiGHS, Gurobi |
| Voltage bounds | Lower/upper limits in per-unit, used for reporting violations |
| Time step | Minutes per step, for time-series mode |

## Running

Click **Run Power Flow**. Progress and solver output stream into the drawer's log; on
completion the one-line diagram animates line loading and bus voltage, and a full results
table is available under the **Results** workspace tab.

## Reading results

- **Voltage profile**: per-bus, per-phase voltage in per-unit, flagged if outside your
  configured bounds
- **Line loading**: current/power flow on every line as a percentage of rated ampacity
- **Losses**: total real and reactive losses for the solved network

Ask [GridMate](../user-guide/gridmate.md) about any of these directly — *"what's the voltage
at 671"* — without opening the results table yourself.
