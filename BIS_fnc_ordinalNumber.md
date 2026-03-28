From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Return number as ordinal number (e.g. 1 become "1st")

Execution:
:   [call](call "call")

Groups:
:   [Strings](offline_stub "Category:Function Group: Strings")

### Syntax

Syntax:
:   [number, language, isFeminine] call BIS_fnc_ordinalNumber

Parameters:
:   number: [Number](Number "Number")
:   language: [String](String "String") - (Optional, current game [language](language "language"))
:   isFeminine: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false"))

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   <private> _second [=](a___b) [42] <call> BIS_fnc_ordinalNumber; // will return "42nd" for English-speaking players

Example 2:
:   <private> _num1enm [=](a___b) [1, "English", <false>] <call> BIS_fnc_ordinalNumber; // returns "1st"
    _num1frm [=](a___b) [1, "French", <false>] <call> BIS_fnc_ordinalNumber; // returns "1er"
    _num1frw [=](a___b) [1, "French", <true>] <call> BIS_fnc_ordinalNumber; // returns "1re"
    _num1esm [=](a___b) [1, "Spanish", <false>] <call> BIS_fnc_ordinalNumber; // returns "1"
    _num1esw [=](a___b) [1, "Spanish", <true>] <call> BIS_fnc_ordinalNumber; // returns "1*" for Portuguese, Italian and Spanish

Example 3:
:   <private> _num1en [=](a___b) [1, "English"] <call> BIS_fnc_ordinalNumber; // returns "1st"
    _num2en [=](a___b) [2, "English"] <call> BIS_fnc_ordinalNumber; // returns "2nd"
    _num3en [=](a___b) [3, "English"] <call> BIS_fnc_ordinalNumber; // returns "3rd"
    _num4en [=](a___b) [4, "English"] <call> BIS_fnc_ordinalNumber; // returns "4th"
    _num9en [=](a___b) [9, "English"] <call> BIS_fnc_ordinalNumber; // returns "9th"

Example 4:
:   <private> _second [=](a___b) [1, "unknownLanguage"] <call> BIS_fnc_ordinalNumber; // will return "1." if language is not recognised/supported

### Additional Information

See also:
:   [language](language "language")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ordinalNumber&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ordinalNumber&oldid=330766>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strings](offline_stub "Category:Function Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")