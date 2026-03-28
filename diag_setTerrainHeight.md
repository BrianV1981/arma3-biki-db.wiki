From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

⚠

Only available in [Diagnostic](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") branch(es).

### Description

Description:
:   Changes the terrain height of the cell in which given position lies. This command is only available with [Arma 3: Diagnostics Exe](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe").

    [![](/wikidata/images/thumb/3/33/A3_diag_setTerrainHeight.png/350px-A3_diag_setTerrainHeight.png)](offline_stub)

    See [Example 1](#Example_1) for the code

    ⚠

    This causes an instant CTD when *position* is out of the map! (< 0 and/or > [worldSize](worldSize "worldSize"))

    🕖

    This information is **obsolete** as of Arma 3 v2.10. Reason: This command is subject to be removed and replaced with: [setTerrainHeight](setTerrainHeight "setTerrainHeight")

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")

### Syntax

Syntax:
:   position diag_setTerrainHeight height

Parameters:
:   position: [Position](Position "Position")
:   height: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _fnc_flattenTerrain [=](a___b)
    {
    <params> ["_start", "_a", "_b", "_h"];
    <for> "_xStep" <from> 0 <to> _a <do>
    {
    <for> "_yStep" <from> 0 <to> _b <do>
    {
    _start <vectorAdd> [_xStep, _yStep, 0] diag_setTerrainHeight _h;
    };
    };
    };
    <private> _desiredTerrainHeight [=](a___b) 150;
    [<getPosWorld> <player>, 50, 50, _desiredTerrainHeight] <spawn> _fnc_flattenTerrain;

### Additional Information

See also:
:   [diag_getTerrainHeight](diag_getTerrainHeight "diag getTerrainHeight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_setTerrainHeight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_setTerrainHeight&oldid=377518>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Diagnostic Branch](offline_stub "Category:Arma 3: Scripting Commands: Diagnostic Branch")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")