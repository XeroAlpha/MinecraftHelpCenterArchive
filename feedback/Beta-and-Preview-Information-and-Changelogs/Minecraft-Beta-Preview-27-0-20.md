---
title: Minecraft Beta & Preview - 27.0.20
date: 2026-12-02T16:08:27Z
updated: 2026-12-02T16:13:57Z
categories: Beta and Preview Information and Changelogs
link: https://feedback.minecraft.net/hc/en-us/articles/50854070328845-Minecraft-Beta-Preview-27-0-20
hash:
  h_01KNPK0P63JGFQT6KG30RZEDW7: information-on-minecraft-preview-and-beta
  user-content-features-and-bug-fixes: features-and-bug-fixes
  user-content-accessibility: accessibility
  user-content-accessibility-features: accessibility-features
  user-content-blocks: blocks
  user-content-gameplay: gameplay
  user-content-graphical: graphical
  user-content-input: input
  user-content-items: items
  user-content-realms: realms
  user-content-sound: sound
  user-content-stability-and-performance: stability-and-performance
  user-content-user-interface: user-interface
  user-content-technical-updates: technical-updates
  user-content-ai-goals: ai-goals
  user-content-minecraft%3Abehavior.summon_entity: minecraftbehaviorsummon_entity
  user-content-api: api
  user-content-%40minecraft%2Fserver: minecraftserver
  user-content-ddui: ddui
  user-content-entity: entity
  user-content-handslot: handslot
  user-content-item-events: item-events
  user-content-loot-tables: loot-tables
  user-content-molangvariablemap: molangvariablemap
  user-content-player-interaction-events: player-interaction-events
  user-content-playerdimensionchangeafterevent: playerdimensionchangeafterevent
  user-content-playerdimensionchangesource: playerdimensionchangesource
  user-content-playerswingstartafterevent: playerswingstartafterevent
  user-content-server-ui: server-ui
  user-content-block-components: block-components
  h_01M8VR5CA6580H2159NDE2Z6F0: blocks-1
  user-content-commands: commands
  user-content-editor: editor
  user-content-entity-components: entity-components
  user-content-minecraft%3Arideable: minecraftrideable
  user-content-entity-event-responses: entity-event-responses
  user-content-entity-filters: entity-filters
  h_01M8VR5CA6JTQSZK6GRA5G62S7: gameplay-1
  h_01M8VR5CA64Q9ZJ4H7VWQNNT2N: graphical-1
  user-content-particles: particles
  user-content-minecraft-debugger: minecraft-debugger
  user-content-molang: molang
  user-content-character-creator: character-creator
  h_01M8VR5CA6KH4JM92212QTRMJT: stability-and-performance-1
  user-content-experimental-technical-updates: experimental-technical-updates
  h_01M8VR5CA6WD3BRTZ6DG8W1VHR: api-1
  h_01M8VR5CA6YDQ8483NRN34JZ4A: loot-tables-1
  user-content-example: example
  user-content-lootalternativesentry: lootalternativesentry
  user-content-sounds: sounds
  h_01M8VR5CA680RJQDSZ84JMTJB4: blocks-2
  user-content-voxel-shapes: voxel-shapes
  h_01M8VR5CA6N5MPYJRB2VA1R349: gameplay-2
  user-content-graphics: graphics
  user-content-off-hand-parity: off-hand-parity
  user-content-pack-settings: pack-settings
---

**Posted:** 2 December 2026

### **Information on Minecraft Preview and Beta:**

