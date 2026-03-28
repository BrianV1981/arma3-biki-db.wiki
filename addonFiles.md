From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns a list of files present in the addon.  

    ⓘ

    Querying protected .ebo addons will return an empty array [].

Groups:
:   [Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

### Syntax

Syntax:
:   addonFiles [prefix, fileExtension]

Parameters:
:   prefix: [String](String "String") - addon prefix available from [allAddonsInfo](allAddonsInfo "allAddonsInfo"). Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") it is possible to also return all files present in a scenario folder from within [Eden Editor](Eden_Editor "Eden Editor") or Eden preview with the special prefix $mission
:   fileExtension: [String](String "String") - (Optional) file extension to filter results, for example ".paa"

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   addonFiles ["a3\3den\", ".paa"];
    /*
    [
    "a3\3den\data\attributes\formation\ech_left_ca.paa",
    "a3\3den\data\attributes\formation\stag_column_ca.paa",
    "a3\3den\data\attributes\stance\down_ca.paa",
    "a3\3den\data\cfg3den\layer\icondisabled_ca.paa",
    "a3\3den\data\controlsgroups\diagmousecontrol\mouse_ca.paa",
    ...
    ]
    */

Example 2:
:   // Since Arma 3 2.22
    addonFiles ["$mission", ".sqf"];

### Additional Information

See also:
:   [allAddonsInfo](allAddonsInfo "allAddonsInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addonFiles&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=addonFiles&oldid=378237>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")