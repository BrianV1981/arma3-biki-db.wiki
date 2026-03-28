From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

Hover & click on the images for description

### Description

Description:
:   Returns array with all [localized](localize "localize") keys from the given  [stringtable](Stringtable.xml "Stringtable.xml") or the array of all stringtables names if empty string "" is given. Common stringtables are: "Global", "Mission", "Campaign".

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Localization](offline_stub "Category:Command Group: Localization")

### Syntax

Syntax:
:   diag_localized stringtable

Parameters:
:   stringtable: [String](String "String") - stringtable name or ""

Return Value:
:   [Array](Array "Array") [Strings](String "String") - see description

### Examples

Example 1:
:   <private> _randomKey [=](a___b) <selectRandom> diag_localized "Global";
    <hint> <format> ["Key: %1\nValue: %2", _randomKey, <localize> _randomKey];

Example 2:
:   <private> _allTables [=](a___b) diag_localized "";

Example 3:
:   diag_localized "Global" <select> 0; // "$STR_A3_SHOWCASE_SLINGLOADING_15_AMMODROPPED_PIL_0"

### Additional Information

See also:
:   [localize](localize "localize") [isLocalized](isLocalized "isLocalized") [getTextRaw](getTextRaw "getTextRaw") [Stringtable.csv](Stringtable.csv "Stringtable.csv") [Stringtable.xml](Stringtable.xml "Stringtable.xml") [BIS_fnc_localize](BIS_fnc_localize "BIS fnc localize")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_localized&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_localized&oldid=377085>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Localization](offline_stub "Category:Command Group: Localization")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")