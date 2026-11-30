title: Alpha v28.5 to Alpha v29.1 Release Notes
summary: Release notes from NEOTOKYO;REBUILD Alpha v28.5 to Alpha v29.1
author(s): kinoko


# Alpha v28.5 to Alpha v29.1 Release Notes
2026-11-30 kinoko

* [Download v29.1-alpha build](https://github.com/NeotokyoRebuild/neo/releases/tag/v29.1-alpha)
* [Install NT;RE (client)](/guide/install/)
* [GitHub Issues (Bug reports and feature requests)](https://github.com/NeotokyoRebuild/neo/issues)

## Gameplay fixes/changes/additions
* Fixed shotguns not shooting the proper amount of pellets
* Fixed cloaked players being less visible whilst inside smoke
* Improved blood splatter consistency
* Various audio fixes related to players and water
* Fixed the player spawn distribution bias
* Fixed player suicides not giving assist points
* Fixed bullets rendering new tracers when penetrating a surface 
* Added toggle options for crouching and sprinting
 
## Gamemode fixes/changes/additions
* Added gamemode specific score / round limits
* Team score can no longer go past the limit in JGR
* Various fixes for the Deathmatch gamemode

## Bot fixes/changes/additions
* Improved the JGR capture reliability
* Bots now use the alt-fire grenade launcher when piloting the JGR
* Bots now drop their primary weapon when pressing use on them
* Bots can no longer be taken over after a round has ended 
* Bots can no longer be taken over in non-teamplay game types
* Various bot related improvements

## Map related fixes/changes/additions
* Added Yard and JGR variant of Sentinel to the official map list
* Added soundscapes for Yard
 
## HUD fixes/changes/additions
* Fixed the friendly fire warning crosshair being shown whilst hipfiring when the player has the hipfire crosshair disabled 
* Fixed the squad list breaking when a player was using a name consisting of whitespace characters
* Changing the `cl_neo_squad_hud_avatar_size` value now updates star texture sizes immediately
* Fixed corner textures overlapping
 
## UI fixes/changes/additions
* Slightly adjusted the UI for spectators
* Various MP3 player related fixes and tweaks

## Mapping related fixes/changes/additions
* Added basic I/O for mappers on objective spawn points
* Fixed `env_sun` being hidden when under the centre of view

## General fixes/changes/additions
* Fixed a `neo_npc_targetsystem` related crash 
* Fixed the camera position not updating correctly when a player is leaned in STV demos
* Added free roaming to demos when a demo is paused
* Fixed missing script sound entries for VPK build 
* Removed the ground glide when noclipping
* Various changes for a smoother demo watching experience
* Fixed `spec_next` and `spec_prev` not skipping dead players in demos
* Fixed listen servers not being able to start demo recordings
* Fixed SRCDS failing to read client cvar defaults 
* Changed the lightbulb in the server room on Rise

