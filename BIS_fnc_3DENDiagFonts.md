From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   [![](/wikidata/images/thumb/a/a6/BIS_fnc_3DENDiagFonts_example.jpg/300px-BIS_fnc_3DENDiagFonts_example.jpg)](offline_stub)

    This display is opened when the function is called in Eden.

    Displays given font in various different sizes. The fontID is the index of the font in <configFile> [>>](config_greater_greater_name) "CfgFontFamilies".  
    Fonts for [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"):

    0. LucidaConsoleB
    1. TahomaB
    2. EtelkaMonospacePro
    3. LCD14
    4. EtelkaMonospaceProBold
    5. EtelkaNarrowMediumPro
    6. PuristaBold
    7. PuristaLight
    8. PuristaMedium
    9. PuristaSemibold
    10. RobotoCondensed
    11. RobotoCondensedBold
    12. RobotoCondensedLight
    13. Caveat

Execution:
:   [call](call "call")

Groups:
:   [Eden Editor](offline_stub "Category:Function Group: Eden Editor")

### Syntax

Syntax:
:   fontID call BIS_fnc_3DENDiagFonts

Parameters:
:   fontID: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   2 <call> BIS_fnc_3DENDiagFonts;

### Additional Information

See also:
:   [Eden Editor](offline_stub "Category:Eden Editor") [BIS_fnc_3DENCamera](BIS_fnc_3DENCamera "BIS fnc 3DENCamera") [BIS_fnc_3DENControlsHint](BIS_fnc_3DENControlsHint "BIS fnc 3DENControlsHint") [BIS_fnc_3DENDiagCreateList](BIS_fnc_3DENDiagCreateList "BIS fnc 3DENDiagCreateList") [BIS_fnc_3DENDiagMouseControl](BIS_fnc_3DENDiagMouseControl "BIS fnc 3DENDiagMouseControl") [BIS_fnc_3DENDrawLocations](BIS_fnc_3DENDrawLocations "BIS fnc 3DENDrawLocations") [BIS_fnc_3DENEntityMenu](BIS_fnc_3DENEntityMenu "BIS fnc 3DENEntityMenu") [BIS_fnc_3DENExportAttributes](BIS_fnc_3DENExportAttributes "BIS fnc 3DENExportAttributes") [BIS_fnc_3DENExportOldSQM](BIS_fnc_3DENExportOldSQM "BIS fnc 3DENExportOldSQM") [BIS_fnc_3DENExportTerrainBuilder](BIS_fnc_3DENExportTerrainBuilder "BIS fnc 3DENExportTerrainBuilder") [BIS_fnc_3DENFlashlight](BIS_fnc_3DENFlashlight "BIS fnc 3DENFlashlight") [BIS_fnc_3DENGrid](BIS_fnc_3DENGrid "BIS fnc 3DENGrid") [BIS_fnc_3DENIntel](BIS_fnc_3DENIntel "BIS fnc 3DENIntel") [BIS_fnc_3DENInterface](BIS_fnc_3DENInterface "BIS fnc 3DENInterface") [BIS_fnc_3DENListLocations](BIS_fnc_3DENListLocations "BIS fnc 3DENListLocations") [BIS_fnc_3DENMissionPreview](BIS_fnc_3DENMissionPreview "BIS fnc 3DENMissionPreview") [BIS_fnc_3DENModuleDescription](BIS_fnc_3DENModuleDescription "BIS fnc 3DENModuleDescription") [BIS_fnc_3DENShowMessage](BIS_fnc_3DENShowMessage "BIS fnc 3DENShowMessage") [BIS_fnc_3DENStatusBar](BIS_fnc_3DENStatusBar "BIS fnc 3DENStatusBar") [BIS_fnc_3DENToolbar](BIS_fnc_3DENToolbar "BIS fnc 3DENToolbar") [BIS_fnc_3DENTutorial](BIS_fnc_3DENTutorial "BIS fnc 3DENTutorial") [BIS_fnc_3DENVisionMode](BIS_fnc_3DENVisionMode "BIS fnc 3DENVisionMode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_3DENDiagFonts&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Nov 01, 2020 - 15:36 (UTC)
:   Code used to generate list:

    _version [=](a___b) <str>(<productVersion> <select> 2);
    _version [=](a___b) <format>["%1.%2", _version <select> [0,1], _version <select> [1, <count> _version]];
    _firstLine [=](a___b) <format> ["Fonts for {{GVI|arma3|%1}}:
    ", _version];
    _s [=](a___b) [_firstLine, "<ol start{{=}}""0"" style=""column-count: 3"">"];
    _cfgFonts [=](a___b) <configProperties> [configfile [>>](config_greater_greater_name) "cfgfontfamilies","isclass _x"];
    _cfgFonts <apply> {
    _s <pushBack> <format>["<li>%1</li>", <configName> [_x](Magic_Variables#x)];
    };
    _s <pushBack> "</ol>";
    _s [=](a___b) _s <joinString> <endl>;
    <copyToClipboard> _s;
    _s;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_3DENDiagFonts&oldid=342196>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Eden Editor](offline_stub "Category:Function Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")