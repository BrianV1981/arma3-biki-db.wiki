From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Loads custom [color settings](User_Interface_Colors "User Interface Colors") from CfgUIDefault.
    If variables are not stored in [profileNamespace](profileNamespace "profileNamespace") yet, the function will declare them.

    |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | Arma 3 v1.99  | Tag | Variable | Description | | --- | --- | --- | | "IGUI" | "BCG_RGB" | Backgrounds | | "TEXT_RGB" | Active Elements | | "WARNING_RGB" | Warnings | | "ERROR_RGB" | Errors | | "TACTPING_RGB" | Tactical Ping | | "GUI" | "BCG_RGB" | Backgrounds | | "TITLETEXT_RGB" | Title Text | | "Map" | "BLUFOR" | BLUFOR | | "OPFOR" | OPFOR | | "Independent" | Independent | | "Civilian" | Civilian | | "Unknown" | Unknown | | "Subtitles" | "Background" | Subtitle background | | "Text" | Subtitle text | | Take On Helicopters v1.00  | Tag | Variable | Description | | --- | --- | --- | | "IGUI" | "IGUI_TEXT_RGB" | HUD color **RGB** | | "IGUI_TEXT_COLOR" | HUD color **RGBA** | | "GUI" | "BCG_RGB" | menu background **RGB** | | "GUI_BCG_COLOR" | menu background **RGBA** | | "GUI_BCG_MEDIUM_RGB" | button background **RGB** (darker version of GUI_BCG_RGB) | | "GUI_BCG_MEDIUM_COLOR" | button background **RGBA** | | "GUI_BCG_ACTIVE_RGB" | active button background color (e.g. focused buttons) **RGB** | |

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [tag, variable] call BIS_fnc_displayColorGet

Parameters:
:   tag: [String](String "String") - tag defined in [CfgUIDefault](User_Interface_Colors "User Interface Colors")
:   variable: [String](String "String") - variable defined in "CfgUIColors" >> Variables

Return Value:
:   [Array](Array "Array") - in format [Color (RGBA)](Color "Color")

### Alternative Syntax

Syntax:
:   init call BIS_fnc_displayColorGet

Parameters:
:   init: [Boolean](Boolean "Boolean") - when used, function will initialize all color presets

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["GUI", "BCG_RGB"] <call> BIS_fnc_displayColorGet;//Returns menu color

### Additional Information

See also:
:   [Color (RGBA)](Color "Color") [BIS_fnc_colorRGBtoHTML](BIS_fnc_colorRGBtoHTML "BIS fnc colorRGBtoHTML") [BIS_fnc_colorRGBAtoHTML](BIS_fnc_colorRGBAtoHTML "BIS fnc colorRGBAtoHTML") [BIS_fnc_colorRGBAtoTexture](BIS_fnc_colorRGBAtoTexture "BIS fnc colorRGBAtoTexture")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_displayColorGet&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_displayColorGet&oldid=349349>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")