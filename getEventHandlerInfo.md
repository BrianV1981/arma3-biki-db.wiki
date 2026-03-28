From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Queries given event handler's information.

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   oper getEventHandlerInfo [type, id]

Parameters:
:   oper: [Object](Object "Object"), [Group](Group "Group"), [Control](Control "Control") or [Display](Display "Display") - subject to which event handler is assigned
:   type: [String](String "String") - event handler name
:   id: [Number](Number "Number") - event handler id returned by [addEventHandler](addEventHandler "addEventHandler"), [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler"), [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler"), or [addMPEventHandler](addMPEventHandler "addMPEventHandler") - **not** any other EH system (e.g [add3DENEventHandler](add3DENEventHandler "add3DENEventHandler") or [addUserActionEventHandler](addUserActionEventHandler "addUserActionEventHandler"))

Return Value:
:   [Array](Array "Array") with [exists, isLast, total] or empty array []

    * exists: [Boolean](Boolean "Boolean") - event handler exists
    * isLast: [Boolean](Boolean "Boolean") - will be executed last (relevant if last event handler modifies default engine behaviour)
    * total: [Number](Number "Number") - total number of event handlers added to the same event

### Alternative Syntax

Syntax:
:   getEventHandlerInfo [type, id]

Parameters:
:   type: [String](String "String") - event handler name
:   id: [Number](Number "Number") - event handler id returned by [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") or [addMusicEventHandler](addMusicEventHandler "addMusicEventHandler") **only**

Return Value:
:   [Array](Array "Array") with [exists, isLast, total] or empty array []

    * exists: [Boolean](Boolean "Boolean") - event handler exists
    * isLast: [Boolean](Boolean "Boolean") - will be executed last (relevant if last event handler modifies default engine behaviour)
    * total: [Number](Number "Number") - total number of event handlers added to the same event

### Examples

Example 1:
:   <private> _info [=](a___b) <player> getEventHandlerInfo ["MPKilled", 1]; // object EH

Example 2:
:   <private> _info [=](a___b) getEventHandlerInfo ["EachFrame", 0]; // mission EH

Example 3:
:   <private> _info [=](a___b) _bullet getEventHandlerInfo ["Deflected", 0]; // projectile EH

Example 4:
:   <private> _info [=](a___b) _group getEventHandlerInfo ["EnemyDetected", 1]; // group EH

Example 5:
:   <private> _info [=](a___b) _control getEventHandlerInfo ["ButtonClick", 1]; // control (UI) EH

### Additional Information

See also:
:   [addEventHandler](addEventHandler "addEventHandler") [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler") [addMPEventHandler](addMPEventHandler "addMPEventHandler") [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") [addMusicEventHandler](addMusicEventHandler "addMusicEventHandler")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getEventHandlerInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getEventHandlerInfo&oldid=377682>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")