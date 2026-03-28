From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Copy Scripted Database content into clipboard for evaluation. Text will be formatted as config.

    ⚠

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92") The function does not insert semicolons at the end of values (not intentional?). You have to manually add them to make the config functional.

Execution:
:   [call](call "call")

Groups:
:   [Database](offline_stub "Category:Function Group: Database")

### Syntax

Syntax:
:   [database, tabs] call BIS_fnc_dbPrint

Parameters:
:   database - [Array](Array "Array"): Database array
:   tabs - [Number](Number "Number"): Number of tabs

Return Value:
:   [String](String "String"): Printed text

### Examples

Example 1:
:   [["#MILLER", ["&KILLS", 1000, "&RANK", "CAPTAIN"], "#TERRA", ["&WEAPON", "MX 6.5mm"]]] <call> BIS_fnc_dbPrint;

Example 2:
:   [["#MILLER", ["&KILLS", 1000, "&RANK", "CAPTAIN"], "#TERRA", ["&WEAPON", "MX 6.5mm"]], 1] <call> BIS_fnc_dbPrint;

### Additional Information

See also:
:   [Database functions](offline_stub "Category:Function Group: Database") [BIS_fnc_dbClassCheck](BIS_fnc_dbClassCheck "BIS fnc dbClassCheck") [BIS_fnc_dbClassId](BIS_fnc_dbClassId "BIS fnc dbClassId") [BIS_fnc_dbClassIndex](BIS_fnc_dbClassIndex "BIS fnc dbClassIndex") [BIS_fnc_dbClassList](BIS_fnc_dbClassList "BIS fnc dbClassList") [BIS_fnc_dbClassRemove](BIS_fnc_dbClassRemove "BIS fnc dbClassRemove") [BIS_fnc_dbClassReturn](BIS_fnc_dbClassReturn "BIS fnc dbClassReturn") [BIS_fnc_dbClassSet](BIS_fnc_dbClassSet "BIS fnc dbClassSet") [BIS_fnc_dbConfigPath](BIS_fnc_dbConfigPath "BIS fnc dbConfigPath") [BIS_fnc_dbImportConfig](BIS_fnc_dbImportConfig "BIS fnc dbImportConfig") [BIS_fnc_dbImportXML](BIS_fnc_dbImportXML "BIS fnc dbImportXML") [BIS_fnc_dbisClass](BIS_fnc_dbisClass "BIS fnc dbisClass") [BIS_fnc_dbisValue](BIS_fnc_dbisValue "BIS fnc dbisValue") [BIS_fnc_dbSymbolClass](BIS_fnc_dbSymbolClass "BIS fnc dbSymbolClass") [BIS_fnc_dbSymbolValue](BIS_fnc_dbSymbolValue "BIS fnc dbSymbolValue") [BIS_fnc_dbValueCheck](BIS_fnc_dbValueCheck "BIS fnc dbValueCheck") [BIS_fnc_dbValueId](BIS_fnc_dbValueId "BIS fnc dbValueId") [BIS_fnc_dbValueIndex](BIS_fnc_dbValueIndex "BIS fnc dbValueIndex") [BIS_fnc_dbValueList](BIS_fnc_dbValueList "BIS fnc dbValueList") [BIS_fnc_dbValueRemove](BIS_fnc_dbValueRemove "BIS fnc dbValueRemove") [BIS_fnc_dbValueReturn](BIS_fnc_dbValueReturn "BIS fnc dbValueReturn") [BIS_fnc_dbValueSet](BIS_fnc_dbValueSet "BIS fnc dbValueSet")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_dbPrint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_dbPrint&oldid=327390>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Database](offline_stub "Category:Function Group: Database")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")