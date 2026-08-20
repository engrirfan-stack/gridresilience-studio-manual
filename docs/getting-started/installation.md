# Installation

## macOS

GridResilience Studio ships as a signed `.dmg` disk image.

1. Download **GridResilience Studio Installer.dmg** and double-click it to mount.
2. Drag the **GridResilience Studio** icon onto the **Applications** shortcut shown in the
   installer window.
3. Eject the disk image, then launch **GridResilience Studio** from Launchpad or
   `/Applications`.

!!! warning "First launch on a Mac other than the one it was built on"
    The installer is signed locally rather than through the Apple Developer Program, so
    Gatekeeper will show an "unidentified developer" warning the first time it runs on a
    different Mac. Right-click (or Control-click) the app in `/Applications` and choose
    **Open**, then confirm — this is only needed once.

## What gets installed

The app bundles its own Python runtime and Qt interface; you do not need a separate Python
installation to run it. Study engines that depend on Julia (PowerModelsDistribution,
PowerModelsONM) and optimization solvers (Gurobi, HiGHS) are configured separately — see the
in-app **Settings** page for solver status and licensing.

## System requirements

- macOS 12 or later, Apple Silicon or Intel
- 8 GB RAM minimum (16 GB recommended for large feeders or multi-period OPF/restoration
  studies)
- A Gurobi license is required to use Gurobi as a solver; HiGHS is bundled and requires no
  license.
