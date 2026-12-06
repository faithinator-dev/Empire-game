# EMPIRE — Story System Design

**Version:** 1.0  
**Status:** Approved design extension  
**Player start:** Young adult origin  
**Narrative model:** Branching, persistent, origin-based single-player story  
**Platform:** Android  
**Engine:** Unity 6 / C#

## 1. Narrative vision

The player begins as a young adult whose birthplace, family circumstances and early relationships are already established. The player is not required to play through childhood. Their past provides context; their future is shaped by their decisions.

The story is integrated into the same seamless world, characters, settlements, economy, military and kingdom simulation used by sandbox gameplay. It is not a separate mission-only mode.

Core principles:
1. Every origin is a valid and equally viable starting experience.
2. Birthplace and family background are separate data choices.
3. Backgrounds provide context, relationships, knowledge and modest starting differences, not permanent class restrictions.
4. Meaningful decisions are persisted and can influence later dialogue, opportunities and world state.
5. The player may pursue military, economic, political, social or exploratory paths, alone or in combination.
6. The main storyline does not end sandbox play.
7. Historical inspiration and fictional invention must be clearly distinguished in content documentation.

## 2. Player start and character creation

The player starts as a young adult, with a recommended configurable age range of approximately 18–25. The exact age is a character-creation setting and does not gate core systems.

Character creation includes:
- Player-defined name.
- Appearance and body presentation options.
- Hair and facial features.
- Gender selection.
- Starting outfit and accessories.
- Starting town.
- Family background.
- Optional personal ambition prompt, expressed through dialogue and early choices rather than a permanent class.

Personality is expressed through player decisions. Avoid assigning permanent personality labels that restrict dialogue or progression.

## 3. Origin model

Origin is composed from independent dimensions:

- **Town origin:** The settlement where the character begins and the local opening narrative.
- **Family background:** The household's occupation, social circumstances and relationships.
- **Personal circumstances:** The immediate situation that introduces the character to the story.

This allows combinations such as a merchant-family character born in an agricultural town or a military-family character from a trading settlement.

### Initial town archetypes

These are fictional content archetypes, not claims that every named location or custom existed historically.

1. **Agricultural settlement:** Farming, land, household obligations and local community.
2. **Trading town:** Markets, merchants, travellers, contracts and commercial relationships.
3. **Royal town:** Courtly households, public duties, influential characters and social expectations.
4. **Crafting town:** Workshops, materials, apprenticeships and production.
5. **Military town:** Service traditions, former service members and institutional connections.
6. **Ordinary town household:** A flexible start focused on local relationships and self-defined ambitions.

The first playable story slice should implement three distinct towns: agricultural, trading and royal.

### Family background options

- Farming family.
- Merchant family.
- Crafting family.
- Military family.
- Noble household.
- Ordinary town household.

Family background can influence starting contacts, introductory dialogue, contextual knowledge, modest resources and optional opportunities. It must not lock the player out of careers or major story outcomes.

## 4. Opening experience

Each origin has a bespoke introduction that establishes the character's home, family context, local environment, key relationships and first meaningful decision.

Recommended opening sequence:
1. Establish the home town and the player's immediate surroundings.
2. Introduce the household or chosen family context.
3. Introduce two or three important local characters.
4. Present a personal or community situation.
5. Give the player a meaningful response with understandable consequences.
6. Establish an initial ambition or commitment.
7. Transition into unrestricted open-world play.

Target duration is approximately 15–25 minutes, depending on exploration and dialogue. Previously completed introductions should be skippable on subsequent characters.

### Example: trading-town introduction

The young adult returns to a family trading household. A family member needs help with a business matter, a local trader presents an opportunity, an acquaintance proposes another direction and a town official seeks a reliable intermediary. The player decides what to pursue first. This establishes relationships and opportunities without deciding the character's entire future.

## 5. Campaign structure

The working campaign title is **The Making of a Name**. It uses six broad chapters:

