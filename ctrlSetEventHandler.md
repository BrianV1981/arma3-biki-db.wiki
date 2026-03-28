From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   🕖

    This information is **obsolete** as of Arma 2 v1.00. Reason: Use [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") instead as it can stack event handlers.

    Sets given event handler of given control: any previously added event handler is removed.

    ⓘ

    * See [User Interface Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers") for the full list of handler names
    * See also [DIK KeyCodes](DIK_KeyCodes "DIK KeyCodes") for a list of key code constants relevant to key-related events like [KeyDown](User_Interface_Event_Handlers#onKeyDown "User Interface Event Handlers") and [KeyUp](User_Interface_Event_Handlers#onKeyUp "User Interface Event Handlers")

    ⚠

    When using the event names listed [here](User_Interface_Event_Handlers "User Interface Event Handlers") with the [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler"), ctrlSetEventHandler, [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler") or [displaySetEventHandler](displaySetEventHandler "displaySetEventHandler") commands, the prefix "on" in the event name must be removed (e.g. '**ButtonDown'** instead of '**onButtonDown'**).

Groups:
:   [GUI Control - Event Handlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   controlName ctrlSetEventHandler [handlerName, function]

Parameters:
:   controlName: [Control](Control "Control")
:   handlerName: [String](String "String")
:   function: [String](String "String") - should return a [Boolean](Boolean "Boolean") indicating that the event has handled this event fully or not and whether the engine should execute its default code or not afterwards

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _control ctrlSetEventHandler ["KeyDown", ""];

Example 2:
:   (_display <displayCtrl> 108) ctrlSetEventHandler ["LBSelChanged","['ListChange',_this] call FireEvents"];

### Additional Information

See also:
:   [displaySetEventHandler](displaySetEventHandler "displaySetEventHandler") [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") [ctrlRemoveEventHandler](ctrlRemoveEventHandler "ctrlRemoveEventHandler") [UI Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers") [DIK KeyCodes](DIK_KeyCodes "DIK KeyCodes")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlSetEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[pierremgi](offline_stub "User:Pierremgi (page does not exist)") - [c](offline_stub "Special:Contributions/pierremgi")
:   Posted on Apr 28, 2021 - 19:59 (UTC)
:   This command doesn't work on map.

    <waitUntil> { [!](__a)<isNull> (<findDisplay> 12 <displayCtrl> 51) };
    (<findDisplay> 12 <displayCtrl> 51) ctrlSetEventHandler ["MouseButtonDblClick", "hint str _this; true"]; // doesn't skip the marker dialog as it should.

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlSetEventHandler&oldid=369343>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Event Handlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")