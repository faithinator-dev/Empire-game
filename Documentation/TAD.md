# EMPIRE — Technical Architecture Document

**Version:** 1.0  
**Engine:** Unity 6  
**Language:** C#  
**Rendering:** Universal Render Pipeline (URP)  
**Platform:** Android  
**Architecture:** Modular monolith, feature-oriented and data-driven

## 1. Architectural objectives

Support a seamless streamed world, independent campaign and battle simulation, multiple AI kingdoms, scalable soldier populations, persistent world state, dual camera perspectives, mobile performance, automated testing and future platform expansion.

Use one Unity application divided into modules. Do not introduce microservices or mandatory network services for an offline single-player game.

## 2. Layers

### Presentation
UI, cameras, animations, audio, visual effects, input presentation and scene presentation.

### Application
Use cases, gameplay orchestration, session management, commands, state transitions and cross-module workflows.

### Domain
Kingdom, military, character, economy, diplomacy, campaign and battle rules; persistent state and battle outcomes.

### Infrastructure
Persistence, asset loading, configuration, logging, platform services and performance instrumentation.

Presentation must not own important gameplay rules. Domain rules should be testable without loading a Unity scene.

## 3. Feature modules

- **Core:** Bootstrap, lifecycle, service registration, typed events, simulation clocks, IDs and error handling.
- **World:** Coordinates, regions, terrain, streaming, settlement placement and navigation.
- **Campaign:** Campaign session, strategic state, campaign time, world simulation, army movement and events.
- **Kingdoms:** Identity, government, ownership, treasury and stability.
- **Military:** Army composition, unit definitions, recruitment, equipment, morale, supplies and command hierarchy.
- **Battle:** Initialization, deployment, combat state, battle AI, resolution and reconciliation.
- **Characters:** Player, NPCs, attributes, equipment, skills, interactions and persistence.
- **Diplomacy:** Relations, treaties, alliances, war and diplomatic history.
- **Economy:** Production, consumption, trade, taxes, markets and resources.
- **Politics:** Noble houses, councils, succession, influence, administration and unrest.
- **AI:** Kingdom, character, army and soldier decision systems.
- **Progression:** Skills, reputation, rewards and dynasty.
- **Persistence:** Serialization, schema versions, backups, migration and recovery.

Use explicit module contracts. A global event bus must not replace all direct dependencies.

## 4. Seamless world and streaming

Represent the continent using logical coordinates divided into streamable regions. A region definition includes stable ID, coordinates, terrain/environment definition, settlement references, navigation data, spawn locations and streaming priority.

Lifecycle:
1. Read player position.
2. Determine required regions.
3. Compare with loaded regions.
4. Request missing assets asynchronously.
5. Activate required regions.
6. Unload regions outside the working set.
7. Release owned assets safely.

Separate logical world state from visual environment state. Unloading a village's scene must not delete its ownership, population, inventory, political state or identity. Use additive scene sections or equivalent streaming units and bounded memory budgets.

## 5. Campaign/battle boundary

### Campaign army
Stores army ID, owner ID, commander ID, unit composition, strategic position, morale, supplies and orders.

### Battle adapter
Converts campaign army data into battle participants. It must not mutate campaign armies during battle simulation.

### Battle result
Produces an immutable result with battle ID, participating army IDs, outcome, casualties, survivors, prisoners, commander status, equipment changes and captured objectives.

### Reconciliation
Campaign validates and applies the result exactly once. Use idempotency protection to prevent duplicate casualties, rewards or save application.

## 6. Soldier simulation

Use hybrid simulation detail:

- **Near:** Detailed movement, animation, tactical behavior and appropriate collision/combat interactions.
- **Mid-distance:** Simplified decision and movement updates, reduced animation complexity.
- **Distant:** Group-level behavior, low update frequency and simplified visual representation.

Separate unit definition, persistent unit state, runtime battle state and visual GameObject. Avoid attaching many independent MonoBehaviours to every soldier. Use centralized systems where profiling supports them.

