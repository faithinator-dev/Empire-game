# EMPIRE — Master Game Design Document

**Version:** 1.0  
**Status:** Approved design baseline  
**Platform:** Android  
**Genre:** Seamless open-world grand strategy / action RPG / real-time army command  
**World:** Original fictional continent  
**Mode:** Offline-first single-player

## 1. Product vision

Empire is a single-player kingdom simulation in which the player explores a persistent 3D world, builds political influence, manages settlements, develops armies, negotiates with rival kingdoms and personally participates in military conflicts.

The game combines open-world exploration, kingdom management, political simulation, military strategy, army command and first-/third-person combat. Player decisions should have persistent consequences.

## 2. Design pillars

1. **Living world:** Kingdoms make decisions, armies travel, settlements develop and political relationships change beyond the player's immediate location.
2. **Meaningful leadership:** Governing, commanding and maintaining a kingdom involve real trade-offs.
3. **Personal participation:** The player can issue strategic orders and directly enter battles.
4. **Persistent consequences:** Military, economic and political outcomes update the same campaign state.
5. **Accessible depth:** Strategic systems have meaningful depth while remaining usable on a touchscreen.

## 3. Platform and audience

- Android first; future platforms may be considered after the core release.
- Offline-capable single-player.
- Touchscreen controls designed for small displays.
- Low, balanced and high graphics profiles.
- No mandatory online account or server dependency.

## 4. Fictional world

The continent is original and divided among distinct kingdoms with their own political structures, visual identities, military traditions and settlements.

### Initial world content targets

- 5 major kingdoms.
- 25 provinces.
- 10 major cities.
- 15 towns.
- 30 villages.
- 15 castles and forts.
- 8 major political factions.

These are planning targets, not hard-coded limits. Final quantities must be validated against streaming, memory and simulation performance.

### Environment families

- Grasslands and savannas.
- Tropical forests.
- Mountains and highlands.
- Rivers and wetlands.
- Agricultural plains.
- Urban settlements.
- Fortified settlements.
- Coastal regions.

### Seamless-world experience

The player travels through a continuous 3D world, approaches settlements, observes travelling armies, encounters characters and enters conflicts in the surrounding world. Internally, the continent is divided into streamable regions. Distant areas use abstract simulation; nearby areas receive detailed rendering and simulation.

Seamless means continuity of player experience and world state. It does not mean every distant asset, NPC and soldier remains loaded.

## 5. Player experience and progression

The player begins with a defined identity and limited influence. Possible paths include:

- Military leadership.
- Political leadership.
- Territorial expansion.
- Economic development.
- Diplomatic influence.
- Dynastic power.

Progression includes skills, combat experience, leadership, reputation, influence, equipment, kingdom development and succession. No single path should be mandatory.

## 6. Core gameplay loop

1. Explore and discover the world.
2. Meet characters and factions.
3. Establish relationships and influence.
4. Acquire and manage resources.
5. Recruit and organize troops.
6. Develop settlements.
7. Respond to political and military events.
8. Encounter conflicts.
9. Command troops or participate personally.
10. Resolve the encounter and apply consequences.
11. Continue the campaign in the same world.

## 7. Camera and character

The player can switch between first-person and third-person during exploration and combat.

**Third-person:** Character-centered follow camera, adjustable distance, orbit, collision handling and target tracking.

**First-person:** Player viewpoint, compatible movement and combat, first-person animation support and appropriate weapon presentation.

Switching perspective must preserve character position, rotation, velocity, movement state, combat state and equipment. Both perspectives use one underlying character controller and state.

Character attributes include health, stamina, movement, combat proficiency, experience, equipment, reputation, skills and political influence. Customization includes facial variations, hair, clothing, armor, weapons and accessories.

## 8. Military system

### Unit categories

- Light infantry.
- Heavy infantry.
- Archers.
- Other fictional ranged specialists where appropriate.
- Light cavalry.
- Heavy cavalry.
- Scouts.
- Elite guards.
- Commanders.
- Kingdom-specific units.

A unit definition describes equipment, role and base attributes. Runtime state tracks health, morale, experience and current condition.

### Army model

An army has a stable ID, owner, commander, unit composition, troop strength, supplies, morale, campaign position and current orders.

### Command vocabulary

Follow, hold, advance, retreat, defend, regroup, formation selection and target designation. Authority and battlefield context determine which commands are available.

## 9. Battlefield system

Battles take place in the persistent world around the encounter location. Campaign armies are converted into battle participants through an adapter.

Stages:
1. Encounter.
2. Preparation.
3. Deployment.
4. Combat.
5. Resolution.
6. Campaign reconciliation.

Outcomes include victory, defeat, retreat and inconclusive engagement. Results can affect casualties, survivors, morale, commanders, prisoners, equipment, objectives, territory and political relationships.

