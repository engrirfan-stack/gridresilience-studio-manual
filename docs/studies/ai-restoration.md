# AI Restoration

AI Restoration is one of the four methods available in the
[Restoration workspace](restoration.md), and also has its own dedicated sidebar page for
quickly loading a saved restoration result.

## How it differs from optimization-based BSR

Full-horizon and rolling-horizon BSR solve a mixed-integer optimization problem directly
against the switching/dispatch decision space every time. AI Restoration instead uses a
learned or uncertainty-aware dispatch policy to propose restoration actions, which is
typically faster to evaluate for a given scenario and is intended for cases where you want a
robust dispatch strategy across many uncertain outage scenarios rather than the single
provably-optimal plan for one specific scenario.

Use AI Restoration when:

- You're evaluating restoration performance across many stochastic damage/demand scenarios
  (from the Scenario Generator) rather than one fixed case
- You want a fast, repeated restoration proposal (e.g. for real-time or near-real-time
  decision support) rather than a one-off offline optimization

Use full- or rolling-horizon BSR when:

- You need the provably optimal (or best-found, with an optimality gap) switching plan for a
  specific, known outage

## Running

Select **AI Restoration** as the method in the [Restoration](restoration.md) settings drawer,
configure the horizon and uncertainty mode, and click **Run Restoration** as usual — or load a
previously saved AI Restoration result directly from the **AI Restoration** sidebar page.

## Results

Results follow the same restoration-timeline and switching-sequence format as BSR, so the two
methods' outputs are directly comparable for the same circuit and scenario set.
