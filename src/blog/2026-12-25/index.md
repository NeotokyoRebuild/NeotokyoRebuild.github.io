title: Beta v37.0 to v38.0 Release Notes
summary: Release notes for NEOTOKYO;REBUILD Beta v37.0 to Beta 38.0
author(s): kinoko


# Beta v37.0 to Beta v38.0 Release Notes - TF2 SDK update
2026-12-25 kinoko

* [Download v38.0-beta build](https://github.com/NeotokyoRebuild/neo/releases/tag/v38.0-beta)
* [Install NT;RE (client)](/guide/install/)
* [GitHub Issues (Bug reports and feature requests)](https://github.com/NeotokyoRebuild/neo/issues)

## New Source SDK update

On December 16th, Valve released an update to the Source SDK. We have now re-synced our source code to Valve's upstream and now builds for latest stable build. For those using the sourcemod install, just make sure your Source SDK 2013 MP is up to date to the latest stable build, dated 2026-12-16 [build 27428190](https://steamdb.info/patchnotes/27428190/).

## Gameplay fixes/changes/additions

* Air acceleration is now closer to OGNT. (Air acceleration in OGNT has added randomness, whereas NT;RE has a fixed delay, which should feel as close to OGNT whilst eliminating the randomness)
* Added configurable commands related to the air acceleration
  * `sv_neo_deadstrafe_classic` - Reset friction periodically, OGNT style, instead of every frame, to achieve classic air acceleration. (Default: 0)
  * `sv_neo_deadstrafe_extension` - When not using the classic (random) style, this can be used to extend the deadstrafe period by a fixed amount for a more consistent feel. (Default: 0.15)
  * Subject to change: Added a configurable clientside commands for viewkick
    * Viewkick also no longer has effect on where the bullets land
  * `cl_neo_viewkick_strength` - Strength of the viewkick. Can also be changed in the options menu (Default: 0.2)
* SRS bolt timing is now parity with OGNT
* Grenades can now be thrown as soon as the pin pulling animation finishes. This matches closer to parity with OGNT.
* The height of a jump after crouch tapping is now the same as in OGNT
* The ghost is now dropped when its carrier joins spectators
* Fixed the Supa-7 racking animation being skipped when sprinting right after a reload
* Dry fire clicks no longer cut off from the last shot sound
* Pistol slides no longer slide forwards when sprinting

## Gamemode fixes/changes/additions
* Added configurable commands related to the deathcam length and its fade. In respawn based modes (TDM, DM), this also acts as the respawn delay
  * `sv_neo_death_animation_time` - The length of the deathcam, can be set from 0.01 to 60. (Default: 6)
  * `sv_neo_death_blackout_time` - The length of the full blackout at the end of the deathcam, can be set from 0 to 60 (Default: 1.5)
  * `sv_neo_death_fadein_time` - The length of the fade back in after the death cam, can be set from 0 to 10 (Default: 1.5)

## Bot fixes/changes/additions
* Bots no longer roam around nearby spawn points in JGR
* Bots now notice a hidden player (cloaked, or standing in very low light) by adding up cues: stance, light, motion, range and visible blood. A still cloaked player is noticed in about 1.5 s in a lit area and about 6 s in a dark one.
* Bots now glance towards the direction they got shot from
* Bots now prefer fighting a threat that they had recently seen
* Bots no longer retreat towards dead teammates
* Bots now leave the weapon they threw to a player alone, whereas before they could pick it up before a player could 
* Bots no longer throw smokes into an area that is already smoked off
* Bots now recheck the positions of their teammates before detonating a detpack
* Bots that cannot properly climb a ladder are now teleported to the ladder's exit area when there are no threats around. In relation, bots now instantly transition into climbing behavior as soon as they attach to a ladder
* Fixed support bots not taking cover in smoke
* Added the cvar `neo_bot_detpack_avoid` which disables the detpack avoidance for bots

## HUD fixes/changes/additions
* Added an indicator that displays on the player's HUD when they are walking
* Weapon pickup markers are now centered
* Crosshairs can now be enabled properly by setting new crosshair settings should a player had disabled their crosshair with `crosshair 0`
* Fixed the wrong names used for the Jitte-S and the Detpack on the pickup markers

## Mapping related fixes/changes/additions
* Ladders are now built for climbable brushes when using `nav_generate`
* Fixed an array assert which caused the ghost boundary brush to not work properly

## General fixes/changes/additions
* Trimmed the bamboo shoots on Dawn
