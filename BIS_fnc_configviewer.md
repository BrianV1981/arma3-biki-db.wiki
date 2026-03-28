From Bohemia Interactive Community

(Redirected from [BIS fnc configviewer](index "BIS fnc configviewer"))

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Opens the [Splendid™ Config Viewer](Arma_3__Splendid_Config_Viewer "Arma 3: Splendid Config Viewer").

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [parent, cfg, showOk, onSelect, onAdd, header] call BIS_fnc_configViewer

Parameters:
:   parent: [Display](Display "Display") - (Optional, default mission display) parent display
:   cfg: [Config](Config "Config") - (Optional, default all configs) root config
:   showOk: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to display OK button. Script will then wait until viewer is closed and return selected class and param
:   onSelect: [Code](Code "Code") - (Optional, default {}) executed upon selecting a class. **Must return [String](String "String")**, which will be shown as structured text instead of params. Currently evaluated config is passed in the _this variable.
:   onAdd: [Code](Code "Code") - (Optional, default {}) executed upon adding a class to list. Returned value (STRING) is item text. Empty string will skip the item. Currently evaluated config is passed in the _this variable.
:   header: [String](String "String") - (Optional, default "%1") custom header. Use %1 to refer to original name ("Splendid Config Viewer")

Return Value:
:   [Array](Array "Array")

    * When OK button is not displayed, empty array is returned
    * Else, an array of currently selected entries in format [class ([Config](Config "Config")), param ([String](String "String"))] is returned.

### Examples

Example 1:
:   <call> BIS_fnc_configViewer;

Example 2:
:   <private> _return [=](a___b) [
    <nil>,
    <configFile> [>>](config_greater_greater_name) "CfgWeapons",
    <true>,
    <nil>,
    {
    <params> ["_cfg"];
    <if> (
    <getNumber>(_cfg [>>](config_greater_greater_name) "scope") [==](a____b) 2 [&&](a____b)
    { // Layzy evaluation
    <getNumber>(_cfg [>>](config_greater_greater_name) "type") <in> [1,2,4] [&&](a____b) // primary, secondary, handgun weapons
    { [!](__a)<isClass> (_cfg [>>](config_greater_greater_name) "LinkedItems") <or> <getText>(_cfg [>>](config_greater_greater_name) "baseWeapon") [==](a____b) <configName> _cfg } // only base weapons, no accessories
    }
    ) <exitWith> {
    [_cfg] <call> <BIS_fnc_displayName>; // add the weapon with its displayname
    };
    "" // don't add
    },
    "Select Weapon"
    ] <call> BIS_fnc_configViewer;
    _cfgSelected [=](a___b) _return <param> [0, <configNull>];
    <systemChat> <str> [<configName> _cfgSelected, _cfgSelected];

### Additional Information

See also:
:   [BIS_fnc_animViewer](BIS_fnc_animViewer "BIS fnc animViewer") [BIS_fnc_help](BIS_fnc_help "BIS fnc help")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_configViewer&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_configViewer&oldid=348118>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")