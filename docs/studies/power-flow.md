# Power Flow

Switch to the **Power Flow** workspace tab on your circuit's canvas to open the settings
drawer.

## System model

The worked example below uses the [IEEE 13-bus test feeder](../index.md) shown on the home
page — the same reference system bundled with the app.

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

## Worked example

A snapshot power flow solved on the IEEE 13-bus feeder (OpenDSS engine, default settings):

| Metric | Value |
|---|---|
| Converged | Yes, in 2 iterations |
| Total power delivered | 3567.1 kW / 1736.4 kvar |
| Total losses | 112.4 kW / 327.9 kvar |
| Voltage range | 0.9608 – 1.056 pu |

Per-phase bus voltages (selected buses, pu):

| Bus | Phase A | Phase B | Phase C |
|---|---|---|---|
| RG60 (regulator output) | 1.0560 | 1.0374 | 1.0560 |
| 671 | 0.9828 | 1.0403 | 0.9649 |
| 675 | 0.9763 | 1.0426 | 0.9630 |
| 611 | 0.9608 | — | — |
| 652 | 0.9753 | — | — |

<figure markdown>
  ![Voltage profile across all buses on the IEEE 13-bus feeder](../assets/images/ieee13_voltage_profile.png)
  <figcaption>Every bus stays within the &plusmn;5% ANSI band under nominal load.</figcaption>
</figure>

Line loading (percentage of each line's configured normal ampere rating):

| Line | Max current (A) | Rating (A) | Loading |
|---|---|---|---|
| 650–632 | 591.7 | 400 | 147.9% |
| 632–670 | 481.9 | 400 | 120.5% |
| 670–671 | 473.8 | 400 | 118.4% |
| 671–692 | 230.9 | 400 | 57.7% |
| 692–675 | 206.8 | 400 | 51.7% |

<figure markdown>
  ![Line loading percentages across the six most-loaded lines](../assets/images/ieee13_line_loading.png)
  <figcaption>Loading above 100% (red) is driven by the reference file's default line rating, per the note below.</figcaption>
</figure>

!!! note "About the 650–632 loading figure"
    The IEEE 13-bus reference file ships with a flat 400 A `NormAmps` rating on every line by
    default, which doesn't reflect an actual conductor's real ampacity — several lines in the
    published test case exceed it under full nominal load. Loading over 100% here reflects
    that default rating, not a validated thermal limit; set a real `NormAmps` per line if you
    need meaningful loading percentages for your own feeder.
