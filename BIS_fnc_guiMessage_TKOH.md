From Bohemia Interactive Community

(Redirected from [BIS fnc guiMessage TKOH](index "BIS fnc guiMessage TKOH"))

![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

Hover & click on the images for description

### Description

Description:
:   Shows customized native message box to user.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [message, header, position, isCancel, parent, pause] spawn BIS_fnc_guiMessage

Parameters:
:   message: [String](String "String"), [Structured Text](Structured_Text "Structured Text") or [Array](Array "Array"):

    * [String](String "String") or [Structured Text](Structured_Text "Structured Text") - message
    * [Array](Array "Array") - listbox, every item is defined as [String](String "String") (enabled) or [String](String "String") in [Array](Array "Array") (disabled)

    When variable **BIS_fnc_guiMessage_cursel** is defined as a [Number](Number "Number"), item with this index will be selected.
:   header: [String](String "String") or [Structured Text](Structured_Text "Structured Text") - (Optional, default "") header text
:   position: [Array](Array "Array") - (Optional) position in format [x,y,w,h]
:   isCancel: [Boolean](Boolean "Boolean") or [Array](Array "Array") - (Optional, default [true](true "true")) [true](true "true") to display cancel button or array with button texts [okText, cancelText]
:   parent: [Display](Display "Display") - (Optional) parent display
:   pause: [Boolean](Boolean "Boolean") - (Optional) [true](true "true") to pause simulation when message window is open

Return Value:
:   [Array](Array "Array") - [endState, lbId]

    * endState: [Boolean](Boolean "Boolean") - [true](true "true") when clicked OK button, [false](false "false") when escaped or clicked on Cancel button
    * lbId: [Number](Number "Number") - (Optional, returned if listbox was used) selected listbox item

    Returned only after message box is closed.

### Examples

Example 1:
:   ["Hello World"] <spawn> BIS_fnc_guiMessage;

Example 2:
:   [![TakeOn BIS fnc guiMessage.jpg](/wikidata/images/thumb/c/ce/TakeOn_BIS_fnc_guiMessage.jpg/200px-TakeOn_BIS_fnc_guiMessage.jpg)](offline_stub)

    ["Message", "Header", <nil>, <true>] <spawn> BIS_fnc_guiMessage;

Example 3:
:   [["Enabled Item", ["Disabled Item"]], "Header"] <spawn> BIS_fnc_guiMessage;

### Additional Information

See also:
:   [hintC](hintC "hintC") [BIS_fnc_GUIhint](BIS_fnc_GUIhint "BIS fnc GUIhint")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_guiMessage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/6/6d/BIS_fnc_guiMessage.jpg/300px-BIS_fnc_guiMessage.jpg)](offline_stub)

    BIS_fnc_guiMessage dialog in Arma 3

    Displays an interactive message dialog in the center of the screen.

    ⚠

    This function internally utilizes suspension ([waitUntil](waitUntil "waitUntil") to be specific) and therefore has to be executed in a [scheduled environment](Scheduler#Scheduled_Environment "Scheduler").

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [message, header, okButton, cancelButton, parent, useParentBox, pause] call BIS_fnc_guiMessage

Parameters:
:   message: [String](String "String") or [Structured Text](Structured_Text "Structured Text") - (Optional, default: "") message
:   header: [String](String "String") - (Optional, default: "") header text
:   okButton [Boolean](Boolean "Boolean") or [String](String "String") - (Optional, default [true](true "true")):

    * [Boolean](Boolean "Boolean") - enable the "OK" button
    * [String](String "String") - custom text for the "OK" button
:   cancelButton: [Boolean](Boolean "Boolean") or [String](String "String") - (Optional, default [false](false "false")):

    * [Boolean](Boolean "Boolean") - enable the "Cancel" button
    * [String](String "String") - custom text for the "Cancel" button
:   parent: [Display](Display "Display") - (Optional, default: [] <call> <BIS_fnc_displayMission>) parent display
:   useParentBox: [Boolean](Boolean "Boolean") - (Optional, default: [false](false "false")) try to use control inherited from "RscMessageBox" in parent instead of creating a new one
:   pause: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) pause simulation while message dialog is open (no effect in multiplayer)

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if the "OK" button was pressed, otherwise [false](false "false"). Returned only after the message box is closed.

### Examples

Example 1:
:   Because this example uses [spawn](spawn "spawn"), the return value of BIS_fnc_guiMessage is lost and can not be used.

    ["Hello World"] <spawn> BIS_fnc_guiMessage;

Example 2:
:   <private> _result [=](a___b) ["Are you sure?", "Confirm", <true>, <true>] <call> BIS_fnc_guiMessage;
    <if> (_result) <then> {
    <systemChat> "The player is sure.";
    } <else> {
    <systemChat> "The player is not sure.";
    };

### Additional Information

See also:
:   [BIS_fnc_GUIhint](BIS_fnc_GUIhint "BIS fnc GUIhint") [BIS_fnc_3DENShowMessage](BIS_fnc_3DENShowMessage "BIS fnc 3DENShowMessage") [hintC](hintC "hintC")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_guiMessage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Jun 24, 2014 - 00:43 (UTC)
:   Message boxes can be force-closed with:

    <uiNamespace> <setVariable> ["BIS_fnc_guiMessage_status", <false>];

[Eden](offline_stub "User:Eden (page does not exist)") - [c](offline_stub "Special:Contributions/Eden")
:   Posted on Jan 13, 2016 - 15:16 (UTC)
:   Calling this function can cause an game crash. When doing this you have to [spawn](spawn "spawn") the function or add an spawn around it so you can use the result:

    [] <spawn>
    {
    <private> _result [=](a___b) ["Are you sure?", "Confirm", <true>, <true>] <call> BIS_fnc_guiMessage;
    // Use _result here
    };

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Nov 01, 2017 - 18:35 (UTC)
:   This function only exists along with mission display ([findDisplay](findDisplay "findDisplay") 46). If this function is called before with *-skipIntro* parameter enabled (see [Arma 3: Startup Parameters](Arma_3__Startup_Parameters "Arma 3: Startup Parameters")) it will result as [Void](Void "Void").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_guiMessage&oldid=329335>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")