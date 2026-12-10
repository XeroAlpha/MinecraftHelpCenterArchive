---
title: Minecraft Beta & Preview - 27.0.22
date: 2026-12-09T16:01:45Z
updated: 2026-12-09T16:46:24Z
categories: Beta and Preview Information and Changelogs
link: https://feedback.minecraft.net/hc/en-us/articles/51028856552845-Minecraft-Beta-Preview-27-0-22
hash:
  h_01M9DRJ59HQGQC1R8ECD8EABDM: information-on-minecraft-preview-and-beta
  h_01M9DRHFBR1AN9TGTJNCQWC0Y1: experimental-features
  h_01M9DRG32VGKW5F1EBGKSERAXG: off-hand-parity
  h_01M9DRG32YNCPGPZ7NE7NN19G2: features-and-bug-fixes
  h_01M9DRG32ZJC2Y2HTFMDNTQD61: accessibility
  h_01M9DRG32Z62ZCQADBANT5RFGS: blocks
  h_01M9DRG32ZGZTSCEE13HZK7MJ0: gameplay
  h_01M9DRG330GAYGQVW7Y0GYQHYK: graphical
  h_01M9DRG331G3NSFC9ZBEYREJX5: input
  h_01M9DRG332CMWZXRMYJ63J2XNR: marketplace
  h_01M9DRG3320DJQEK5PHADKXGAX: realms
  h_01M9DRG334N9KWVJRK41709XH3: stability-and-performance
  h_01M9DRG33560TG5Z9B6MHRAM6Y: user-interface
  h_01M9DRG3376KGVTWD2JZFB421Y: technical-updates
  h_01M9DRG337DK3W7A7SM9PBKR03: api
  h_01M9DRG338P07ABA8NGBX9C0M8: jigsaw-structures
  h_01M9DRG33ASAGJN66YS0817XMD: block-components
  h_01M9DRG33ATP55X0DC9M76PFQP: ""
  h_01M9DRG33BT769ZTRRKKVWA2ZN: dedicated-server
  h_01M9DRG33BKEHWEBR5PBAHDQQD: editor
  h_01M9DRG33ECN6BF2Q8R3KG8JDR: entities
  h_01M9DRG33EVYPG9YDMYAG2WF0S: entity-components
  h_01M9DRG33N6YYFN67MAAJ07K13: entity-event-responses
  h_01M9DRG33PNGBGKVFA4VW4ZQ6E: features
  h_01M9DRG33QVT0XHFRA2DZS5HRH: graphical-1
  h_01M9DRG33Q0BWBSRD0RH3WAR4N: particles
  h_01M9DRG33SCXQ8G9M23TXY8G35: molang
  h_01M9DRG33TVHQ9X3SFDVGJDKE5: character-creator
  h_01M9DRG33TJAK39S17SH44AVVG: experimental-technical-updates
  h_01M9DRG33T5D0TN345TBANH32D: actor
  h_01M9DRG33V85WD5D0ECAGF5MX8: block-components-1
  h_01M9DRG33VSV0Q0AE379PDQNMJ: commands
  h_01M9DRG33VN9D63406YDWFVBHM: gametest
---

**Posted:** 9 December 2026

### **Information on Minecraft Preview and Beta:**

