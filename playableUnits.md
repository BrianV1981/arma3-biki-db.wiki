From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns a list of playable units in a multiplayer game (occupied by both AI or players), created on the following sides [east](east "east")/[opfor](opfor "opfor"), [west](west "west")/[blufor](blufor "blufor"), [resistance](resistance "resistance")/[independent](independent "independent") and [civilian](civilian "civilian") only.
    Does not contain units of [sideLogic](sideLogic "sideLogic").

    ⓘ

    This command returns an empty array in Singleplayer; use [switchableUnits](switchableUnits "switchableUnits") instead.

    ⚠

    This command does not include dead players awaiting for respawn.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   playableUnits

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   { [_x](Magic_Variables#x) <groupChat> "I'm a playable unit."; } <forEach> playableUnits;

Example 2:
:   _playableInGroup [=](a___b) <units> <group> <player> <arrayIntersect> playableUnits;

Example 3:
:   _nonPlayableInGroup [=](a___b) <units> <group> <player> <-> playableUnits;

### Additional Information

See also:
:   [playableSlotsNumber](playableSlotsNumber "playableSlotsNumber") [allPlayers](allPlayers "allPlayers") [allCurators](allCurators "allCurators") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [switchableUnits](switchableUnits "switchableUnits") [vehicles](vehicles "vehicles") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allDeadMen](allDeadMen "allDeadMen") [isPlayer](isPlayer "isPlayer") [playersNumber](playersNumber "playersNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playableUnits&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Dec 23, 2014 - 23:13 (UTC)
:   To get a list of all player-controlled units:

    _allPlayers [=](a___b) [];
    {
    <if> (<isPlayer> [_x](Magic_Variables#x)) <then>
    {
    _allPlayers <pushBack> [_x](Magic_Variables#x);
    };
    } <forEach> playableUnits;

[FR Starfox64](offline_stub "User:FR Starfox64 (page does not exist)") - [c](offline_stub "Special:Contributions/FR Starfox64")
:   Posted on Aug 16, 2015 - 10:05 (UTC)
:   playableUnits will not return dead players, use [allPlayers](allPlayers "allPlayers") instead.

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Feb 14, 2017 - 22:05 (UTC)
:   Using the Editor (multiplayer attributes) for unchecking "enable AI", or disabling AI(s) in lobby, will make playableUnits as a public variable, updated by each JIP on disabled slot.
    So, if all slots are disabled AI, playableUnits is same as allPlayers  
    Furthermore, in this case, non-played slot (playable and disabled AI) units simply don't exist!  
    i.e. If you name 8 playable units: u1..u8, then 2 players in game: u3 & u6  
    playableUnits will return [u3,u6], and true for isNil "u1", isNil "u2"... until another player takes the slot.

Retrieved from "<https://community.bistudio.com/wiki?title=playableUnits&oldid=376985>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")