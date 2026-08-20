# Quick Start — Your First Circuit

This walkthrough builds a tiny circuit from scratch and runs a power flow on it, so you can
see the whole loop — build, study, read results — in one pass.

<figure markdown>
  ![Workflow: component library, canvas, study workspace, results, GridMate](../assets/images/workflow.svg)
  <figcaption>The whole app is built around one shared one-line diagram: build once, run any study against it.</figcaption>
</figure>

## 1. Open Grid Engineering Studio

From the sidebar, choose **Grid Engineering Studio**. This opens the **System Builder**
workspace tab with an empty canvas, the **Component Library** on the left, and a toolbar
above the canvas (Select, Pan, Fit, zoom, P/Q flow refresh, mini-map, and Full Canvas focus
mode).

## 2. Place a source and a load

1. In the component library, find **Vsource** (or your feeder's substation source) under
   *Sources* and drag it onto the canvas.
2. Drag a **Line** between two buses to connect them — drop it near two nearby bus symbols,
   or double-click the Line tool to activate wiring mode and click bus-to-bus.
3. Drag a **Load** onto the far end and set its `kW`/`kvar` in the property editor that opens
   on the right when the component is selected.

## 3. Set base voltage and validate

Open **Study Settings** or the **Validate** action in the ribbon to check the model — it
flags issues like unconnected buses, missing base kV, or components with default 0-rated
values before you try to solve anything.

## 4. Run a Power Flow

Switch to the **Power Flow** workspace tab (still on the same canvas). In the settings
drawer on the right:

- **Engine**: OpenDSS snapshot (fastest) or PowerModelsDistribution (for formulations other
  than the OpenDSS solver)
- **Mode**: single snapshot, or time-series if you've attached load shapes
- Click **Run Power Flow**

Results appear in the **Results** tab and animate directly on the one-line diagram (line
loading and voltage color the diagram; use **P/Q Flow** in the toolbar to refresh the
animation after a re-solve).

## 5. Ask GridMate about it

Open **GridMate** (bottom-right chat button) and ask something like *"what is the voltage at
[bus name]"* — it reads the study you just ran and answers directly, asking a clarifying
question if the bus name is ambiguous. See [GridMate Assistant](../user-guide/gridmate.md)
for the full range of what it can do, including building and running whole studies from a
plain-language request.

## Next steps

- Load one of the bundled reference feeders (IEEE 13-, 123-, or 240-bus) from **Import
  Convert** instead of building from scratch — see [Circuit Modeling](../user-guide/circuit-modeling.md).
- Read [Component Library](../user-guide/component-library.md) for what each part does.
- Move on to [Optimal Power Flow](../studies/opf.md), [Fault Analysis](../studies/fault-analysis.md),
  or restoration studies once your circuit solves cleanly.
