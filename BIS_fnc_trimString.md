From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Get a substring out of the string.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Use [select](select#Alternative_Syntax_3 "select") instead.

Execution:
:   [call](call "call")

Groups:
:   [Strings](offline_stub "Category:Function Group: Strings")

### Syntax

Syntax:
:   [someText, beginning, length] call BIS_fnc_trimString

Parameters:
:   someText: [String](String "String") - source string
:   beginning: [Number](Number "Number") (Optional, default 0) - start index; indexing starts at 0
:   length: [Number](Number "Number") (Optional, default end of string) - end index. A negative number means X chars *from the string end*

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   ["dreaded_is_the_man", 0, 6] <call> BIS_fnc_trimString; // will return "dreaded"

Example 2:
:   ["dreaded_is_the_man", 15] <call> BIS_fnc_trimString; // will return "man"

Example 3:
:   ["dreaded_is_the_man"] <call> BIS_fnc_trimString; // will return "dreaded_is_the_man"

### Additional Information

See also:
:   [select](select "select")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_trimString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Aug 24, 2017 - 15:45 (UTC)
:   "test" <select> [0, 4]; // 0.0007 ms
    ["test", 0, 4] <call> BIS_fnc_trimString; // 0.013 ms

    The first method is about **18 times faster**.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_trimString&oldid=340879>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strings](offline_stub "Category:Function Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")