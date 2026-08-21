# Fault Analysis

Fault Analysis runs directly on the shared one-line diagram — no separate model to build or
keep in sync.

## System model

The worked example below uses the [IEEE 13-bus test feeder](../index.md), applying faults at
bus 671 (a main three-phase junction) and bus 634 (a 480 V bus just downstream of the
`XFM1` step-down transformer).

## Selecting fault buses

In the **Fault Analysis Settings** drawer, select one or more buses from the list (populated
from your circuit), then click **Add selected buses** to add them as fault cases. Each case
appears in a table with its own **Bus / Fault / Phases / R (ohm) / On** columns, so you can
build a batch of different fault scenarios before running anything.

## Fault settings

| Field | Options |
|---|---|
| Fault type | Single line-to-ground, line-to-line, double line-to-ground, three-phase-to-ground |
| Phases | Populated based on the selected fault type (e.g. A/B/C for single line-to-ground; ABC-G for three-phase) |
| Resistance | Fault resistance in ohms |
| Run mode | **Independent bus scan** (each case solved separately) or **Simultaneous multi-bus faults** (all selected cases applied together) |

## Solve behavior

Each case is solved with OpenDSS's normal solve first; if that fails to converge, the app
automatically falls back to a Direct solve and reports which method was used, rather than
silently returning a non-converged result.

## Running and results

Click **Run Fault Study**. Results report fault current magnitude and post-fault voltage at
every bus, for every case — export them from the **Results** workspace tab, or ask
[GridMate](../user-guide/gridmate.md) to summarize a specific case.

## Worked example

Two independent fault cases solved on the IEEE 13-bus feeder (fault resistance 0.001 Ω):

| Case | Bus | Fault type | Fault current | System minimum voltage |
|---|---|---|---|---|
| 1 | 671 | Three-phase-to-ground | ≈5850–5949 A per phase | 0.0021 pu |
| 2 | 634 | Single line-to-ground | ≈16,400 A | 0.0592 pu |

Both cases converged. The three-phase fault at 671 (a main feeder junction, three phases
present) draws roughly 5.9 kA per phase and collapses system voltage almost to zero, as
expected for a solid three-phase fault close to the substation electrically. The
single-line-to-ground fault at 634 — a low-voltage (480 V) bus just downstream of the `XFM1`
transformer — draws a much higher fault current in amperes because of the low nominal voltage
at that bus, even though the fault is electrically farther from the source; this is a normal
characteristic of LV buses just past a step-down transformer, not a modeling artifact.

<figure markdown>
  ![Fault current comparison between the two cases](../assets/images/ieee13_fault_current.png)
  <figcaption>Fault current in amperes scales with how close a bus sits to the substation electrically and how low its nominal voltage is.</figcaption>
</figure>
