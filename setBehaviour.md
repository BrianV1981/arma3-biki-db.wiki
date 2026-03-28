From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets individual unit behaviour **on every unit in a group**.

    ⚠

    This command doesn't set AI [Group](Group "Group") behaviour, see [setCombatBehaviour](setCombatBehaviour "setCombatBehaviour") or [setBehaviourStrong](setBehaviourStrong "setBehaviourStrong") for this.

    ⓘ

    See [AI Behaviour](AI_Behaviour "AI Behaviour") for details of the effect of this command on AI units.

    Comparison of Behaviour commands

    | Command | Applies To |
    | --- | --- |
    | setBehaviour | **Every unit** in the group, but **not the group** itself |
    | [setBehaviourStrong](setBehaviourStrong "setBehaviourStrong") | **Every unit** in the group, and the **group** itself |
    | [setCombatBehaviour](setCombatBehaviour "setCombatBehaviour") | If argument is [Object](Object "Object"), only that **unit**, and if argument is [Group](Group "Group"), the **group** itself (not its units) |

Groups:
:   [Groups](offline_stub "Category:Command Group: Groups")[AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")

### Syntax

Syntax:
:   groupOrUnit setBehaviour behaviour

Parameters:
:   groupOrUnit : [Group](Group "Group") or [Object](Object "Object") - unit or a [group](group "group")
:   behaviour: [String](String "String") - can be one of:

    * "CARELESS"
    * "SAFE"
    * "AWARE"
    * "COMBAT"
    * "STEALTH"

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _group1 setBehaviour "SAFE";

### Additional Information

See also:
:   [setCombatBehaviour](setCombatBehaviour "setCombatBehaviour") [combatBehaviour](combatBehaviour "combatBehaviour") [AIBehaviour](AIBehaviour "AIBehaviour") [behaviour](behaviour "behaviour") [setBehaviourStrong](setBehaviourStrong "setBehaviourStrong") [setWaypointBehaviour](setWaypointBehaviour "setWaypointBehaviour") [combatMode](combatMode "combatMode") [setCombatMode](setCombatMode "setCombatMode") [skill](skill "skill") [setSkill](setSkill "setSkill") [Arma 3: AI Skill](Arma_3__AI_Skill "Arma 3: AI Skill")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setBehaviour&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[SNKMAN](offline_stub "User:SNKMAN") - [c](offline_stub "Special:Contributions/SNKMAN")
:   Posted on Jan 03, 2009 - 15:57 (UTC)
:   Warning! Since Armed Assault v.1.14 the command setBehaviour "COMBAT" does not work correctly any longer.
    Units ( Groups ) which are using this behaviour and then get a move order will not move to the given position.

[MadRussian](offline_stub "User:MadRussian (page does not exist)") - [c](offline_stub "Special:Contributions/MadRussian")
:   Posted on Feb 14, 2010 - 08:19 (UTC)
:   Although setBehaviour can be called on an individual unit, the entire group will be affected.

[MulleDK13](offline_stub "User:MulleDK13") - [c](offline_stub "Special:Contributions/MulleDK13")
:   Posted on Nov 22, 2010 - 19:18 (UTC)
:   If setting a behaviour on an individual unit is required, it can be achieved by creating a temporary group, use joinSilent to make the individual unit belong to that group, then change his behaviour, use joinSilent into the original group, then delete the temporary group.

Retrieved from "<https://community.bistudio.com/wiki?title=setBehaviour&oldid=364537>"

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