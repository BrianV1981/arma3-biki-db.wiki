From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Instantly set date and share it across network with optional transition effect.

    [![BIS fnc setDate.jpg](/wikidata/images/thumb/f/fc/BIS_fnc_setDate.jpg/300px-BIS_fnc_setDate.jpg)](offline_stub)

Execution:
:   [call](call "call")

Groups:
:   [Environment](offline_stub "Category:Function Group: Environment")

### Syntax

Syntax:
:   [value, global, transition] call BIS_fnc_setDate

Parameters:
:   value: [Number](Number "Number") or [Array](Array "Array") in format [Date](Date "Date")

    * [Number](Number "Number") - hours to skip. To show exactly *30 minutes later* put 30 [/](a___b) 60; 0.5 will show 29 minutes later
    * [Array](Array "Array") in format [Date](Date "Date") - date
:   global: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") for global execution
:   transition: [Boolean](Boolean "Boolean") (Optional, default [false](false "false")) [true](true "true") to show a transition effect instead of an immediate skip

Return Value:
:   [Date](Date "Date") - the new date

### Examples

Example 1:
:   [[2035, 12, 31, 23, 59], <true>, <true>] <call> BIS_fnc_setDate;

Example 2:
:   [4, <true>, <true>] <call> BIS_fnc_setDate; // skip 4 hours. Same as image in description

Example 3:
:   [30 [/](a___b) 60, <true>, <true>] <call> BIS_fnc_setDate; // skip 30 minutes and show a "30 minutes later" message

### Additional Information

See also:
:   [date](date "date") [setDate](setDate "setDate") [skipTime](skipTime "skipTime")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setDate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setDate&oldid=341320>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Environment](offline_stub "Category:Function Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")