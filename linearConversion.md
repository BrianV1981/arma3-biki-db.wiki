From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts given value from given "from" range to wanted "to" range. If clipping is set to [true](true "true"), the resulting value is guaranteed to be within "to" range no matter what.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Faster alternative to [BIS_fnc_linearConversion](BIS_fnc_linearConversion "BIS fnc linearConversion").

Groups:
:   [Math](offline_stub "Category:Command Group: Math")

### Syntax

Syntax:
:   linearConversion [minFrom, maxFrom, value, minTo, maxTo, clip]

Parameters:
:   minFrom: [Number](Number "Number") - start "from" range
:   maxFrom: [Number](Number "Number") - end "from" range
:   value: [Number](Number "Number") - given value from "from" range
:   minTo: [Number](Number "Number") - start "to" range
:   maxTo: [Number](Number "Number") - end "to" range
:   clip: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true"), resulting value cannot leave "to" range

Return Value:
:   [Number](Number "Number") - respectful value from "to" range

### Examples

Example 1:
:   // Say given range is 0 to 1 and wanted range is 0 to 100 (percent calculation). Given value 0.55 then will be 55
    linearConversion [0, 1, 0.55, 0, 100];
    // but if given value is 1.1 it will return 110
    linearConversion [0, 1, 1.1, 0, 100, <false>];
    // or if clipping is true it will return 100
    linearConversion [0, 1, 1.1, 0, 100, <true>];

Example 2:
:   linearConversion [4, 8, 5, 0, 1, <false>];

Example 3:
:   // Calculate days from 1/1/1970
    fnc_daysFromEpoc [=](a___b)
    {
    <private> _year [=](a___b) <param> [0];
    <private> _days [=](a___b) 0;
    <for> "_i" <from> 1970 <to> _year <-> 1 <do>
    {
    _days [=](a___b) _days [+](_) <round> linearConversion [0, 1, <dateToNumber> [_i, 12, 31, 23, 59], 0, 365, <false>];
    };
    _days [+](_) linearConversion [0, 1, <dateToNumber> [_this](Magic_Variables#this), 0, 365, <false>];
    };
    <hint> <str> (<date> <call> fnc_daysFromEpoc);

### Additional Information

See also:
:   [round](round "round") [floor](floor "floor") [ceil](ceil "ceil") [vectorLinearConversion](vectorLinearConversion "vectorLinearConversion") [bezierInterpolation](bezierInterpolation "bezierInterpolation")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=linearConversion&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=linearConversion&oldid=364172>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")