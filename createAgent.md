From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates an agent of the given type. An agent does not have a group or leader or the standard soldier [FSM](FSM "FSM") associated with it - for instance, an enemy soldier spawned as an agent has limited AI and will do nothing when fired upon - which can be useful to limit the amount of AI processing being done in a mission with very large numbers of "AI". Animals are also commonly created as agents.

    ⓘ

    * Players assigned to an agent using [selectPlayer](selectPlayer "selectPlayer") will be able to control the agent, operate weapons and other actions, but will not be able to access their inventory using the gear screen.
    * To create objects of type "Logic", use [createUnit](createUnit "createUnit").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   createAgent [type, position, markers, placement, special]

Parameters:
:   type: [String](String "String") - class from [CfgVehicles](CfgVehicles "CfgVehicles")
:   position: [Object](Object "Object") or [PositionAGL](Position#PositionAGL "Position") or [Position2D](Position#Introduction "Position") - desired placement position
:   markers: [Array](Array "Array") - if the markers array contains any markers, the position is randomly picked from array of given markers plus desired placement position. If any of the markers were given z coordinate with setMarkerPos, the vehicle will also be created at given z coordinate.
:   placement: [Number](Number "Number") - placement radius, the unit is randomly place in a circle with this radius
:   special: [String](String "String") - one of:

    * "NONE" - will look for a suitable empty position near given position (subject to other placement params) before creating the agent
    * "CAN_COLLIDE" - creates the agent at given position (subject to other placement params), without checking if others objects can cross its 3D model

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   <private> _agent [=](a___b) createAgent ["B_Soldier_F", <getPosATL> <player>, [], 0, "NONE"];

Example 2:
:   <private> _agent [=](a___b) createAgent ["Snake_random_F", <ASLToAGL> <getPosASL> <player>, [], 0, "CAN_COLLIDE"]; // Creates a snake at player's feet

### Additional Information

See also:
:   [agent](agent "agent") [agents](agents "agents") [isAgent](isAgent "isAgent") [forEachMemberAgent](forEachMemberAgent "forEachMemberAgent") [execFSM](execFSM "execFSM") [BIS_fnc_execFSM](BIS_fnc_execFSM "BIS fnc execFSM")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createAgent&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 29, 2014 - 20:03 (UTC)
:   In Arma 3, default FSM is calling [BIS_fnc_animalBehaviour](BIS_fnc_animalBehaviour "BIS fnc animalBehaviour") script upon agent creation, which takes on some animal behavioural logic. The problem here is that it is almost impossible to make animal do what is told. Until now. Since Arma 3 v1.32 you can set *BIS_fnc_animalBehaviour_disable* variable on the agent at the moment of agent creation, to override the function.

    tr [=](a___b) <createTrigger> ["EmptyDetector", <player> <modelToWorld> [0, 10, 0]];
    tr <setTriggerArea> [5, 5, 0, <true>];
    tr <setTriggerActivation> ["CIV", "PRESENT", <true>];
    rabbits [=](a___b) [];
    <private> "_r";
    <for> "_i" <from> 1 <to> 10 <do> {
    _r [=](a___b) createAgent ["Rabbit_F", <position> tr, [], 0, "NONE"];
    _r <setVariable> ["BIS_fnc_animalBehaviour_disable", <true>];
    rabbits <pushBack> _r;
    };
    tr <setTriggerStatements> [
    "if (rabbits isEqualTo thisList) exitWith {
    _r = thisList select floor random count thisList;
    _r moveTo (_r modelToWorld [2.5 - random 5, 2.5 - random 5, 0]);
    };
    _esc = rabbits - thisList;
    doStop _esc;
    {_x moveTo position thisTrigger} forEach _esc;
    systemChat str [time, _esc];
    false",
    "",
    ""
    ];

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Apr 18, 2015 - 07:17 (UTC)
:   Agents seem to use the same collision model that the player uses, unlike normal AI. Normal AI don't collide with objects, but agents are physically stopped by obstacles the same way players are. This also probably means agents cost more resources than normal AI.

Retrieved from "<https://community.bistudio.com/wiki?title=createAgent&oldid=377389>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")