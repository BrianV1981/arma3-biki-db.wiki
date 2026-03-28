From Bohemia Interactive Community

(Redirected from [BIS fnc DataTerminalAnimate](index "BIS fnc DataTerminalAnimate"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

Hover & click on the images for description

### Description

Description:
:   Animate a Data Terminal ("Land_DataTerminal_01_F").

Execution:
:   [call](call "call")

Groups:
:   [Scripts](offline_stub "Category:Function Group: Scripts")

### Syntax

Syntax:
:   [dataTerminal, step] call BIS_fnc_dataTerminalAnimate

Parameters:
:   dataTerminal: [Object](Object "Object")
:   step: [Number](Number "Number") - in range 0..3, steps being:

    * 0: closed terminal
    * 1: case opened
    * 2: antenna up (but closed)
    * 3: antenna opened and transmitting.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [myTerminal, 3] <call> BIS_fnc_dataTerminalAnimate;

### Additional Information

See also:
:   [End Game (MP mode)](MP_End_Game "MP End Game") [BIS_fnc_dataTerminalColor](BIS_fnc_dataTerminalColor "BIS fnc dataTerminalColor")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_dataTerminalAnimate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_dataTerminalAnimate&oldid=327212>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Scripts](offline_stub "Category:Function Group: Scripts")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")