This mod is aimed to provide the most convenient way to teleport across your points of interest. All interaction happens only with graphical interface, no chat commands anymore. Menu can be opened with "P" key press.

_This is for both server and client._

Features
-----

Mod will provide to you:

* ability to create **camps** - private world points for your individual usage.

* ability to create **locations** - public world points, which will be synchronized with every player on server. By default locations can only be created by operators.

* ability to teleport to any player on the server. Players will have special privacy profiles: _free_ (any player can teleport to you at any moment), _request_ (players will need to send special request to you and you will need to accept it to allow teleportation) and _disabled_ (no one will be able to teleport to you or send request) which will define teleportation behavior.

* ability to set **favorite camp** and teleport to it with key press ("H" by default).

Also camps and locations can have special names, descriptions and preview images. 

Mod features can be configured with "config.json" file located in ".../config/oxygen/teleportation/" directory (will be created after first game start).

Navigation
-----
[Mod Configuration](https://github.com/AustereTony-MCMods/Oxygen-Teleportation/wiki/Mod-Configuration)

Technical Information
-----

All mod data saved in "<game folder>/oxygen/" folder, data unique for every world and player. For each created world in its folder will be created "worldid.txt" file with world identifier, used by Oxygen to link world data and world itself.