From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return a list of agents in the current mission.

Groups:
:   [Teams](offline_stub "Category:Command Group: Teams")[Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   agents

Return Value:
:   [Array](Array "Array") of [Team Members](Team_Member "Team Member")

### Examples

Example 1:
:   { <agent> [_x](Magic_Variables#x) <moveTo> <position> <player> } <forEach> agents;

### Additional Information

See also:
:   [teams](teams "teams") [agent](agent "agent") [createAgent](createAgent "createAgent") [isAgent](isAgent "isAgent") [forEachMemberAgent](forEachMemberAgent "forEachMemberAgent") [entities](entities "entities") [allCurators](allCurators "allCurators") [allGroups](allGroups "allGroups") [allDead](allDead "allDead") [playableUnits](playableUnits "playableUnits") [switchableUnits](switchableUnits "switchableUnits") [vehicles](vehicles "vehicles") [allUnitsUAV](allUnitsUAV "allUnitsUAV") [allDeadMen](allDeadMen "allDeadMen")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=agents&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Rocket](offline_stub "User:Rocket") - [c](offline_stub "Special:Contributions/Rocket")
:   Posted on Apr 04, 2012 - 10:48 (UTC)
:   Note that agents returns a reference to the agent itself, not the object. For example:

    { <alive> [_x](Magic_Variables#x) } <count> agents;

    would return an error
    But you can assign the agent a reference using [setVariable](setVariable "setVariable"), and then reference it, for example:

    { <alive> ([_x](Magic_Variables#x) <getVariable> ["agentObject", <objNull>]) } <count> agents;

    would return the number of agents still alive - BUT you would need to define "agentObject" after you create the agent, for example:

    _agent [=](a___b) <createAgent> [_type, _position, [], _radius, "NONE"];_agent <setVariable>["agentObject",_agent,<true>];

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 01, 2013 - 21:55 (UTC)
:   Alternatively, to get object from agent reference use [agent](agent "agent") command.

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on May 26, 2020 - 14:10 (UTC)
:   In debug console, pointing at an agent:

    <cursorObject>; // seems to refer to an agent (ex.: Agent 0xcbce41c0), but it is an object
    <teamMember> <cursorObject>; // returns the same value Agent 0xcbce41c0, but now it is the agent
    <cursorObject> <in> agents; // will return false (even if you can read the value Agent 0xcbce41c0 in the agents array)
    <teamMember> <cursorObject> <in> agents; // returns true. TeamMember allows to refer to the agent under the cursorObject
    <agent> <teamMember> <cursorObject> <isEqualTo> <cursorObject>; // true, same object.

Retrieved from "<https://community.bistudio.com/wiki?title=agents&oldid=340882>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Teams](offline_stub "Category:Command Group: Teams")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")