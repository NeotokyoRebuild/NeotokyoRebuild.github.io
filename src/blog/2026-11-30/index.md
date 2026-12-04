title: Alpha v28.5 to Alpha v29.1 Release Notes
summary: Release notes from NEOTOKYO;REBUILD Alpha v28.5 to Alpha v29.1
author(s): kinoko


# Alpha v28.5 to Alpha v29.1 Release Notes
2026-12-04 kinoko

* [Download v29.1-alpha build](https://github.com/NeotokyoRebuild/neo/releases/tag/v29.1-alpha)
* [Install NT;RE (client)](/guide/install/)
* [GitHub Issues (Bug reports and feature requests)](https://github.com/NeotokyoRebuild/neo/issues)

## Gameplay fixes/changes/additions
* Fixed the Supa-7 firing 7 pellets per shot instead of 8
* Fixed rendering issues with cloaked players, including being less visible whilst inside smoke and when viewed through thermal vision
* Bullets that pass through a surface now keep at least a quarter of their damage, as in the original game, so blood splatter only appears for hits that do meaningful damage
* Players now make the correct footstep sounds in water, and water splash and ripple effects now appear when players enter water
* Fixed some spawn points being picked more often than others. Spawns are now shuffled evenly each round
* Fixed bullets drawing an extra tracer from the gun each time they passed through a surface
* Added toggle binds for crouching and sprinting (`toggle_duck` and `toggle_sprint`), found in the keybind settings as "Duck (toggle)" and "Sprint (toggle)"
 
## Gamemode fixes/changes/additions
* Added gamemode-specific round and score limits. `sv_neo_<gamemode>_score_limit` and `sv_neo_<gamemode>_round_limit`, for `tdm`, `ctg`, `vip`, `dm` and `jgr` 
  * The old `neo_score_limit` and `neo_round_limit` now only apply to Capture the Ghost
* Team score can no longer go past the limit in JGR when the Juggernaut gets the winning kill
* Fixed several Deathmatch issues: 
  * Spawn points were not picked correctly
  * Players could try to spawn after the round had ended, and end up frozen
  * Old squad info was still shown and the map preview camera started at a deathmatch spawn

## Bot fixes/changes/additions
* Bots can no longer be taken over after a round has ended or in non-teamplay game types
* Bots now capture the Juggernaut (JGR) objective more reliably, for example when a teammate is blocking the way or is already capturing it
* Juggernaut (JGR) bots now fire the alt-fire grenade launcher, and retreat when their gun overheats
* Bot commanding is now on by default: press use on a bot to have it follow you (`sv_neo_bot_cmdr_enable 1`)
* When bot commanding is disabled, pressing use on a bot now makes it drop its primary weapon
* Various bot-related improvements, including bots messaging their commander about what they are doing, pausing fire after hurting a teammate, and climbing ladders more reliably

## Map related fixes/changes/additions
* Added the Juggernaut (JGR) map Yard (`ntre_yard_jgr`), and a JGR version of Sentinel (`ntre_sentinel_jgr`) to the official map list
* Added soundscapes for Yard
 
## HUD fixes/changes/additions
* Added separate crosshair settings for pistols, shotguns and grenades. The hipfire crosshair option is now part of the crosshair settings, replacing the `cl_neo_crosshair_hip_fire` cvar
* Fixed the friendly fire warning crosshair being shown whilst hipfiring when the player has the hipfire crosshair disabled 
* Fixed the squad list breaking when a player was using a name consisting of whitespace characters
* Fixed rounded HUD corner textures overlapping
 
## UI fixes/changes/additions
* Added automatic server monitoring and joining for free player slots
* Various MP3 player fixes and tweaks

## Mapping related fixes/changes/additions
* Reworked the Juggernaut spawn pattern, removing its spawn bias, and added basic I/O for mappers on objective spawn points (enabling and disabling is not fully respected yet)
* Added compile presets for the 64-bit Hammer editor
* Fixed the crack overlay on broken `func_breakable_surf` windows appearing in the wrong place on rotated windows
* Rain now passes through grates
* Screen fades are no longer drawn when building cubemaps, which left them black on most maps

## General fixes/changes/additions
* Improved Linux compatibility with older x86-64 processors
* Fixed the camera position not updating correctly when a player leans in SourceTV demos. This is the only change in v28.5
* Added free roaming to demos when a demo is paused
* Fixed several sounds, including the missing ghost ping and vision mode toggle sounds
* Removed the ground glide when noclipping
* Fixed automatic demo recording (`sv_neo_server_autorecord`) not starting when hosting a second listen server after disconnecting from the first
* Fixed dedicated servers printing "GetConVarDefault failed to find var" errors for `cl_updaterate` and `cl_interp_ratio` whenever a player connected
* Changed the lightbulb in the server room on Rise
