# EMPIRE — Engineering Execution Pack

**Version:** 1.0  
**Status:** Ready for implementation planning; coding not started  
**Engine:** Unity 6  
**Target:** Android

## 1. Engineering mission

Deliver a stable, scalable and playable Android game through verified milestones. Code existing in a branch is not proof of completion: every feature must compile, integrate, pass relevant tests and demonstrate its acceptance criteria.

## 2. Repository and project setup

Recommended Unity project and repository name: `Empire` / `Empire-game`.

Suggested project structure:

```text
Assets/
  Art/
  Audio/
  Materials/
  Prefabs/
  Scenes/
  Scripts/
    Core/
    World/
    Campaign/
    Kingdoms/
    Military/
    Battle/
    Characters/
    Diplomacy/
    Economy/
    Politics/
    AI/
    Progression/
    Persistence/
    UI/
  Settings/
  Tests/
Packages/
ProjectSettings/
Documentation/
Builds/
Tools/
README.md
.gitignore
```

Required setup:
- Unity 6 with Android Build Support.
- Android SDK/NDK and Java tooling managed through supported Unity tooling.
- Git and GitHub.
- Code editor.
- Android test device.

Establish C# conventions, namespaces, assembly definitions, test assemblies, logging, documentation standards and ignore rules before gameplay implementation.

## 3. Milestones and gates

### M0 — Production readiness
Tasks:
- Create and configure Unity project.
- Configure URP and Android target.
- Establish folders and assembly definitions.
- Configure Git and repository standards.
- Add test assemblies and documentation.
- Produce a clean Android development build.

Acceptance: project opens cleanly, Android build succeeds, repository is operational and dependencies are documented.

### M1 — Core foundation
Tasks: bootstrap, lifecycle, service registration, typed event contracts, simulation clocks, logging, error handling, configuration and basic tests.

Acceptance: deterministic initialization order, pause/advance campaign clock, clean event subscription lifecycle and passing tests.

### M2 — Character and cameras
Tasks: character controller, movement, rotation, Input System, touch controls, third-person camera, first-person camera, switching, animation controller and collision handling.

Acceptance: both camera modes work; switching preserves state; one controller only; touch input is reliable.

### M3 — Seamless world
Tasks: coordinate system, region definitions, terrain prototype, environment loading, activation/unloading, streaming priorities, settlement placement, navigation and logical/visual state separation.

Acceptance: travel across multiple regions; visuals unload/reload; campaign data survives; no duplicate entities; streaming performance measured.

### M4 — NPC foundation
Tasks: character model, stable identity, equipment data, NPC spawning, navigation, interactions, lifecycle and persistence.

Acceptance: NPCs spawn/interact and retain identity/state across relevant region transitions.

### M5 — Military foundation
Tasks: unit definitions, runtime state, army domain model, composition, recruitment, soldier spawning, formation data, basic orders, pooling and animation LOD.

Acceptance: valid army composition, soldiers respond to orders, strength calculations are correct and pooled objects reset completely.

### M6 — Battlefield prototype
Tasks: battle initialization, encounter handling, participant conversion, deployment, player combat, AI combat, command UI, health/morale, objectives, battle clock and result generation.

Acceptance: two armies engage, player fights in both camera modes, AI operates and a valid battle result is produced.

### M7 — Campaign foundation
Tasks: campaign session, kingdom/province/settlement definitions, ownership, army strategic movement, campaign time, event scheduling and initial AI kingdoms.

Acceptance: two kingdoms, owned settlements, moving armies, advancing campaign clock and basic AI decisions.

### M8 — Campaign/battle integration
Tasks: campaign army adapter, encounter generation, battle setup, reconciliation, casualty/morale/prisoner processing, commander updates and duplicate-result protection.

Acceptance: campaign armies enter battles; outcomes update campaign state exactly once; the world continues after battle.

### M9 — Economy
Tasks: resources, treasury, production, consumption, taxes, trade, market data, settlement development and army upkeep.

Acceptance: validated resource calculations, scheduled economy ticks, changing settlement prosperity and correct consumption.

### M10 — Diplomacy and politics
Tasks: relationships, treaties, alliances, war, peace, noble houses, royal council, succession, stability, unrest and rebellion events.

Acceptance: persistent relationship changes, functioning treaties and political changes that affect campaign state.

### M11 — Content production
Tasks: additional kingdoms, visual identities, settlements, soldier classes, characters, equipment, environment families, audio, weather and battle locations.

Acceptance: new content uses existing systems, meets art/performance standards and avoids unnecessary special-case code.

### M12 — Save/load
Tasks: save schema, campaign/world/army/character serialization, validation, backup slots, atomic writes, version migration and recovery.

Acceptance: campaign restores consistently; interrupted saves do not silently destroy the previous valid save; supported older saves migrate.

### M13 — Optimization
Tasks: CPU/GPU/memory profiling, animation/AI/physics profiling, texture compression, mesh LOD, streaming optimization, performance profiles and thermal testing.

Acceptance: agreed targets met on representative devices, memory within defined budgets and long-session tests pass.

### M14 — Quality assurance
Tasks: campaign, battle, save/load, camera, input, Android lifecycle, low-memory, extended-session and UI regression tests.

Acceptance: no critical gameplay blockers, no known save-corruption defects and no critical release crashes in test coverage.

### M15 — Release preparation
Tasks: branding, app icon, Android package configuration, release signing, build verification, release notes, store assets and final documentation.

Acceptance: signed release build installs, saves reliably and passes release checklist.

## 4. Dependency order