1. **Where You Come From:** Origin, family, town and first relationships.
2. **Finding Your Place:** Explore opportunities and establish a reputation.
3. **Beyond Your Town:** Visit other settlements and build wider connections.
4. **A Changing Kingdom:** Become involved in regional and kingdom events.
5. **The Weight of Influence:** Earlier choices create new responsibilities and difficult decisions.
6. **Your Own Legacy:** Resolve the central personal storyline and define the character's future.

Chapters are narrative groupings, not strictly linear levels. Each chapter may include optional missions, alternative paths and sandbox activities. The player may delay suitable story content while continuing to explore and manage other activities.

### Narrative layers

- **Personal:** Family, friends, mentors, rivals, ambitions and personal obligations.
- **Regional:** Towns, local communities, trade, public duties and provincial events.
- **Kingdom:** Royal institutions, diplomacy, succession, large-scale events and political change.

The layers communicate through explicit story events and validated commands.

## 6. Life paths

The player may pursue several overlapping paths:

- Military service and leadership.
- Commerce and business ownership.
- Craftsmanship and production.
- Local leadership and public administration.
- Political influence and royal service.
- Exploration and travel.
- Family, household and community life.

No path is mandatory, and starting origin is not a permanent class. Career progression should be supported by existing economy, character, military, kingdom and politics systems rather than duplicated inside the story module.

## 7. Relationships and NPCs

Important NPCs have stable IDs and persistent identities. Their data includes:
- Name, identity and home settlement.
- Occupation and social position.
- Motivations and personal storyline.
- Current location and life status.
- Relationship state with the player.
- Knowledge of significant player actions.
- Relevant story flags and history.

Relationship dimensions should be independently represented:
- Trust.
- Respect.
- Affection or personal closeness.
- Fear or intimidation.
- Obligation.

A character may respect the player without trusting them. Relationships change through dialogue, meaningful actions, fulfilled or broken promises, shared events and other authored interactions. Avoid reducing all relationships to one universal score.

## 8. Choices and consequences

Three consequence scopes are supported:

- **Immediate:** Current dialogue, mission outcome or local reward.
- **Long-term:** Relationships, future dialogue, opportunities and personal storylines.
- **World-level:** Settlement, regional, faction or kingdom state.

Important decisions are recorded as immutable story events with stable IDs and context. Outcomes are applied through validated commands to the owning gameplay modules. Each outcome must be idempotent so it cannot grant duplicate rewards or apply the same state change repeatedly.

Not every choice needs a dramatic reward. Some choices should primarily affect how characters remember and respond to the player.

Example decision pattern: a town official asks the player to help resolve a disagreement between two households. The player may support one side, encourage a compromise, decline involvement or seek another acceptable solution. Outcomes may change local trust, access to opportunities and the relationship between involved characters.

## 9. Mission types

Supported mission categories:
- Dialogue and character meetings.
- Exploration and discovery.
- Social and community activities.
- Economic and trade activities.
- Military campaign participation.
- Political and administrative activities.
- Personal character storylines.
- Settlement and regional events.

Missions should not default to combat. The story should give equal design attention to people, places, decisions and everyday life.

## 10. World integration

Missions use the actual streamed world and existing gameplay systems. A mission may direct the player to a real settlement, where NPCs exist in the world and react through the character and dialogue systems. The outcome is recorded and applied to persistent world state.

Story content must not create a parallel copy of the settlement, economy, NPC or inventory systems.

Story state exists independently of loaded scenes. Unloading a region must not erase mission progress, NPC identity, ownership or narrative state. On re-entry, the region reconstructs its presentation from authoritative persistent state.

## 11. Dialogue presentation

Dialogue supports:
- Multiple player choices.
- Character-, relationship- and story-flag-dependent lines.
- Optional and repeatable conversations.
- Interruptible and resumable conversations where appropriate.
- Camera framing and character animation.
- Subtitles, readable text sizing and accessibility settings.
- Touch-friendly Android choice controls.

Dialogue presentation should be cinematic but restrained. It should not unnecessarily obscure the world or make mobile interaction cumbersome.

## 12. Story state and data model

### Static definitions

Use ScriptableObjects or validated content assets for:
- OriginDefinition.
- FamilyBackgroundDefinition.
- StoryChapterDefinition.
- MissionDefinition.
- DialogueGraphDefinition.
- StoryConditionDefinition.
- StoryOutcomeDefinition.
- CharacterStoryDefinition.

