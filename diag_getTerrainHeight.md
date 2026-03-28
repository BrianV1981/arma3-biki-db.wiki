From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") branch(es).

### Description

Description:
:   Returns terrain height at the specified location.

    ⓘ

    Unlike [getTerrainHeightASL](getTerrainHeightASL "getTerrainHeightASL") which returns the exact position's height, this commands returns the apex of the terrain polygon.

    🕖

    This information is **obsolete** as of Arma 3 v2.10. Reason: This command is subject to be removed and replaced with: [getTerrainHeight](getTerrainHeight "getTerrainHeight")

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")

### Syntax

Syntax:
:   diag_getTerrainHeight positionWorld

Parameters:
:   positionWorld: [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - position in world coordinates either in [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position")

Return Value:
:   [Number](Number "Number") - terrain height

### Examples

Example 1:
:   <private> _h [=](a___b) diag_getTerrainHeight <position> <player>;

### Additional Information

See also:
:   [diag_setTerrainHeight](diag_setTerrainHeight "diag setTerrainHeight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_getTerrainHeight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_getTerrainHeight&oldid=348945>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")