# Component Library

The library groups OpenDSS component classes into categories so you can find the right part
without knowing its exact OpenDSS class name. Every entry maps 1:1 to a class in the
[OpenDSS Component Property Reference](../reference/opendss-component-reference.md).

## Core categories

- **Sources** — `Vsource`, `Isource`, `GICsource`
- **Lines & Conductors** — `Line`, `LineCode`, `LineGeometry`, `LineSpacing`, `CNData`,
  `TSData`
- **Transformers & Regulators** — `Transformer`, `AutoTrans`, `RegControl`
- **Loads and Machines** — `Load`, `Generator`, `IndMach012`
- **Protection & Switching** — `Fuse`, `Recloser`, `Relay`, `SwtControl`, `Fault`
- **Monitoring & Control** — `Monitor`, `EnergyMeter`, `Sensor`, `CapControl`, `ExpControl`,
  `InvControl`, `GenDispatcher`, `StorageController`
- **DER & Storage** — `PVSystem`, `Storage`, `Capacitor`, `Reactor`
- **Shapes** — `LoadShape`, `GrowthShape`, `TShape`, `PriceShape`, `Spectrum`
- **Power Electronics** — Battery, AC/DC converter, DC/DC converter, Composite BESS, and
  **SST** (solid-state transformer) — an app-level chain built on top of `Storage` and
  `Transformer` primitives, see below

## Power-electronics chains

Battery, converter, and SST components form a chain rather than standing alone: a `Storage`
device needs an `assigned_converter_id` pointing at its AC/DC (or SST) interface, and its
`kv` rating must match the bus it's actually wired to. **Validate** checks this chain
specifically — see [Circuit Modeling → Validation](circuit-modeling.md#validation) — because
a mismatched interface assignment is a common source of a circuit that looks complete on the
canvas but won't solve.

## Two-port devices

Most components attach to exactly one bus. **SST** is a two-port device: it attaches to both
its medium-voltage side and its low-voltage side, modeling the same medium-voltage-to-DC-to
-low-voltage-AC conversion a real solid-state transformer performs. See
[SST Data Center Interface](sst-data-center.md) for the guided wizard that builds a correct
SST-fed load interface in one step.

## Searching the library

The library search box filters by component name and by OpenDSS class, so searching
"transformer" surfaces both `Transformer` and `AutoTrans`, and searching a specific property
name (like "kvar") surfaces every class that has it.
