From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns system time.

Groups:
:   [Time](offline_stub "Category:Command Group: Time")

### Syntax

Syntax:
:   systemTime

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number") in format [year, month, day, hour, minute, second, millisecond]

### Examples

Example 1:
:   <private> _currentTime [=](a___b) systemTime;

Example 2:
:   systemTime <apply> {<if> ([_x](Magic_Variables#x) [<](a_less_b) 10) <then> {"0" [+](_) <str> [_x](Magic_Variables#x)} <else> {<str> [_x](Magic_Variables#x)}}; // ["2021","05","03","14","09","37","593"]

Example 3:
:   systemTime <params> ["_year", "_month", "_day", "_hour", "_minute", "_second", "_millisecond"];

### Additional Information

See also:
:   [systemTimeUTC](systemTimeUTC "systemTimeUTC") [date](date "date") [time](time "time") [dayTime](dayTime "dayTime") [diag_tickTime](diag_tickTime "diag tickTime") [serverTime](serverTime "serverTime") [missionStart](missionStart "missionStart") [diag_deltaTime](diag_deltaTime "diag deltaTime")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=systemTime&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=systemTime&oldid=347950>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Time](offline_stub "Category:Command Group: Time")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")