From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.56") [0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")

Hover & click on the images for description

### Description

Description:
:   Compiles an expression / takes an existing [HashMap](HashMap "HashMap") and makes it final, preventing it from being modified or overwritten (by [=](_ "=") assignation, [publicVariable](publicVariable "publicVariable"), [set](set "set") or any other command).

    ⓘ

    This feature is only available in the retail version of Arma 3.

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   compileFinal expression

Parameters:
:   expression: [String](String "String"), [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [Code](Code "Code") or [HashMap](HashMap "HashMap")

Return Value:
:   [Code](Code "Code") or [HashMap](HashMap "HashMap")

### Examples

Example 1:
:   _myCode [=](a___b) compileFinal "a = a + 1";
    <call> _myCode;
    // repeated compile won't have any effect
    _myCode [=](a___b) compileFinal "a = a + 2";

Example 2:
:   // duplicate code will be final as well
    _myDuplicateCode [=](a___b) _myCode;
    // an alternative is to copy str'd code (since Arma 3 v2.02)
    <private> _myNonFinalCopy [=](a___b) <compile> <toString> _myCode;

Example 3:
:   // since Arma 3 v2.14
    <private> _readonlyCode [=](a___b) compileFinal { <systemChat> "Hello World!"; };
    <private> _readonlyHashMap [=](a___b) compileFinal _myHashMap;

### Additional Information

See also:
:   [compile](compile "compile") [compileScript](compileScript "compileScript") [isFinal](isFinal "isFinal") [call](call "call") [spawn](spawn "spawn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=compileFinal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev01](offline_stub "User:AgentRev01") - [c](offline_stub "Special:Contributions/AgentRev01")
:   Posted on Aug 15, 2013 - 00:35 (UTC)
:   When broadcasting a compileFinal'ed variable using [publicVariable](publicVariable "publicVariable") or its variants, the variable also becomes final on the other client(s) and/or the server.
    Also, compileFinal does not prevent [event handlers](Event_handlers "Event handlers") from being removed or overwritten.

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on May 27, 2017 - 11:58 (UTC)
:   in Arma 3 v1.70.141838, compileFinal also works for [profileNamespace](profileNamespace "profileNamespace") and [uiNamespace](uiNamespace "uiNamespace"). But be careful with that.

[Hypoxic125](offline_stub "User:Hypoxic125") - [c](offline_stub "Special:Contributions/Hypoxic125")
:   Posted on Jun 22, 2024 - 23:41 (UTC)
:   Making a base class read only using HashMapObjects

    Class_Dog [=](a___b) compileFinal <createHashMapObject> [
    // Properties
    ["#type", "Dog"],
    ["owner", <objNull>],
    ["legs", 4],
    ["health", 100],
    ["vehicleclass", "Dog_Base_F"],
    ["vehicle", <objNull>],
    // Constructor
    ["#create", {
    <params> [["_owner", <objNull>], ["_vehicle", <objNull>]];
    <if> ([_owner, _vehicle] <findIf> {<isNull> [_x](Magic_Variables#x)} [!=](a____b) -1) <exitWith> {};
    [_self](Magic_Variables#self) <set> ["owner", _owner];
    [_self](Magic_Variables#self) <set> ["vehicle", _vehicle]
    }]
    ];
    NewDog [=](a___b) <createHashMapObject> [
    [["#base", Class_Dog]],
    [player_1, <createVehicle> [Class_Dog <get> "vehicleclass", [0,0,0], 0, [], "NONE"]]
    ];
    NewDog <set> ["owner", player_2];
    NewDog <get> "owner"; // returns player_2
    Class_Dog <set> ["owner", player_1]; // Error: Read Only

Retrieved from "<https://community.bistudio.com/wiki?title=compileFinal&oldid=376834>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")