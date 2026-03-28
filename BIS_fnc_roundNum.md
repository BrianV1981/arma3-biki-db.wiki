From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Round a number to the provided factor.

Execution:
:   [call](call "call")

Groups:
:   [Math](offline_stub "Category:Function Group: Math")

### Syntax

Syntax:
:   [number, factor, secondary factor] call BIS_fnc_roundNum

Parameters:
:   number: [Number](Number "Number") - number that should be rounded.
:   factor: [Number](Number "Number") - factor
:   secondary factor: [Number](Number "Number") - (optional) Secondary factor, used when number / primary factor is smaller than 10 (scalar).

Return Value:
:   [Number](Number "Number") - rounded number

### Examples

Example 1:
:   [10.254,2,3] <call> BIS_fnc_roundNum;//Returns 9

Example 2:
:   [10.254,1,3] <call> BIS_fnc_roundNum;//Returns 10

### Additional Information

See also:
:   [BIS_fnc_randomInt](BIS_fnc_randomInt "BIS fnc randomInt") [BIS_fnc_geometricMean](BIS_fnc_geometricMean "BIS fnc geometricMean") [BIS_fnc_arithmeticMean](BIS_fnc_arithmeticMean "BIS fnc arithmeticMean") [BIS_fnc_nearestNum](BIS_fnc_nearestNum "BIS fnc nearestNum") [BIS_fnc_sortNum](BIS_fnc_sortNum "BIS fnc sortNum")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_roundNum&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_roundNum&oldid=349030>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Math](offline_stub "Category:Function Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")