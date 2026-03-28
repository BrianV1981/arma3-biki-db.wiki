From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Moves the soldier into the vehicle's turret. (Immediately, without animation).

    ⓘ

    See [AI Group Vehicle Management](AI_Group_Vehicle_Management "AI Group Vehicle Management") for more information.

    ⚠

    If the unit is already in a vehicle, nothing will happen. You should use [moveOut](moveOut "moveOut") to move the unit out of his vehicle before trying to move him into a new (or same) vehicle.

Groups:
:   [Turrets](offline_stub "Category:Command Group: Turrets")

### Syntax

Syntax:
:   unitName moveInTurret [vehicle, turretPath]

Parameters:
:   unitName: [Object](Object "Object")
:   vehicle: [Object](Object "Object")
:   turretPath: [Turret Path](Turret_Path "Turret Path")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldierOne moveInTurret [_tank, [0, 0]];

### Additional Information

See also:
:   [allTurrets](allTurrets "allTurrets") [fullCrew](fullCrew "fullCrew") [assignAsTurret](assignAsTurret "assignAsTurret") [moveInAny](moveInAny "moveInAny") [moveInCargo](moveInCargo "moveInCargo") [moveInCommander](moveInCommander "moveInCommander") [moveInDriver](moveInDriver "moveInDriver") [moveInGunner](moveInGunner "moveInGunner") [assignAsCargo](assignAsCargo "assignAsCargo") [assignAsCommander](assignAsCommander "assignAsCommander") [assignAsDriver](assignAsDriver "assignAsDriver") [assignAsGunner](assignAsGunner "assignAsGunner") [GetInTurret](ArmA__Actions#GetInTurret "ArmA: Actions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=moveInTurret&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Mar 06, 2008 - 20:31 (UTC)
:   To find out which turrets are available on a vehicle (**edit:** before [allTurrets](allTurrets "allTurrets")), and what the syntax is, you can use [this little script](http://kronzky.info/turrets/index.htm).

[hcpookie](offline_stub "User:Hcpookie") - [c](offline_stub "Special:Contributions/hcpookie")
:   Posted on Feb 13, 2014 - 01:56 (UTC)
:   Examples for nested turrets:
    MainTurret =

    _soldierOne moveInTurret [_tank, [0]];

    CommanderTurret =

    _soldierOne moveInTurret [_tank, [0, 0]];

    ... where:
    MainTurret is the standard BIS MainTurret... e.g:

    ```
    class Turrets 
    {
    	class MainTurret {};
    };
    ```

    CommanderTurret is the standard BIS CommanderTurret located on the MainTurret... e.g:

    ```
    class Turrets 
    {
    	class MainTurret
    	{
    		class Turrets 
    		{
    			class CommanderTurret {};
    		};
    	};
    };
    ```

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 19, 2014 - 00:07 (UTC)
:   Here is a small function to find available *turret paths* for a given vehicle. It will only search 2 levels deep, hence called *commonTurrets*:

    KK_fnc_commonTurrets [=](a___b) {
    <private> ["_arr","_trts"];
    _arr [=](a___b) [];
    _trts [=](a___b) <configFile> [/](a___b) "CfgVehicles" [/](a___b) <typeOf> [_this](Magic_Variables#this) [/](a___b) "Turrets";
    <for> "_i" <from> 0 <to> <count> _trts <-> 1 <do> {
    _arr <set> [<count> _arr, [_i]];
    <for> "_j" <from> 0 <to> <count> (
    _trts [/](a___b) <configName> (_trts <select> _i) [/](a___b) "Turrets"
    ) <-> 1 <do> {
    _arr <set> [<count> _arr, [_i, _j]];
    };
    };
    _arr
    };

    Example call:

    <hint> <str> (<vehicle> <player> <call> KK_fnc_commonTurrets); // [[0],[0,0]]

    See also [allTurrets](allTurrets "allTurrets")

Retrieved from "<https://community.bistudio.com/wiki?title=moveInTurret&oldid=377492>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Turrets](offline_stub "Category:Command Group: Turrets")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")