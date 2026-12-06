# EMPIRE — Art Production Bible

**Version:** 1.0  
**Art direction:** Cinematic stylized realism  
**Platform:** Android  
**Rendering:** Unity URP

## 1. Visual identity

Empire uses grounded, cinematic stylized realism. The world should feel believable without the cost of fully photorealistic assets.

Priorities:
- Readable character silhouettes.
- Distinctive, optimized settlements.
- Recognizable military units.
- Atmospheric natural environments.
- Consistent material quality.
- Controlled lighting and effects.
- Cohesive kingdom identities.

Avoid cartoonish proportions, excessive effects and inconsistent asset styles.

## 2. Palette and materials

Use a grounded natural palette: earth, grass, stone, timber and clay for environments; muted gold and bronze for royal/UI accents; kingdom-specific military colors; deep charcoal UI backgrounds; restrained red and green feedback colors.

Use consistent physically based materials. Keep visual contrast and text readability strong on small Android screens.

## 3. Environment families

### Grasslands
Grass variations, trees, shrubs, rocks, paths, small structures and suitable wildlife.

### Forests
Tree varieties, dense foliage, ground cover, streams, woodland paths and environmental props.

### Mountains
Rock formations, cliffs, slopes, mountain paths, fortified locations and vegetation variations.

### Rivers and wetlands
Water surfaces, riverbanks, bridges, wetland vegetation and water-edge structures.

### Urban environments
Houses, markets, administrative buildings, royal residences, walls, gates, roads and public spaces.

## 4. Settlement kits

Build reusable modular kits containing foundations, walls, doors, windows, roof variations, decoration, market structures, public buildings and props.

Settlement types: village, town, major city, castle, fort and royal capital. Differentiate them by size, wealth, geography and kingdom identity.

## 5. Kingdom identity packages

Each kingdom receives:
- Flag and emblem.
- Primary and secondary colors.
- Architectural language.
- Soldier equipment style.
- Royal clothing.
- Cultural props.
- Settlement decorations.
- UI symbols.

Kingdoms must not be simple recolors. Their silhouettes, buildings and equipment should be recognizable.

## 6. Character production

Create a modular player character using compatible body, head, hair, facial, clothing, armor, accessory and weapon components.

NPC categories include rulers, nobles, governors, commanders, merchants, craftspeople, guards, civilians and soldiers. Reuse compatible skeletons where practical.

## 7. Soldier production

Initial families: light infantry, heavy infantry, archer, cavalry, elite guard and commander.

Each family requires a base model, equipment variations, materials, idle, walk, run, combat, hit reaction and defeat animations, plus formation-compatible movement.

Soldiers should remain visually identifiable at ordinary mobile viewing distances.

## 8. Weapons and equipment

Categories include swords, spears, shields, bows, axes, armor, helmets, clothing and riding equipment. Designs must match the fictional world's cultures and technology. Keep equipment readable at gameplay distance.

## 9. Animation

Player animation needs include idle, walk, run, turn, interaction, attack, block, dodge and equipment handling; mounting may be added when supported by gameplay.

Soldier animation includes formation idle, march, run, attack, defend, reposition, retreat, victory and defeat.

Maintain consistent timing, minimize foot sliding, use responsive transitions and correct attachment points. Use animation LOD for distant troops.

## 10. Camera presentation

**Third-person:** Character-focused framing, readable environment, smooth movement and controlled collision.

**First-person:** Correct viewpoint height, compatible weapon presentation, appropriate field of view and responsive movement feedback.

Camera transitions must not obscure the battlefield or break player state.

## 11. Lighting and atmosphere

Time-of-day presets: morning, midday, afternoon, sunset and night.

Weather presets: clear, cloudy, rain, fog and wind.

Prefer baked lighting for static environments and carefully budgeted real-time lighting for dynamic gameplay. Effects must respect device profiles.

## 12. UI art direction

Premium strategy-game interface:
- Deep charcoal panels.
- Muted bronze accents.
- Restrained decorative borders.
- Readable typography.
- Consistent iconography.
- Touch-friendly controls.

Screens include main menu, campaign information, kingdom, settlement, army, diplomacy, economy, political council and battlefield command.

Battle UI should prioritize health, stamina, equipment, unit commands, formations, objectives, battle status and camera toggle. Avoid overcrowding.

## 13. Audio identity

Audio categories: environment ambience, movement, weapons, combat, battle atmosphere, settlement ambience, markets, music, UI feedback and campaign events.

Use original, properly licensed or public-domain audio. Regions and kingdoms should have distinct musical identities.

## 14. Asset standards

Every asset must record name, category, source, license, intended use, texture requirements, LOD requirements, import settings and mobile performance classification.

Suggested naming:
- CHR_Soldier_Infantry_01
- ENV_Forest_Tree_01
- BLD_Village_House_01
- WPN_Spear_01
- UI_Icon_Army

## 15. Quality tiers

- **Tier 1 — Hero:** Player, major rulers and close-up characters.
- **Tier 2 — Gameplay:** Soldiers, buildings and nearby environment objects.
- **Tier 3 — Distant:** LOD models, simplified buildings, distant crowds and environment representations.

All tiers must share the same art direction.

## 16. Mobile asset budgets

Use compressed textures, appropriate atlases, mesh LODs, reusable materials, baked lighting where suitable, limited transparent effects, controlled shadow casting and efficient rigs.

Do not impose one polygon budget on every asset. Set budgets by asset class and validate in profiling.

## 17. Version 0.1 art deliverables

- One player character.
- Three soldier families.
- Three weapon families.
- One village environment kit.
- One small city/fortification kit.
- One grassland environment.
- One basic forest environment.
- One battlefield environment.
- Initial UI kit.
- First animation library.
- Initial audio package.

## 18. Art acceptance gates

Approve an asset only when it matches the art direction, has correct scale and materials, works with its rig/animations, has valid import settings, performs acceptably on target hardware, has documented provenance/license and has been reviewed inside the game environment.


## 19. Origin-based character identity

Story origins influence starting presentation without creating six unrelated character rigs. Use the modular character system to compose compatible clothing, accessories, hairstyles and materials for the player's town and family background.

Visual identity may include locally appropriate woven fabrics, garment silhouettes, headwear, beads, leather containers, craft tools and status markers. Royal, merchant, artisan, farming and military households should be distinguishable through researched clothing and props, not only color changes.

For historically inspired kingdoms, cultural references must be researched and recorded with provenance. Do not assume that every protective pouch contains a blade, medicine or another specific object. Distinguish documented historical items, plausible artistic interpretation and fictional game accessories in the asset metadata. Avoid presenting invented customs as historical fact.

Origin outfits must support the same rig, animation set, camera presentation and mobile performance standards as other player clothing. Use modular meshes and material variants where practical; profile cloth simulation and use lightweight alternatives on lower device profiles.
