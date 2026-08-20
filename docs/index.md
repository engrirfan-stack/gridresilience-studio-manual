# GridResilience Studio

**GridResilience Studio** is a desktop application for building, studying, and restoring
electric distribution grids under OpenDSS, built around a visual one-line circuit editor,
a shared study workspace, and an integrated AI assistant ("GridMate") that can build
circuits and run studies from natural-language requests.

<figure markdown>
  ![IEEE 13-bus test feeder rendered from real circuit data](assets/images/ieee13_oneline.png)
  <figcaption>The IEEE 13-bus test feeder, one of the reference systems shipped with the app, rendered directly from its OpenDSS bus coordinates and line/transformer data.</figcaption>
</figure>

## What it does

GridResilience Studio combines a drag-and-drop OpenDSS circuit builder with a full stack of
power-system studies, all sharing the same one-line diagram so you never have to re-model a
circuit to switch between analyses:

| Capability | Engine |
|---|---|
| Circuit modeling & visual one-line editing | OpenDSS (via `opendssdirect.py`) |
| Power Flow | OpenDSS snapshot / PowerModelsDistribution.jl |
| Optimal Power Flow (OPF) | PowerModelsDistribution.jl (ACP, ACR, IVR, LinDist3Flow formulations) |
| Fault Analysis | OpenDSS fault-current solves across single/multi-bus scans |
| Maximal Load Delivery (MLD) | PowerModelsONM.jl, with selectable constraint sets |
| Block/Sectionalizing Restoration (BSR) | Full-horizon and rolling-horizon restoration optimization |
| AI Restoration | Robust, uncertainty-aware restoration dispatch |
| Solvers | Gurobi and HiGHS (MIP), Ipopt (NLP) |

## Who this manual is for

This manual assumes you're comfortable with basic distribution power-system concepts (buses,
lines, loads, per-unit voltage) but does **not** assume prior OpenDSS scripting experience —
the app is built so you rarely need to hand-write DSS text, though you always can.

## Where to start

- New to the app? Start with [Installation](getting-started/installation.md), then
  [Quick Start — Your First Circuit](getting-started/quickstart.md).
- Already have a circuit? Jump straight to the study you need under **Studies** in the nav.
- Looking for a specific OpenDSS property? See the
  [Component Property Reference](reference/opendss-component-reference.md).

!!! note "Source availability"
    This manual documents GridResilience Studio's features and workflows. The application
    itself is distributed as a signed installer rather than as open-source code.
