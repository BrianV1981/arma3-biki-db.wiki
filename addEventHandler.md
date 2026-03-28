From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds an Event Handler to the given object.

    * As many Event Handlers of any type can be added - existing Event Handlers do not get overwritten
    * Use [removeEventHandler](removeEventHandler "removeEventHandler") to remove an Event Handler

    Read [Event Handlers](offline_stub "Category:Event Handlers") for more information and a list of all available Event Handlers.

Multiplayer:
:   Some event handlers are persistent (i.e they stay attached to the unit, even after it dies and respawns).

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   target addEventHandler [type, code]

Parameters:
:   target: [Object](Object "Object") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [Group](Group "Group")
:   type: [String](String "String") - see [Event Handlers](offline_stub "Category:Event Handlers") for the full list of available options
:   code: [Code](Code "Code") or [String](String "String") - code that should be executed when the Event Handler fires; executed in [missionNamespace](missionNamespace "missionNamespace") by default. Several [Magic Variables](Magic_Variables "Magic Variables") are available:

    * Event Handler parameters are accessible via [_this](Magic_Variables#this)
    * The Event Handler type is available as [_thisEvent](Magic_Variables#thisEvent)
    * The Event Handler index is available as [_thisEventHandler](Magic_Variables#thisEventHandler)

Return Value:
:   [Number](Number "Number") - the index of the added Event Handler. Indices start at 0 for each unit and increment with each added Event Handler.

### Examples

Example 1:
:   [this](Magic_Variables#this_2) addEventHandler ["Killed", {
    <params> ["_unit", "_killer"];
    <systemChat> <format> ["%1 has been killed by %2.", _unit, _killer];
    }];

Example 2:
:   _index [=](a___b) <player> addEventHandler ["Killed", { [_this](Magic_Variables#this) <exec> "playerKilled.sqs" }]

### Additional Information

See also:
:   [removeEventHandler](removeEventHandler "removeEventHandler") [removeAllEventHandlers](removeAllEventHandlers "removeAllEventHandlers") [Event Handlers](offline_stub "Category:Event Handlers") [addMPEventHandler](addMPEventHandler "addMPEventHandler") [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler") [getEventHandlerInfo](getEventHandlerInfo "getEventHandlerInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 07, 2015 - 21:06 (UTC)
:   When using overridable EH, such as "InventoryOpened" and similar, where returning [true](true "true") allows to override default action, [exitWith](exitWith "exitWith") cannot be used to return value. So:

    <if> (whatever) <exitWith> {<true>}; <false>;

    Forget about it, will not work. Instead use:

    <if> (whatever) <then> {<true>} <else> {<false>};

    100% satisfaction guaranteed!

Retrieved from "<https://community.bistudio.com/wiki?title=addEventHandler&oldid=363476>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")