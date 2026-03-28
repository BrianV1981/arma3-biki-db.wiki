From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

Hover & click on the images for description

### Description

Description:
:   Spectator instance.

Execution:
:   [call](call "call")

Groups:
:   [Spectator](offline_stub "Category:Function Group: Spectator")

### Syntax

Syntax:
:   [mode, [spectator, whitelistedSides, allowAi, allowFreeCamera, allow3PPCamera, showFocusInfo, showCameraButtons, showControlsHelper, showHeader, showLists]] call BIS_fnc_EGSpectator

Parameters:
:   mode: [String](String "String") - function mode, can be:

    * "Initialize"
    * "Terminate"

    **See the [in-game Functions Viewer](Arma_3__Functions_Viewer "Arma 3: Functions Viewer") to see all the possible values. The following parameters are for "Initialize".**
:   spectator: [Object](Object "Object") - player
:   whitelistedSides: [Array](Array "Array") - (Optional, default: []) sides that can be spectated
:   allowAi: [Boolean](Boolean "Boolean") - (Optional, default: [false](false "false")) whether AI can be viewed by the spectator
:   allowFreeCamera: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether free camera mode is available
:   allow3PPCamera: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether 3rd Person camera mode is available
:   showFocusInfo: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether to show Focus Info stats widget
:   showCameraButtons: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether or not to show camera buttons widget
:   showControlsHelper: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether to show controls helper widget
:   showHeader: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether to show header widget
:   showLists: [Boolean](Boolean "Boolean") - (Optional, default: [true](true "true")) whether to show entities / locations lists

Return Value:
:   [Boolean](Boolean "Boolean") - the return value depends on the mode. For "Initialize" and "Terminate" a [Boolean](Boolean "Boolean") indicating successful execution is returned.

### Examples

Example 1:
:   ["Initialize", [<player>]] <call> BIS_fnc_EGSpectator;

### Additional Information

See also:
:   [Arma 3: End Game Spectator Mode](Arma_3__End_Game_Spectator_Mode "Arma 3: End Game Spectator Mode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_EGSpectator&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_EGSpectator&oldid=348958>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Spectator](offline_stub "Category:Function Group: Spectator")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")