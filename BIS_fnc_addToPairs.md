From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

Hover & click on the images for description

### Description

Description:
:   Adds given value to pair array, stored under unique key.  
      
    If value is found:  
    a) both values are scalars: values are added and stored as a single scalar  
    b) one or both values are array: values are added and stored as a single array  
    c) anything else: an array is created and both values are stored there  
      

    ⓘ

    Function by default modifies the input array. This can be overrriden by setting '_copyArray' param to true.

Execution:
:   [call](call "call")

Groups:
:   [Arrays](offline_stub "Category:Function Group: Arrays")

### Syntax

Syntax:
:   [array, key, value, copyArray] call BIS_fnc_addToPairs

Parameters:
:   array: [Array](Array "Array") - array to search through
:   key: [String](String "String") - key to search for
:   value: [Number](Number "Number") - (Optional, default [nil](nil "nil")) default return value if no match was found
:   copyArray: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to copy the array and return it, [false](false "false") to modify the original array

Return Value:
:   [Array](Array "Array") - resulting modified array or a copy

### Examples

Example 1:
:   [[["apple",3],["pear",2]],"pear",10] <call> BIS_fnc_addToPairs; // Returns [["apple",3],["pear",12]]

Example 2:
:   [[["apple",3],["pear",2]],"apple",-2] <call> BIS_fnc_addToPairs; // Returns [["apple",1],["pear",2]]

Example 3:
:   [[["greetings","Hello!"],["rudewords",""]],"greetings","Hi!"] <call> BIS_fnc_addToPairs; // Returns [["greetings",["Hello!","Hi!"]],["rudewords",""]]

### Additional Information

See also:
:   [find](find "find") [findIf](findIf "findIf") [BIS_fnc_findInPairs](BIS_fnc_findInPairs "BIS fnc findInPairs") [BIS_fnc_getFromPairs](BIS_fnc_getFromPairs "BIS fnc getFromPairs") [BIS_fnc_removeFromPairs](BIS_fnc_removeFromPairs "BIS fnc removeFromPairs") [BIS_fnc_setToPairs](BIS_fnc_setToPairs "BIS fnc setToPairs")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addToPairs&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addToPairs&oldid=352076>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Arrays](offline_stub "Category:Function Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")