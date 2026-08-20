# Interface Overview

## Sidebar

The left sidebar is the app's primary navigation:

| Page | Purpose |
|---|---|
| Dashboard | Landing page and recent activity |
| Smart Meter Calendar | Load-shape/meter data browsing |
| Scenario Generator | Synthesize load-profile and contingency scenarios for a system |
| Run and Validate | Batch validation and execution of configured studies |
| Maximal Load Delivery | Direct MLD launch shortcut |
| Network Viewer | Inspect an existing circuit without opening the full builder |
| Results | Browse saved study outputs |
| Power Flow & OPF | Direct launch shortcuts for those two studies |
| AI Restoration | Direct AI Restoration launch shortcut |
| Fault Analysis Lab | Standalone fault-analysis workspace |
| **Grid Engineering Studio** | The main hub — circuit builder plus every study, sharing one diagram |
| Settings | Solver licensing, environment paths, GridMate API key |

Most day-to-day work happens in **Grid Engineering Studio**, since it's the only page where
building and every study type share the same one-line diagram.

## Grid Engineering Studio layout

Grid Engineering Studio is organized as a row of workspace tabs across the top:

**System Builder · Import Convert · Unified Library · Studies · Fault Matrix · Animated
One-Line · Export Validate · Schema Test Library · Execution Log**

Below that, a second tab row — **Workspace: Build · Power Flow · OPF · Fault Analysis · MLD
· Restoration · Converter/BESS · Results** — switches which study is active on the *same*
canvas. Selecting a study workspace other than Build opens the **study settings drawer** on
the right, with fields specific to that study (see each study's page under **Studies**).

## Canvas toolbar

Above the canvas itself is a compact toolbar: **Components** (open the searchable palette),
**Properties** (toggle the property editor), **Select**/**Pan** tools, zoom in/out, **Fit**
(fit the whole network), **Fit Selection**, **100%** (reset zoom), **P/Q Flow** (refresh the
animated power-flow overlay), **Pause** (freeze the animation), **Mini-map** (toggle the
bottom-right overview), and **Full Canvas** (Cmd+Shift+F distraction-free mode). On a narrow
window the toolbar wraps to a second row rather than truncating labels.

A small mini-map in the bottom-right corner of the canvas shows the whole diagram with the
current viewport highlighted — useful once a feeder has more than a screenful of components.

## Property editor

Selecting any component opens its property editor, generated directly from the
[OpenDSS component property reference](../reference/opendss-component-reference.md) — every
field maps to a real OpenDSS property, with the same name, type, and default the DSS engine
uses.
