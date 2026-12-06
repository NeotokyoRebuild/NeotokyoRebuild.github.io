title: Alpha v30.0 to Alpha v36.0 Release Notes
summary: Release notes from NEOTOKYO;REBUILD Alpha v30.0 to Alpha v36.0 Release Notes
author(s): kinoko, sunmachine, rain


# Alpha v30.0 to Alpha v36.0 Release Notes
2026-12-06 kinoko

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
* Added cheat cvars for testing that pin the Ghost or the Juggernaut (JGR) to a specific spawn point (`sv_neo_ghost_spawn_force`, `sv_neo_jgr_spawn_force`), or place the Ghost at any position (`sv_neo_ghost_spawn_pos`)
* Fixed the following Deathmatch issues:
  * Opponents who share a team are no longer treated as teammates
  * Assists no longer count as team damage
  * Rounds now start when everyone picks the same team
  * Bots now treat opponents on the same team as enemies 
* Replaced the `.start` chat command with `.forcelive`, which forces the match live regardless of ready-ups

## Bot fixes/changes/additions
* When a bot carrying the ghost calls out enemies to its teammates, those enemies now show as red triangle pips on your compass
* Bots will now move between cover when attacking
* Bots will now place player pings when engaging with enemies
* Bots will now visibly react to grenades when they are running for cover
* Bots will now move to a vantage point before throwing their grenade
* Bots can now pick up weapons they prefer from the ground when they could not choose them at spawn, because of their rank or class restrictions
* Bots now choose routes that suit their weapon: shotgun bots avoid open areas with many lines of sight, and scoped or semi-auto rifle bots favor them
* Bots will now walk silently when following their commander or a ping, if the commander is walking (`+walk`)
* Bots will now message their commander when they leave a squad, join another player's squad, or change squad (Alpha, Bravo and so on)
* Bots will no longer ping in non-teamplay modes
* Bots that cannot pick up the ghost, for example when it ends up in an awkward area, will now patrol instead of repeatedly retrying
* Lone bots will now wait near and search around the ghost for enemies, and may plant a detpack there as an ambush
* Damage you dealt before you died now counts toward your assists, including when you then take over a bot as a spectator
* Fixed bots not being able to see the ghost carrier through smoke, even though players can see the glowing beacon
* Fixed bots choosing empty weapon slots
* Bots now notice cloaked players more easily when they are aiming at them
* Bots now fire suppressively at the last known position of a threat hidden by smoke or cloak
* Bots now aim grenades at the point where they will detonate
* Bots now avoid walking into the blast radius of an enemy detpack they can see
* Bots now back away from enemies that get too close
* Taking over a bot no longer overwrites your own class and loadout choice

## Map related fixes/changes/additions
* Added the map Apparatus (`ntre_apparatus_dm`), a Deathmatch map set out at sea, with soundscapes

## HUD fixes/changes/additions
* Added a HUD element to display area callouts, should the area have one in its NavMesh
* Added a key to show the names of all nearby areas. Hold it down, or use `+showPlaceNames`. It is listed as "Show Nearby Place Names" in the keybind settings
* Each shotgun pellet that hits is now counted as a hit in the damage report
* You now get the assist when a player you damaged dies to the world, for example from a fall, and assists are now shown in the kill feed
* The damage you dealt to and took from your killer now shows as columns in the scoreboard when you are dead, and the killer box is smaller
* The "players killed" damage report now resets every round, and the damage report now also works in Deathmatch
* Fixed the ammo and vitals panels drawing at the wrong size at higher resolutions such as 4K, and the rounds drawing larger when the magazine is empty
* Fixed the grenade and detpack icon not showing on the death HUD

## UI fixes/changes/additions
* Added a built-in spectator overlay with player cards, for demos and live games. Off by default: `cl_neo_hud_spectator_overlay_enabled 1`. Team names and logos can be set from the main menu settings.
* Added contextual hints when the player is hovering over most interactable objects
* The class menu no longer shows how many players are on each class in non-teamplay modes
* Fixed chat messages starting with a quote losing their first and last character 
* Fixed chat showing a player's name in the wrong team color, which could happen for players you had not seen yet
* The software mouse cursor is now off by default, which fixes it being misaligned on Linux at non-native resolutions. You can turn it back on in the video settings.
* Tweaked contextual hint capitalization 
* Added a new scoreboard with a tie counter, ready-up indicators, and a right-click menu to mute players, copy their crosshair, open their profile and manage friends. Muted players now have a red background.
* Fixed the MP3 player hanging and stopping the game from closing, and not working with audio that has more than two channels

## Mapping related fixes/changes/additions
* Mappers can now name areas in the navigation mesh, and the game shows them as place names (see the HUD section)
* Capture zones with no team set now count as attacker-owned, as in the original game
* Added `Enable` and `Disable` inputs, and a `Start Disabled` option, for capture zones
* Water can now receive shadows. Added support for the `$lightmapwaterfog` water texture parameter. Requires water with this parameter to have a lightmap in order to work properly (check it with `mat_luxels 1`)
* Fixed the default Hammer editor config to use the correct launcher name, and removed the 32-bit Hammer config
* Fixed a syntax error in the FDG
* Mappers can now set custom contextual hint text on buttons, or disable the hint per button

## General fixes/changes/additions
* Reduced dedicated server build time
* Fixed the game crashing when the team, class or loadout menu was opened from the main menu
* Fixed a server crash on `mp_restartgame` when a bot had a class change pending
* Fixed a server crash when the ghost carrier left the server on a map with a ghost boundary
* Linux and Windows now start through a standalone launcher, and Linux installs with wrongly cased engine files are repaired at launch
* Inspected the vent system on Engage
