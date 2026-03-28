From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Moves a unit into a vehicle cargo position (immediately and without animation).

    ⓘ

    See [AI Group Vehicle Management](AI_Group_Vehicle_Management "AI Group Vehicle Management") for more information.

    ⚠

    If the unit is already in a vehicle, nothing will happen. You should use [moveOut](moveOut "moveOut") to move the unit out of his vehicle before trying to move him into a new (or same) vehicle.

Multiplayer:
:   ⓘ

    The command should execute where the **unit** (not **vehicle**) is local.

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   unit moveInCargo vehicle

Parameters:
:   unit: [Object](Object "Object")
:   vehicle: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   unit moveInCargo [vehicle, cargoIndex, canReassign]

Parameters:
:   unit: [Object](Object "Object")
:   vehicle: [Object](Object "Object")
:   cargoIndex: [Number](Number "Number")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   canReassign: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) try to move *unit* into the first free *vehicle* cargo seat if *cargoIndex* is already occupied

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldierOne moveInCargo _jeepOne;

Example 2:
:   _soldierOne moveInCargo [_jeepOne, 1];

### Additional Information

See also:
:   [moveInAny](moveInAny "moveInAny") [moveInCommander](moveInCommander "moveInCommander") [moveInDriver](moveInDriver "moveInDriver") [moveInGunner](moveInGunner "moveInGunner") [moveInTurret](moveInTurret "moveInTurret") [assignAsCargo](assignAsCargo "assignAsCargo") [assignAsCommander](assignAsCommander "assignAsCommander") [assignAsDriver](assignAsDriver "assignAsDriver") [assignAsGunner](assignAsGunner "assignAsGunner") [getCargoIndex](getCargoIndex "getCargoIndex")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=moveInCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 04, 2006 - 14:42 (UTC)
:   *Notes from before the conversion*  
    If you place a soldier in a vehicle with the moveInCargo command, he wont "know" he's in the vehicle, and thus he won't disembark properly when the vehicle reaches a Transport Unload waypoint.
    Therefore you have to use the [assignAsCargo](assignAsCargo "assignAsCargo") command, in order for the AI to catch on. Something like this:

    _soldier moveInCargo helo1; _soldier <assignAsCargo> helo1;

[Ceeeb](offline_stub "User:Ceeeb") - [c](offline_stub "Special:Contributions/Ceeeb")
:   Posted on Feb 02, 2007 - 07:00 (UTC)
:   In **OFP v1.96**, the moveIn commands will not trigger an associated getIn [event](Operation_Flashpoint__EventHandlers_List "Operation Flashpoint: EventHandlers List"). To ensure the getIn event is fired, use the "getIn Cargo" [action](Operation_Flashpoint__Actions_List "Operation Flashpoint: Actions List") command.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Mar 18, 2014 - 19:08 (UTC)
:   In Arma 3 when using the alternative syntax of moveInCargo, it is necessary to call [assignAsCargoIndex](assignAsCargoIndex "assignAsCargoIndex") because it is not called automatically.

    unit1 moveInCargo [heli, 3];
    unit1 <assignAsCargoIndex> [heli, 3];

    Alternatively avoid this broken syntax all together and use:

    unit1 <assignAsCargoIndex> [heli, 3];
    unit1 moveInCargo heli;

Retrieved from "<https://community.bistudio.com/wiki?title=moveInCargo&oldid=351994>"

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
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")