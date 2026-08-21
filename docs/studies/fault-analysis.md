# Fault Analysis

Fault Analysis runs directly on the shared one-line diagram — no separate model to build or
keep in sync.

## System model

The worked examples below run against all three bundled [reference
feeders](../user-guide/reference-feeders.md), each with a three-phase fault at a main
junction bus and a second fault case at a more electrically remote bus.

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

## Worked examples

=== "IEEE 13-Bus"

    Two independent fault cases (fault resistance 0.001 Ω):

    | Case | Bus | Fault type | Fault current | System minimum voltage |
    |---|---|---|---|---|
    | 1 | 671 | Three-phase-to-ground | ≈5850–5949 A per phase | 0.0021 pu |
    | 2 | 634 | Single line-to-ground | ≈16,400 A | 0.0592 pu |

    Both cases converged. The three-phase fault at 671 (a main feeder junction) draws roughly
    5.9 kA per phase and collapses system voltage almost to zero, as expected for a solid
    three-phase fault close to the substation electrically. The single-line-to-ground fault at
    634 — a low-voltage (480 V) bus just downstream of the `XFM1` transformer — draws a much
    higher fault current in amperes because of the low nominal voltage at that bus, even
    though the fault is electrically farther from the source; this is a normal characteristic
    of LV buses just past a step-down transformer, not a modeling artifact.

    <figure markdown>
      ![Fault current comparison between the two 13-bus cases](../assets/images/ieee13_fault_current.png)
      <figcaption>Fault current in amperes scales with how close a bus sits to the substation electrically and how low its nominal voltage is.</figcaption>
    </figure>

=== "IEEE 123-Bus"

    | Case | Bus | Fault type | Fault current | System minimum voltage |
    |---|---|---|---|---|
    | 1 | 57 | Three-phase-to-ground | ≈8340–9433 A per phase | 0.0034 pu |
    | 2 | 2 (single-phase lateral) | Single line-to-ground | ≈16,669 A | 0.0069 pu |

    <figure markdown>
      ![Fault current comparison on the 123-bus feeder](../assets/images/123Bus_fault_current.png)
      <figcaption>Bus 2 sits on a single-phase lateral, which is why its fault case is a genuine single-line-to-ground rather than three-phase.</figcaption>
    </figure>

=== "Iowa 240-Bus"

    | Case | Bus | Fault current |
    |---|---|---|
    | 1 | `t_bus1003_l` | ≈104.4–104.5 A per phase |
    | 2 | `t_bus1010_l` | ≈62.3–62.4 A per phase |

    <figure markdown>
      ![Fault current comparison on the Iowa 240-bus network](../assets/images/iowa240_fault_current.png)
      <figcaption>Both cases came back three-phase once solved (the second bus wasn't purely single-phase as intended) — fault currents are far lower here than on the two smaller feeders, consistent with this network's much lighter loading.</figcaption>
    </figure>

    !!! note "System minimum voltage omitted"
        As with the [power flow example](power-flow.md#worked-examples) on this network, the
        raw system-wide minimum voltage during these faults reads 0.0 pu — an artifact of
        de-energized buses behind open switches elsewhere in the network, not a physically
        meaningful post-fault voltage. We're reporting fault current only for this feeder.
