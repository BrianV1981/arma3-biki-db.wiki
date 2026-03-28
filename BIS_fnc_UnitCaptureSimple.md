From Bohemia Interactive Community

(Redirected from [BIS fnc UnitCaptureSimple](index "BIS fnc UnitCaptureSimple"))

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Records movement data of input unit over a specified period of time. Simplified.
    Pressing the `Esc` key, the duration ending, or the unit dying ends the recording.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Scenes](offline_stub "Category:Function Group: Scenes")

### Syntax

Syntax:
:   [unit, duration, FPS, firing, startTime] spawn BIS_fnc_unitCaptureSimple

Parameters:
:   unit: [Object](Object "Object") - unit to capture movement data from
:   duration: [Array](Array "Array") - duration to capture for
:   FPS: [Number](Number "Number") - (Optional, default 20) frames recorded per second (default 20). Limit is 1 - 100
:   firing: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true"), will record the input unit's weapon fire data as well
:   startTime: [Number](Number "Number") - (Optional, default 0) starting time offset for the frame time

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

    ⓘ

    [Copies to clipboard](copyToClipboard "copyToClipboard") an [Array](Array "Array") of [Arrays](Array "Array") in format [frameTime, unitPosition, unitDirection] for each frame.

### Examples

Example 1:
:   [BIS_Vehicle, 50, 30, <true>, 10] <spawn> BIS_fnc_unitCaptureSimple;

### Additional Information

See also:
:   [BIS_fnc_unitCaptureFiring](BIS_fnc_unitCaptureFiring "BIS fnc unitCaptureFiring") [BIS_fnc_unitPlaySimple](BIS_fnc_unitPlaySimple "BIS fnc unitPlaySimple") [BIS_fnc_unitPlayFiring](BIS_fnc_unitPlayFiring "BIS fnc unitPlayFiring") [BIS_fnc_unitCapture](BIS_fnc_unitCapture "BIS fnc unitCapture") [BIS_fnc_unitPlay](BIS_fnc_unitPlay "BIS fnc unitPlay")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_unitCaptureSimple&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_unitCaptureSimple&oldid=347971>"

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