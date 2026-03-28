From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Splits given string according to given separator(s).

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    See [splitString](splitString "splitString").

Execution:
:   [call](call "call")

Groups:
:   [Strings](offline_stub "Category:Function Group: Strings")

### Syntax

Syntax:
:   [stringToSplit, separators, byWord] call BIS_fnc_splitString

Parameters:
:   stringToSplit: [String](String "String")
:   separators: [String](String "String") - (Optional, default "") by default each letter is a separator. If *byWord* is set to [true](true "true"), the separator will be treated as whole word
:   byWord: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) by default uses [splitString](splitString "splitString") behaviour e.g. each letter is a separator. If set to [true](true "true"), the separator will be treated as whole word

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   ["this is a test", " "] <call> BIS_fnc_splitString; // returns ["this", "is", "a", "test"]

Example 2:
:   ["this is a test", "st"] <call> BIS_fnc_splitString; // returns ["hi"," i"," a ","e"]

Example 3:
:   ["this is a test", "is"] <call> BIS_fnc_splitString; // returns ["th"," "," a te","t"]

Example 4:
:   ["this is a test", "is", <true>] <call> BIS_fnc_splitString; // returns ["th"," "," a test"]

### Additional Information

See also:
:   [splitString](splitString "splitString") [toArray](toArray "toArray") [toString](toString "toString")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_splitString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_splitString&oldid=323143>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strings](offline_stub "Category:Function Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")