Pool soldiers, projectiles, effects and repeated temporary objects. Pool lifecycle must reset all state and references.

## 7. Camera and input

Create a common player viewpoint contract with first-person and third-person implementations. Both consume the same character state and controller.

Use Unity Input System action maps for exploration, combat, army commands and menus. Mobile controls include movement joystick, look input, contextual interaction, combat controls, camera switching and command interface.

Define input ownership so UI interactions do not accidentally trigger world actions.

## 8. Simulation clocks

- **Campaign clock:** Pause, 1x, 2x, 3x and scheduled world ticks.
- **Battle clock:** Combat simulation and fixed-step updates.
- **Presentation clock:** Animation, visual effects and UI transitions.

Presentation time must not control economy or political outcomes.

## 9. AI

Use finite-state machines and utility-based decisions initially.

Kingdom AI evaluates economy, military strength, threats, relations, stability and goals. Army AI considers orders, objectives, information, supply and tactical situation. Character AI considers role, schedule, location and goals. Soldier AI considers unit orders, local threats, allies and combat state.

Schedule updates according to importance and distance. Make decisions reproducible in tests using controlled inputs and simulation seeds.

## 10. Data and identifiers

Use ScriptableObjects for immutable/static definitions such as KingdomDefinition, UnitDefinition, WeaponDefinition, BuildingDefinition, SettlementDefinition, EnvironmentDefinition and SkillDefinition.

Use serializable runtime/domain data for changing state. ScriptableObjects must not be authoritative storage for mutable campaign state.

Every persistent entity has a stable ID: characters, kingdoms, armies, settlements, provinces, items and events. Do not use scene object references as persistent relationships.

## 11. Events and commands

Use strongly typed events for facts that have already happened, e.g. CampaignAdvanced, ArmyMoved, SettlementOwnershipChanged, BattleStarted, BattleResolved, DiplomacyChanged, CharacterDied and RulerChanged.

Use commands for requests to perform actions. Document ownership, lifecycle and error behavior for subscriptions.

## 12. Persistence

Save metadata includes schema version, game version, save ID, creation date, last update date and campaign identifier.

Save data includes player, world, kingdoms, characters, armies, settlements, diplomacy, economy, events and progression.

Requirements: versioned serialization, migration, atomic write strategy, backup slot, validation before load and recovery from incomplete saves. JSON is recommended during development for inspectability; evaluate compressed production serialization using measured save size and load time.

## 13. Assets and scenes

Use Addressables where appropriate for asynchronous managed asset loading. Define asset ownership and release rules.

Initial scenes: Bootstrap, MainMenu, WorldRoot and DevelopmentTestScene. Stream the world through additive sections or equivalent; do not create a permanent scene per feature.

## 14. Performance

Provisional targets:
- Low profile: 30 FPS.
- Balanced profile: 30–45 FPS.
- High profile: 60 FPS.

Validate on representative devices. Measure CPU/GPU frame time, memory, garbage collection, draw calls, animation, physics, streaming stalls, battery and thermal behavior. Use LOD, occlusion where useful, GPU instancing, baked static lighting, texture compression and bounded shadow distances based on profiling.

## 15. Testing

**Unit:** Economy, diplomacy, recruitment, battle reconciliation, save validation and campaign time.

**Integration:** Campaign-to-battle conversion, battle reconciliation, save/load, streaming with persistent state and camera switching.

**Play mode:** Movement, army spawning, interactions, combat and input.

**Device:** Android lifecycle, touch, low memory, performance, thermal behavior and long sessions.

## 16. Reliability

Validate save data, handle interrupted writes, prevent duplicate result application, separate content from runtime state and avoid unnecessary network dependencies.

## 17. Architectural acceptance criteria

- Campaign and battle modules can operate independently.
- Battle results reconcile exactly once.
- Visual regions unload without loss of logical state.
- Both cameras use one character state.
- AI updates can be scheduled independently.
- Saves survive application restarts.
- Modules can be tested without loading the entire game.
- Android performance can be measured through repeatable profiling.
