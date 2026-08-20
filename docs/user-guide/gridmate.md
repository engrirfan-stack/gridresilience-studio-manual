# GridMate Assistant

GridMate is the chat assistant docked in the bottom-right of the app. It has two distinct
modes, and which one answers you depends on what you ask and whether an API key is
configured.

## Local, free mode — asking about results

Without any API key, GridMate can still answer direct questions about studies you've already
run: *"what is the power flow"*, *"what's the voltage at bus 632"*, *"summarize the last
fault study"*. It:

- Searches for the most relevant result on disk (preferring whatever study is currently open
  on screen)
- If your question is ambiguous — e.g. asking for "the voltage" on a 130-bus result without
  naming a bus — it lists the available buses and asks you to pick one, then answers with a
  short per-phase voltage table once you do
- Understands power flow, OPF, fault, MLD, and restoration result formats

This mode never leaves your machine and requires no account or API key.

## Agent mode — building and running studies for you

With an Anthropic API key configured (**Settings → GridMate**), GridMate can act on your
circuit instead of just answering questions about it. You can ask things like:

> "Create a 5-bus distribution system with two switches and run OPF on it"

and it will ask clarifying questions where it matters (distribution vs. transmission voltage
class, radial vs. meshed, load sizing) before building the circuit and running the study,
using the same tools described below.

### What GridMate can do in agent mode

| Tool | Effect |
|---|---|
| List systems | Enumerate available circuits/reference feeders |
| Create test system | Build a new circuit from a size/topology request |
| Run power flow | Snapshot or time-series, OpenDSS or PowerModelsDistribution |
| Run OPF | Any of the four supported formulations |
| Run fault study | Single or multi-bus fault scan |
| Run MLD | With a selected constraint set |
| Run BSR | Full-horizon or rolling-horizon restoration |
| Run AI Restoration | Uncertainty-aware restoration dispatch |

Every tool call is a real solve against the actual engines — GridMate doesn't fabricate
results, and every action it takes is visible in the chat as a tool-call step before the
result comes back.

## Setting up an API key

Anthropic API usage is billed per token by Anthropic, separately from GridResilience Studio
itself. If you'd rather not use agent mode, the local free mode above covers day-to-day
result Q&A without any cost or account.