The battle module must not directly mutate campaign armies while combat is running. It produces a result that the campaign validates and applies exactly once.

## 10. Kingdom and political systems

Each kingdom contains a ruler, government, political factions, provincial administration, military organization, treasury, resources, population, settlement network and diplomatic relationships.

Political roles may include royal councils, noble houses, governors, commanders and local administrators. Systems include influence, succession, stability, unrest and rebellions. Kingdoms may have distinct constitutional and cultural structures.

## 11. Economy

Initial resources:
- Food.
- Currency.
- Timber.
- Stone.
- Metal.
- Manufactured goods.

Systems include production, consumption, taxes, trade, market demand, settlement prosperity, construction costs, army upkeep and supplies. Economic simulation advances on scheduled campaign ticks, not every rendered frame.

## 12. Diplomacy

Relationship states include friendly, neutral, hostile, allied, at war and truce.

Actions include negotiation, agreements, alliances, assistance requests, trade proposals, war declarations and peace negotiations. AI considers military strength, interests, resources, stability and diplomatic history.

## 13. AI simulation

- **World AI:** Kingdom strategy, diplomacy and priorities.
- **Character AI:** Individual schedules, roles, interactions and behavior.
- **Army AI:** Strategic orders and tactical decisions.
- **Soldier AI:** Local movement, unit orders and combat behavior.

Update frequency and simulation detail depend on relevance and distance from the player.

## 14. Time

Campaign time supports pause, 1x, 2x and 3x. Campaign simulation time is distinct from real frame time. Battles use a separate simulation clock. Presentation animation and UI transitions must not determine economic or political outcomes.

## 15. Save/load

Support multiple campaign slots, manual and automatic saves, versioned schemas, backups, world-state persistence, validation, recovery and migration between supported game versions.

## 16. Version 0.1 playable scope

- One playable world region.
- Two kingdoms.
- Three settlements.
- One player character.
- Three soldier classes.
- Two armies.
- One battlefield scenario.
- Initial target of 20–30 active soldiers for the test scenario.
- Basic army movement.
- Exploration and camera switching.
- One complete campaign → battle → campaign loop.
- Basic save/load and Android touch controls.

This is a feasibility target, not a promise of final army capacity.

## 17. Version 1.0 direction

A coherent single-player experience with an explorable continent, functioning kingdoms, diplomacy, economy, recruitment, army management, multiple environments, settlement interaction, battlefield command, both camera perspectives, persistent consequences and reliable saves. Final content quantities are set after prototype profiling.

## 18. Non-goals for initial release

- Multiplayer.
- Persistent online servers.
- Real-money trading.
- User-generated mod marketplace.
- Large-scale multiplayer battles.
- Live-service dependency.
- Mandatory cloud accounts.

## 19. Success criteria

The player can explore, recruit and move armies, enter and complete battles, switch camera perspectives, see AI kingdoms operate, apply battle results to the campaign and save/restore the same persistent world reliably on supported Android devices.


## 20. Origin-based story mode

Empire includes a persistent, branching story mode. The player begins as a young adult with an established birthplace, family context and early relationships. Childhood gameplay is not required.

The player's starting town and family background are separate choices. Initial town archetypes include agricultural, trading, royal, crafting, military and ordinary household settlements. The first playable story slice implements agricultural, trading and royal towns. Family backgrounds include farming, merchant, crafting, military, noble and ordinary households. Backgrounds provide contextual relationships, knowledge and starting opportunities but never lock the player into a career.

The working campaign title is **The Making of a Name**, structured into six broad chapters: Where You Come From, Finding Your Place, Beyond Your Town, A Changing Kingdom, The Weight of Influence and Your Own Legacy. Chapters support optional missions and alternate paths rather than forcing a single linear route.

Player paths include military service, commerce, craftsmanship, local leadership, political influence, exploration and family/community life. These paths can overlap and use existing gameplay systems.

The story has personal, regional and kingdom layers. Important NPCs retain stable identities and relationships. Relationship dimensions include trust, respect, affection, fear and obligation. Choices can have immediate, long-term or world-level consequences. Important choices and outcomes are recorded persistently and applied exactly once.

Missions use the actual streamed world and existing NPC, economy, character, kingdom and military systems. Story state remains valid when visual regions unload. Completing the main story does not end sandbox play.

The first playable story slice targets one kingdom, three distinct starting towns, three family backgrounds, three opening storylines, approximately 9–12 important NPCs, one initial chapter, 6–9 missions, 10–15 dialogue scenes and three major decision points. This is a focused vertical slice; it does not expand the original core combat feasibility target automatically.

See [Story System Design](STORY_SYSTEM_DESIGN.md) for narrative, data, integration, persistence and acceptance requirements.