Static definitions are content templates and must not be used as mutable player save storage.

### Runtime state

Serializable runtime/domain data includes:
- Selected origin, town and family background.
- Current chapter and mission state.
- Available, active, completed and failed missions.
- Recorded choices and story flags.
- Character relationships.
- Important NPC state references.
- Town and kingdom reputation.
- Unresolved personal storylines.
- Story event history and milestones.

Use stable IDs, not Unity scene object references, for persistent relationships.

## 13. Technical module boundaries

The Story module owns narrative progression and content interpretation. It does not own the economy, inventory, settlement simulation, character life simulation, kingdom politics or battle rules.

Suggested submodules:
- **Origin:** Origin selection, background composition and starting-state creation.
- **Narrative:** Chapters, story flags, decisions and outcomes.
- **Quest:** Mission lifecycle and objective tracking.
- **Dialogue:** Conversation state and choice evaluation.
- **Relationship integration:** Requests relationship changes through the Characters module.
- **Journal:** Player-facing history and mission records.
- **Persistence:** Story-state serialization and migration through the Persistence module's contracts.

Use typed commands for requested changes and typed events for facts that have occurred. Avoid a global event bus as a substitute for explicit ownership and module contracts.

## 14. Persistence and reliability

The save system must include story state with the campaign save:
- Origin and background IDs.
- Chapter and mission state.
- Story flags and choices.
- Relationship references and relevant values.
- NPC narrative states.
- Reputation values.
- Event history and applied-outcome IDs.

Requirements:
- Versioned schemas and migration.
- Stable content IDs.
- Validation of references on load.
- Atomic save strategy and backups.
- Idempotent outcome application.
- Recovery behavior for missing or changed content.
- Region unload/reload tests proving story state persists.

## 15. First playable story slice

The first story slice is a focused validation target, not a promise that all origin campaigns ship in v0.1.

Recommended scope:
- One kingdom.
- Three starting towns: agricultural, trading and royal.
- Three family backgrounds for the first slice.
- Three opening storylines.
- Approximately 9–12 important NPCs.
- One initial chapter.
- Approximately 6–9 missions across the slice.
- Approximately 10–15 dialogue scenes.
- Three major decision points.
- Multiple recorded outcomes.
- Open-world transition.
- Save/load and region streaming persistence.

The trading-town opening is a practical first implementation because it can validate character, family, market, NPC, dialogue, mission and relationship integrations. The other two origins must still be included in the first origin-selection prototype and completed before the origin feature is considered content-complete.

## 16. Acceptance criteria

- Player begins as a young adult; childhood gameplay is not required.
- Town origin and family background are independently selectable.
- Three initial town archetypes produce meaningfully different opening scenes.
- Backgrounds influence context without locking careers.
- Dialogue choices persist and can affect later content.
- Important NPCs retain stable identity and narrative state across region streaming.
- Missions use actual world locations and existing gameplay systems.
- Story outcomes are applied exactly once.
- Story state survives save/load and application restart.
- Main-story progression does not disable sandbox play.
- Touch controls and subtitles are usable on Android.
- Narrative content distinguishes historical evidence from fictional invention.

## 17. Production sequence

1. Define origin, family, story and mission data schemas.
2. Build origin selection and character-start integration.
3. Implement dialogue graph and choice evaluation.
4. Implement mission lifecycle and objective tracking.
5. Integrate character relationships and reputation.
6. Implement the first trading-town narrative slice.
7. Add agricultural and royal-town openings.
8. Integrate story events with streamed world and campaign systems.
9. Implement journal, save/load and migration.
10. Validate branching, repeatability, accessibility and Android performance.

## 18. Future expansion

Possible later features include additional origin towns, deeper personal storylines, household development, marriage and family systems where appropriate to the game's rating and design, dynastic succession and generational legacy. These are not dependencies for the first playable story slice.

The generational legacy system should be designed as a later extension of the existing character, family, succession and persistence systems—not as a second progression engine.
