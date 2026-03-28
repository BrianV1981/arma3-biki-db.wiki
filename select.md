From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Selects an element from an array, config entry from [Config](Config "Config") or substring from a string or a range from an array.

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")[Strings](offline_stub "Category:Command Group: Strings")[Config](offline_stub "Category:Command Group: Config")

### Syntax 1

Syntax:
:   array select index

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   index: [Number](Number "Number") - index 0 denotes the first element, 1 the second, etc. If index has decimal places it gets rounded down for fractions less than or equal .5, otherwise it gets rounded up.  
    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") negative index can be used to select from the end of the array, i.e. -1 means last array element.

Return Value:
:   [Anything](Anything "Anything") - a reference to the array element given by its index

    ⚠

    When the index equals the size of the array, there is no error for out of range selection and [nil](nil "nil") is returned - see [Example 8](#Example_8).

### Syntax 2

Syntax:
:   array select boolean

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   boolean: [Boolean](Boolean "Boolean") - [false](false "false") selects the **first** element of the [Array](Array "Array"), [true](true "true") the **second** one

Return Value:
:   [Anything](Anything "Anything") - a reference to the array element

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

### Syntax 3

Syntax:
:   config select index

Parameters:
:   config: [Config](Config "Config")
:   index: [Number](Number "Number") - index 0 denotes the first element, 1 the second, etc. If index has decimal places it gets rounded down for fractions less than or equal .5, otherwise it gets rounded up

Return Value:
:   [Config](Config "Config")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.28") [1.28](offline_stub "Category:Introduced with Arma 3 version 1.28")

### Syntax 4

Syntax:
:   string select [start, length]

Parameters:
:   string: [String](String "String")
:   start: [Number](Number "Number") - string position to start selection from. 0 denotes the first character of the string, 1 the second, etc. If passed number has decimal places it gets rounded down for fractions less than or equal .5, otherwise it gets rounded up
:   length: [Number](Number "Number") - (Optional, default *string*'s length) number of characters to select

Return Value:
:   [String](String "String")

    ⓘ

    Substring version of select operates with the ANSI charset; if Unicode support is desired, see [forceUnicode](forceUnicode "forceUnicode").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

### Syntax 5

Syntax:
:   array select [start, count]

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   start: [Number](Number "Number") - array index to start selection from
:   count: [Number](Number "Number") - (Optional after [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")) number of array elements to select. If the selected range exceeds source array boundaries, selection will be made up to the last element of the array.

    ⓘ

    Since v2.14 'count' is optional, if omitted the selection is made from *start* until the end of the array.

Return Value:
:   [Array](Array "Array") - a new array from selection

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

### Syntax 6

Syntax:
:   array select expression

Parameters:
:   array: [Array](Array "Array") of [Anything](Anything "Anything")
:   expression: [Code](Code "Code") - expression that is expected to return [Boolean](Boolean "Boolean") or [Nothing](Nothing "Nothing").
    If [true](true "true") is returned, the original array value of currently tested element [_x](Magic_Variables#x "Magic Variables") will be added to the output array

Return Value:
:   [Array](Array "Array") - a new array of all elements from the original array that satisfied expression condition

### Examples

Example 1:
:   ["a", "b", "c", "d"] select 2; // result is "c"
    <position> <player> select 2; // result is Z coordinate of player position

Example 2:
:   ["", <currentWeapon> <player>] select <alive> <player>; // if player is dead, "" is selected

Example 3:
:   (<configFile> [>>](config_greater_greater_name) "cfgVehicles" [>>](config_greater_greater_name) <typeOf> <vehicle> <player> [>>](config_greater_greater_name) "Turrets") select 0 [>>](config_greater_greater_name) "gunnerAction";

Example 4:
:   <hint> <str> ("japa is the man!" select [8]); // the man!
    <hint> <str> ("japa is the man!" select [0, 7]); // japa is

Example 5:
:   <hint> <str> ([1,2,3,4,5,6] select [1, 4]); // [2,3,4,5]

Example 6:
:   _even [=](a___b) [1,2,3,4,5,6,7,8,9,0] select { [_x](Magic_Variables#x) [%](a___b) 2 [==](a____b) 0 }; // returns [2, 4, 6, 8, 0]

Example 7:
:   JavaScript endsWith() alternative:

    <private> _fnc_endsWith [=](a___b)
    {
    <params> ["_string", "_endswith"];
    _string select [<count> _string <-> <count> _endswith] <isEqualTo> _endswith
    };
    ["Arma 3", "3"] <call> _fnc_endsWith; // true
    ["Arma 3", "4"] <call> _fnc_endsWith; // false

Example 8:
:   select index traps:

    <private> _array [=](a___b) ["a", "b", "c", "d"];
    _array select 0; // "a"
    _array select 3; // "d"
    _array select 4; // nil - no error shown
    _array select 5; // error
    // can sometimes be useful
    <private> _firstEnemyNearMe [=](a___b) <units> <opfor> select { <player> <distance> [_x](Magic_Variables#x) [<](a_less_b) 10 } select 0; // nil if no enemies nearby
    <if> (<isNil> "_firstEnemyNearMe") <exitWith> { <systemChat> "no enemy found" };
    <systemChat> <format> ["enemy found: %1", <name> _firstEnemyNearMe];
    // get the last element properly
    _array select (<count> _array); // wrong - nil is returned
    _array select (<count> _array <-> 1); // correct - "d" is returned

Example 9:
:   [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") -1 can be used to select the last element of an array.

    <private> _array [=](a___b) [1, 2, 3, 4, 5];
    <hint> <str> (_array select -1); // 5

### Additional Information

See also:
:   [#](a_hash_b "a hash b") [selectRandom](selectRandom "selectRandom") [selectRandomWeighted](selectRandomWeighted "selectRandomWeighted") [set](set "set") [resize](resize "resize") [reverse](reverse "reverse") [in](in "in") [find](find "find") [findIf](findIf "findIf") [toArray](toArray "toArray") [toString](toString "toString") [forEach](forEach "forEach") [count](count "count") [deleteAt](deleteAt "deleteAt") [deleteRange](deleteRange "deleteRange") [append](append "append") [sort](sort "sort") [param](param "param") [params](params "params") [splitString](splitString "splitString") [joinString](joinString "joinString") [pushBack](pushBack "pushBack") [pushBackUnique](pushBackUnique "pushBackUnique") [apply](apply "apply") [forceUnicode](forceUnicode "forceUnicode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=select&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[General Barron](offline_stub "User:General Barron") - [c](offline_stub "Special:Contributions/General Barron")
:   Posted on Mar 03, 2009 - 02:02 (UTC)
:   When combined with the [count](count "count") command, this can be used to read all entries out of a config; even when you don't know exactly how many entries there will be.
    See the notes under [count](count "count") for more info.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 28, 2013 - 00:53 (UTC)
:   Rounding of fractions with select is not the same as when you use [round](round "round") command:

    _roundThis [=](a___b) 0.5;
    <hint> <str> ([0,1] select _roundThis); // 0
    <hint> <str> ([0,1] select <round> _roundThis); // 1

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Jul 14, 2016 - 04:18 (UTC)
:   You can substract array from array using select:

    _array [=](a___b) [[1], [2], [3]];
    _sub [=](a___b) [2];
    _array <-> _sub; // [[1], [2], [3]]
    _array select { [!](__a)([_x](Magic_Variables#x) <isEqualTo> _sub) }; // [[1], [3]]
    [[1],[2],[2],[2],[2],[3]] select { [!](__a)([_x](Magic_Variables#x) <isEqualTo> _sub) }; // [[1], [3]]

[Commy2](offline_stub "User:Commy2") - [c](offline_stub "Special:Contributions/Commy2")
:   Posted on Nov 12, 2016 - 22:36 (UTC)
:   It is not safe to escape the code block of alternative syntax #5 with [exitWith](exitWith "exitWith"), [breakOut](breakOut "breakOut") etc:

    x3 [=](a___b) [1,2,3,4,5] select {
    <if> ([_x](Magic_Variables#x) [==](a____b) 3) <exitWith>
    {
    <false>;
    };
    <true>
    };
    // could be expected to be: x3 = [1,2,4,5]
    // actual result: x3 = false

[Igneous01](offline_stub "User:Igneous01") - [c](offline_stub "Special:Contributions/Igneous01")
:   Posted on Feb 14, 2017 - 16:26 (UTC)
:   [Syntax 5](#Syntax_5) is the equivalent of passing in a predicate that returns a boolean. In SQF, a piece of code will always return what the last executed command returned.

    myAliveUnits [=](a___b) <allUnits> select { <alive> [_x](Magic_Variables#x) }; // alive returns a boolean, the last statement run was alive _x,
    // therefore this piece of code will return a true/false to the select command
    myEastGroups [=](a___b) <allGroups> select { <side> [_x](Magic_Variables#x) [==](a____b) <east> }; // returns all east groups
    my4ManGroups [=](a___b) <allGroups> select { <count> <units> [_x](Magic_Variables#x) [==](a____b) 4 }; // returns all groups that have 4 men in them
    unitsThatDetectedMe [=](a___b) <allUnits> select { [_x](Magic_Variables#x) <knowsAbout> <player> [>](a_greater_b) 0.1 }; // returns a list of units that have detected the player

Retrieved from "<https://community.bistudio.com/wiki?title=select&oldid=377134>"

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
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")