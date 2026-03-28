From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Controls whether a lamp is lit or not.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command was originally designed to only work with CfgNonAIVehicles class "StreetLamp" only.
    Since Arma 3 v1.92 this command was extended to work with street lights and some prop lights, like portable construction light.

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   lamp switchLight mode

Parameters:
:   lamp: [Object](Object "Object")
:   mode: [String](String "String") - mode can be: "ON", "OFF" or "AUTO" (*lamp* is on only during nighttime, default)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   (<object> 12345) switchLight "OFF";

Example 2:
:   <nearestObject> [<player>, "Streetlamp"] switchLight "OFF";

Example 3:
:   <cursorObject> switchLight "ON";

### Additional Information

See also:
:   [lightIsOn](lightIsOn "lightIsOn") [BIS_fnc_switchLamp](BIS_fnc_switchLamp "BIS fnc switchLamp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=switchLight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 16, 2013 - 11:14 (UTC)
:   *Before Arma 3 v1.92* use [setHit](setHit "setHit") instead:

    _lamp [=](a___b) <nearestObject> [<player>, "Lamps_base_F"];
    _lamp <setHit> ["light_1_hitpoint", 0.97]; // off
    _lamp <setHit> ["light_1_hitpoint", 0]; // on

    Switch all lights off in the 500 radius of player:

    <private> _lamps [=](a___b) <nearestObjects> [<player>, ["Lamps_base_F", "PowerLines_base_F", "PowerLines_Small_base_F"], 500];
    {
    <for> "_i" <from> 0 <to> (<count> <getAllHitPointsDamage> [_x](Magic_Variables#x) -1) <do>
    {
    [_x](Magic_Variables#x) <setHitIndex> [_i, 0.97];
    };
    } <forEach> _lamps;

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Mar 01, 2023 - 14:12 (UTC)
:   How to disable all lamps using the latest Arma 3 commands, a modern method. Disable all lights that are pre-placed on the map, on the entire map:

    {
    [_x](Magic_Variables#x) switchLight "OFF";
    } <forEach> (1 <allObjects> 0);

    Disable all script-spawned and editor-placed lamps:

    {
    [_x](Magic_Variables#x) switchLight "OFF";
    } <forEach> (8 <allObjects> 0);

    These snippets iterate through all buildings and run switchLight on them. If they're lamps, they'll be turned off.

Retrieved from "<https://community.bistudio.com/wiki?title=switchLight&oldid=364994>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")