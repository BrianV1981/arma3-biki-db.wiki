From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds event handler attached to the current mission and returns event handler handle. For the list of available mission event handlers see: [Arma 3: Mission Event Handlers](Arma_3__Mission_Event_Handlers "Arma 3: Mission Event Handlers")

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   addMissionEventHandler [event, expression, arguments]

Parameters:
:   event: [String](String "String") - event name
:   expression: [Code](Code "Code") or [String](String "String") - expression that will be executed in [missionNamespace](missionNamespace "missionNamespace") when event handler fires.

    * If the event handler has some data to return upon activation they are stored in the _this variable
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64") the event handler's handle is stored in _thisEventHandler variable and is available during event handler code execution
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") it is possible to pass additional arguments to the EH code via optional param. The *args* are stored in _thisArgs variable

    ⚠

    Only arguments of simple types get proper serialization. [Objects](Object "Object"), [Groups](Group "Group") etc will not serialize and appear as NULLs on game load.

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") the event's name is available from _thisEvent variable

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
:   arguments: [Array](Array "Array") of [Anything](Anything "Anything") - (Optional, default []) additional arguments to be passed to the EH code. Available during code execution via _thisArgs variable.

Return Value:
:   [Number](Number "Number") - the index of the currently added mission event handler is returned

### Examples

Example 1:
:   _id [=](a___b) addMissionEventHandler ["PlayerDisconnected", { <systemChat> <str> [_this](Magic_Variables#this) }];

Example 2:
:   _id [=](a___b) addMissionEventHandler ["EachFrame", { <systemChat> <str> [[_thisArgs](Magic_Variables#thisArgs), <time>] }, [<time>]];

### Additional Information

See also:
:   [removeMissionEventHandler](removeMissionEventHandler "removeMissionEventHandler") [removeAllMissionEventHandlers](removeAllMissionEventHandlers "removeAllMissionEventHandlers") [getEventHandlerInfo](getEventHandlerInfo "getEventHandlerInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addMissionEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addMissionEventHandler&oldid=377813>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")