From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets an individual unit entity behaviour (main syntax) or a group entity behaviour (alternative syntax). The group in this case is a [Group](Group "Group") entity and not a simple collection of units. To retrieve unit or group behaviour see [combatBehaviour](combatBehaviour "combatBehaviour"). The behaviour is one of:

    * "CARELESS"
    * "SAFE"
    * "AWARE"
    * "COMBAT"
    * "STEALTH"

    ⓘ

    See [AI Behaviour](AI_Behaviour "AI Behaviour") for details of the effect of this command on AI units. Group behaviour usually is "CARELESS" or "SAFE"

    Comparison of Behaviour commands

    | Command | Applies To |
    | --- | --- |
    | [setBehaviour](setBehaviour "setBehaviour") | **Every unit** in the group, but **not the group** itself |
    | [setBehaviourStrong](setBehaviourStrong "setBehaviourStrong") | **Every unit** in the group, and the **group** itself |
    | setCombatBehaviour | If argument is [Object](Object "Object"), only that **unit**, and if argument is [Group](Group "Group"), the **group** itself (not its units) |

Groups:
:   [AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")[Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   unit setCombatBehaviour behaviour

Parameters:
:   unit: [Object](Object "Object") - AI unit
:   behaviour: [String](String "String") - see description

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   group setCombatBehaviour behaviour

Parameters:
:   group: [Group](Group "Group") - AI group
:   behaviour: [String](String "String") - see description

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   unit1 setCombatBehaviour "SAFE";

Example 2:
:   group1 setCombatBehaviour "CARELESS";

### Additional Information

See also:
:   [AIBehaviour](AIBehaviour "AIBehaviour") [combatBehaviour](combatBehaviour "combatBehaviour") [behaviour](behaviour "behaviour") [setBehaviour](setBehaviour "setBehaviour") [setBehaviourStrong](setBehaviourStrong "setBehaviourStrong") [setWaypointBehaviour](setWaypointBehaviour "setWaypointBehaviour") [combatMode](combatMode "combatMode") [setCombatMode](setCombatMode "setCombatMode") [skill](skill "skill") [setSkill](setSkill "setSkill")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setCombatBehaviour&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setCombatBehaviour&oldid=321904>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")