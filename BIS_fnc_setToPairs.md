From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Works similar to the [BIS_fnc_addToPairs](BIS_fnc_addToPairs "BIS fnc addToPairs") but it doesn't try to add values. It just overwrites the volue if the key already exists.

Execution:
:   [call](call "call")

Groups:
:   [Arrays](offline_stub "Category:Function Group: Arrays")

### Syntax

Syntax:
:   [array, key, newValue] call BIS_fnc_setToPairs

Parameters:
:   array: [Array](Array "Array") - array to search through
:   key: [String](String "String") - key to search for
:   newValue: [Anything](Anything "Anything") - (Optional, default 1) new value set if match was found

Return Value:
:   [Array](Array "Array") - resulting modified array

### Examples

Example 1:
:   [[["apple",3],["pear",2]],"pear",10] <call> BIS_fnc_setToPairs; // Returns [["apple",3],["pear",10]]

### Additional Information

See also:
:   [find](find "find") [findIf](findIf "findIf") [BIS_fnc_findInPairs](BIS_fnc_findInPairs "BIS fnc findInPairs") [BIS_fnc_getFromPairs](BIS_fnc_getFromPairs "BIS fnc getFromPairs") [BIS_fnc_addToPairs](BIS_fnc_addToPairs "BIS fnc addToPairs") [BIS_fnc_removeFromPairs](BIS_fnc_removeFromPairs "BIS fnc removeFromPairs")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setToPairs&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setToPairs&oldid=349084>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Arrays](offline_stub "Category:Function Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")