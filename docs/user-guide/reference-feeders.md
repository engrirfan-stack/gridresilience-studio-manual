# Reference Feeders

GridResilience Studio ships several standard IEEE/EPRI test feeders so you can try every
study type without building a circuit from scratch. The diagrams below are rendered directly
from each feeder's real OpenDSS bus coordinates and line/transformer data — not stylized
mockups — so they match exactly what you'll see on the canvas after loading them.

## IEEE 13-Bus

The smallest bundled feeder, and the one used throughout this manual's worked examples. A
compact radial feeder with one substation transformer, three single-phase voltage regulators,
one normally-open tie switch, and a mix of three-, two-, and single-phase laterals — enough
topology variety to exercise every study type quickly.

<figure markdown>
  ![IEEE 13-bus one-line diagram](../assets/images/ieee13_oneline.png)
  <figcaption>16 buses, 17 branches (lines, regulators, and the 671&ndash;692 tie switch).</figcaption>
</figure>

## IEEE 123-Bus

A much larger, more realistic unbalanced distribution feeder with extensive single-phase
laterals, multiple normally-open and normally-closed switches, and a voltage regulator —
useful for testing performance and scale, and for restoration/MLD studies where switching
topology matters more than in a small feeder.

<figure markdown>
  ![IEEE 123-bus one-line diagram](../assets/images/ieee123_oneline.png)
  <figcaption>130 buses, 127 branches, rendered from the feeder's real BusCoords data.</figcaption>
</figure>

## Iowa 240-Bus

A large synthetic distribution network used for multi-network/time-series MLD and restoration
studies where a bigger, denser topology is needed. This feeder's reference file doesn't ship
geographic bus coordinates, so the diagram below is a force-directed topology graph — real
branch connectivity, auto-laid-out rather than geographically placed:

<figure markdown>
  ![Iowa 240-bus topology graph](../assets/images/iowa240_topology.png)
  <figcaption>437 buses total, laid out by connectivity (Kamada&ndash;Kawai) since no geographic coordinates are available in the reference file.</figcaption>
</figure>

!!! note "Why 437 buses, not 240"
    The "240" in this feeder's name refers to its **240 primary distribution buses**
    (`bus1001`, `bus1002`, ... — the actual topology nodes the name describes). The OpenDSS
    circuit also includes **195 secondary-side buses** (`t_bus...`), one per service
    transformer stepping down to customer voltage, plus a handful of substation and regulator
    buses — 437 in total. That's standard for a feeder modeled down to the service-transformer
    level, not an error: the same 437 comes back independently whether you solve the circuit
    live in OpenDSS or just parse its `Line`/`Transformer` definitions directly, as this
    manual's renderer does.

See [Circuit Modeling](circuit-modeling.md) for how to import any of these — or your own
feeder — into a new document.

## Loading a reference feeder

From **Import Convert**, choose the feeder by name rather than pointing at a file path — the
app resolves all of its `Redirect`/`Compile` includes and bus coordinates automatically, the
same way it would for an imported model of your own.
