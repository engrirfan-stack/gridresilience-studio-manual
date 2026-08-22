# Power Flow

Switch to the **Power Flow** workspace tab on your circuit's canvas to open the settings
drawer.

## System model

The worked examples below run against all three bundled [reference
feeders](../user-guide/reference-feeders.md) — IEEE 13-bus, IEEE 123-bus, and Iowa
240-bus — so you can see how results scale with feeder size.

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

## Worked examples

=== "IEEE 13-Bus"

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
        The IEEE 13-bus reference file ships with a flat 400 A `NormAmps` rating on every line
        by default, which doesn't reflect an actual conductor's real ampacity — several lines
        in the published test case exceed it under full nominal load. Loading over 100% here
        reflects that default rating, not a validated thermal limit.

=== "IEEE 123-Bus"

    | Metric | Value |
    |---|---|
    | Converged | Yes, in 19 iterations |
    | Total power delivered | 3615.2 kW / 1311.5 kvar |
    | Total losses | 96.0 kW / 192.5 kvar |
    | Voltage range | 0.9792 – 1.050 pu |
    | Buses / lines | 132 / 126 |

    <figure markdown>
      ![Most-loaded lines on the IEEE 123-bus feeder](../assets/images/123Bus_line_loading.png)
      <figcaption>Same NormAmps-default caveat as the 13-bus case applies to the lines above 100%.</figcaption>
    </figure>

    A larger feeder needs more Newton-Raphson iterations to converge (19, vs. 2 for the
    13-bus case) but the solved voltage profile stays comfortably within the ANSI band —
    123-bus is a well-conditioned test system by design.

=== "Iowa 240-Bus"

    | Metric | Value |
    |---|---|
    | Converged | Yes, in 2 iterations |
    | Total power delivered | 51.0 kW / 1131.3 kvar |
    | Total losses | 46.2 kW / 41.5 kvar |
    | Buses / lines | 437 / 435 |

    !!! info "Why 437, not 240"
        See [Reference Feeders](../user-guide/reference-feeders.md#iowa-240-bus) — the name
        refers to 240 primary buses; the rest are secondary-side service-transformer buses.

    <figure markdown>
      ![Most-loaded lines on the Iowa 240-bus network](../assets/images/iowa240_line_loading.png)
      <figcaption>A much larger, lightly-loaded synthetic network — loading stays well under 15% on every line shown.</figcaption>
    </figure>

    !!! warning "Minimum voltage reads near zero"
        This solve's raw minimum voltage came back at 0.036 pu, which is not a real
        under-voltage condition — it reflects one or more buses that are electrically
        de-energized behind an open switch or breaker in this large synthetic network's
        default configuration, not a converged operating point. We're leaving the number out
        of the table above rather than presenting it as if it were physically meaningful;
        treat any single extreme low-voltage reading on a large multi-switch network as a
        signal to check switch states before trusting it as a violation.
