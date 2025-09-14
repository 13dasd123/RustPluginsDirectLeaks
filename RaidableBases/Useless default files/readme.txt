These are default files created by the plugin, and serve no purpose other than to compare against your own files to see what's changed.

Everyone else should read the update notes each and every update for detailed information on those changes.

3.0.3:
Fixed elevator issues
Fixed compatibility with IQDronePatrol
Fixed mounts being ejected across the map
Fixed all known issues with siege options
Fixed high wall soft side being rotated outwards
Fixed racks to only accept weapons or weapon mods
Fixed npc not waking up when Unwakeable is set false
Fixed fridge and clearing of fridge inventory when enabled
Fixed certain actions being blocked for players when above or below an event they are not participating at
Fixed issue where new events could spawn on the top of a base still in the process of despawning
Fixed flat terrain check that was causing some bases to spawn in bad terrain
Fixed containers and turrets not being destroyed when clipping into terrain
Fixed jetpack eject causing player to lose partial control of their character
Fixed refunds not working with custom plugin payments when a player despawns their own purchased event
Fixed difficulties removed with rb.difficulty showing messages that it was not removed correctly on plugin reload
Revoked ability for raidablebases.allow permission to exceed Max Manual Events limit (rcon and server admins bypass this)
Added raidablebases.bypassmaxmanualeventlimit permission to bypass Max Manual Events limit (intended for admin/staff/mod. use at your own risk for players)
Added `Divide Weapon Rack Loot When Enabled` (true) to distribute equally between boxes and racks (20 weapons spawn 10 in boxes and 10 on racks)
Added check for train tunnels to avoid issues where players erroneously enter an event above it
Added null check in OnPlayerSleepEnded
Added `Npcs -> Use Random Names` (true)
Added `Npcs -> Use Capitalized Names` (false)
Added command: rb.config inventories false (disables pasting of all container's inventory within your copypaste files) - Don't forget about: rb.config stability true
Retroactively added Spawn Database File options to profiles for Buyable, Maintained and Scheduled

3.0.2:
Fixed damage to ladders
Fixed npcs walking through high walls
Fixed siege scale options not applying on non-primitive servers
Fixed issue where turrets could ignore a player and not target or shoot
Fixed turret sight range being limited to 30
Fixed turret interference applying on turrets deployed by players within the event
Fixed colors not displaying when set in the mode language messages
Fixed arena walls being demolishable by players that deploy a TC outside of the event
Fixed arena walls not spawning enough stacks
Fixed `Despawn Dropped Loot Bags From Npc When Base Despawns`
Fixed issue where queue could become stuck which required reload or /rb queue_clear
Fixed issue where new ridablehorse2 in the copypaste file would be ejected on spawn
Fixed issue where identical profile and difficulty name would cause a conflict
Fixed issue where a space in a difficulty name could not be purchased
Fixed weapons skins in auto turrets not being random since 3.0.1
Fixed ParseHexComponent exception when invalid hex codes exist in your config file
Fixed /buyraid throwing errors with ParseHexComponent due to translation issue (RU)
Fixed `Block Damage Outside Of The Dome To Npcs Inside` blocking damage when NPC leaves the dome
Fixed custom spawn points not loading when disabled by zone manager only option
Added `rb.toggle scheduled_reload` which will toggle off new events and auto-reload the plugin after all events have despawned
Added `Use Primitive Loot From The Current Era" (false)
Added `Move Weapons Onto Weapon Racks` (true)
Added support for npcs to use many new weapons
Added `Allow Siege Raiding Only` (false) - EXPERIMENTAL!
Added `Enabled (Forced Height Level)` (false)
Forcefully reset `Force All Bases To Spawn At Height Level` back to -1 and disabled it
Improved npc ai to be more aggressive
Improved npc chase distance
Improved placement of loot bags dropped from containers when destroyed by players
Restored `Max Amount Allowed To Automatically Spawn Per Difficulty` functionality so it does not revert back to 0 when all are set to -1
Blocked copypaste files with testridablehorse to prevent CopyPaste errors (either remove testridablehorse or use the new prefab)
Deprioritized buyable events in queue as the time difference is negligible
Auto-decrease sight range of turrets after a random period of 15 to 30 seconds once doubled
Auto-decrease doubled sight range when player target dies
Many performance improvements with CanEntityTakeDamage hook