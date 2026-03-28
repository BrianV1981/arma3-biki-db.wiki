From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Displays Picture in Picture.

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [renderTarget, cameraParams, vehicle, replace] call BIS_fnc_PIP

Parameters:
:   renderTarget: [String](String "String") - render target
:   cameraParams: [Object](Object "Object") or [Array](Array "Array")

    * [Object](Object "Object") - existing camera
    * [Array](Array "Array") - camera params in format [position, target]:
      + position: [Array](Array "Array") in format [Position3D](Position#Introduction "Position") or [attachTo](attachTo "attachTo") [object, position]
      + target: [Object](Object "Object") or [Array](Array "Array") in format [Position3D](Position#Introduction "Position") (same as [camPrepareTarget](camPrepareTarget "camPrepareTarget"))
:   vehicle: [Object](Object "Object") - (Optional) vehicle to which action is added (to memory point "action_screen1")
:   replace: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) true to replace existing PIP on same target

Return Value:
:   [Object](Object "Object") - camera

### Examples

Example 1:
:   ["rendertarget0", [[heli1, heli1 <selectionPosition> "slingload0"], cargo1], heli1, <false>] <call> BIS_fnc_PIP;

Example 2:
:   ["rendertarget0", _myCamera] <call> BIS_fnc_PIP;

Example 3:
:   ["rendertarget0"] <call> BIS_fnc_PIP; // terminate
    [] <call> BIS_fnc_PIP; // terminate "livefeedrendertarget0"

### Additional Information

See also:
:   [isPiPEnabled](isPiPEnabled "isPiPEnabled")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_PIP&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_PIP&oldid=376142>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")