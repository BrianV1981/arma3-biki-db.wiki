From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets AI  [group](Group "Group") combat mode (engagement rules). For individual unit's combat mode see [setUnitCombatMode](setUnitCombatMode "setUnitCombatMode"). Mode may be one of the following:

    * "BLUE" : Never fire, keep formation
    * "GREEN" : Hold fire, keep formation
    * "WHITE" : Hold fire, engage at will/loose formation
    * "YELLOW" : Fire at will, keep formation
    * "RED" : Fire at will, engage at will/loose formation

    See [Combat Modes](Combat_Modes "Combat Modes") for more information on combat modes.

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")[AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")

### Syntax

Syntax:
:   group setCombatMode mode

Parameters:
:   group: [Group](Group "Group") or [Object](Object "Object") - if the argument is unit [Object](Object "Object"), unit's current group is used.
:   mode: [String](String "String") - see description

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _group1 setCombatMode "BLUE";

### Additional Information

See also:
:   [Combat Modes](Combat_Modes "Combat Modes") [Use in Waypoints](Mission_Editor__Waypoints#Combat_Mode "Mission Editor: Waypoints") [combatMode](combatMode "combatMode") [behaviour](behaviour "behaviour") [setBehaviour](setBehaviour "setBehaviour") [skill](skill "skill") [setSkill](setSkill "setSkill") [Arma 3: AI Skill](Arma_3__AI_Skill "Arma 3: AI Skill") [setUnitCombatMode](setUnitCombatMode "setUnitCombatMode") [unitCombatMode](unitCombatMode "unitCombatMode") [setCombatBehaviour](setCombatBehaviour "setCombatBehaviour") [combatBehaviour](combatBehaviour "combatBehaviour")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCombatMode&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Jan 01, 2020 - 07:35 (UTC)
:   * Combat mode can only be changed via scripting/waypoints - not by player radio commands for an AI group.

      

    * "Engage at will" means AI can form subgroups and break off to engage known or assigned enemies. These AI will then act largely on their own.
    * As player one can use the "engage at will" radio command to achieve the same/similar behavior. However this will not change the unit's combat mode. Yet one can override the "keep/loose formation" status of combat mode with radio commands.

      

    * "Never fire" means AI will actually never fire. Whereas under "Hold fire", AI will shoot back if getting fired upon, hostiles get too close, or they get a target explicitly assigned by the (sub)group leader.
    * As player, one can override the fire status with radio commands ("Hold fire", "Open fire", "Fire"). However this will not change the unit's combat mode.
    * "Never fire"/combat mode blue cannot be overridden by group leader target assignment. One needs to command "Open fire" or switch to a different combat mode (with "Hold fire") to be able to do so.

      

    * Applying combat mode blue, clears the attack target commands from AI subgroups. Might be useful in combination with [doFollow](doFollow "doFollow")/[commandFollow](commandFollow "commandFollow"). Note: It will not affect [assignedTargets](assignedTarget "assignedTarget").

Retrieved from "<https://community.bistudio.com/wiki?title=setCombatMode&oldid=364240>"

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
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Command Group: AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")