From Bohemia Interactive Community

(Redirected from [foreach](index "foreach"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Executes the given command(s) on every item of an [Array](Array "Array") or a [HashMap](HashMap "HashMap").

    [![Arma 2](/wikidata/images/thumb/9/97/Logo_A2.png/48px-Logo_A2.png)](offline_stub "Arma 2")

    Since Arma 2, the variable [_x](Magic_Variables#x "Magic Variables") is always [private](private "private") to the forEach block so it is safe to nest them (see [Example 8](#Example_8)).

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")[Arrays](offline_stub "Category:Command Group: Arrays")[HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   code forEach array

Parameters:
:   |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- |
    | Game | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") | [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") | [tkoh logo small.png](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") |
    | [String](String "String") support | Checked | | | Unchecked | | | |
    | [Code](Code "Code") support | Unchecked | Checked | | | | | |

    code: [String](String "String") only in Operation Flashpoint until v1.85 or [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/22px-Logo_A0.png)](offline_stub "Category:Introduced with Arma: Cold War Assault version 1.85") [1.85](offline_stub "Category:Introduced with Arma: Cold War Assault version 1.85 (page does not exist)") [Code](Code "Code") - available variables:

    * [_x](Magic_Variables#x "Magic Variables"): iterated item
    * [![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/22px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55") [1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55") [_forEachIndex](Magic_Variables#forEachIndex "Magic Variables"): item's index
:   array: [Array](Array "Array") - the array to iterate over

Return Value:
:   [Anything](Anything "Anything") - will return the value of last executed statement

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### Alternative Syntax

Syntax:
:   code forEach hashMap

Parameters:
:   code: [Code](Code "Code") - code applied to each key-value pair - available variables:

    * [_x](Magic_Variables#x "Magic Variables"): key
    * [_y](Magic_Variables#x "Magic Variables"): value
    * [_forEachIndex](Magic_Variables#forEachIndex "Magic Variables"): iteration number
:   hashMap : [HashMap](HashMap "HashMap") - the HashMap to iterate over

Return Value:
:   [Anything](Anything "Anything") - will return the value of last executed statement

### Examples

Example 1:
:   // SQF
    { [_x](Magic_Variables#x) <setDamage> 1 } forEach <units> <player>;

    ; SQS
    "_x setDammage 1" forEach <units> <player>

Example 2:
:   This command can also easily be used to execute a single command multiple times without respect to the array items - see also [for](for "for")

    { <player> <addMagazine> "30Rnd_556x45_Stanag" } forEach [1, 2, 3, 4];
    // equivalent to
    <for> "_i" <from> 1 <to> 4 <do> { <player> <addMagazine> "30Rnd_556x45_Stanag" };

Example 3:
:   You can also use multiple commands in the same block:

    {
    [_x](Magic_Variables#x) <setCaptive> <true>;
    <removeAllWeapons> [_x](Magic_Variables#x);
    <doStop> [_x](Magic_Variables#x);
    } forEach <units> <group> [this](Magic_Variables#this_2);

Example 4:
:   To get the index of a forEach loop, use [_forEachIndex](Magic_Variables#forEachIndex "Magic Variables"):

    { <systemChat> <str> [_forEachIndex](Magic_Variables#forEachIndex); } forEach ["a", "b", "c"]; // will return: "0", "1", "2" in systemChat messages

Example 5:
:   Iterating a [HashMap](HashMap "HashMap")'s [_forEachIndex](Magic_Variables#forEachIndex "Magic Variables"):

    // shows "0, k1, v1", "1, k2, v2" in systemChat messages
    {
    <systemChat> <format> ["%1, %2, %3", [_forEachIndex](Magic_Variables#forEachIndex), [_x](Magic_Variables#x), [_y](Magic_Variables#y)];
    } forEach <createHashMapFromArray> [
    ["k1", "v1"],
    ["k2", "v2"]
    ];

Example 6:
:   [findIf](findIf "findIf") equivalent for [HashMap](HashMap "HashMap"):

    <private> _resultKey [=](a___b) {
    <if> ([_y](Magic_Variables#y) <isEqualTo> "wantedValue") <exitWith> { [_x](Magic_Variables#x) };
    ""
    } forEach _hashmap;

Example 7:
:   Array is edited by reference:

    _arr1 [=](a___b) [1,2,3];
    _arr2 [=](a___b) [6,7,8];
    _arr3 [=](a___b) [0];
    { [_x](Magic_Variables#x) <set> [1, "changed"] } forEach [_arr1, _arr2, _arr3];
    // _arr1 = [1, "changed", 3]
    // _arr2 = [6, "changed", 8]
    // _arr3 = [0, "changed"]

Example 8:
:   {
    <private> _verticalValue [=](a___b) [_x](Magic_Variables#x); // needed, otherwise _horizontalValues' _x made this one inaccessible
    {
    [[_x](Magic_Variables#x), _verticalValue] <call> TAG_fnc_doSomething;
    } forEach _horizontalValues;
    } forEach _verticalValues;

### Additional Information

See also:
:   [Control Structures](Control_Structures "Control Structures") [for](for "for") [apply](apply "apply") [while](while "while") [select](select "select") [findIf](findIf "findIf") [count](count "count") [forEachReversed](forEachReversed "forEachReversed")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=forEach&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on Nov 28, 2017 - 13:46 (UTC)
:   Be careful when deleting ([deleteAt](deleteAt "deleteAt")) elements from an Array while you iterate over it.  
    [_forEachIndex](forEachIndex "forEachIndex") will not move to reflect your change.  
    The forEach code is doing the same as

    <private> [_forEachIndex](Magic_Variables#forEachIndex) [=](a___b) 0;
    <while> { [_forEachIndex](Magic_Variables#forEachIndex) [<](a_less_b) <count> _array } <do>
    {
    (_array <select> [_forEachIndex](Magic_Variables#forEachIndex)) <call> code;
    [_forEachIndex](Magic_Variables#forEachIndex) [=](a___b) [_forEachIndex](Magic_Variables#forEachIndex) [+](_) 1;
    };

    So if you delete your current element from the array the other elements will shift forward. Meaning you skip one element.  
    Example:

    _array [=](a___b) [1,2,3,4,5,6];
    { _array <deleteAt> [_forEachIndex](Magic_Variables#forEachIndex) } forEach _array;

    After the first iteration your Array will be [2,3,4,5,6] and the _forEachIndex will be 1.  
    So on next iteration you get the element at index 1 which will be 3. So you've just skipped the 2.  
    So in the end you will only iterate over 1, 3 and 6.

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Apr 02, 2023 - 09:04 (UTC)
:   Use new [forEachReversed](forEachReversed "forEachReversed") command for deleting array items with [deleteAt](deleteAt "deleteAt"). Check its examples for details.

Retrieved from "<https://community.bistudio.com/wiki?title=forEach&oldid=378167>"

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
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")