- These work-in-progress versions can be unstable and may not be representative of final version quality
- Minecraft Preview is available on Xbox, PlayStation, Windows, and iOS devices. More information can be found at [aka.ms/PreviewFAQ](https://aka.ms/PreviewFAQ)
- The beta is available on Android (Google Play). To join or leave the beta, see [aka.ms/JoinMCBeta](https://aka.ms/JoinMCBeta) for detailed instructions

It's time for another Preview and Beta release! For the full list of goodies, browse the changelog below. And as always, we’re keen to get your feedback on these new features at [feedback.minecraft.net](https://feedback.minecraft.net/) , and you can report any bugs you find at [bugs.mojang.com](https://bugs.mojang.com/) .

\
Features and Bug Fixes
======================

## Accessibility

- Text-to-speech now reads pack information and validation results in the Technical Details and Storage Pack Info windows
- Identify Block now shows and reads out the localized name of custom entities, the same way it does for custom blocks
- Changed the narration on multiple text input fields to be more consistent with other text input fields

## Accessibility Features

- Player timeline rows now enumerate correctly

## Blocks

- Fix crash when using rails in redstone contraptions ([MCPE-243588](https://bugs.mojang.com/browse/MCPE-243588) )
- Brittle Ice now starts cracking when the player stands on top while the gamerule "mob_griefing" is disabled
- Vine block can now be placed on the underside of a block
- Vine block now spread to the face nearest to where the player is looking when placed
- Players can now put Vine block on more than one side of the same block ([MCPE-140143](https://bugs.mojang.com/browse/MCPE-140143) )
- Vine blocks changing states now sends neighbor updates
  - Observers can see Vine blocks grow and faces disappearing
  - Vine blocks without support from above will now die

## Gameplay

- Fixed custom items tagged as hoes or axes not playing the expected use sound or swing animation when tilling soil or stripping logs
- Attack and interaction range is now measured to the closest point of a mob's hitbox instead of its feet
  - Fixed attacks and interactions sometimes failing on large mobs, such as Ghasts, when the player is above them
  - Applies to worlds using a base game version of 1.27.0 or later
- In Survival food items with `can_always_eat` set to `false` can no longer be used at full hunger when they also have `minecraft:use_modifiers` ([MCPE-188410](https://bugs.mojang.com/browse/MCPE-188410) )
- Ice Balls no longer damage a perched Ender Dragon\
  -Fixed an issue that could cause players to appear dismounted after player load
- Fixed Droppers sometimes failing to dispense items when their Redstone connection also powers other Redstone devices ([MCPE-169220](https://bugs.mojang.com/browse/MCPE-169220) )

## Graphical

- Fixed an issue where water in some structures was invisible after placement
- Fixed rails appearing faded or missing on translucent blocks
- The spyglass overlay now remains visible while zoomed in with ray tracing enabled
- Reduced overly intense reflections on closed Pocket Music Boxes from the "Music on the Move" Add-On ([MCPE-244086](https://bugs.mojang.com/browse/MCPE-244086) )
- Filled Maps now play the off-hand equip animation when swapping between different maps ([MCPE-244560](https://bugs.mojang.com/browse/MCPE-244560) )
- Eliminates blurriness while Bloom and TAAU upscaling are enabled in Vibrant Visuals
- Improved the definition of full screen effects in first-person view while TAAU is enabled in Vibrant Visuals
- Fixed a small graphical issue with handheld item rendering where using animation could be played for the wrong hand while switching items
- Fixed held emissive blocks turning into non-emissive blocks when walking near an emissive block in the world in Vibrant Visuals

## Input

- New presses of the Use button are no longer blocked by a previous action's input delay when using items or interacting with entities, while item cooldowns and inventory-opening restrictions remain unchanged
- Fixed an issue where a delayed Crossbow charge-completion notification could cause the next Use input to be ignored
- Fixed an issue where held touch buttons could remain pressed after lifting a finger while the controls were hidden
- Pressing any key other than Shift, Ctrl, Alt or Caps Lock in menus now switches the input hints to keyboard

## Items

- Swapping items with the offhand no longer restores an outdated hotbar selection
- Picking up dropped items while swapping with the offhand no longer leaves hotbar slots out of sync
- Ice Balls can now be brewed with a Water Bottle to make a Mundane Potion
- Swapping items of the same type with different names, enchantments, or components now plays the equip animation in either hand

## Realms

- Fixed an issue where available add-ons were listed in a random order in Realm world settings
- Fixed an issue where an unused Realms subscription could be offered again for setup after it was already used to create a Realm, causing the setup to fail
- Fixed formatting of Realms terms of service on purchase route
- Changing text and narration on slots screen accordion when the world has no active packs
- Updated saving server configurations flow
- The upload speed for Realms worlds on Playstation consoles has been improved ([MCPE-244057](https://bugs.mojang.com/browse/MCPE-244057) )

## Sound

- Correct sound now plays when the Toolsmith is working ([MCPE-244134](https://bugs.mojang.com/browse/MCPE-244134) )
- Lowered the breaking sounds for Ice, Packed ice, Blue ice and Frosted ice

## Stability and Performance

- Fixed an intermittent crash when opening the crafting screen
- Fixed a crash when exporting structures containing empty subchunks as 3D models ([MCPE-241193](https://bugs.mojang.com/browse/MCPE-241193) )
- Fixed a crash that could occur with Vibrant Visuals enabled when many entities are visible at once
- Improved game startup time by avoiding redundant localization copies without retaining oversized localization arenas

## User Interface

- Minecart with Command Block menus now retain previously entered commands and display command output when available ([MCPE-170463](https://bugs.mojang.com/browse/MCPE-170463) )
- Fixed an issue where the closed Friends drawer could be clicked outside the screen safe area ([MCPE-191349](https://bugs.mojang.com/browse/MCPE-191349) )
- Pressing and dragging on a slider's bar now moves the slider handle with the pointer instead of only updating when the mouse button is released ([MCPE-229321](https://bugs.mojang.com/browse/MCPE-229321) )
- Fix for cursor starting at last known position in text field when using gamepad to focus
- Failed Marketplace downloads now return to a retryable state after the error dialog is dismissed instead of continuing with invalid content data
- Fixed Add-Ons not being applied when activated from a Marketplace product detail page
- Fixed an issue where mouse clicks along the top edge of some Ore UI buttons were ignored ([MCPE-223293](https://bugs.mojang.com/browse/MCPE-223293) )
- Fixed Redstone-related tooltips for several items ([MCPE-243149](https://bugs.mojang.com/browse/MCPE-243149) ) ([MCPE-242731](https://bugs.mojang.com/browse/MCPE-242731) ) ([MCPE-242566](https://bugs.mojang.com/browse/MCPE-242566) )
- Fixed the Gift button disappearing after purchasing a Marketplace item
- Fixed some GIF animations appearing partially frozen in Ore UI
- Fixed an issue on Android where buttons and icons in menus could become transparent after signing in to a Microsoft account
- Cooldown overlays in the hotbar and off-hand slot now appear only for item-use cooldowns, not attack cooldowns
- Fixed tile selection borders being clipped on the Marketplace Pass page when the `mc-mpp-ore-ui` treatment is enabled
- Recipe book tabs now get hidden if last recipe in a given category is locked using cheat commands
- Clarified which image to use when adjusting Vibrant Visuals brightness ([MCPE-243025](https://bugs.mojang.com/browse/MCPE-243025) )
- Off-hand Fishing Rod textures now update correctly when the main-hand Fishing Rod is removed while a line is cast ([MCPE-244487](https://bugs.mojang.com/browse/MCPE-244487) )
- Off-hand item icons now start their pickup animation only when the stack count increases ([MCPE-244426](https://bugs.mojang.com/browse/MCPE-244426) )
- Arrows can now be moved into the off-hand slot using quick move or Shift-click ([MCPE-244468](https://bugs.mojang.com/browse/MCPE-244468) )
- The displayed item name now refreshes when the main-hand item type changes, including when swapping with the off hand ([MCPE-244556](https://bugs.mojang.com/browse/MCPE-244556) )
- Double-clicking to collect matching items now includes the off-hand slot in the inventory ([MCPE-244555](https://bugs.mojang.com/browse/MCPE-244555) )
- Fixes scroll bar overlapping button images on resource/behavior pack tabs
- Changing Languages now properly updates the bundle text to the new language
- Added player permissions icons for in-game settings screen ([MCPE-239484](https://bugs.mojang.com/browse/MCPE-239484) )
- Fixed an issue where offline sign-in could fail with error code "Podzol" when attempting to link accounts ([MCPE-244224](https://bugs.mojang.com/browse/MCPE-244224) )

# Technical Updates

## AI Goals

- Added `turn_speed_vertical` and `turn_speed_horizontal` to `minecraft:behavior.look_at_target`, `minecraft:behavior.look_at_player`, `minecraft:behavior.look_at_entity`, `minecraft:behavior.look_at_trading_player`, `minecraft:behavior.random_look_around` and `minecraft:behavior.random_look_around_and_sit`

### minecraft:behavior.summon_entity

- Added `sphere` as a value for the `shape` field of a summon step, which spreads summoned entities over the surface of a sphere
- Added the `shape_y_offset`, `random_offset`, `randomize_rotation` and `snap_to_ground_reach` fields to summon steps to control where entities are summoned
  - `snap_to_ground_reach` is required when a summon step uses `shape_y_offset` or the `sphere` shape
- Added the `on_step_start` field to summon steps to trigger an event on the summoner when a step starts summoning
- Added the `spawn_particle` field to summon steps to emit a particle at each summoned entity
- Added the `require_target_to_start` and `require_target_to_continue` fields to control whether summoning can start or continue without a target
  - Without a target, shapes extend in the direction the summoner faces and the `min_activation_range` and `max_activation_range` fields are ignored
- Added the `look_at_target` field to control whether the goal controls where the summoner looks
- Added the `facing` field to summon steps to make summoned entities face toward or away from the summoner or the target, straight up or straight down
  - Summoned entities with a `minecraft:projectile` component are launched in that direction
  - `toward_target` and `away_from_target` require `require_target_to_start` and `require_target_to_continue` to be true
- From format version 1.27.0, consecutive summon steps without a `base_delay` summon on the same tick
  - Earlier format versions keep the one-tick gap between steps
- From format version 1.27.0, the `weight` field of a summon choice defaults to 1 and must be a whole number from 1 to 10000000
  - The weights of all summon choices must add up to at most 2147483647
  - Earlier format versions multiply their weights by 100 and round them, so fractional weights keep their relative odds instead of being truncated

## API

- `onPlayerInteract` and `beforeOnPlayerPlace` will only be called from block-permutations that are defined to do so ([MCPE-225746](https://bugs.mojang.com/browse/MCPE-225746) )
- Released `@minecraft/server` version 2.13.0
- Added `@minecraft/server` version 2.14.0-beta
- Script modules declaring `script_eval` now require explicit host approval before execution; Bedrock Dedicated Server hosts can grant approval by setting `"allow_eval": true` in `config/<script-module-uuid>/permissions.json`, or in `config/default/permissions.json` for modules without their own configuration; eval is denied by default, and `allowed_modules: ["*"]` alone does not grant eval permission
- Released `BlockEntityStorageComponent`, `BlockEntityStorageInfo`, and `ItemBlockEntityStorageComponent` in `@minecraft/server` version `2.13.0` to stable
- Updated the Editor status bar and Script API to support customization, with per-item popup menus for display options and a status bar options menu for changing item visibility and order

### @minecraft/server

- Released `world.afterEvents.portalActivate`, `PortalActivateAfterEventSignal`, and `PortalActivateAfterEvent` with its `player`, `dimension`, and `location` properties in version 2.13.0, while `portalType` and `PortalType` remain in beta

### DDUI

- Released `CustomFormOptions` with `topCloseButtonVisibility` property to version 2.5.0 of `@minecraft/server-ui`

### Entity

- Added `Entity.getItemInHandSlot` to scripts version `2.13.0` to retrieve a copy of the item in a hand slot, returning `undefined` when the slot is empty
- Added `Entity.setItemInHandSlot` to scripts version `2.13.0` to replace the item in a hand slot, or clear the slot when the item is omitted or `undefined`
- Added `Entity.isHoldingItem` to scripts version `2.13.0` to check whether an item in either hand matches a supplied predicate, checking non-empty hands in mainhand then offhand order and stopping at the first match

### HandSlot

- Added the `HandSlot` enum with `Mainhand` and `Offhand` values to scripts version `2.13.0`

### Item Events

- Added beta property `handSlot` to `ItemUseBeforeEvent`, `ItemUseAfterEvent`, `ItemStartUseAfterEvent` and `ItemCompleteUseAfterEvent` to identify the hand used
- Added optional beta property `handSlot` to `ItemReleaseUseAfterEvent` and `ItemStopUseAfterEvent`, which is `undefined` when no item was being used
- Added beta property `handSlot` to `ItemComponentUseEvent` and `ItemComponentUseOnEvent` to identify the hand that triggered the custom component event

### Loot Tables

- The `carry_over_block_entity_data` loot function, including its `dynamic_properties` and `entity_storage` options, no longer requires the Upcoming Creator Features experiment

### MolangVariableMap

- Fixed variable names with a `v.` prefix or uppercase letters being rejected or ignored by Molang

### Player Interaction Events

- Added beta property `handSlot` to `PlayerInteractWithBlockBeforeEvent`, `PlayerInteractWithBlockAfterEvent`, `PlayerInteractWithEntityBeforeEvent` and `PlayerInteractWithEntityAfterEvent` to identify the hand used
- Added beta property `handSlot` to `PlayerPlaceBlockBeforeEvent` and `PlayerPlaceBlockAfterEvent` to identify the hand used to place the block
- Added beta property `handSlot` to `BlockComponentPlayerInteractEvent` to identify the hand used to interact with the block
- Added beta property `handSlot` to `BlockComponentPlayerPlaceBeforeEvent` to identify the hand used to place the block

### PlayerDimensionChangeAfterEvent

- Moved the `source` property from beta to `2.13.0`

### PlayerDimensionChangeSource

- Moved the `PlayerDimensionChangeSource` enum and its values `Portal`, `TeleportCommand`, `PlayerRespawn`, and `Unknown` from beta to `2.13.0`

### PlayerSwingStartAfterEvent

- `heldItemStack` now reports the item in the swinging hand, and the `heldItemOption` filter in `PlayerSwingEventOptions` now checks the swinging hand
- Added beta property `handSlot` to identify the hand used to swing

### Server-ui

- Released version 2.5.0 and added 2.6.0 beta of `@minecraft/server-ui`

## Block Components

- Fixed block culling rules with `cull_against_full_and_opaque` set to `false` still hiding faces next to full opaque blocks ([MCPE-240757](https://bugs.mojang.com/browse/MCPE-240757) )
- The `entity_storage` field of `minecraft:block_entity` no longer requires the Upcoming Creator Features experiment

## Blocks

- Fixed issue where an Unknown Block would trigger an assert

## Commands

- Fixed a syntax error when a message or string argument starts with an even number of periods followed by a number

## Editor

- Three-point select functions better in void worlds and sparse skies
- An in-progress/non-finalized three-point selection is colored a darker orange to indicate incompleteness
- The mouse cursor preview is not rendered while three-point select is active
- Fixed an issue where CTRL+D / Clear would not work sometimes after creating selections
- Fixed an issue where the Position & Size vector labels in the selection tool were not in-sync with the selection volume in the world
- Fixed a bug where players could not change personal game mode, use `/gamemode`, or update game mode abilities when switching game modes in a Test World
- Fixed a bug where player dynamic properties set during an Editor extension's shutdown or `IDisposable` teardown were not saved
- Changed some Primitives Tool log strings to be localized
- Fixed a bug where the Locator Bar remained visible in Tool Mode during multiplayer sessions
- Fixed a bug where the Navigation tool's Delete Stored Location confirmation pop-up had a wide gap between the message and the buttons
- Fixed issue where where Vibrant Visuals settings rendered as raw number and text fields instead of their intended controls: number timeline, color timeline, slider, color, vector3
- Fixed a bug that caused the Guide Planes Y position slider to stop moving after a few keyboard steps
- Fixed tooltip description text for "Drawing Distance Scaling" toggle in Annotation Management panel
- Fixed a bug that caused a player to get stuck in Layout Editor when switching dimensions
- Fixed arrow-key navigation on the Editor landing page
- Fixed a bug that caused clicking Mirror Z-axis checkbox to change the state of Mirror X-axis
- Fixed issue that was causing Annotation to render while in Layout Editor mode
- Layouts baked into the editor world for a World Export or Test World are now always removed from it afterwards, even when the bake or the export fails
- World Export and Test World now include Layouts from every dimension, not just the Overworld, and load each Layout instance in full
- Fixed rotated or offset Layout structures not being fully removed from the editor world after a World Export or Test World
- A World Export or Test World no longer hangs when an area cannot be loaded or the export fails
- Layouts left baked in the editor world by an interrupted World Export or Test World are now removed automatically the next time the world is opened
- World Export and Test World now show their progress, and Test World reports why it failed instead of failing silently
- World Export and Test World are faster in worlds with many Layout instances
- Added a Bake Layouts toggle, off by default, to Test World and to World Export (except Project Backup). Layouts are only baked into the exported or test world when it is on
- A World Export or Test World now completes, with a warning, when some Layouts cannot be removed from the editor world afterwards. They are removed the next time the world is opened or exported
- World Export and Test World now show their progress in a dialog that blocks the editor until they finish, and wait for Bake All or the removal of Layouts left by an interrupted export instead of exporting the world while it is changing
- World Export and Test World can now be cancelled from their progress dialog. Layouts already baked are still removed from the world, and Test World does not open the test world
- Removing Layouts left baked by an interrupted World Export or Test World when the world opens now shows its progress in a dialog that blocks the editor until it finishes
- The World Export and Test World progress dialogs now show the current step, how many Layouts it has baked or removed, and an estimate of the time remaining
- The Bake All Layouts dialog, and the dialog shown while Layouts left by an interrupted export are removed, now show how many Layouts have been baked or removed and an estimate of the time remaining
- Added the white outline to the Comment Entity speech-bubble model
- Added the Comment Entity's delayed twirl and bob animation, including while the Editor simulation is paused
- Centered the Comment Entity editor gizmo on the speech-bubble model bounds
- Added support for two action-menu display modes in the Block Table

## Entity Components

- Added the following fields to the `minecraft:projectile` component for format versions 1.26.70 and newer
  - `lifetime`: The minimum and maximum time in seconds the projectile exists before it expires, picked at random when the projectile spawns
    - Defaults to no lifetime, so the projectile never expires
  - `on_expire`: Subcomponents that run at the projectile's position when `lifetime` elapses, before the projectile is removed
    - Supports the `spawn_aoe_cloud` and `spawn_chance` subcomponents
    - Requires `lifetime`
- Added a new `minecraft:on_collision` entity component, available to entity definitions using the `beta` format version, which runs an entity event when another entity's collision box touches or overlaps the entity's collision box
  - Requires `minecraft:is_collidable`
  - Detects mobs, players and falling blocks, and, when the entity has `minecraft:is_stackable`, other entities that also have it, like boats and minecarts
  - `triggers`: A list of at least one entry, checked in order so that only the first entry checked that tick whose filters pass runs its event for each colliding entity
    - `event`: The entity event to run
    - `filters`: Optional filters that must pass, where `self` is the entity and `other` is the colliding entity
    - `target`: The entity to run the event on, either `self` or `other` (the colliding entity), defaulting to `self`
    - `collides_with`: What the entity must collide with for the entry to react
      - `entity`: Reacts to another entity's collision box touching or overlapping the entity's collision box, regardless of which entity moved
    - `trigger_mode`: When the entry is checked, defaulting to `once_per_contact`
      - `once_per_contact`: Checks the entry only on the first tick of a contact
      - `continuous`: Checks the entry every tick while the contact lasts
- Added the minecraft:immovable component, which makes the entity unable to move through navigation, water, knock-back or fishing rods
- Added a new `minecraft:deals_no_collision_damage` entity component, available to entity definitions using the `beta` format version, which stops entities that collide into the entity from taking collision damage
  - Requires `minecraft:is_collidable`
  - Currently only prevents `fly_into_wall` damage
  - The colliding entity takes no collision damage for the rest of that tick
  - `filters`: Optional filters that must pass for a colliding entity to take no collision damage, where `self` is the entity and `other` is the colliding entity
    - When omitted, no colliding entity takes collision damage

### minecraft:rideable

- Fixed `rotate_rider_by` and `lock_rider_rotation` on `seats` being ignored for entities with a `format_version` of 1.26.60 or newer
  - Setting either field enables it for the seat, even when it is set to its default value, matching older format versions

## Entity Event Responses

- Added the `spawn_group` entity event response, which spawns a spawn group a random horizontal distance away from the target entity
  - `spawn_group`, the spawn group to spawn, from `definitions/spawn_groups`
  - `spawn_offset`, the range of horizontal distances in blocks to spawn the group at
  - `sound`, an optional sound to play where the group spawns
  - `set_home_to_source_ground`, whether to set the home of spawned mobs with a `minecraft:home` component to the ground below the target entity
  - `target`, the entity to spawn the group around
  - This response is still under development and will be released to creators in an upcoming release

## Entity Filters

- Added the `is_owned_by_self` entity filter that tests whether the subject entity is owned by the calling entity

## Gameplay

- Rain sounds and fog now resume correctly when rejoining a world while it is raining

## Graphical

- Updated Vibrant Visuals autoexposure settings to improve visibility in low light environments

### Particles

- Particle curves in format version `1.27.0` validate their type and control-node counts when loading: `linear` accepts 1-100 nodes, `bezier` exactly 4, and `catmull_rom` 4-100
- Particle curve names must not be empty
- Bezier chain nodes require `value` or both `left_value` and `right_value`, and `slope` or both `left_slope` and `right_slope`
- Bezier chains use an array at `particle_effect.curves.<name>.nodes`, for example `[{"time": "0.5", "node": {"value": 1, "slope": 0}}]`, with string times using the historical numeric-prefix conversion to finite floats in nondecreasing order
- Fixed a bug in `minecraft:particle_lifetime_events` so events due in the same update now consistently fire in ascending numeric `timeline` order, including for older format versions, while preserving event array order at each timestamp

## Minecraft Debugger

- Added support for using the server Entity System profiler through Minecraft Debugger

## Molang

- Hand slot queries now also accept `'slot.weapon.mainhand'` and `'slot.weapon.offhand'` as slot names
  - Applies to `query.get_equipped_item_name`, `query.is_item_equipped`, `query.item_is_charged`, `query.item_remaining_use_duration`, and `query.equipped_item_is_attachable`
- Equipment slot queries now also accept `'main_hand'` and `'off_hand'` as slot names
  - Applies to `query.is_cooldown_category`, `query.cooldown_time`, `query.cooldown_time_remaining`, `query.equipped_item_any_tag`, and `query.equipped_item_all_tags`
  - `query.cooldown_time_remaining('main_hand')` and `query.cooldown_time_remaining('off_hand')` now read the item in that hand instead of looking up a cooldown category with that name
- `query.is_item_name_any`, `query.equipped_item_any_tag` and `query.equipped_item_all_tags` now return 0 without a content error when their slot name is an empty string
- `query.is_cooldown_category`, `query.cooldown_time`, `query.cooldown_time_remaining`, `query.is_item_name_any`, and `query.equipped_item_is_attachable` no longer log a content error when evaluated without an entity

## Character Creator

- Fixed crash when equipping a custom skin on Amazon devices

## Stability and Performance

- Performance improvements for memory allocation on iOS

# Experimental Technical Updates

## API

Adds `includeNamespaces` and `excludeNamespaces` to `ItemFilter`. Items with a namespace in `includeNamespaces` will pass the filter, while items with a namespace in `excludeNamespaces` will be rejected. `excludeNamespaces` takes priority over `includeNamespaces`

- Added `showSearchBox` property to `DiagnosticsTableViewOptions` inside `debug-utilities` module
- Fixed a bug where each live diagnostics tab could only contain a single view (chart or table).
- Fixed a bug where live diagnostics tab data someones wouldn't update correctly.
- Fixed incorrect tooltip overflow message for shulker box items when modifying contents through `ItemInventoryComponent.container` ([MCPE-244268](https://bugs.mojang.com/browse/MCPE-244268) )
- Added a new API into the `@minecraft/debug-utilities` module for interacting with the profiler
  - Added new class `ProfilerManager` and `profilerManager` instance.
  - This new class includes methods for starting, stopping and checking if a profile is active, alongside methods for adding custom profiler scopes and messages.
  - Added `ProfilerError` class and `ProfilerErrorReason` enum for error handling with profiler API interactions.
- Added `PortalType` enum and `PortalActivateAfterEvent.portalType` property to `@minecraft/server` in `beta`
- `world.afterEvents.portalActivate` now also fires when a player activates an End portal by inserting the final Eye of Ender or when the Ender Dragon dies and spawns the End exit portal, reporting the portal's center as its location
- Adds `includeNamespaces` and `excludeNamespaces` to `SoundDefinitionFilter`. If a Sound Definition has a namespace listed in `includeNamespaces`, it will be accepted by the filter. If a Sound Definition has a namespace listed in `excludeNamespaces`, it will be excluded by the filter. `excludeNamespaces` takes priority over `includeNamespaces`
- Adds `includeNamespaces` and `excludeNamespaces` to the beta version of `EntityEventOptions` filter. If an entity has a namespace listed by `includeNamespaces`, the event will trigger. If an entity has a namespace listed by `excludeNamespaces`, the event will not trigger. `excludeNamespaces` takes priority over `includeNamespaces`
- Adds `includeNamespaces` and `excludeNamespaces` to `BlockEventOptions`. If `includeNamespaces` is set, this event will only fire if the namespace of the impacted block is listed. If `excludeNamespaces` is set, this event will not fire if the namespace of the impacted block is listed. `excludeNamespaces` takes priority over `includeNamespaces`
- Added beta method `Entity.getHitboxes()` to read an entity's hit-detection boxes
- Added the beta `world.afterEvents.chunkLoad` and `world.afterEvents.chunkUnload` events for server chunk scripting availability transitions
- Added the `speedModifier` property to the beta `minecraft:climbable` script API component, which returns the factor by which the default climbing speed is adjusted
- Added beta Script API access to the `minecraft:flammable` block component through `BlockFlammableComponent`. This API allows access to the 4 properties in `minecraft:flammable`: "catchChanceModifier", "destoryChanceModifier", "lavaFlammable", and "infiniteBurning".

### Loot Tables

- Added the `alternatives` loot pool entry type, which uses the first entry in its `children` array whose conditions pass, requiring the Upcoming Creator Features experiment and a `format_version` of `1.27.0` or higher
  - The `alternatives` entry's own `conditions` are checked before any of its `children`
  - The chosen child takes part in the pool's weighted selection using its own `weight` and `quality`, and applies its own `functions` and `pools`
  - Children can be any entry type, including nested `alternatives` entries
  - `weight`, `quality`, `functions`, and `pools` set directly on an `alternatives` entry are ignored and report a content log warning
  - A content log warning is reported when a child without `conditions` prevents the children after it from ever being picked
- Loot pool entry `type` values can now use the optional `minecraft:` namespace, such as `minecraft:item`, with the Upcoming Creator Features experiment and a `format_version` of `1.27.0` or higher

#### Example

The following loot table drops a diamond when the mob was killed by a player or their pet, and otherwise drops a stick:

{\
  "format_version": "1.27.0",\
  "pools": \[\
    {\
      "rolls": 1,\
      "entries": \[\
        {\
          "type": "minecraft:alternatives",\
          "children": \[\
            {\
              "type": "minecraft:item",\
              "name": "minecraft:diamond",\
              "conditions": \[ { "condition": "killed_by_player_or_pets" } \]\
            },\
            {\
              "type": "minecraft:item",\
              "name": "minecraft:stick"\
            }\
          \]\
        }\
      \]\
    }\
  \]\
}\

### LootAlternativesEntry

- Added beta class `LootAlternativesEntry` to `@minecraft/server` to read `alternatives` loot pool entries, which are available with the Upcoming Creator Features experiment
  - Added read-only property `children` that returns the child entries in the order they are evaluated
  - Added read-only property `conditions` that returns the conditions checked before the children are evaluated
  - `LootPool.entries` includes `alternatives` entries in beta, and omits them in stable versions

### Sounds

- In `beta`, `Dimension.playSound` can now use the broadcast option when passing in an entity as a location

## Blocks

- Added an optional `speed_modifier` field to the experimental `minecraft:climbable` block component. This modifier will be removed in an upcoming preview
- A `minecraft:collision_box` component using a voxel shape ID now falls back to the default shape if the shape is completely out of collision bounds (16x24x16). The default voxel shape for collision is a full unit cube.
- Applying transformations through the `minecraft:transformation` component will no longer cause the `minecraft:collision_box` component to go out of bounds.
  - If the applied transformation causes a collision box to partially go out of bounds, it will clamp the shape to the allowed collision bounds with a warning.
  - If the applied transformation causes a collision box to completely go out of bounds, it will fall back to the default shape
- Added the experimental `minecraft:flammable` block component, which defines a new field "infinite_burning" that allows fires on top of the block to burn indefinitely. Upcoming Creator Features experiment to be turned on

### Voxel Shapes

- Vanilla blocks now get their support from support voxel shapes when the Voxel Shapes experiment is enabled
  - Walls give Center support on their connected sides
  - Hanging signs and anvils give Center support on their top face
  - Cauldrons, enchanting tables, farmland, dirt paths, stonecutters, and end portal frames give Center support on their sides, and end portal frames with an eye also give it on their top face
  - Structure blocks give support on every face
- More vanilla blocks get their support from support voxel shapes when the Voxel Shapes experiment is enabled, including hoppers, glass panes, and corner stairs
  - Inner corner stairs give support on both of their full sides
  - Outer corner stairs no longer give support on their back face, since they only cover part of it
  - Border blocks and the new walls give Center support on their connected sides, like other walls
- More vanilla blocks get their support from support voxel shapes when the Voxel Shapes experiment is enabled, including concrete and wool slabs and stairs, calcite blocks, snow bricks, packed ice bricks, red shrubs, and shelf mushrooms
  - Inner corner stairs give support on both of their full sides
  - Outer corner stairs no longer give support on their back face, since they only cover part of it

## Gameplay

- With Offhand Parity enabled, Shields now lower when Use is released even when the other hand holds a charged Crossbow

## Graphics

- With Offhand Parity enabled, charged offhand Crossbows no longer hide main-hand items
- Fixed emissive blocks in hand not glowing on medium block light quality settings

## Off-hand Parity

- Main-hand Spears no longer inherit the off-hand Spear's charging rotation in first-person or third-person view with the Off-hand Parity experiment enabled
- Off-hand Tridents now use mirrored Riptide poses in first- and third-person views with the Off-hand Parity experiment enabled
- Off-hand Spyglasses now align with the corresponding eye in third-person view with the Off-hand Parity experiment enabled
- Fire Aspect and other on-hit enchantment effects now work with Spears held in the off-hand ([MCPE-244409](https://bugs.mojang.com/browse/MCPE-244409) )
- Spears held in the off-hand no longer move when attacking with the main hand in third-person view
- Off-hand attachable items now receive first-person breathing bob when view bobbing and the Off-hand Parity experiment are enabled
- Pointed Dripstone, Sulfur Spikes, and Icicles held in the off-hand now mirror their main-hand positioning in third-person view ([MCPE-244432](https://bugs.mojang.com/browse/MCPE-244432) )
- Locked off-hand items now display their item-lock indicator in the hotbar when the `showtags` gamerule and the Off-hand Parity experiment are enabled
- The off-hand hotbar slot now has rounded corners, matching Java Edition ([MCPE-244406](https://bugs.mojang.com/browse/MCPE-244406) )
- Filling a Glass Bottle from the off-hand in Creative Mode now produces only one Water Bottle ([MCPE-244441](https://bugs.mojang.com/browse/MCPE-244441) )
- Respawn Anchors now prioritize charging from the offhand if they can, before being used when fully charged
- Off-hand Spears now turn in the viewing direction while held or charged in third-person view with the Off-hand Parity experiment enabled
- The off-hand hotbar slot background now matches the opacity of the main hotbar with the Off-hand Parity experiment enabled
- Off-hand Spears keep their third-person holding pose while the main-hand Spear jabs
- Goat Horns now face the correct direction when blown in the off-hand in third-person view ([MCPE-244504](https://bugs.mojang.com/browse/MCPE-244504) )
- Heavy Cores held in the off-hand now match their main-hand size in third-person view ([MCPE-244503](https://bugs.mojang.com/browse/MCPE-244503) )
- Candles held in the off-hand can now be placed on Cakes when the player cannot eat the Cake ([MCPE-244562](https://bugs.mojang.com/browse/MCPE-244562) )
- Increased the gap between the off-hand slot and hotbar to match Java Edition ([MCPE-244577](https://bugs.mojang.com/browse/MCPE-244577) )
- Spears held in the off-hand now mirror the main-hand arm animation during swimming and crawling in third-person view ([MCPE-244520](https://bugs.mojang.com/browse/MCPE-244520) )
- Fixed a crash when entering Crosshair mode in Editor while holding an item in the off-hand slot ([MCPE-244571](https://bugs.mojang.com/browse/MCPE-244571) )
- Bows and Crossbows now show their charging animations in the hotbar and off-hand slot while being used ([MCPE-244169](https://bugs.mojang.com/browse/MCPE-244169) )
- Arms now sway naturally while holding a charged Crossbow in third-person view ([MCPE-244416](https://bugs.mojang.com/browse/MCPE-244416) )
- Available with the Off-hand Parity experiment enabled
- HUD interaction prompts now show actions available with the item in your off-hand when the item in your main hand has no interaction available

## Pack Settings

- Fixed issue where when creating a world, pack settings that were set on some packs would not be saved during the world's creation
