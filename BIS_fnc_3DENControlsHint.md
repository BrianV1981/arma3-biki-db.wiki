From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Used by Eden to display control hints for the current Eden operation as seen in the bottom right corner of the Editor display.

Execution:
:   [call](call "call")

Groups:
:   [Eden Editor](offline_stub "Category:Function Group: Eden Editor")

### Syntax

Syntax:
:   [mode] call BIS_fnc_3DENControlsHint

Parameters:
:   mode: [String](String "String") - **case-sensitive**, can be one of:

    * "show" - Shows controls hints
    * "hide" - Hides controls hints
    * "toggle" - Toggles controls hints

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ["toggle"] <call> BIS_fnc_3DENControlsHint; // toggle Eden controls hints

### Additional Information

See also:
:   [Eden Editor](offline_stub "Category:Eden Editor") [BIS_fnc_3DENCamera](BIS_fnc_3DENCamera "BIS fnc 3DENCamera") [BIS_fnc_3DENDiagCreateList](BIS_fnc_3DENDiagCreateList "BIS fnc 3DENDiagCreateList") [BIS_fnc_3DENDiagFonts](BIS_fnc_3DENDiagFonts "BIS fnc 3DENDiagFonts") [BIS_fnc_3DENDiagMouseControl](BIS_fnc_3DENDiagMouseControl "BIS fnc 3DENDiagMouseControl") [BIS_fnc_3DENDrawLocations](BIS_fnc_3DENDrawLocations "BIS fnc 3DENDrawLocations") [BIS_fnc_3DENEntityMenu](BIS_fnc_3DENEntityMenu "BIS fnc 3DENEntityMenu") [BIS_fnc_3DENExportAttributes](BIS_fnc_3DENExportAttributes "BIS fnc 3DENExportAttributes") [BIS_fnc_3DENExportOldSQM](BIS_fnc_3DENExportOldSQM "BIS fnc 3DENExportOldSQM") [BIS_fnc_3DENExportTerrainBuilder](BIS_fnc_3DENExportTerrainBuilder "BIS fnc 3DENExportTerrainBuilder") [BIS_fnc_3DENFlashlight](BIS_fnc_3DENFlashlight "BIS fnc 3DENFlashlight") [BIS_fnc_3DENGrid](BIS_fnc_3DENGrid "BIS fnc 3DENGrid") [BIS_fnc_3DENIntel](BIS_fnc_3DENIntel "BIS fnc 3DENIntel") [BIS_fnc_3DENInterface](BIS_fnc_3DENInterface "BIS fnc 3DENInterface") [BIS_fnc_3DENListLocations](BIS_fnc_3DENListLocations "BIS fnc 3DENListLocations") [BIS_fnc_3DENMissionPreview](BIS_fnc_3DENMissionPreview "BIS fnc 3DENMissionPreview") [BIS_fnc_3DENModuleDescription](BIS_fnc_3DENModuleDescription "BIS fnc 3DENModuleDescription") [BIS_fnc_3DENShowMessage](BIS_fnc_3DENShowMessage "BIS fnc 3DENShowMessage") [BIS_fnc_3DENStatusBar](BIS_fnc_3DENStatusBar "BIS fnc 3DENStatusBar") [BIS_fnc_3DENToolbar](BIS_fnc_3DENToolbar "BIS fnc 3DENToolbar") [BIS_fnc_3DENTutorial](BIS_fnc_3DENTutorial "BIS fnc 3DENTutorial") [BIS_fnc_3DENVisionMode](BIS_fnc_3DENVisionMode "BIS fnc 3DENVisionMode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_3DENControlsHint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2017-07-23 - 02:34 (UTC)

[Larrow](offline_stub "User:Larrow")
:   Although a lot of this function may be of no use to the end user there are a number of UINamespace variables a designer may find helpful
      
      
    **uiNamespace getVariable "BIS_fnc_3DENControlsHint_selected"**

    :   default - [0,[0,0,0,0,0,0],[[],[],[],[],[],[]]]

    * 0 - total number of selected Eden entities
    * 1 - count of selected Eden entities by type
      + 0 - units
      + 1 - groups
      + 2 - triggers
      + 3 - waypoints
      + 4 - logics/systems/modules
      + 5 - markers
    * 2 - same results as [get3DENSelected](get3DENSelected "get3DENSelected") "" . Which is the same order as above for counts

      
    **uiNamespace getVariable "BIS_fnc_3DENControlsHint_place"**

    :   default - ["", false]

    * 0 - Class name of current Eden entity being placed
    * 1 - true if class simulation type is a kind of vehicle

    :   :   ["car","carx","tank","tankx","helicopter","helicopterx",
        :   "helicopterrtd","airplane","airplanex","ship","shipx",
        :   "submarinex","hovercraftx","motorcycle","parachute","paraglide"]

      
    **uiNamespace getVariable "BIS_fnc_3DENControlsHint_mouseButtons"**

    :   default - [false, false]

    * 0 - left mouse button is down in Asset tree
    * 1 - right mouse button is down in Asset tree

      
    **uiNamespace getVariable "BIS_fnc_3DENControlsHint_connect"**

    :   default - ["", ""]

    * 0 - text description of current connection being made eg "Sync to"
    * 1 - config path to CfgWrapperUI cursor texture

      
    **uiNamespace getVariable "BIS_fnc_3DENControlsHint_pos"**

    :   default - [1.40902,1.37676,0.309598,0.401606] - may vary between different setups
    :   default position and size of Eden controls hint - [ctrlPosition](ctrlPosition "ctrlPosition")

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_3DENControlsHint&oldid=363834>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Eden Editor](offline_stub "Category:Function Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")