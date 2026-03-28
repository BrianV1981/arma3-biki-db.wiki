From Bohemia Interactive Community

(Redirected from [BIS fnc UnitPlaySimple](index "BIS fnc UnitPlaySimple"))

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Plays back input movement data on input unit. Simplified.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Scenes](offline_stub "Category:Function Group: Scenes")

### Syntax

Syntax:
:   [unit, data, varDone, stateIngnore, debug, sleep, skipTime] spawn BIS_fnc_unitPlaySimple

Parameters:
:   unit: [Object](Object "Object") - unit to play movement data on
:   data: [Array](Array "Array") - movement data to use
:   varDone: [Array](Array "Array") - (Optional, default []) variable to set on specified Object once playback has finished in format:

    * 0: [Object](Object "Object"), [Group](Group "Group") or [Namespace](Namespace "Namespace") - target
    * 1: [String](String "String") - variable name
:   stateIgnore: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) whether to ignore if the Unit is dead and/or cannot move
:   debug: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false") whether to give debug information on played frames per second
:   sleep: [Number](Number "Number") - (Optional, default 0) time to sleep between frames. This is if you want to be recording another unit and playing back movement data on another as well. Limit is 0-1 seconds.
:   skipTime: [Number](Number "Number") - (Optional, default 0) amount of time to skip at the start of playback. For example if you wish to play the data from halfway instead of the start.

Return Value:
:   [Script Handle](Script_Handle "Script Handle") - script handle

### Examples

Example 1:
:   <private> _capturedData [=](a___b) [[0, [8208.26, 1953.13, 296.04], 67]];
    [BIS_Vehicle, _capturedData, [BIS_Object, "DoneRecording"], <true>, <false>, 0.2, 5] <spawn> BIS_fnc_unitPlaySimple;

### Additional Information

See also:
:   [BIS_fnc_unitCaptureFiring](BIS_fnc_unitCaptureFiring "BIS fnc unitCaptureFiring") [BIS_fnc_unitCaptureSimple](BIS_fnc_unitCaptureSimple "BIS fnc unitCaptureSimple") [BIS_fnc_unitPlayFiring](BIS_fnc_unitPlayFiring "BIS fnc unitPlayFiring") [BIS_fnc_unitPlay](BIS_fnc_unitPlay "BIS fnc unitPlay") [BIS_fnc_unitCapture](BIS_fnc_unitCapture "BIS fnc unitCapture")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_unitPlaySimple&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_unitPlaySimple&oldid=349494>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Scenes](offline_stub "Category:Function Group: Scenes")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")