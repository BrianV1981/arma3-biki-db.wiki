From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Overrides group params from CfgORBAT. See [ORBAT Viewer](ORBAT_Viewer "ORBAT Viewer") for a detailed explanation.

Execution:
:   [call](call "call")

Groups:
:   [Strategic](offline_stub "Category:Function Group: Strategic")

### Syntax

Syntax:
:   [target, idType, size, type, side, name, shortName, texture, textSizeCoef, insignia, textColour, commName, commRank, description, assets] call BIS_fnc_ORBATSetGroupParams

Parameters:
:   target: [Config](Config "Config") - path to class in CfgORBAT
:   idType: [Number](Number "Number") or [String](String "String") - ID Type (e.g. 1 to result in "1st", or a specific string)
:   size: [String](String "String") - size as a class from CfgChainOfCommand > Sizes (e.g., "Platoon")
:   type: [String](String "String") - type as a class from CfgChainOfCommand > Types (e.g., "Infantry")
:   side: [String](String "String") - side as a class from CfgChainOfCommand > Sides (e.g., "West")
:   name: [String](String "String") - name. Passed arguments are: %1 - ID, %2 - type, %3 - size)
:   shortName: [String](String "String") - short name. Passed arguments are: %1 - ID, %2 - type, %3 - size)
:   texture: [String](String "String") - texture. Can be link to a file or a class from CfgMarkers
:   textSizeCoef: [Number](Number "Number") - texture size coeficient. 1 is the default size
:   insignia: [String](String "String") - insignia displayed in tooltip and in the ORBAT viewer background
:   textColour: [Array](Array "Array") - texture color in format RGBA
:   commName: [String](String "String") - commander name. Can be the name directly or a class from CfgWorlds > GenericNames
:   commRank: [String](String "String") - commander rank
:   description: [String](String "String") - description shown in tooltip
:   assets: [Array](Array "Array") of [Arrays](Array "Array") in format [vehicleClass, count]:

    * vehicleClass: [String](String "String") - vehicle class name
    * count: [Number](Number "Number") - quantity of vehicles

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [
    <configFile> [>>](config_greater_greater_name) "CfgORBAT" [>>](config_greater_greater_name) "BIS" [>>](config_greater_greater_name) "B_1_A_1",
    1,
    "Platoon",
    "Infantry",
    "West",
    "Name: %1 %2 %3",
    "Short Name: %1 %2 %3",
    "b_air",
    3,
    "\A3\Air_F_EPB\Heli_Light_03\data\UI\Heli_Light_03_CA.paa",
    [0,0,0,1],
    "Commander Name",
    "General",
    "Description",
    [["B_MRAP_01_F",5]]
    ] <call> BIS_fnc_ORBATSetGroupParams;

### Additional Information

See also:
:   [ORBAT Viewer](ORBAT_Viewer "ORBAT Viewer") [BIS_fnc_ORBATAddGroupOverlay](BIS_fnc_ORBATAddGroupOverlay "BIS fnc ORBATAddGroupOverlay") [BIS_fnc_ORBATAnimate](BIS_fnc_ORBATAnimate "BIS fnc ORBATAnimate") [BIS_fnc_ORBATConfigPreview](BIS_fnc_ORBATConfigPreview "BIS fnc ORBATConfigPreview") [BIS_fnc_ORBATGetGroupParams](BIS_fnc_ORBATGetGroupParams "BIS fnc ORBATGetGroupParams") [BIS_fnc_ORBATOpen](BIS_fnc_ORBATOpen "BIS fnc ORBATOpen") [BIS_fnc_ORBATRemoveGroupOverlay](BIS_fnc_ORBATRemoveGroupOverlay "BIS fnc ORBATRemoveGroupOverlay") [BIS_fnc_ORBATSetGroupFade](BIS_fnc_ORBATSetGroupFade "BIS fnc ORBATSetGroupFade") [BIS_fnc_ORBATTooltip](BIS_fnc_ORBATTooltip "BIS fnc ORBATTooltip")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_ORBATSetGroupParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_ORBATSetGroupParams&oldid=349199>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strategic](offline_stub "Category:Function Group: Strategic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")