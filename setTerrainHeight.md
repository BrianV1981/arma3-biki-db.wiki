From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set the current terrain's altitude on provided location(s).

    ⚠

    * Heightmap changes:
      + are internally converted (rounded) to heightmap coordinates
      + are stored in the JIP queue
      + are **not** removed from the JIP queue if the values are set back to terrain's default value
      + are updated in the JIP queue for updated positions **if** the same group of positions are edited (order does not matter, but amount does);  
        editing positions by terrain *sections* is good for multiplayer optimisation (see [Example 2](#Example_2))
      + are **not** updated and sent twice (old one then new one) if position edits are not exactly the same (see point above and [Example 2](#Example_2)).
    * Edited terrain heights are **not** saved inside savegames, they need to be restored manually on savegame load.
    * Known issues:
      + Terrain sections can become invisible if the change is too extreme
      + Walking on the edge of extreme height changes can catapult the player away

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   setTerrainHeight [positionAndAltitudeArray, adjustObjects]

Parameters:
:   positionAndAltitudeArray: [Array](Array "Array") of [PositionASL](Position#PositionASL "Position") - [[x1, y1, newASLHeight1], [x2, y2, newASLHeight2], ...]
:   adjustObjects: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if true then objects on modified points are moved up/down to keep the same ATL height

    ⚠

    **All** objects above modified terrain will be adjusted, even flying ones.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _fnc_flattenTerrain [=](a___b)
    {
    <params> ["_start", "_a", "_b", "_h"];
    <private> _newPositions [=](a___b) [];
    <for> "_xStep" <from> 0 <to> _a <do>
    {
    <for> "_yStep" <from> 0 <to> _b <do>
    {
    <private> _newHeight [=](a___b) _start <vectorAdd> [_xStep, _yStep, 0];
    _newHeight <set> [2, _h];
    _newPositions <pushBack> _newHeight;
    };
    };
    _newPositions;
    };
    <private> _desiredTerrainHeight [=](a___b) 150;
    <private> _positionsAndHeights [=](a___b) [<getPosWorld> <player>, 50, 50, _desiredTerrainHeight] <call> _fnc_flattenTerrain;
    setTerrainHeight [_positionsAndHeights, <true>];

Example 2:
:   Bad example:

    // first update
    setTerrainHeight [[[1000, 1000, 25], [1005, 1000, 25], [1000, 1005, 25], [1005, 1005, 25]]];
    // second update - this will make the JIP queue keep both messages
    setTerrainHeight [[[1005, 1000, 50]]];

    Good example:

    // first update
    setTerrainHeight [[[1000, 1000, 25], [1005, 1000, 25], [1000, 1005, 25], [1005, 1005, 25]]];
    // second update - this will update the JIP queue properly
    setTerrainHeight [[[1000, 1000, 25], [1005, 1000, 50], [1000, 1005, 25], [1005, 1005, 25]]];

### Additional Information

See also:
:   [getTerrainInfo](getTerrainInfo "getTerrainInfo") [getTerrainHeight](getTerrainHeight "getTerrainHeight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTerrainHeight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setTerrainHeight&oldid=377594>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")