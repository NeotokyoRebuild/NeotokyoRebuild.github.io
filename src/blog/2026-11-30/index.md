title: Alpha v28.5 to Alpha v29.1 Release Notes
summary: Release notes from NEOTOKYO;REBUILD Alpha v28.5 to Alpha v29.1
author(s): kinoko


# Alpha v28.5 to Alpha v29.1 Release Notes
2026-11-30 kinoko

* [Download v29.1-alpha build](https://github.com/NeotokyoRebuild/neo/releases/tag/v29.1-alpha)
* [Install NT;RE (client)](/guide/install/)
* [GitHub Issues (Bug reports and feature requests)](https://github.com/NeotokyoRebuild/neo/issues)

## Gameplay fixes/changes/additions
* Fixed shotguns not firing the correct number of pellets
* Fixed rendering issues with cloaked players, including being less visible whilst inside smoke and when viewed through thermal vision
* Improved blood splatter consistency
* Various audio fixes related to players and water
* Fixed the player spawn distribution bias
* Fixed bullets rendering new tracers when penetrating a surface 
* Added toggle binds for crouching and sprinting
 
## Gamemode fixes/changes/additions
* Added gamemode-specific score/round limits
* Team score can no longer go past the limit in JGR
* Various fixes for the Deathmatch gamemode

## Bot fixes/changes/additions
* Bots can no longer be taken over after a round has ended or in non-teamplay game types
* Improved bot JGR capture reliability
* Bots now use the alt-fire grenade launcher when piloting the JGR
* Bot commanding and waypoint following are now enabled by default (`sv_neo_bot_cmdr_enable 1`)
* When bot commanding is disabled, pressing use on a bot now makes it drop its primary weapon
* Various bot-related improvements

## Map related fixes/changes/additions
* Added Yard and JGR variant of Sentinel to the official map list
* Added soundscapes for Yard
 
## HUD fixes/changes/additions
* Added separate crosshair settings for pistols/shotguns and for hipfire
* Fixed the friendly fire warning crosshair being shown whilst hipfiring when the player has the hipfire crosshair disabled 
* Fixed the squad list breaking when a player was using a name consisting of whitespace characters
* Fixed rounded HUD corner textures overlapping
 
## UI fixes/changes/additions
* Added automatic server monitoring and joining for free player slots
* Various MP3 player fixes and tweaks

## Mapping related fixes/changes/additions
* Added basic I/O for mappers on objective spawn points
* Added compile presets for the 64-bit Hammer editor

## General fixes/changes/additions
* Improved Linux compatibility with older x86-64 processors
* Fixed a crash related to `neo_npc_targetsystem`
* Fixed the camera position not updating correctly when a player is leaned in STV demos
* Added free roaming to demos when a demo is paused
* Fixed missing script sound entries for VPK build
* Removed the ground glide when noclipping
* Fixed listen servers not being able to start automatic demo recordings
* Fixed SRCDS failing to read client cvar defaults 
* Changed the lightbulb in the server room on Rise
