From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the number of given empty positions in the vehicle.

    ⓘ

    To return the actual units in the vehicle use [fullCrew](fullCrew "fullCrew"). However if only the number is desired, use emptyPositions because it is faster.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   vehicle emptyPositions position

Parameters:
:   vehicle: [Object](Object "Object")
:   position: [String](String "String") - can be one of:

    * "Commander"
    * "Driver"
    * "Gunner"
    * "Cargo" - all cargo positions, FFV or not
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") "" - all empty positions
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") "CargoNoFFV" - non-FFV cargo
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") "CargoFFV" - FFV cargo
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") "Turret" - empty turrets (no FFV turrets, they are included in "CargoFFV")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _freeCargoAndFFVPositions [=](a___b) <vehicle> <player> emptyPositions "Cargo";

Example 2:
:   _freeCargoOnlyPositions [=](a___b) <vehicle> <player> emptyPositions "CargoNoFFV";

### Additional Information

See also:
:   [moveInDriver](moveInDriver "moveInDriver") [moveInTurret](moveInTurret "moveInTurret") [moveInCommander](moveInCommander "moveInCommander") [moveInGunner](moveInGunner "moveInGunner") [moveInCargo](moveInCargo "moveInCargo") [getCargoIndex](getCargoIndex "getCargoIndex")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=emptyPositions&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Mar 20, 2022 - 00:08 (UTC)
:   **emptyPositions** combines both turret and cargo in its output. If you must know the true count of either, you will have to use [fullCrew](fullCrew "fullCrew") (tested on several vehicles)
      
    I have not found a way to test for copilot in helicopters

Retrieved from "<https://community.bistudio.com/wiki?title=emptyPositions&oldid=337586>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")