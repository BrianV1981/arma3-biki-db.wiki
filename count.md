From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Can be used to count:

    * The number of elements in an array (returns the already internally known array size)
    * The number of elements in an array matching the condition
    * The number of sub-entries in a config entry
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.28") [1.28](offline_stub "Category:Introduced with Arma 3 version 1.28") The number of characters in an ANSI string

      ⓘ

      If Unicode support is desired, see [forceUnicode](forceUnicode "forceUnicode").

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")[Strings](offline_stub "Category:Command Group: Strings")[Config](offline_stub "Category:Command Group: Config")[HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   count value

Parameters:
:   value: [String](String "String"), [Config](Config "Config"), [HashMap](HashMap "HashMap") or [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Number](Number "Number")

### Alternative Syntax

Syntax:
:   condition count array

Parameters:
:   condition: [Code](Code "Code") - condition that must return [true](true "true") for the tested element to be counted. The variable [_x](Magic_Variables#x "Magic Variables") will contain the currently tested element

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    If the provided array contains different data types, use [isEqualTo](isEqualTo "isEqualTo") for item comparison instead of [==](__ "==").
:   array: [Array](Array "Array") of [Anything](Anything "Anything")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   count [0, 0, 1, 2]; // returns 4
    count <units> <group> <player>; // returns number of units in player group

Example 2:
:   <private> _cnt [=](a___b) { [_x](Magic_Variables#x) [==](a____b) 4 } count [1, 9, 8, 3, 4, 4, 4, 5, 6]; // returns 3
    _cnt [=](a___b) { <alive> [_x](Magic_Variables#x) } count <allUnits>; // returns the number of alive units

Example 3:
:   <private> _cnt [=](a___b) count (<configFile> [>>](config_greater_greater_name) "CfgVehicles");

Example 4:
:   <hint> <str> count "japa is the man!"; // 16

Example 5:
:   <hint> <format> ["There are %1 elements in the provided hashmap", count _myHashMap];

### Additional Information

See also:
:   [apply](apply "apply") [select](select "select") [in](in "in") [find](find "find") [countFriendly](countFriendly "countFriendly") [countEnemy](countEnemy "countEnemy") [countUnknown](countUnknown "countUnknown") [countSide](countSide "countSide") [countType](countType "countType") [findIf](findIf "findIf") [forceUnicode](forceUnicode "forceUnicode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=count&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 03, 2006 - 14:27 (UTC)
:   *Notes from before the conversion:*  
    Use this to calculate how many "M16" mags a soldier has left.

    { [_x](Magic_Variables#x) [==](a____b) "M16" } count <magazines> soldier1;

    Take care when using count to determine how many units are left alive in a group: count units [group](group "group") [player](player "player") or count units groupname Will return the number of units the leader of the group thinks are alive. If some units have been killed out of sight of other members of the group then it may take sometime for this to be the actual numbers in the group. To determine exactly how many units are really alive in a group use:

    { <alive> [_x](Magic_Variables#x) } count <units> <group> <player>;

    or

    { <alive> [_x](Magic_Variables#x) } count <units> groupname;

[Heeeere's Johnny!](offline_stub "User:Heeeere's Johnny!") - [c](offline_stub "Special:Contributions/Heeeere's Johnny!")
:   Posted on Dec 15, 2014 - 00:01 (UTC)
:   *count* can be (ab)used for a very fast and simple check if at least one element in an array fulfills a certain condition:

    <if> ({ <if> (/* _x fulfills condition */) <exitWith> {1}; <false> } count _array <isEqualTo> 1) <then>
    {
    // do whatever here
    };

    This code will exit the *count* loop as soon as it finds an element fulfilling the condition, leaving the *count* with the value of 1, hence make the larger if-condition be *true*.  
    If no array element fulfills the condition, the *count* will be 0 and the if-condition will be *false*.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Dec 29, 2014 - 21:23 (UTC)
:   Quit loop at first fulfilled condition (same as above but faster):

    {
    <if> ([_x](Magic_Variables#x) [==](a____b) 4) <exitWith> {
    // do something when we reach 4
    }
    } count [1,2,3,4,5,6];

[Heeeere's Johnny!](offline_stub "User:Heeeere's Johnny!") - [c](offline_stub "Special:Contributions/Heeeere's Johnny!")
:   Posted on Jan 02, 2015 - 22:32 (UTC)
:   Using [exitWith](exitWith "exitWith") inside a **count** loop will overwrite the default functionality and make **count** return whatever the **exitWith** returns:

    _result [=](a___b) {
    <if> ([_x](Magic_Variables#x) <isEqualTo> 3) <exitWith> { "Hello" }
    } count [1,2,3,4,5];
    // _result = "Hello"

[Ebay](offline_stub "User:Ebay") - [c](offline_stub "Special:Contributions/Ebay")
:   Posted on Aug 22, 2016 - 19:41 (UTC)
:   With the alternative syntax each iteration should result in an interior return of bool or nothing. Example:

    <createDialog> "RscFunctionsViewer";
    { <lbAdd> [292901, [_x](Magic_Variables#x)]; } count ["first", "second", "third"];

    [lbAdd](lbAdd "lbAdd") returns a number, so this throws "Error Type Number, expected Bool". Tested in A2OA 1.63.131129

Retrieved from "<https://community.bistudio.com/wiki?title=count&oldid=377184>"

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
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")