title: Alpha v30.0 to Alpha v36.0 Release Notes
summary: Release notes from NEOTOKYO;REBUILD Alpha v30.0 to Alpha v36.0 Release Notes
author(s): kinoko, sunmachine, rain


# Alpha v30.0 to Alpha v36.0 Release Notes
2026-12-02 kinoko

* [Download v36.0-alpha build](https://github.com/NeotokyoRebuild/neo/releases/tag/v36.0-alpha)
* [Install NT;RE (client)](/guide/install/)
* [GitHub Issues (Bug reports and feature requests)](https://github.com/NeotokyoRebuild/neo/issues)

## Gameplay fixes/changes/additions
* Weapons can now be picked up by pressing the use key
* Weapons are now reloaded at the last reload click instead of them being reloaded only when the animation is fully finished. This diverts from parity.
* Smokes no longer obscure vision in thermal vision more than they do in OGNT
* Experimental: Added "true" ADS mode for the M41, M41S and MilSO. Try it with `cl_neo_ads 1` in the console. It changes the view only, and doesn't affect spread, FOV, nor movement speed. Work in progress.
* Aim punch is now applied on your own client. This removes desyncs and fake blood splatter, but the flinch can arrive slightly late at high ping.
* Fixed an issue where the players legs would not turn towards their aim direction while leaning
* Fixed a few player animation related issues, such as the Tachi and Milso not showing the slide locked back when empty
* Fixed players being teleported or pushed through walls when touching certain physics props.
* Footstep audio now plays consistently between crouching, walking, and aiming. Movement speeds are unchanged.
* Fixed an issue where footsteps would play on the wrong players or be missing entirely.
* Fixed dead players making footstep sounds
* Fixed the issue where sneaking into or out of water would play a splash sound when it should not have
* Firing your weapon no longer cancels aim punch when you are hit
* Toggling vision modes is now smoother at high ping, with no screen flicker
* Fixed players being treated as standing on the ground when they spawn in mid-air or above water. This allowed Recons to super jump before landing.
*  Vision mode sounds, including a new sound when you turn vision off, and the ghost pickup sound now play on their own audio channels, so other sounds do not cut them off
* Added a separate sound channel for vision sounds
* The distance shown to a capture zone is now measured to its edge, not to its center
* Fixed an exploit where pressing reload while sprinting refilled the Tachi or Milso in 0.6 seconds, with no animation, instead of the full 2.1 seconds.
* Fixed players stacking on the same spawn at match start
* Fixed the ghost pickup sound not playing on its own special channel
* Player's momentum is now carried into their ragdoll when dead
* Various fixes and improvements

* Added configurable class limits. These are set to "no limit" by default.
  * `sv_neo_class_limit_recon` - Maximum number of Recon class players per team. (Default: -1)
  * `sv_neo_class_limit_assault` - Maximum number of Assault class players per team. (Default: -1)
  * `sv_neo_class_limit_support` - Maximum number of Support class players per team. (Default: -1)

* Experimental: Added hitbox group penetration. Off by default.
  * `sv_neo_hitboxgroup_pen` hitbox group penetration. Shots that hit an arm or leg can now continue into the head, chest, or stomach behind it. (Default: 0)

* Added new server side commands for restoring XP and score of players and teams: `sv_neo_restore_xp`, `sv_neo_restore_session`, `sv_neo_restore_round_snapshot`
* Removed `sv_neo_score_set_jinrai` and `sv_neo_score_set_nsf`
* Added a debugging cheat cvar `sv_neo_wep_xp_override` for testing XP-gated weapon behavior without grinding XP
* Experimental: Added timing-based jump buffering cvar.
  * `sv_neo_jumpbuffer` (Default: 0) 

## Gamemode fixes/changes/additions
* Added the Attack/Defend gamemode. Team-based gamemode where the attackers win by capturing the ghost or eliminating the defenders whilst defenders win by eliminating the attackers or by timeout. 
* Added cheat commands to pin the Ghost and JGR spawns to a specific spawn point
* Deathmatch related fixes 
* Replaced the `.start` command with `.forcelive`

## Bot fixes/changes/additions
* "Callouts" of a ghosting bot are now shown as red triangle pips in a player's compass
* Bots will now move between cover when attacking
* Bots will now place player pings when engaging with enemies
* Bots will now visibly react to grenades when they are running for cover
* Bots will now move to a vantage point before throwing their grenade
* Bots will now swap for more powerful weapons
* Bots can now loot weapons that they could not select on spawn due to class restrictions
* Bots can now change their path based on the primary weapon they're using
* Bots will now silently walk to ping waypoints if their commander had `+walk` engaged
* Bots will now notify the player when leaving or joining a squad or when changing their squad star
* Bots will no longer ping in non-teamplay modes
* Bots that cannot capture the ghost will now patrol around
* Lone bots will now wait near and search around the ghost for enemies
* Players are now awarded assist points for the damage inflicted before death and bot spectator takeover
* Fixed bots not being able to see the ghoster behind smoke
* Fixed bots choosing empty weapon slots
* Tons of bot related improvements and optimizations

## Map related fixes/changes/additions
* Added map Apparatus to the game
* Added soundscapes for Apparatus

## HUD fixes/changes/additions
* Added a HUD element to display area callouts, should the area have one in its NavMesh
* Added a command to display all nearby place names
* Individual pellet damage is now counted in the damage report
* Assisted suicides are now properly shown in the kill feed
* Fixes to the damage report
* Fixed the ammo panel's empty mag font and round size
* Fixed the death icon logic 
* HUD related improvements

## UI fixes/changes/additions
* Added a native spectator overlay
* Added contextual hints when the player is hovering over most interactable objects
* Fixed the amount of players showing up as X class in the player's team in non-teamplay modes
* Fixed chat messages starting with a quote losing their first and last character 
* Fixed incorrect chat colors
* Software cursor is now disabled by default
* Tweaked contextual hint capitalization 
* Scoreboard related fixes
* NeoUI related changes and improvements
* Spectator overlay related fixes
* MP3 player related fixes

## Mapping related fixes/changes/additions
* Added support for NavMesh based callouts
* Fixed capzones without a team key
* Added toggles for cap zones
* Added support for the `$lightmapwaterfog` water texture parameter. Requires water with this parameter to have a lightmap in order to work properly.
* Fixed default Hammer config
* Removed the 32-bit Hammer config 
* Fixed an FGD related error 

## General fixes/changes/additions
* Added a WIP Steam Audio based HRTF spatializer 
* Reduced dedicated server build time
* Various crashing related fixes
* Various minor fixes and improvements
* Inspected the vent system on Engage
