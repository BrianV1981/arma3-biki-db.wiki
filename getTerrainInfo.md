From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Returns the terrain heightmap information, as well as sea level offset (due to tides, if available).

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   getTerrainInfo

Return Value:
:   [Array](Array "Array") with [landGridWidth, landGridSize, terrainGridWidth, terrainGridSize, seaLevel]

    * landGridWidth: [Number](Number "Number") - width of each land grid, in meters
    * landGridSize: [Number](Number "Number") - number of land grid pixels
    * terrainGridWidth: [Number](Number "Number") width of each terrain grid, in meters (also known as "cell size")
    * terrainGridSize: [Number](Number "Number") - number of terrain grid pixels (also known as "heightmap resolution")
    * seaLevel: [Number](Number "Number") - sea level without waves. The value is 0 if tides are disabled.

    ⓘ

    * The result of landGridWidth * landGridSize and terrainGridWidth * terrainGridSize is always equal to the [worldSize](worldSize "worldSize").
    * "land grid" is used by the game for object placement (e.g. finding the [nearestObject](nearestObject "nearestObject")), dynamic simulation, etc.
    * "terrain grid" is the actual terrain, used to display the terrain, calculate [terrain height](getTerrainHeightASL "getTerrainHeightASL"), [surface normal](surfaceNormal "surfaceNormal"), etc.

### Examples

Example 1:
:   <private> _terrainInfo [=](a___b) getTerrainInfo; // Stratis: [32,256,4,2048,0]; Altis: [30,1024,7.5,4096,0]

Example 2:
:   [![](/wikidata/images/thumb/5/56/Terrain_grid_on_Stratis.jpg/300px-Terrain_grid_on_Stratis.jpg)](offline_stub)

    Terrain grid on Stratis

    // Draws a 20x20 terrain grid when clicking on the map
    // Each triangle of the terrain is formed by a diagonal
    // that starts from the top-left corner of the cell and ends at the bottom-right corner.
    // The green lines show the cell diagonals
    <onMapSingleClick> {
    getTerrainInfo <params> ["", "", "_cellsize", "_resolution"];
    gridLines [=](a___b) [];
    _pos <apply> { <floor> ([_x](Magic_Variables#x) [/](a___b) _cellsize) } <params> ["_x0", "_y0"];
    <for> "_x" <from> ((_x0 <-> 10) <max> 0) <to> ((_x0 [+](_) 10) <min> _resolution) <do>
    {
    <for> "_y" <from> ((_y0 <-> 10) <max> 0) <to> ((_y0 [+](_) 10) <min> _resolution) <do>
    {
    <private> _p1 [=](a___b) [[_x](Magic_Variables#x), [_y](Magic_Variables#y)] <vectorMultiply> _cellsize; // bottom-left corner
    <private> _p2 [=](a___b) [[_x](Magic_Variables#x), [_y](Magic_Variables#y) [+](_) 1] <vectorMultiply> _cellsize; // top-left corner
    <private> _p3 [=](a___b) [[_x](Magic_Variables#x) [+](_) 1, [_y](Magic_Variables#y)] <vectorMultiply> _cellsize; // bottom-right corner
    // Positions are AGL, and Z value of 0 is already at the terrain surface (except on water surface).
    // Just move them up a few centimeters so they're visible.
    _p1 <set> [2, 0.1];
    _p2 <set> [2, 0.1];
    _p3 <set> [2, 0.1];
    gridLines <pushBack> [_p1, _p2, [1,0,0,1]];
    gridLines <pushBack> [_p1, _p3, [1,0,0,1]];
    gridLines <pushBack> [_p2, _p3, [0,1,0,1]];
    };
    };
    <onEachFrame> {
    {
    <drawLine3D> [_x](Magic_Variables#x);
    } <forEach> gridLines;
    }
    };

### Additional Information

See also:
:   [getTerrainHeight](getTerrainHeight "getTerrainHeight") [setTerrainHeight](setTerrainHeight "setTerrainHeight") [worldSize](worldSize "worldSize")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getTerrainInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getTerrainInfo&oldid=377882>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")