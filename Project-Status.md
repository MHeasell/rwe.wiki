## UI

## In-Game Graphics

### Terrain

- :heavy_check_mark: map terrain rendering
- :heavy_check_mark: performance optimizations

### Units
- :heavy_check_mark: unit model rendering
- :heavy_check_mark: unit shadows
- :wrench: unit shading
  - flat shading only (when enabled), no Gouraud shading
- :x: performance optimizations
  - rendering units is **very slow** and will be unacceptably slow for large games

### Features
- :heavy_check_mark: sprite-based features
- :x: model-based features
- :x: animated features
- :x: performance optimizations
  - rendering features is **very slow** and will be unacceptably slow for maps with lots of features

### Effects
- :heavy_check_mark: weapon impact explosion
- :heavy_check_mark: weapon smoke
- :wrench: nanolathe effect
  - placeholder effect (green line), no particle system yet
- :x: wind influence on smoke
- :x: "white flash" effect
- :x: `explode` calls from script
  - bitmap explosions, shatter, flying debris, etc.
- :x: `emit-sfx` calls from script
  - smoke, wakes, thrusters, etc.

### In-World UI
- :heavy_check_mark: health bars
- :wrench: waypoint indicators
  - just crude green lines for now, no cursor graphics or animation

### "Chrome" UI
- :heavy_check_mark: minimap
- :heavy_check_mark: "top bar" resource indicators
- :heavy_check_mark: build menu
- :wrench: orders menu
  - buttons don't enable or disable depending on the unit
- :wrench: "bottom bar"
  - :wrench: hovered / selected unit status
    - :heavy_check_mark: health bar
    - :heavy_check_mark: energy and metal production and consumption
    - :x: current orders
  - :x: hovered unit info for build menu
  - :x: hovered feature info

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
- :x: pause game
- :x: handling of dropped players
  - currently game just freezes with no way to continue

## Simulation

### Unit Behaviour

### Economy

### Scripting

### Pathfinding

### Opponent AI

### Fog of War

### Weapons


