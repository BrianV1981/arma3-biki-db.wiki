From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Creates a dialog which is defined either in the mission's [description.ext](Description.ext "Description.ext"), in the campaign's description.ext or in the global [resource.cpp](Resource.cpp_bin "Resource.cpp/bin"). The given name has to be the class name used in one of these files. If another dialog is already opened, the desired dialog is created as a child dialog of the one already opened.

    ⓘ

    By default, displays created with [createDisplay](createDisplay "createDisplay") are rendered on top of dialogs created with createDialog. If *forceOnTop* is set to [true](true "true"), the dialog will be rendered on top of displays.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   createDialog dialogName

Parameters:
:   dialogName: [String](String "String") - class name used in the description.ext, resource.cpp or config.cpp

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when the dialog was created successfully

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Alternative Syntax

Syntax:
:   createDialog [dialogName, forceOnTop]

Parameters:
:   dialogName: [String](String "String") - class name used in the description.ext, resource.cpp or config.cpp
:   forceOnTop: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true"), dialog will be rendered on top of displays

Return Value:
:   [Display](Display "Display") - created dialog

### Examples

Example 1:
:   <private> _ok [=](a___b) createDialog "RscDisplayGame";
    <if> ([!](__a)_ok) <then> { <hint> "Dialog could not be opened!" };

### Additional Information

See also:
:   [displayCtrl](displayCtrl "displayCtrl") [createDisplay](createDisplay "createDisplay") [closeDialog](closeDialog "closeDialog") [dialog](dialog "dialog") [displayNull](displayNull "displayNull") [controlNull](controlNull "controlNull") [ctrlCreate](ctrlCreate "ctrlCreate") [displayParent](displayParent "displayParent")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createDialog&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jul 29, 2017 - 09:04 (UTC)
:   A user dialog created with [createDisplay](createDisplay "createDisplay") over mission display ([findDisplay](findDisplay "findDisplay") 46) will stop [display event handlers](displayAddEventHandler "displayAddEventHandler") added to mission display from firing. However if it is created with createDialog then the event handlers continue to work.

Retrieved from "<https://community.bistudio.com/wiki?title=createDialog&oldid=338553>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")