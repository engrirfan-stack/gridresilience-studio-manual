# About the Developer

<figure markdown>
  ![Irfan Ullah](https://engrirfan-stack.github.io/assets/Irfan_profile.png){ width="180" style="border-radius:50%;" }
</figure>

## Irfan Ullah

**Power Systems Researcher · Ph.D. Researcher, Electrical Engineering**
Texas A&M University — Aug. 2022–Present
Bryan/College Station, TX

- Email: [irfan@tamu.edu](mailto:irfan@tamu.edu)
- LinkedIn: [linkedin.com/in/irfan2012](https://www.linkedin.com/in/irfan2012)
- GitHub: [github.com/engrirfan-stack](https://github.com/engrirfan-stack)
- Personal site: [engrirfan-stack.github.io](https://engrirfan-stack.github.io/)

## Background

Irfan is a Ph.D. researcher in Electrical Engineering at Texas A&M University, focused on the
resilient operation of electric power distribution systems — black-start restoration, maximal
load delivery, microgrid coordination, and distributed energy resources. Related interests
include converter-based systems, solid-state transformers, grid-forming/grid-following
converter control, and data-center power infrastructure resilience — the same research areas
that shape GridResilience Studio's [MLD](studies/mld.md), [restoration](studies/restoration.md),
and [SST data center interface](user-guide/sst-data-center.md) features.

Education: B.Sc. in Electronics Engineering, M.Sc. in Electrical Engineering, and current
Ph.D. in Electrical Engineering at Texas A&M University. Prior experience includes summer
research internships at Los Alamos National Laboratory (2024, 2025) and teaching as a TA for
ECEN 325 (Electronics) at Texas A&M.

Technical background: Julia/JuMP, PowerModelsDistribution.jl, PowerModelsONM.jl, Python,
OpenDSS, mixed-integer optimization solvers, power electronics modeling, and physics-based
system simulation — the exact stack GridResilience Studio is built on.

## GridResilience Studio

Irfan founded and developed GridResilience Studio, an integrated research software platform
for power-system modeling, simulation, optimization, restoration, validation, visualization,
and diagnostics. It grew directly out of the research above: a way to make the same
OpenDSS/PowerModelsDistribution.jl/PowerModelsONM.jl workflow behind the publications below
accessible without hand-writing Julia scripts for every study.

### End-to-end automation framework

At its core, GridResilience Studio is an end-to-end automation framework that creates or
imports OpenDSS networks, prepares load and PV profiles, generates uncertainty scenarios,
configures studies, executes the Python and Julia backends, validates the resulting operating
states in OpenDSS, and exports results as JSON, CSV, Excel, plots, and technical reports. The
same pipeline carries a circuit from first component placement through to a finished,
validated study — see [Circuit Modeling](user-guide/circuit-modeling.md) and
[Scenario Generator](user-guide/circuit-modeling.md#scenario-generator) for how that looks in
practice.

### Studies and constraints

The platform implements snapshot and time-series [power flow](studies/power-flow.md),
snapshot and multi-period [optimal power flow](studies/opf.md), single-network and
multinetwork [maximal load delivery](studies/mld.md), full-horizon and rolling-horizon
[black-start restoration](studies/restoration.md), and MLD studies under load and PV
uncertainty scenarios. Across these studies, it integrates voltage, thermal, ampacity,
radiality, switching, DER, BESS, transformer-tap, capacitor-control, grid-forming-source, and
intertemporal storage constraints — the same constraint families exposed as toggles on the
[MLD settings page](studies/mld.md#selecting-constraints).

### AI-based restoration research

Beyond the optimization-based methods, Irfan has developed experimental AI-based restoration
methods using multi-agent decision-making, reinforcement learning, and Decision Transformer
models for topology reconfiguration, priority-based load pickup, DER and BESS dispatch, and
electrical-feasibility screening — the research direction behind
[AI Restoration](studies/ai-restoration.md).

### Visual system builder and diagnostics

A visual system builder lets you add, connect, edit, and configure buses, lines, switches,
transformers, regulators, loads, generators, PV systems, BESS units, capacitors, and monitors,
with automatic generation of OpenDSS-ready circuits — see
[Interface Overview](user-guide/interface-overview.md) and
[Component Library](user-guide/component-library.md). On top of that, the platform adds
single-line visualization, component inspection, energized-path tracing, restoration
playback, voltage and loading overlays, dispatch visualization, and scenario comparison.

### GridMate

Irfan also developed **GridMate**, an offline assistant built into the app that explains
component properties, solver outputs, infeasible models, topology errors, voltage and
thermal violations, invalid parameters, and OpenDSS validation failures — no API key or
internet connection required for this mode. See the [GridMate Assistant](user-guide/gridmate.md)
page for the full picture, including its optional LLM-agent mode for building and running
studies from natural-language requests.

### Technologies

Python, Julia, JuMP, PowerModelsONM.jl, PowerModelsDistribution.jl, OpenDSS, PySide6, Gurobi,
Ipopt, and HiGHS.

## Selected publications

- **IEEE PES General Meeting** (Jul. 2026) — *Two-stage robust maximal load delivery on a
  large-scale distribution system* (accepted)
- **IEEE PES T&D** (May 2026) — Poster: *Robust black-start restoration under demand
  uncertainty*
- **IEEE TPEC** (Feb. 2026) — *Sequential black-start restoration using
  PowerModelsDistribution and PowerModelsONM*
- **NAPS** (2025) — *Sequential black-start restoration using PowerModelsONM.jl*
- **IEEE PES General Meeting** (Jul. 2025) — Poster: *PowerModelsONM-based maximal load
  delivery under load and PV variability*
- **Grid Science Winter School and Conference** (Jan. 2025) — Black-start restoration
  presentation
- **IEEE TPEC** (2025) — *Power-loss minimization in active distribution systems using
  PowerModelsDistribution*
- **NAPS** (2024) — *Sequential black-start restoration in active distribution networks and
  microgrids*
- **IEEE PES General Meeting** (Jul. 2024) — Poster: *Black-start restoration for power
  distribution systems*
- **TAMU / LANL** (Mar. 2024) — Poster: *Distribution-system resilience under extreme weather
  events*

For the full, up-to-date list, see [engrirfan-stack.github.io](https://engrirfan-stack.github.io/).
