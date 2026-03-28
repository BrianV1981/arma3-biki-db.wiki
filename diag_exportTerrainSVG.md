From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") branch(es).

### Description

Description:
:   [![](/wikidata/images/thumb/0/04/A3_diag_exportTerrainSVG_Example.jpg/400px-A3_diag_exportTerrainSVG_Example.jpg)](offline_stub)

    Highly detailed map of [Stratis](Stratis "Stratis")

    Like the old [TOPOGRAPHY](Arma_3__Cheats#TOPOGRAPHY "Arma 3: Cheats") cheat code, exports terrain, but in modern SVG format instead of the proprietary EMF format.

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")

### Syntax

Syntax:
:   diag_exportTerrainSVG [filePath, drawLocationNames, drawGrid, drawCountlines, drawTreeObjects, drawMountainHeightpoints, simpleRoads]

Parameters:
:   filePath: [String](String "String") - path on disk. File name and extension have to be included
:   drawLocationNames: [Boolean](Boolean "Boolean") - whether or not to draw location names
:   drawGrid: [Boolean](Boolean "Boolean") - whether or not to draw grid
:   drawCountlines: [Boolean](Boolean "Boolean") - whether or not to count lines
:   drawTreeObjects: [Boolean](Boolean "Boolean") - whether or not to draw trees
:   drawMountainHeightpoints: [Boolean](Boolean "Boolean") - whether or not to draw mountain height spots
:   simpleRoads: [Boolean](Boolean "Boolean") - simplify roads. Draw roads as one long polyline instead of separate segments. Uses average road width as overall width

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   diag_exportTerrainSVG ["C:\Users\USERNAME\Desktop\Stratis_Map.svg", <true>, <true>, <true>, <true>, <true>, <false>]; // replace USERNAME with your username!

### Additional Information

See also:
:   [Arma 3: Diagnostics Exe](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_exportTerrainSVG&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_exportTerrainSVG&oldid=349370>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")