Mod behavior configurated via "config.json" file. It will be created after first game start in ".../config/oxygen/teleportation" folder.

The structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Teleportation/blob/info/wiki/images/config_structure.png)

### Settings

** Main **

Main setting section.

1. "image_width"

Preview image width in pixels. Preview images used by _camps_ and _locations_.

2. "image_height"

Preview image height in pixels. Preview images used by _camps_ and _locations_.

3. "process_teleportation_on_move"

If set to "false" player must not move to teleport. After using "move" button in menu or using keybinding to teleport to favorite camp there are 1 second delay before teleportation. With this setting set to "false" teleportation will be cancelled if player move.

4. "enable_cross_dim_teleportation"

If set to "false" teleportation to points or players in different dimension is unavailable.

5. "enable_favorite_camp"

If set to "true" favorite camps and "Move to favorite Camp" keybinding usage will be available.

6. "default_jump_profile"

Defines default privacy profile for players to teleport via "Players" section. All players will have this profile on world join by default: 0 - "free" - any player can teleport to you at any moment; 1 - "request" - player will need to send request to you, 2 - "disabled" - no one can teleport or send request to you (players with such profile will be displayed in player list only for _operators_). 

7. "jump_request_expire_seconds"

Teleportation request expire time in seconds. Requests can be send to players with "request" privacy profiles.

** Camps **

1. "enable_camps"

If "true" camps section will be available in menu. Camps points usage and creation also verified by this on server side.

2. "max_amount"

Maximum amount of camp point player can create.

3. "teleport_delay_seconds"

Delay (in seconds) before teleportation after "move" button press or favorite camp keybinding press.

4. "cooldown_seconds"

Teleportation cooldown (in seconds) for camps. Untill cooldown expires teleportation to another camp will be impossible.

** Locations **

1. "enable_locations"

If "true" locations section will be available in menu. Locations points usage and creation also verified by this on server side.

2. "max_amount"

Maximum amount of location point server can have.

3. "teleport_delay_seconds"

Delay (in seconds) before teleportation after "move" button press.

4. "cooldown_seconds"

Teleportation cooldown (in seconds) for locations. Untill cooldown expires teleportation to another location will be impossible.

** Players **

1. "enable_players"

If "true" players section will be available in menu.

2. "teleport_delay_seconds"

Delay (in seconds) before teleportation after "move" button press or teleportation request acceptance (delay will be applied to "visitor" to delay teleportation).

3. "cooldown_seconds"

Teleportation cooldown (in seconds) for players. Untill cooldown expires teleportation to another player will be impossible.
