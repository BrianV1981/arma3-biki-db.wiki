From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Show tutorial in [Eden Editor](offline_stub "Category:Eden Editor").

Execution:
:   [call](call "call")

Groups:
:   [Eden Editor](offline_stub "Category:Function Group: Eden Editor")

### Syntax

Syntax:
:   [path, index, oneStep, display] call BIS_fnc_3DENTutorial

Parameters:
:   path: [Array](Array "Array") - path in format [<categoryClass>,<tutorialClass>], classes are from **Cfg3DEN >> Tutorials**
:   index: [Number](Number "Number") - (Optional, default 0) index of step at which tutorial starts
:   oneStep: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) true to show only one step, without ability to go forward or backward
:   display: [Display](Display "Display") - (Optional, default Eden display) display used

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [["Editing", "Connecting"], 0, <false>] <call> BIS_fnc_3DENTutorial;

### Additional Information

See also:
:   [Eden Editor](offline_stub "Category:Eden Editor") [Eden Editor: Configuring Tutorials](Eden_Editor__Configuring_Tutorials "Eden Editor: Configuring Tutorials")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_3DENTutorial&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_3DENTutorial&oldid=348963>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Eden Editor](offline_stub "Category:Function Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")