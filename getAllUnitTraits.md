From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns unit traits (native or set by [setUnitTrait](setUnitTrait "setUnitTrait")).

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getAllUnitTraits unit

Parameters:
:   unit: [Object](Object "Object") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") [String](String "String") - a unit or a class name

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [name, value]

    * name: [String](String "String") - trait's name
    * value [String](String "String") or [Boolean](Boolean "Boolean") - trait's value

### Examples

Example 1:
:   <private> _playerTraits [=](a___b) getAllUnitTraits <player>;
    /*
    Could return something like this:
    [
    ["Medic", false],
    ["Engineer", false],
    ["ExplosiveSpecialist", false],
    ["UavHacker", false],
    ["CamouflageCoef", 1],
    ["AudibleCoef", 1],
    ["LoadCoef", 1],
    ["test", "custom"]
    ]
    */

Example 2:
:   <private> _unitTraits [=](a___b) getAllUnitTraits _unit;
    <private> _indexes [=](a___b) [_unitTraits, "Medic"] <call> <BIS_fnc_findNestedElement>;
    <private> _unitCanHeal [=](a___b) _unitTraits <select> (_indexes <select> 0) <select> 1;

Example 3:
:   Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18"):

    <hint> <str> getAllUnitTraits "O_Engineer_F";
    /*
    [
    ["Medic", false],
    ["Engineer", true],
    ["ExplosiveSpecialist", true],
    ["UavHacker", false],
    ["CamouflageCoef", 1],
    ["AudibleCoef", 1],
    ["LoadCoef", 1]
    ]
    */

### Additional Information

See also:
:   [getUnitTrait](getUnitTrait "getUnitTrait") [setUnitTrait](setUnitTrait "setUnitTrait")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getAllUnitTraits&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[BrettMayson](offline_stub "User:BrettMayson") - [c](offline_stub "Special:Contributions/BrettMayson")
:   Posted on Nov 27, 2023 - 02:54 (UTC)
:   Local argument assumed, needs confirmation

Retrieved from "<https://community.bistudio.com/wiki?title=getAllUnitTraits&oldid=377673>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")