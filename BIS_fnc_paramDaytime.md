From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets time of the day to the hour. Minutes will always be zero.

Execution:
:   [call](call "call")

Groups:
:   [Mission Parameters](offline_stub "Category:Function Group: Mission Parameters")

### Syntax

Syntax:
:   datetime call BIS_fnc_paramDaytime

Parameters:
:   datetime: [Number](Number "Number") or [Array](Array "Array") - (Optional, default [dayTime](dayTime "dayTime")):

    * [Number](Number "Number") - day hour. This will set the hour **in the same day** (unless 23 < *hour* < 0).  
      Float numbers are [floored](floor "floor")
    * [Array](Array "Array") - [dayTime](dayTime "dayTime") format: [year, month, day, hour, minute]

Return Value:
:   [Array](Array "Array") - set date

### Examples

Example 1:
:   <private> _date [=](a___b) 12 <call> BIS_fnc_paramDaytime;

Example 2:
:   <private> _date [=](a___b) [2001, 01, 01, 12, 00] <call> BIS_fnc_paramDaytime;

Example 3:
:   <private> _date [=](a___b) <call> BIS_fnc_paramDaytime;

### Additional Information

See also:
:   [dayTime](dayTime "dayTime") [date](date "date") [setDate](setDate "setDate") [Mission Parameters](Mission_Parameters "Mission Parameters")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_paramDaytime&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_paramDaytime&oldid=352533>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Mission Parameters](offline_stub "Category:Function Group: Mission Parameters")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")