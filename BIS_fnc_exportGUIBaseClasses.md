From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Export GUI macros and base classes to the clipboard.

    🕖

    This information is **obsolete** as of Arma 3 v2.01.146644. Reason: the [import](import__Config_ "import (Config)") keyword was introduced.

    ⚠

    The exported the Eden Editor base classes have several inheritance issues.
    If you need the base classes you can get them [**here**](https://github.com/LarrowZurb/A3_GUI_Defines).

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")[Diagnostic](offline_stub "Category:Function Group: Diagnostic")[Broken Functions](offline_stub "Category:Function Group: Broken Functions")

### Syntax

Syntax:
:   mode call BIS_fnc_exportGUIBaseClasses

Parameters:
:   mode: [String](String "String") - mode, **case-sensitive**; can be one of:

    * "Default" - classic base classes like RscText or RscPicture
    * "3DEN" - [Eden Editor](offline_stub "Category:Eden Editor") base classes like ctrlStatic or ctrlStaticPicture
    * "all" - all GUI base classes, including more exotic ones

    ⚠

    All modes are case sensitive. If the capitalisation is disregarded the function will default to the "all" mode.
    In fact there is no explicit "all" mode, rather it is the fallback if the mode is not one of "Default" or "3DEN".

Return Value:
:   [String](String "String") - .hpp file content to be included in [Description.ext](Description.ext "Description.ext"), also copied to the clipboard

### Examples

Example 1:
:   "all" <call> BIS_fnc_exportGUIBaseClasses;

### Additional Information

See also:
:   [Arma: GUI Configuration](Arma__GUI_Configuration "Arma: GUI Configuration") [Arma 3: Utilities](Arma_3__Utilities "Arma 3: Utilities")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportGUIBaseClasses&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 28, 2018 - 14:37 (UTC)
:   You can use [Arma 3: Utilities](Arma_3__Utilities "Arma 3: Utilities") to get the base class for your mission config.
    For example if you need RscPicture base, enter **utils 2** in the debug console and click **LOCAL EXEC**, type RscPicture and press Enter, check **Include Inherited** box, then click **COPY**.
    The config is now copied to Clipboard and you can paste it in your [description.ext](Description.ext "Description.ext") and then derive your class from it.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportGUIBaseClasses&oldid=347871>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")
* [Function Group: Broken Functions](offline_stub "Category:Function Group: Broken Functions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")