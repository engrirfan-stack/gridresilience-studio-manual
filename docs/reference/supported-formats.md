# Supported Formats & Roadmap

An honest accounting of what GridResilience Studio can import today, and what's planned.

## Today

| Format | Status |
|---|---|
| **OpenDSS** (`.dss`, including `Redirect`/`Compile` file trees) | ✅ Fully supported — this is the app's native circuit format. Import Convert resolves includes and bus coordinates automatically; see [Circuit Modeling](../user-guide/circuit-modeling.md). |

Every reference feeder in this manual — the [IEEE 13-bus, 123-bus, and Iowa 240-bus
systems](../user-guide/reference-feeders.md) — was loaded this way, and every worked example
in the [Studies](../studies/power-flow.md) section was run against a genuine OpenDSS model
with no format conversion involved.

## Planned

| Format | Status |
|---|---|
| **MATPOWER / MATLAB case files** (`.m`, `mpc.bus`/`mpc.branch`/`mpc.gen` structs) | 🔲 Not yet implemented |
| **PSS/E RAW** (`.raw`, PTI fixed-format bus/branch/generator records) | 🔲 Not yet implemented |
| **PSCAD** project files | 🔲 Not planned — PSCAD's project format is a complex, largely undocumented proprietary XML structure; feasibility depends on further investigation |

Both MATPOWER and PSS/E RAW import are on the roadmap for the **Network Viewer** and **Import
Convert**. Neither is available in the current build — if a page or tooltip elsewhere ever
implies otherwise, treat this page as the source of truth.

## Why this matters for you today

If you have an existing model in MATPOWER or PSS/E format, the practical path right now is to
convert it to OpenDSS outside the app (for example with `pandapower`'s MATPOWER/PSS-E
converters, or PowerModels.jl's `parse_file`, exporting the resulting network to DSS text)
and then import the converted `.dss` file normally. This manual will be updated the moment
native import lands.
