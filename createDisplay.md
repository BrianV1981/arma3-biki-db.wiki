From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates child display of given display and loads from "resourceName". The notable difference between createDisplay and [createDialog](createDialog "createDialog") is that with createDisplay the player would be able to move around while the display is shown.  
    Displays created with createDisplay or [createDialog](createDialog "createDialog") will take control of the mouse pointer and will close when user presses `Esc`.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v1.50 createDisplay returns [Display](Display "Display") and will first look in [description.ext](Description.ext "Description.ext") for resourceName config, if not found, it will then look in main config.

    ⓘ

    If an *overlay* is needed instead, use [cutRsc](cutRsc "cutRsc").

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   parent createDisplay resourceName

Parameters:
:   parent: [Display](Display "Display")
:   resourceName: [String](String "String") - custom display class defined in [description.ext](Description.ext "Description.ext") or existing display class from main config

Return Value:
:   [Display](Display "Display") (since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50"), [Nothing](Nothing "Nothing") before)

### Examples

Example 1:
:   <findDisplay> 46 createDisplay "RscCredits";

Example 2:
:   // creates an empty display
    <private> _emptyDisplay [=](a___b) <findDisplay> 46 createDisplay "RscDisplayEmpty";

### Additional Information

See also:
:   [closeDisplay](closeDisplay "closeDisplay") [createDialog](createDialog "createDialog") [displayCtrl](displayCtrl "displayCtrl") [dialog](dialog "dialog") [displayNull](displayNull "displayNull") [controlNull](controlNull "controlNull") [ctrlCreate](ctrlCreate "ctrlCreate") [displayParent](displayParent "displayParent")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createDisplay&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[MrPineapple](offline_stub "User:MrPineapple") - [c](offline_stub "Special:Contributions/MrPineapple")
:   Posted on Nov 15, 2014 - 13:20 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

    When using createDisplay instead of [createDialog](createDialog "createDialog"), all the commands for working with the controls of the display only work with the control version, not the IDC version:

    <lbAdd> [1234, "item"]; // does not work on displays, and won't error either
    _ctrl <lbAdd> "item"; // does work with displays

    So you have to use the control(DisplayCtrl) and not the IDC.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 29, 2017 - 09:02 (UTC)
:   A user dialog created with createDisplay over mission display ([findDisplay](findDisplay "findDisplay") 46) will stop [display event handlers](displayAddEventHandler "displayAddEventHandler") added to mission display from firing. However if it is created with [createDialog](createDialog "createDialog") then the event handlers continue to work.

[Target_practice](offline_stub "User:Target practice (page does not exist)") - [c](offline_stub "Special:Contributions/Target practice")
:   Posted on Jun 21, 2020 - 17:01 (UTC)
:   Creating a display with the same parent as an existing display will destroy the latter and all of its children. However, their [onUnload](User_Interface_Event_Handlers#onUnload "User Interface Event Handlers"), [onChildDestroyed](User_Interface_Event_Handlers#onChildDestroyed "User Interface Event Handlers"), and [onDestroy](User_Interface_Event_Handlers#onDestroy "User Interface Event Handlers") event handlers will not fire.

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Feb 05, 2022 - 15:47 (UTC)
:   When trying to create a display with createDisplay on a non existing display the command will fail silently and return [displayNull](displayNull "displayNull").

Retrieved from "<https://community.bistudio.com/wiki?title=createDisplay&oldid=369323>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")