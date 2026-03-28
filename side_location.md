From Bohemia Interactive Community

(Redirected from [side location](index "side location"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the side of a unit, vehicle, object or location.

    * side of a renegade soldier is [sideEnemy](sideEnemy "sideEnemy")
    * side of an empty vehicle is [civilian](civilian "civilian")
    * side of a crewed vehicle is, if present, commander's > gunner's > driver's or > cargo's side, in this order
    * side of a captive or dead unit is [civilian](civilian "civilian"). Use side <group> _unit to get the underlying side (see [Example 2](#Example_2))
    * you can use [playerSide](playerSide "playerSide") to know the real player's side

    ⓘ

    Converting a side to string will **not** always return the side command text: e.g <str> <resistance>; // returns "GUER".  
    See [Side](Side "Side") page to see the return value of all side commands.

Groups:
:   [Sides](offline_stub "Category:Command Group: Sides")

### Syntax

Syntax:
:   side target

Parameters:
:   target: [Object](Object "Object"), [Group](Group "Group") or [Location](Location "Location")

Return Value:
:   [Side](Side "Side")

### Examples

Example 1:
:   <if> (side <player> [==](a____b) <west>) <then> { <hint> "Player is on the West side" };

Example 2:
:   _sideAlsoWorkingForDead [=](a___b) side <group> _deadUnit;

Example 3:
:   _sideLocation [=](a___b) side myLocation;

Example 4:
:   <if> (side <player> [!=](a____b) <playerSide>) <then> { <hint> "player is renegade or dead"; };

Example 5:
:   Check the side of the vehicle:

    _vehicleSide [=](a___b) side <group> _vehicle; // sideUnknown (CIV for Arma 3) if empty or dead crew, otherwise the appropriate side

### Additional Information

See also:
:   [CfgVehicles Config Side Value](CfgVehicles_Config_Reference#side "CfgVehicles Config Reference") [Side](Side "Side") [playerSide](playerSide "playerSide") [west](west "west") [east](east "east") [resistance](resistance "resistance") [civilian](civilian "civilian") [sideLogic](sideLogic "sideLogic") [sideFriendly](sideFriendly "sideFriendly") [sideEnemy](sideEnemy "sideEnemy") [sideUnknown](sideUnknown "sideUnknown") [sideEmpty](sideEmpty "sideEmpty") [sideAmbientLife](sideAmbientLife "sideAmbientLife") [Side Relations](Side_Relations "Side Relations") [BIS_fnc_sideID](BIS_fnc_sideID "BIS fnc sideID") [BIS_fnc_objectSide](BIS_fnc_objectSide "BIS fnc objectSide")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=side&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Mar 23, 2007 - 04:51 (UTC)
:   In **Arma**, the following objects are on side [civilian](civilian "civilian"): dead bodies and vehicles, empty vehicles, all mission editor placed objects (that do not have an inherit side), all objects with interactive components such as ladders and doors, man made structures such as buildings (including classless wrp placed objects), docks, high tension powerlines, see-saws, large rubbish bins, fountains. Basically if an object uses a non-simple damage or physics simulation it is likely to be on the civilian side.  
    **NOTE:** If you need to know the side of a dead body, you can use [faction](faction "faction") command as a workaround -- [Killzone_Kid](offline_stub "User:Killzone Kid")

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Feb 12, 2007 - 06:28 (UTC)
:   In **Operation Flashpoint v1.96**, the side return value for a vehicle is based on the side of its commander, then gunner, then driver, then cargo. It will retain its side value until it is either empty, or a unit of another side takes over in a equal or higher role, irrespective of the side of other units still on board. This can be used to simulate friendly fire, as a vehicle can be made to appear to be an enemy even though all units on board are actually friendly.

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Mar 19, 2010 - 16:48 (UTC)
:   As Ceeeb says above, in **Arma 2**, side for a vehicle often depends on who the command or driver is, for example, A KA52, piloted by a USMC guy will have side WEST. For an accurate result of what 'where the vehicle was made', use [faction](faction "faction"). This ignores the pilot/commander, so in my example here, this KA52 will always return faction "RU". Note that faction returns different values to side though.

[RKurtzDmitriyev](offline_stub "User:RKurtzDmitriyev") - [c](offline_stub "Special:Contributions/RKurtzDmitriyev")
:   Posted on Feb 04, 2011 - 18:11 (UTC)
:   Side values for ambient life (animals) are bizarre. side _unit returns "CIV", but [playerSide](playerSide "playerSide") returns "AMBIENT LIFE" when the player is an animal. In that case, <playerSide> [==](a____b) side <player>; returns false!
    Fortunately, you can easily check if a unit is an animal with _unit <isKindOf> "ANIMAL";

Retrieved from "<https://community.bistudio.com/wiki?title=side&oldid=341641>"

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
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")