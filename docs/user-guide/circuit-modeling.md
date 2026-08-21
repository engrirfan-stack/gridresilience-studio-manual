# Circuit Modeling

## Building visually

Circuits are built by dragging components from the library onto the canvas and wiring them
with **Line** connections. Every component keeps its underlying OpenDSS representation, so
what you build is exactly what gets exported and solved — there's no lossy translation step.

## Importing an existing feeder

Use **Import Convert** to bring in an existing OpenDSS model (a `Master.dss`/`Compile`-style
file tree). The importer:

- Resolves `Redirect`/`Compile` includes recursively, so components defined in separate files
  (line codes, load definitions, regulator controls) are pulled into the same document
- Rewrites `Buscoords` file references to absolute paths, so bus coordinates still resolve
  correctly if the imported copy lives in a different folder than the original
- Synthesizes a flat `LoadShape` for any `Load` that's missing one, so time-series and
  scenario tooling downstream doesn't fail on an undefined `pmult`/`qmult`

The app ships several reference feeders out of the box, including the **IEEE 13-bus**,
**123-bus**, and **240-bus (Iowa)** test systems — see
[Reference Feeders](reference-feeders.md) for diagrams of each, rendered from their real
circuit data.

## Bus coordinates and the one-line layout

Bus positions on the canvas come from the circuit's `Buscoords` data when present (as in the
IEEE 13-bus diagram on the home page); otherwise the app auto-lays-out new buses as you place
components. You can drag any bus to reposition it — layout is purely cosmetic and never
affects the underlying electrical model.

## Scenario Generator

The **Scenario Generator** page creates variant load profiles and contingency sets for a
system — multiple demand scenarios, switching states, or fault contingencies — for use in
restoration and robust-optimization studies. It works against single-network and
multi-network (time-series) models, and against every bundled reference feeder size (13-,
123-, and 240-bus).

## Validation

Run **Validate** before any study. It checks for:

- Unconnected or dangling buses
- Components missing a base kV or other required rating
- Power-electronics chains (battery → converter → SST, etc.) with an unassigned or
  mismatched interface — see [SST Data Center Interface](sst-data-center.md) for the case
  this specifically guards against
- Devices attached to more buses than their type supports (most components attach to one bus;
  two-port devices like SST attach to two)

## Exporting

**Export Validate** writes the circuit back out as plain OpenDSS text — a `Master.dss` you
can open in any OpenDSS-compatible tool outside this app.
