From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the target assigned to an unit or the vehicle's [effectiveCommander](effectiveCommander "effectiveCommander"). The target can be assigned by the group/vehicle/formation leader (as player via [quick command menu](Arma_3__Field_Manual_-_Commanding#Target_Assignment "Arma 3: Field Manual - Commanding") or ["target" complex command menu](Operation_Flashpoint__Commander_Guide#TARGET_.282.29 "Operation Flashpoint: Commander Guide")).  
    To unassign the target use [doWatch](doWatch "doWatch") [objNull](objNull "objNull") or [commandWatch](commandWatch "commandWatch") [objNull](objNull "objNull") or as player and group leader order "no target" in the ["target" complex command menu](Operation_Flashpoint__Commander_Guide#TARGET_.282.29 "Operation Flashpoint: Commander Guide").

    ⓘ

    * This command does not return the target a unit is actually engaging ("attack unit"). For this information, see [getAttackTarget](getAttackTarget "getAttackTarget").
    * If a player is inside a vehicle as the [effectiveCommander](effectiveCommander "effectiveCommander"), the vehicle's crew assignedTarget will always be [objNull](objNull "objNull").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   assignedTarget vehicleName

Parameters:
:   vehicleName: [Object](Object "Object")

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   _target [=](a___b) assignedTarget _T72;

### Additional Information

See also:
:   [getAttackTarget](getAttackTarget "getAttackTarget") [commandTarget](commandTarget "commandTarget") [doTarget](doTarget "doTarget") [commandWatch](commandWatch "commandWatch") [doWatch](doWatch "doWatch") [effectiveCommander](effectiveCommander "effectiveCommander") [setEffectiveCommander](setEffectiveCommander "setEffectiveCommander")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=assignedTarget&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=assignedTarget&oldid=364219>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")