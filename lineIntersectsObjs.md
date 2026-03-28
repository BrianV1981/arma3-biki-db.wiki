From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.10") [1.10](offline_stub "Category:Introduced with Arma 3 version 1.10")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns a list of objects intersected by the line from *begPos* to *endPos*. Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20"), there is an alternative syntax that does multiple checks in parallel, faster than multiple calls.

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   lineIntersectsObjs [begPos, endPos, ignoreObj1, ignoreObj2, sortByDistance, flags]

Parameters:
:   begPos: [PositionASL](Position#PositionASL "Position") - virtual line start
:   endPos: [PositionASL](Position#PositionASL "Position") - virtual line end
:   ignoreObj1: [Object](Object "Object") - (Optional) - object to ignore
:   ignoreObj2: [Object](Object "Object") - (Optional) - object to ignore
:   sortByDistance: [Boolean](Boolean "Boolean") - (Optional) - [true](true "true"): furthest object first, closest object last; [false](false "false"): unsorted
:   flags: [Number](Number "Number") - (Optional)

    * 1 - CF_ONLY_WATER
    * 2 - CF_NEAREST_CONTACT
    * 4 - CF_ONLY_STATIC
    * 8 - CF_ONLY_DYNAMIC
    * 16 - CF_FIRST_CONTACT
    * 32 - CF_ALL_OBJECTS (Usable only with CF_FIRST_CONTACT and it will check one contact per object)

    Flags can be combined: 2 + 4 = 6 is CF_NEAREST_OBJECT + CF_ONLY_STATIC

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object") - intersecting objects

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Alternative Syntax

Syntax:
:   lineIntersectsObjs [[element1, element2, ...]]

Parameters:
:   elementN: [Array](Array "Array") with [begPos, endPos, ignoreObj1, ignoreObj2, sortByDistance, flags]

    * begPos: [PositionASL](Position#PositionASL "Position") - virtual line start
    * endPos: [PositionASL](Position#PositionASL "Position") - virtual line end
    * ignoreObj1: [Object](Object "Object") - (Optional) - object to ignore
    * ignoreObj2: [Object](Object "Object") - (Optional) - object to ignore
    * sortByDistance: [Boolean](Boolean "Boolean") - (Optional) - [true](true "true"): furthest object first, closest object last; [false](false "false"): unsorted
    * flags: [Number](Number "Number") - (Optional)
      + 1 - CF_ONLY_WATER
      + 2 - CF_NEAREST_CONTACT
      + 4 - CF_ONLY_STATIC
      + 8 - CF_ONLY_DYNAMIC
      + 16 - CF_FIRST_CONTACT
      + 32 - CF_ALL_OBJECTS (Usable only with CF_FIRST_CONTACT and it will check one contact per object)

    Flags can be combined: 2 + 4 = 6 is CF_NEAREST_OBJECT + CF_ONLY_STATIC

Return Value:
:   [Array](Array "Array") with [result1, result2, ...] - each result is an [Array](Array "Array") of intersecting objects for the Nth element

### Examples

Example 1:
:   data [=](a___b) [];
    displayFunction [=](a___b) {
    {
    data <set> [_foreachindex, lineIntersectsObjs [<eyePos> <player>, <ATLToASL> <screenToWorld> [0.5, 0.5], <objNull>, <objNull>, <false>, [_x](Magic_Variables#x)]];
    } <forEach> [1, 2, 4, 8, 16, 32];
    <hintSilent> <format> ["ONLY_WATER: %1\nNEAREST_CONTACT: %2\nONLY_STATIC: %3\nONLY_DYNAMIC: %4\nFIRST_CONTACT: %5\nALL_OBJECTS: %6",
    data <select> 0, data <select> 1, data <select> 2, data <select> 3, data <select> 4, data <select> 5];
    };
    ["sample_id", "onEachFrame", "displayFunction"] <call> <BIS_fnc_addStackedEventHandler>;
    // example display objects' array in the middle of the screen sorted by 6 flags

Example 2:
:   Alternative syntax to check intersections in parallel:

    <private> _enemies [=](a___b) <units> <opfor>;
    <private> _enemyDataArray [=](a___b) _enemies <apply> { [<eyePos> <player>, <aimPos> [_x](Magic_Variables#x), <player>, [_x](Magic_Variables#x), <true>] };
    <private> _result [=](a___b) lineIntersectsObjs [_enemyDataArray];

### Additional Information

See also:
:   [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [lineIntersects](lineIntersects "lineIntersects") [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") [terrainIntersectAtASL](terrainIntersectAtASL "terrainIntersectAtASL") [terrainIntersect](terrainIntersect "terrainIntersect") [intersect](intersect "intersect") [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lineIntersectsObjs&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Mar 29, 2016 - 06:07 (UTC)
:   Distance sorting is relative to object model center, and not intersect position.

Retrieved from "<https://community.bistudio.com/wiki?title=lineIntersectsObjs&oldid=377627>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.10](offline_stub "Category:Introduced with Arma 3 version 1.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")