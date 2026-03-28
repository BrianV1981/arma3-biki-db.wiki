From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Convert a number into string (avoiding scientific notation).

Execution:
:   [call](call "call")

Problems:
:   It is very imprecise with larger numbers. See [Example 3](#Example_3). It also does not work with floating point numbers.

Groups:
:   [Math](offline_stub "Category:Function Group: Math")[Strings](offline_stub "Category:Function Group: Strings")

### Syntax

Syntax:
:   [number, modulo] call BIS_fnc_numberText

Parameters:
:   number: [Number](Number "Number")
:   modulo: [Number](Number "Number") - (Optional, default 3)

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   [4096] <call> BIS_fnc_numberText; // "4 096"

Example 2:
:   [512, 1] <call> BIS_fnc_numberText; // "5 1 2"

Example 3:
:   [999999999999] <call> BIS_fnc_numberText; // "909 999 995 904"

Example 4:
:   [1234.5678] <call> BIS_fnc_numberText; // "1 234"

### Additional Information

See also:
:   [BIS_fnc_numberDigits](BIS_fnc_numberDigits "BIS fnc numberDigits") [BIS_fnc_cutDecimals](BIS_fnc_cutDecimals "BIS fnc cutDecimals")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_numberText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_numberText&oldid=336883>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Math](offline_stub "Category:Function Group: Math")
* [Function Group: Strings](offline_stub "Category:Function Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")