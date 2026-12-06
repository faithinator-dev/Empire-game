# EMPIRE

**An Android-first seamless-world kingdom strategy and action game.**

Empire is a single-player game set on an original fictional continent. It combines open-world exploration, kingdom management, political and economic simulation, army recruitment and command, and direct battlefield combat.

## Approved design baseline

| Area | Decision |
|---|---|
| Platform | Android first |
| Engine | Unity 6 |
| Language | C# |
| Rendering | Universal Render Pipeline (URP) |
| World | Seamless persistent 3D world, internally streamed in regions |
| Gameplay | Open-world exploration + grand strategy + action combat |
| Battlefield camera | Switchable first-person and third-person |
| Campaign time | Pause, 1x, 2x and 3x |
| Mode | Offline-first single-player |
| Art direction | Cinematic stylized realism |
| Architecture | Modular, feature-oriented, data-driven |

## Documentation

The production baseline is maintained in `Documentation/`:

- [Master Game Design Document](Documentation/GDD.md)
- [Technical Architecture Document](Documentation/TAD.md)
- [Art Production Bible](Documentation/ART_BIBLE.md)
- [Engineering Execution Pack](Documentation/EXECUTION_PACK.md)
- [Story System Design](Documentation/STORY_SYSTEM_DESIGN.md)

## Current status

**Pre-production documentation finalized. Implementation has not started.**

The first engineering milestone is production readiness (M0), after a feasibility review of seamless region streaming, dual-camera character control, soldier simulation and Android performance.

## First playable target (v0.1)

- One explorable world region
- Two kingdoms and three settlements
- One player character
- First-person and third-person camera switching
- Three soldier classes and two armies
- Basic army movement
- One playable battle
- Campaign → battle → campaign result integration
- Basic save/load
- Android touch controls

The first playable build must prove one complete, persistent gameplay loop before large-scale content production begins.

## Development principles

1. Preserve one persistent world state across exploration, settlements and battles.
2. Separate domain rules from presentation and Unity scene objects.
3. Keep campaign simulation separate from battle simulation, connected through explicit adapters and result reconciliation.
4. Use simulation LOD and profiling to support larger armies on mobile.
5. Treat save compatibility, Android performance and automated testing as core requirements.
6. Do not mark features complete without integration and acceptance testing.

## Repository status

This repository currently contains the approved design and engineering documentation. No game implementation is included yet.
