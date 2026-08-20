# SST Data Center Interface

Solid-state transformers (SSTs) are increasingly used to interface large, power-electronics
-dominated loads — like AI/HPC data centers — directly to the medium-voltage distribution
feeder, replacing a conventional line-frequency transformer with an MV-to-DC-to-LV-AC
converter chain. GridResilience Studio includes a guided wizard that builds this interface
correctly in one step, informed by published SST data-center modeling work and the solid
-state-transformer topology described in *"SST-Based Marine Shipboard System"* (Ullah,
Rahman, Khan — IEEE TPEC 2023).

## What the wizard builds

Right-click a medium-voltage bus and choose **Create SST Data Center Interface** to generate:

1. An **SST** component (`afe_control_mode = grid_following` by default), attached to the
   selected MV bus and a new LV bus (480 V by default)
2. An **IT load** on the LV bus, sized in kW with a configurable Power Usage Effectiveness
   (PUE)
3. A **VFD cooling load**, sized proportionally to the IT load's PUE overhead
4. A battery + DC/DC converter + DC bus/link chain, with the battery's
   `assigned_converter_id` set to the SST (since the SST itself performs the AC/DC role — no
   separate converter is needed) and its `kv` matched to the LV bus

## Why the connection order matters

The LV-side attachment is created **before** the MV-side attachment internally. The app
resolves which bus a device sits on by walking attachments in order, so getting this backward
silently assigns the wrong bus to downstream devices even though the diagram looks correct.
If you build an SST interface by hand instead of using the wizard, wire the LV side first.

## Validating the chain

Run **Validate** after building or editing an SST interface — it specifically checks that
every power-electronics device (`storage`, `acdc_converter`, `dcdc_converter`,
`composite_bess`, `sst`) has a correctly assigned interface and matching voltage rating, and
will flag a battery still pointing at a nonexistent converter or carrying its parent bus's
voltage instead of the LV bus's.

## Studying it

Once built, the SST interface behaves like any other part of the circuit — run
[Power Flow](../studies/power-flow.md) or [Fault Analysis](../studies/fault-analysis.md)
against it directly, or include it in an [MLD](../studies/mld.md) or
[restoration](../studies/restoration.md) study as a controllable/curtailable load block.
