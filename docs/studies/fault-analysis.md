# Fault Analysis

Fault Analysis runs directly on the shared one-line diagram — no separate model to build or
keep in sync.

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
