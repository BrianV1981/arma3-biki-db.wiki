From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Adds an event handler to the given display. See [User Interface Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers") for the full list of event names.
    If applicable, see [DIK_KeyCodes](DIK_KeyCodes "DIK KeyCodes") for a list of key code constants, which are relevant to key related user interface events like: [KeyDown](User_Interface_Event_Handlers#onKeyDown "User Interface Event Handlers") & [KeyUp](User_Interface_Event_Handlers#onKeyUp "User Interface Event Handlers").

    ⚠

    Display EHs are processed from last to first added; an input override should be set up in the first added EH.

    ⓘ

    The event handler ID can be accessed inside the event handler code using the [_thisEventHandler](Magic_Variables#thisEventHandler) [magic variable](Magic_Variables#thisEventHandler "Magic Variables").

Groups:
:   [GUI Control - Event Handlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   display displayAddEventHandler [eventName, code]

Parameters:
:   display: [Display](Display "Display")
:   eventName: [String](String "String") - event name

    ⚠

    When using the event names listed [here](User_Interface_Event_Handlers "User Interface Event Handlers") with the [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler"), [ctrlSetEventHandler](ctrlSetEventHandler "ctrlSetEventHandler"), displayAddEventHandler or [displaySetEventHandler](displaySetEventHandler "displaySetEventHandler") commands, the prefix "on" in the event name must be removed (e.g. '**ButtonDown'** instead of '**onButtonDown'**).
:   code: [String](String "String") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.06") [1.06](offline_stub "Category:Introduced with Arma 3 version 1.06") [Code](Code "Code") - the code which gets executed when event is triggered. Returning [true](true "true") in event handler code will override default engine handling for keyboard events.
    Several [Magic Variables](Magic_Variables "Magic Variables") are available:

    * Event Handler parameters are accessible via _this
    * The Event Handler type is available as _thisEvent
    * The Event Handler index is available as _thisEventHandler

Return Value:
:   [Number](Number "Number") - index of the newly added event handler or -1 if creation failed

### Examples

Example 1:
:   moduleName_keyDownEHId [=](a___b) <findDisplay> 46 displayAddEventHandler ["KeyDown", "hint str _this;"];

Example 2:
:   moduleName_keyDownEHId [=](a___b) <findDisplay> 46 displayAddEventHandler ["KeyDown", { <hint> <str> [_this](Magic_Variables#this) }];

### Additional Information

See also:
:   [disableSerialization](disableSerialization "disableSerialization") [displayRemoveAllEventHandlers](displayRemoveAllEventHandlers "displayRemoveAllEventHandlers") [displayRemoveEventHandler](displayRemoveEventHandler "displayRemoveEventHandler") [displaySetEventHandler](displaySetEventHandler "displaySetEventHandler") [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") [UI Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers") [findDisplay](findDisplay "findDisplay") [DIK Key Codes](DIK_KeyCodes "DIK KeyCodes") [keyName](keyName "keyName")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=displayAddEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Axyl](offline_stub "User:Axyl") - [c](offline_stub "Special:Contributions/Axyl")
:   Posted on Mar 10, 2014 - 14:52 (UTC)
:   From within an Addon, you must assign the events from a spawned script. e.g.

    0 <spawn> { <findDisplay> 46 displayAddEventHandler ["KeyDown", "_this call my_KeyDownFunctionhandler"]; };

[Pigneedle](offline_stub "User:Pigneedle (page does not exist)") - [c](offline_stub "Special:Contributions/Pigneedle")
:   Posted on Jan 22, 2016 - 08:15 (UTC)
:   Be sure to wait until the main display is initialized before using this command by using:

    <waitUntil> { [!](__a)<isNull> (<findDisplay> 46) };

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on May 28, 2017 - 11:32 (UTC)
:   use ([#define](PreProcessor_Commands# "PreProcessor Commands")) if you want displayAddEventHandler to use data defined in the same script. You can then integrate that data either directly, or by applying [format](format "format") to the second parameter.

[DrSova](offline_stub "User:DrSova") - [c](offline_stub "Special:Contributions/DrSova")
:   Posted on Aug 07, 2017 - 15:08 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

    Using **KeyUp** you can't override default engine action by returning **true**

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jun 26, 2021 - 16:17 (UTC)
:   To prevent a display from getting closed by pressing ESC, add the following event handler.

    #include "\a3\ui_f\hpp\definedikcodes.inc"
    _display displayAddEventHandler ["KeyDown",
    {
    <params> ["", "_key"];
    _key [==](a____b) DIK_ESC; // ESC pressed while dialog is open, overwrite default behaviour
    }];

Retrieved from "<https://community.bistudio.com/wiki?title=displayAddEventHandler&oldid=369069>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Event Handlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")