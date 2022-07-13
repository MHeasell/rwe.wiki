This page describes the current status of feature support within the engine.

See also [[Roadmap]] for an overview of what is being worked on.
The [Projects](https://github.com/MHeasell/rwe/projects) section also contains more details the current development tasks.

## Legend

| Symbol | Meaning |
| ------ | ------- |
| :heavy_check_mark: | Supported |
| :wrench: | Partially Supported |
| :x: | Not Supported |
| :man_shrugging: | Irrelevant |

## Pre/Post Game Menus

- :wrench: GUI file support
- :heavy_check_mark: main menu
- :heavy_check_mark: single player menu
- :heavy_check_mark: skirmish menu
- :wrench: map selection dialog
  - working but some known issues
- :wrench: loading screen
  - sort of implemented internally but never actually appears,
    as RWE loads everything on the main thread which freezes rendering
- :x: campaign menu
- :man_shrugging: options menu
  - handled by RWE launcher
- :man_shrugging: multi player menu
  - handled by RWE launcher
- :x: post-game results screen

## In-Game Graphics

### Terrain

- :heavy_check_mark: map terrain rendering
- :heavy_check_mark: performance optimizations

### Units
- :heavy_check_mark: unit model rendering
- :heavy_check_mark: team colors
- :x: animated textures
- :heavy_check_mark: unit shadows
- :wrench: unit shading
  - flat shading only (when enabled), no Gouraud shading
- :x: performance optimizations
  - rendering units is **very slow** and will be unacceptably slow for large games

### Features
- :heavy_check_mark: sprite-based features
- :heavy_check_mark: model-based features
- :x: animated features
- :x: performance optimizations
  - rendering features is **very slow** and will be unacceptably slow for maps with lots of features

### Weapons
- :heavy_check_mark: lasers
- :heavy_check_mark: sprite-based projectiles
- :wrench: model-based projectiles
  - known issues with orientation of some projectiles
- :wrench: lightning
  - placeholder effect similar to laser
- :x: mindgun

### Effects
- :heavy_check_mark: weapon impact explosion
- :heavy_check_mark: unit death explosion
- :heavy_check_mark: weapon smoke
- :wrench: nanolathe effect
  - placeholder effect (green line), no particle system yet
- :x: wind influence on smoke
- :x: "white flash" effect
- :x: `explode` calls from script
  - bitmap explosions, shatter, flying debris, etc.
- :x: `emit-sfx` calls from script
  - smoke, wakes, thrusters, etc.
- :x: screen shake

### In-World UI
- :heavy_check_mark: health bars
- :wrench: waypoint indicators
  - ✔️ cursor graphics (thanks Skirmisher!)
  - :heavy_check_mark: building rectangles
  - 🔧 waypoint lines (just crude green lines for now)

### "Chrome" UI
- :wrench: minimap
  - :heavy_check_mark: show units
  - :x: show projectiles
- :heavy_check_mark: "top bar" resource indicators
- :heavy_check_mark: build menu
- :wrench: orders menu
  - buttons don't enable or disable depending on the unit
- :wrench: "bottom bar"
  - :wrench: hovered / selected unit status
    - :heavy_check_mark: team color badge
    - :heavy_check_mark: unit name + health bar
    - :heavy_check_mark: energy and metal production and consumption
    - :x: current orders
  - :x: hovered unit info for build menu
  - :x: hovered feature info
- :x: score tab (hold space)
- :x: in-game options menus (press tab)

## Misc. UI
- :heavy_check_mark: left-click interface mode
- :heavy_check_mark: right-click interface mode
- :heavy_check_mark: animated cursors
- :x: unit group assignment and recall [#125](https://github.com/MHeasell/rwe/issues/125)

## Sound

- :heavy_check_mark: unit selection sound
- :heavy_check_mark: unit ack sound
- :heavy_check_mark: weapon firing sound
- :heavy_check_mark: weapon impact sound
- :heavy_check_mark: limit volume when multiple sounds are playing
- :x: positional-based sound attenuation
- :x: music

## Chat and Notifications

- :x: player chat
- :x: unit ACKs
- :x: unit under attack notification
- :x: commander under attack notification

## Networking

- :heavy_check_mark: ability to play a network game
- :heavy_check_mark: mechanism to keep players roughly in sync
- :x: handling of dropped players
  - currently game just freezes with no way to continue

Note: network architecture currently p2p based.
This has not worked well for network performance / lag
and we would like to scrap this and replace with a client/server model.

## Game Management

- :wrench: victory conditions
  - "commander dies: game ends" is the hard-coded condition
  - no "victory" or "defeat" text display
- :x: pausing [#153](https://github.com/MHeasell/rwe/issues/153)
- :x: respect game settings

## Debug Features

- :heavy_check_mark: spawn units
- :heavy_check_mark: cob script static variable inspection
- :heavy_check_mark: overlays
  - pathfinding
  - collision
- :x: control other player

## Simulation

### Unit Attributes

See [[Unit Tag Support]]

- :heavy_check_mark: tanks
- :heavy_check_mark: kbots
- :x: ships
- :x: subs
- :x: aircraft
- :x: hovercraft
- :x: veterancy bonus

### Unit Control

- :wrench: orders
  - :wrench: move order
    - :heavy_check_mark: single unit move order
    - :wrench: multi-unit move order
      - units currently all ordered to go to same spot
  - :heavy_check_mark: 
  - :heavy_check_mark: attack unit order
  - :heavy_check_mark: attack ground order
  - :heavy_check_mark: build order
  - :heavy_check_mark: build assist order
  - :heavy_check_mark: guard order
    - unit stay close to guarded units and assist building
      but will not repair or fire back at attackers
  - :x: repair order
  - :x: reclaim order
  - :x: capture order
  - :x: resurrect order
  - :x: patrol order
  - :x: command-fire (d-gun) order
  - :x: self-destruct order [#132](https://github.com/MHeasell/rwe/issues/132)
- :heavy_check_mark: factory build queue
- :wrench: standing fire orders
  - :heavy_check_mark: hold fire
  - :heavy_check_mark: fire at will
  - :x: return fire
- :x: standing move orders
  - units effectively always hold position
- :x: cloaking
- :x: transport loading / unloading
- :x: air repair pad repair
- :wrench: tracking (camera centers on and tracks a unit as it moves with 'T' or 'Ctrl-C')
  - Ctrl-C and general tracking with groups implemented [#114](https://github.com/MHeasell/rwe/pull/114)
  - tracking of projectiles (long range cannon, nukes) not implemented
- :x: selection shortcuts (double-click unit(?), Ctrl-A, Ctrl-Z, Ctrl-C...) [Ctrl-Hotkey implementation Issue list](https://github.com/MHeasell/rwe/projects/3)

### Features

See also [[Feature Tag Support]]

- :heavy_check_mark: movement blocking features
- :heavy_check_mark: non-blocking features
- :x: destructible features
- :x: burning features
- :x: reclaiming features

### Economy

- :heavy_check_mark: energy and metal production
- :heavy_check_mark: metal extraction
- :heavy_check_mark: building consumes resources
- :x: resource "refund" / in-progress building decay
- :x: weapons consuming resources to fire
- :x: storage buildings increase capacity
- :x: reclaiming
- :x: wind
- :x: tidal

### Scripting

See also [[COB Scripting Support]]

- :heavy_check_mark: basic COB script support

### Pathfinding

- :heavy_check_mark: async unit pathfinder
- :wrench: movement class restrictions
  - :heavy_check_mark: footprint size
  - :heavy_check_mark: max slope
  - :heavy_check_mark: min water depth
  - :heavy_check_mark: max water depth
  - :x: bad slope
- :wrench: correct basic handling of multiple unit pathing
  - moving units currently considered obstacles

### Opponent AI

- :x: basic AI
- :x: utilize build weights and limits

### Fog of War

- :x: basic fog of war
- :x: unmapped terrain
- :x: radar
- :x: radar jamming
- :x: sonar
- :x: sonar jamming

### Misc. Gameplay

- :x: unit corpses
- :wrench: teams
  - some support internally for fixed teams

### Weapons

See also [[Weapon Tag Support]]

- :heavy_check_mark: unguided line-of-sight weapons
- :heavy_check_mark: ballistic weapons
- :wrench: splash damage
  - no edge effectiveness support yet
- :x: guided weapons
- :x: two-phase weapons
- :x: interceptable weapons / interceptor weapons
- :x: kamikaze weapons (crawling bombs)

### Environmental Effects

- :x: meteor showers
- :x: gravity
- :x: wind influence

## Multiplayer

- :heavy_check_mark: public internet multiplayer rooms
  - via RWE launcher
- :x: direct connect multiplayer
- :x: LAN play
- :wrench: mod management
  - extremely early prototype incorporated in RWE launcher

## Misc. Features

- :x: game recording and replay