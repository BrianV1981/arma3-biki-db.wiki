From Bohemia Interactive Community

(Redirected from [in location](index "in location"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Checks whether value is in array, unit is in vehicle, position is inside location or ANSI string is part of other ANSI string. If Unicode support is desired, see [forceUnicode](forceUnicode "forceUnicode").

    ⓘ

    [String](String "String") comparison is case-sensitive (see Examples **2** and **6**).

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Arrays](offline_stub "Category:Command Group: Arrays")[Locations](offline_stub "Category:Command Group: Locations")[HashMap](offline_stub "Category:Command Group: HashMap")[Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax 1

Syntax:
:   value in array

Parameters:
:   value: [Anything](Anything "Anything") - any value (cannot match [Array](Array "Array") before Arma 3)
:   array: [Array](Array "Array") - array of values

Return Value:
:   [Boolean](Boolean "Boolean")

### Syntax 2

Syntax:
:   unit in vehicle

Parameters:
:   unit: [Object](Object "Object") - [alive](alive "alive") unit
:   vehicle: [Object](Object "Object") - entity vehicle

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

### Syntax 3

Syntax:
:   position in location

Parameters:
:   position: [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position")
:   location: [Location](Location "Location")

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

### Syntax 4

Syntax:
:   needle in haystack

Parameters:
:   needle: [String](String "String") - string to search **for**
:   haystack: [String](String "String") - string to search **in**

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Syntax 5

Syntax:
:   key in hashMap

Parameters:
:   key: [HashMapKey](HashMapKey "HashMapKey")
:   hashMap : [HashMap](HashMap "HashMap")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   1 in [0, 1, 2]; // true

Example 2:
:   <private> _myArray [=](a___b) ["Aaa", "AAa", "AAA"];
    "aaa" in _myArray; // false
    "AAa" in _myArray; // true
    // Case-insensitive alternatives:
    _myArray <findIf> { [_x](Magic_Variables#x) [==](a____b) "aaa"; } [!=](a____b) -1; // true
    ({
    <if> ([_x](Magic_Variables#x) [==](a____b) "aaa") <exitWith> { [_forEachIndex](Magic_Variables#forEachIndex) };
    -1
    } <forEach> _myArray) [!=](a____b) -1; // true, less performant but valid before the introduction of the findIf command
    { <if> ([_x](Magic_Variables#x) [==](a____b) "aaa") <exitWith> { 1 } } <count> _myArray [>](a_greater_b) 0; // true
    { [_x](Magic_Variables#x) [==](a____b) "aaa"; } <count> _myArray [>](a_greater_b) 0; // true, worst performance, only option available in OFP

Example 3:
:   [1,2,3] in [[1,2,3], [4,5,6]]; // true - Arma 3 only

Example 4:
:   <private> _isInCar [=](a___b) <player> in Car;

Example 5:
:   <private> _isInside [=](a___b) [1000,2000,0] in MyLocation;

Example 6:
:   <private> _isInString [=](a___b) "foo" in "foobar"; // true
    _isInString [=](a___b) "Foo" in "foobar"; // false

Example 7:
:   <private> _onFoot [=](a___b) _unit in _unit;

    Other options:

    <private> _onFoot [=](a___b) <vehicle> _unit [==](a____b) _unit;

    <private> _onFoot [=](a___b) <isNull> <objectParent> _unit;

### Additional Information

See also:
:   [inPolygon](inPolygon "inPolygon") [inArea](inArea "inArea") [find](find "find") [findIf](findIf "findIf") [toArray](toArray "toArray") [forceUnicode](forceUnicode "forceUnicode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=in&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2019-10-08 - 21:08 (UTC)

[Lou Montana](offline_stub "User:Lou Montana")
:   *From a description note:*  
    *<unit>* in *<vehicle>* literally does this: [vehicle](vehicle "vehicle") <unit> == <vehicle>. If *<vehicle>* is the same as *<unit>* the expression will return [true](true "true") for when the *<unit>* is on foot and [false](false "false") for when *<unit>* is in vehicle (see example **7** & **8**).

Retrieved from "<https://community.bistudio.com/wiki?title=in&oldid=377765>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")