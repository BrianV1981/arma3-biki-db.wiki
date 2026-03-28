From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55") [1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds a multiplayer event handler (EH) to the given object and returns EH handle. See  [Event Handlers](offline_stub "Category:Event Handlers").

    ⚠

    A Multiplayer Event Handler is **not** saved in a save file and therefore will not be restored on load - use it accordingly.

Multiplayer:
:   Multiplayer EHs are added globally to every client and the server will fire on itself and every client upon event.
    The only exception is the **MPRespawn** EH that one only fires where the respawned unit is local. Make sure to check the EHs' locality in  [Event Handlers](offline_stub "Category:Event Handlers") pages.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   object addMPEventHandler [type, expression]

Parameters:
:   object: [Object](Object "Object") - object to monitor
:   type: [String](String "String") - event handler name
:   expression: [String](String "String") or [Code](Code "Code") - expression to execute.  
    If EH has some data to return upon event (e.g. the "MPKilled" EH will return an array with 2 elements: the killed unit, and the killer), it is passed in _this variable.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v.1.64 the EH handle is also stored in _thisEventHandler variable and is available during EH code execution.

    * Event Handler parameters are accessible via [_this](Magic_Variables#this)
    * The Event Handler type is available as [_thisEvent](Magic_Variables#thisEvent)
    * The Event Handler index is available as [_thisEventHandler](Magic_Variables#thisEventHandler)

Return Value:
:   [Number](Number "Number") - event handler index

### Examples

Example 1:
:   _index [=](a___b) <player> addMPEventHandler ["MPKilled", { [_this](Magic_Variables#this) <execVM> "playerKilled.sqf"; }];

### Additional Information

See also:
:   [EventHandlers List](offline_stub "Category:Event Handlers") [removeMPEventHandler](removeMPEventHandler "removeMPEventHandler") [removeAllMPEventHandlers](removeAllMPEventHandlers "removeAllMPEventHandlers") [getEventHandlerInfo](getEventHandlerInfo "getEventHandlerInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addMPEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addMPEventHandler&oldid=369855>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")