- These work-in-progress versions can be unstable and may not be representative of final version quality
- Minecraft Preview is available on Xbox, PlayStation, Windows, and iOS devices. More information can be found at [aka.ms/PreviewFAQ](https://aka.ms/PreviewFAQ)
- The beta is available on Android (Google Play). To join or leave the beta, see [aka.ms/JoinMCBeta](https://aka.ms/JoinMCBeta) for detailed instructions

It's time for another Preview and Beta release! For the full list of goodies, browse the changelog below. And as always, we’re keen to get your feedback on these new features at [feedback.minecraft.net](https://feedback.minecraft.net/), and you can report any bugs you find at [bugs.mojang.com](https://bugs.mojang.com/).

# Experimental Features

## Off-hand Parity

- Spyglasses now have the same reduced aiming sensitivity in either hand ([MCPE-244418](https://bugs.mojang.com/browse/MCPE-244418))
- Blocking an attack while holding Shields in both hands now only plays the hit-blocking animation on the actively blocking Shield ([MCPE-244436](https://bugs.mojang.com/browse/MCPE-244436))
- Fixed items with high-resolution (\>16x16) resource pack textures rendering oversized, offset, or clipped in the off-hand ([MCPE-244430](https://bugs.mojang.com/browse/MCPE-244430))
- Holding a Riptide-enchanted Trident in the main hand on land no longer prevents using off-hand items ([MCPE-244481](https://bugs.mojang.com/browse/MCPE-244481))
- With the Off-hand Parity experiment enabled, the player's free hand now visibly pulls the string when charging a Crossbow in either hand in first-person view
- Holding the block button no longer prevents players from attacking while the Shield is disabled due to an Axe attack ([MCPE-244473](https://bugs.mojang.com/browse/MCPE-244473))
- Equipping a Shield in the main-hand while already blocking with an off-hand Shield no longer makes the main-hand Shield appear to block instead of the active off-hand Shield ([MCPE-244462](https://bugs.mojang.com/browse/MCPE-244462))
- Breaking instant-break blocks such as Sweet Berry Bushes on touch controls while holding a usable item in the off-hand now drops loot instead of also triggering off-hand item use ([MCPE-244465](https://bugs.mojang.com/browse/MCPE-244465))
- With the Off-hand Parity experiment enabled, charged Crossbows held in the main hand now rest centered below the crosshair without idle bobbing in first-person view
- Breeze Rod in the off-hand now mirrors the main hand in first-person view ([MCPE-244511](https://bugs.mojang.com/browse/MCPE-244511))

# Features and Bug Fixes

## Accessibility

- Screen narration now reads the info messages under the resource and behavior pack lists when creating or editing a world, including Realms worlds

## Blocks

- Icicles now use the same map color as other ice blocks

## Gameplay

- Friends-only text communication settings are now respected when joining LAN games and dedicated servers while signed in to Xbox Live
- Auto-jump now defaults to off when launching with keyboard/mouse controls on iOS or Android
- Upgrading older mobile settings now keeps Normal difficulty instead of changing it to Easy
- Players can now go through Nether and End portals while riding or carrying riders, and everyone arrives still mounted

## Graphical

- Player paper dolls no longer stay blank when a skin's geometry is slow to load or fails to load
- Fixed an issue where visual artifacts could appear after suspending and resuming the title in Vibrant Visuals mode on Android devices.
- On mobile, switching between Simple and Fancy graphics no longer changes leaf transparency; use the Fancy Leaves video setting to choose transparent or opaque leaves

## Input

- Ctrl+Pause (Break) key bindings now display the correct key name instead of "Button3" in Keyboard & Mouse settings on Windows ([MCPE-242522](https://bugs.mojang.com/browse/MCPE-242522))

## Marketplace

- Fixed issue that prevented texture pack activation when activated immediately after download
- Introduced a new Marketplace search experience with improved navigation and scrolling

## Realms

- Added Realms Pro section to Realms product details page
- Fix for shared screenshot to realms stories being duplicated on initial fetch
- `/structure save` and `/structure load` now capture and spawn entities on Realms Pro when `includeEntities` is enabled ([REALMS-14608](https://bugs.mojang.com/browse/REALMS-14608))
- Fixed a bug where content owned by another player on the same device showed as owned.

## Stability and Performance

- Fixed a crash on iOS when entering a world with Vibrant Visuals enabled
- Fixed an issue where addon import could fail when packs with similar names already existed on disk
- Fixed an issue where packs would fail to register after successful import due to conflicting paths
- Fixed an issue on Xbox that could cause similarly named content to fail to import
- Fixed players being disconnected from some servers when an inventory slot or container was updated

## User Interface

- Fixed a bug where quickly reordering a resource or behavior pack after expanding another one could leave a pack stuck as if being dragged
- Fixed a bug where the achievements summary could load indefinitely on the achievements page when player stats failed to load
- Controller hints no longer appear in Ore UI screens when moving the mouse while "Hide Controller Hints" is enabled ([MCPE-244471](https://bugs.mojang.com/browse/MCPE-244471))
- Added 'Clear Hotbar' option to Joy-Con 2 Mouse settings ([MCPE-244335](https://bugs.mojang.com/browse/MCPE-244335))
- Fixed an issue where quick touchscreen taps could be ignored by some menu buttons
- Some Chinese and Japanese characters no longer overlap the previous character in chat and other text that uses the smooth font ([MCPE-244627](https://bugs.mojang.com/browse/MCPE-244627))
- Small resource packs now download automatically when transferring between online servers
- The friend requests modal can now be closed with the dedicated back button ([MCPE-243097](https://bugs.mojang.com/browse/MCPE-243097))
- Added Invite To Realm button to friend options menu

# Technical Updates

## API

- Released chiseled bookshelf support in existing `BlockInventoryComponent` previously restricted to `beta`

### Jigsaw Structures

- Projection in jigsaw structures can now be written in an optional object form
  - Use `rigid`, `terrain_matching`, or an object with `type` set to `terrain_matching`
  - The object form of `terrain_matching` supports an additional property: `terrain_matching_offset`
  - Customizes the amount a structure piece is lowered into the ground. Offsets range from `-1024` to `1024`
  - `terrain_matching` without an explicit offset defaults to `-1`

## Block Components

### `minecraft:loot`

- Worlds locked to a base game version older than 1.26.70 no longer report false content log warnings about missing loot tables for Vanilla walls and the calcite pillar

## Dedicated Server

- Added the `stun-server` setting to Bedrock Dedicated Server to discover public connection addresses using STUN

## Editor

- Fixed a bug that caused the edited layout to flash out after adding or removing tags.
- Fixed default selected block in Block Picker for the generated selection manifest
- 3D cursor will no longer move when moving the mouse on UI elements
- Fixed a bug that caused the Guide Planes X and Z position fields to reset negative values to 0
- Structure thumbnails are now rendered in both Fancy and Vibrant Visuals graphic modes
- Drawing annotations opaque and transparent mixing is now consistent and drawing order is correct

## Entities

- Added optional `item_swap_animation_duration` field to the player's `minecraft:client_entity` `description` to configure the first-person held item swap animation timing
  - Supports `lower_seconds` and `raise_seconds` (non-negative numbers, defaulting to `0.125` each) to control how long the arm takes to lower and raise when swapping held items

## Entity Components

- Added the `trigger_for_each_entity` property to the subsensors of the `minecraft:entity_sensor` component
  - When `true`, the subsensor's event is triggered for each entity that matches the search instead of once for the whole search
- Added the `target` property to the subsensors of the `minecraft:entity_sensor` component
  - Determines which entity the subsensor's event is sent to, either `self` or `other`
- Added the `shape` property to the subsensors of the `minecraft:entity_sensor` component
  - Supported values are `box`, `sphere`, `cylinder`, and `ellipsoid`
- Replaced the `range` property of the subsensors of the `minecraft:entity_sensor` component with `range_min` and `range_max`
  - Defines the inner and outer bounds of the search area
- Added the `shape` property to the `minecraft:area_attack` component
  - Supported values are `box`, `sphere`, `cylinder`, and `ellipsoid`
  - Defaults to `box`
- Replaced the `damage_range` property of the `minecraft:area_attack` component with `damage_range_min` and `damage_range_max`
  - Defines the inner and outer bounds of the attack area
  - `damage_range_min` defaults to `0.0` and `damage_range_max` defaults to `0.2`
- Added the `minecraft:collision_sensor` component, which runs entity events when another entity's collision box starts or stops touching this entity's collision box
  - `triggers`: A list of at least one entry, checked on the first tick of a contact
    - Every entry whose filters pass reacts to the contact
    - `mode`: How the entry reacts to contacts
      - `each_contact` (default): Runs `on_collision_start` and `on_collision_stop` once per colliding entity
        - `other` in these events is the colliding entity
      - `any_contact`: Runs `on_collision_start` when the first matching contact starts and `on_collision_stop` when the last one ends
        - `other` isn't available in these events
    - `filters`: Optional filters, where `self` is the entity and `other` is the colliding entity
    - `on_collision_start`: Runs on the first tick of a contact
    - `on_collision_stop`: Runs on the tick a contact ends
    - Each entry needs `on_collision_start`, `on_collision_stop` or both, each the name of an entity event to run on the entity

## Entity Event Responses

- Added the `despawn_entities` entity event response, which despawns entities in an area around the entity running the event without them dying or dropping loot
  - `shape` defines the shape of the area as `box`, `sphere`, `cylinder`, or `ellipsoid`, and defaults to `box`
  - `range_min` defines the inner bounds of the area as `[horizontal, vertical]` distances in blocks that entities must not intersect, and defaults to `[0, 0]`
  - `range_max` is required and defines the outer bounds of the area as `[horizontal, vertical]` distances in blocks that entities must intersect
  - `entity_filter` defines the conditions an entity must meet to be despawned, where `self` is the entity running the event and `other` is the entity being checked
  - Players and the entity running the event are never despawned

## Features

- Fixed a bug where vines generated by world generation could float without a supporting block
- Reduced the disk size of newly-saved world block data. Existing save data is unaffected
- Added `zstd` as a `compression-algorithm` for dedicated servers, and a `compression-level` property where higher levels use more CPU to make packets smaller
- Changed the default `compression-algorithm` for dedicated servers to `zstd`, which sends less data than `zlib` and uses less CPU

## Graphical

### Particles

- Particle format version `1.27.0` represents emitter local space with one string: `world`, `emitter_velocity`, `emitter_position`, or `emitter_position_rotation`
- Billboard `direction` in particle format version `1.27.0` is a number for the velocity-derived minimum speed threshold, or a three-expression array for custom direction
- Billboard UV settings in particle format version `1.27.0` require `mapping`, either `[[u, v], [size_x, size_y]]` for static UVs or a flipbook object requiring `base_UV` and `max_frame`; the integer fields `texture_width` and `texture_height` are siblings of `mapping`
- Particle colors in format version `1.27.0` serialize as their authored four-expression RGBA array, three-expression RGB array, or `#`-prefixed ARGB string
- Emitter `timeline` and `travel_distance_events` in particle format `1.27.0` use entries such as `[{"key":"","events":["spawn"]},{"key":"1.5seconds","events":["finish"]}]`; keys must be unique, lexically ordered, and resolve to finite time values, with numeric-equivalent keys selecting the lexically first entry at runtime
- Particle timelines in format `1.27.0` select `{"type":"numeric","entries":[{"key":"1","events":["finish"]}]}` or `{"type":"ordered","entries":[{"time":"-0","events":["spawn"]}]}`; both fire chronologically, while the ordered form preserves stored entry order and finite decimal time strings. Event-list order is retained within each time
- Keyed color gradients in particle format `1.27.0` use `{"stops":[{"time":"0","color":[1,0,0,1]},{"time":"1","color":[0,1,0,1]}]}`, with nonempty, unique, lexically ordered stop keys containing finite numeric prefixes; uniform-color arrays are a separate form
- Color gradients in particle format `1.27.0` require at least one color in both the uniform-color array and `stops` forms; empty gradients from earlier format versions fail binary cooking and should be fixed in source

## Molang

- `query.get_animation_frame` now returns the animation frame for the item in the currently rendered slot instead of always returning the main hand item.
- Added new mob Molang variables for off-hand animations
  - `variable.left_arm_attack_time` is the use-animation progress of the off-hand
  - `variable.item_in_use_hand_slot` is the hand of the item in use, either `'main_hand'` or `'off_hand'`, or an empty string when no item is in use
- Added `context.hand_sign` for attachables, which is `1.0` in the main hand, `-1.0` in the off-hand, and `0.0` in other slots, to help with mirroring hand animations

## Character Creator

- Fixed assert from trying to equip an unowned Character Creator piece by recoloring it

# Experimental Technical Updates

## Actor

- `Entity.startPassengerOfBlock` now throws `ArgumentOutOfBoundsError` when an `offset` component is outside \[-5, 5\] or `rotationLimit` is outside \[0, 360\]

## Block Components

- Added `support_type` to `minecraft:placement_filter` conditions in the Beta block format, behind the Beta APIs and Voxel Shapes experiments
  - Set it to `center`, `edge`, or `full`, or to a list of them. With a list, the neighbor only needs to give one of the listed supports
  - A condition with both `block_filter` and `support_type` passes when the neighbor matches `block_filter` or gives the requested support

## Commands

### Gametest

- Adjusted the `/gametest runthis` and `/gametest runthese` commands from `GameTest` to now take an optional `structureSearchRadius`. If a `structureSearchRadius` is specified, the value is used to search for the nearest GameTest's structure and runs that test. If no value is specified the default search radius is used.
- Adjusted `clearAll` command for `GameTest` to take optional tags. If no tags are specified, all tests will be cleared. If tags are specified, tests with the included tags will be cleared. If the optional withoutTags parameter is used, tests with those tags will not be cleared.
- Any test created using the `create` command in `GameTest` going forward can be cleared using the `clearAll` command in `GameTest`.
- Added the `createSet` command for `GameTest`, which creates structures for a set of `GameTest` instances without running them. Multiple sets with different tags can be created at once, and tests with certain tags can be ignored by using the `withoutTags` parameter.