```text
M0 → M1 → M2 → M3 → M4 → M5 → M6 → M7 → M8
                                                ├→ M9 ─┐
                                                └→ M10 ─┤
                                                        ↓
                                                       M11
                                                        ↓
                                                       M12
                                                        ↓
                                                       M13
                                                        ↓
                                                       M14
                                                        ↓
                                                       M15
```

Art production and documentation can proceed alongside engineering once their inputs and quality gates are defined.

## 5. Definition of done

A feature is complete only when:
1. Requirements are satisfied.
2. Architecture is respected.
3. Implementation compiles.
4. Relevant automated tests pass.
5. Integration behavior is verified.
6. Performance impact is understood.
7. Documentation is updated.
8. Acceptance criteria are demonstrated.

## 6. Build profiles

**Development:** Debug information, development logging, profiling and test utilities.

**Testing:** Release-like configuration with QA instrumentation and controlled scenarios.

**Production:** Optimized rendering, appropriate logging, release signing and no development-only functionality.

## 7. AI-assisted development rules

AI tools may assist with architecture, C# generation, tests, documentation, debugging, asset organization, UI and code review.

AI agents must not rewrite approved architecture without approval, delete working systems without impact analysis, claim device testing they did not perform, introduce unapproved dependencies, mark unfinished work complete or replace real assets with undocumented placeholders.

All changes require review and verification.

## 8. Risk register

| Risk | Mitigation |
|---|---|
| Mobile performance | Early profiling and budgets |
| Scope expansion | Milestone acceptance gates |
| Inconsistent AI-generated code | Architecture contracts and review |
| Streaming defects | Region lifecycle tests |
| Duplicate battle outcomes | Idempotent reconciliation |
| Save corruption | Atomic writes, backups and migration |
| Inconsistent art | Art bible and quality gates |
| AI simulation cost | Scheduled updates and simulation LOD |
| Unstable builds | Repeatable build verification |

## 9. Version 0.1 release gate

The first playable build demonstrates:
- One functioning seamless world region.
- One controllable player character.
- First-person and third-person cameras.
- Two functioning kingdoms.
- Basic settlement representation.
- Two armies and three soldier classes.
- Basic army movement.
- One playable battle with AI opponents.
- Campaign-to-battle conversion and battle-to-campaign reconciliation.
- Basic save/load.
- Android touch controls.

## 10. Change control

Changes to core architecture, simulation model, save schema, world streaming, army representation or campaign/battle boundaries require architecture review and an impact assessment before implementation.

## 11. Final engineering principle

Build the smallest complete version of the actual game, not a collection of unrelated demonstrations.

The first engineering milestone is to prove that the world, player, armies, battle and campaign state work together reliably—not to create the largest possible army.


## 12. Story system implementation track

The origin-based story system is a first-class feature track and should be developed alongside character, NPC, world and campaign foundations.

### ST0 — Narrative and data contracts
- Approve origin, family background, chapter, mission, dialogue, condition and outcome schemas.
- Define stable ID conventions and content validation.
- Define ownership contracts with Characters, Economy, World, Kingdoms and Persistence.

Acceptance: schemas are documented, content can be validated and no story content owns another module's state.

### ST1 — Origin and character-start integration
- Implement young-adult character start.
- Add independent town-origin and family-background selection.
- Create validated starting-state composition.
- Connect origin to starting clothing, contacts and introductory context.

Acceptance: all three initial town archetypes and three initial family backgrounds can be composed without hard-coded career restrictions.

### ST2 — Dialogue and narrative state
- Implement dialogue graphs, choice evaluation, story flags and decision records.
- Add touch-friendly dialogue presentation and subtitles.

Acceptance: dialogue branches correctly from conditions and player choices persist.

### ST3 — Mission lifecycle
- Implement available, active, completed and failed states.
- Add objective tracking, world-location references and outcome application.

Acceptance: missions use actual world locations, survive region unload/reload and apply outcomes once.

### ST4 — Relationships and journal
- Integrate trust, respect, affection, fear and obligation through the Characters module contract.
- Add story journal and history presentation.

Acceptance: significant interactions change the correct relationship dimensions and are visible in the journal where appropriate.

### ST5 — First origin story slice
- Build trading-town opening first.
- Add agricultural and royal-town openings.
- Add important NPCs, dialogue scenes, missions and meaningful decision points.

Acceptance: each town has a distinct opening and transitions into the same persistent sandbox world.

### ST6 — Persistence and validation
- Add story state to versioned saves.
- Add migration, validation and applied-outcome protection.
- Test save/load and region lifecycle.

Acceptance: origin, choices, relationships, missions and outcomes restore correctly after restart.

### ST7 — Narrative QA and Android polish
- Verify alternate paths, missing content behavior, subtitles, touch input and long sessions.
- Profile dialogue and journal UI on representative Android devices.

Acceptance: no blocking narrative progression defects, duplicate outcomes or story-state loss.

### Dependency guidance

ST0 can begin during M0 documentation and project setup. ST1 depends on character creation and origin data contracts. ST2 and ST3 can proceed after core identity and event contracts are stable. ST4 depends on the Characters module contract. ST5 depends on NPC, dialogue and mission foundations. ST6 depends on Persistence schema foundations. ST7 follows integration.

The story vertical slice is an additional content target; it does not silently increase the initial combat prototype's army or world scale targets.

## 13. Story-system definition of done

A story feature is complete only when its content validates, state transitions are tested, outcomes are idempotent, relevant module boundaries are respected, save/load behavior is verified, region streaming does not erase narrative state and Android interaction is usable.
