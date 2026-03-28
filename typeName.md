From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the [Data Type](offline_stub "Category:Data Types") of an expression.
    The type is returned as on of the following all-uppercase strings:

    * "[ARRAY](Array "Array")"
    * "[BOOL](Boolean "Boolean")"
    * "[CODE](Code "Code")"
    * "[CONFIG](Config "Config")"
    * "[CONTROL](Control "Control")"
    * "[DISPLAY](Display "Display")"
    * "[GROUP](Group "Group")"
    * "[OBJECT](Object "Object")"
    * "[SCALAR](Number "Number")" (and "[NaN](Number "Number")")
    * "[SCRIPT](Script_Handle "Script Handle")"
    * "[SIDE](Side "Side")"
    * "[STRING](String "String")"
    * "[TEXT](Structured_Text "Structured Text")"
    * [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/22px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08") "[LOCATION](Location "Location")"
    * [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") "[TEAM_MEMBER](Team_Member "Team Member")"
    * [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") "[NAMESPACE](Namespace "Namespace")"
    * [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") "[DIARY_RECORD](Diary_Record "Diary Record")"
    * [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") "[TASK](Task "Task")"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") "[HASHMAP](HashMap "HashMap")"

    They represent the available [Data Types](offline_stub "Category:Data Types") in Arma.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    For type comparison, use [isEqualType](isEqualType "isEqualType") command instead.

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   typeName anything

Parameters:
:   anything: [Anything](Anything "Anything")

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   _msg [=](a___b) "hello"; _result [=](a___b) typeName _msg; //_result will be "STRING"

Example 2:
:   _unit [=](a___b) <player>; _result [=](a___b) typeName _unit; //_result becomes "OBJECT"

Example 3:
:   Values representing direct [Data Types](offline_stub "Category:Data Types"):

    <hint> typeName 0; // SCALAR
    <hint> typeName 1e39; // NaN
    <hint> typeName ""; // STRING
    <hint> typeName <true>; // BOOL
    <hint> typeName []; // ARRAY
    <hint> typeName {}; // CODE
    <hint> typeName <scriptNull>; // SCRIPT (since Arma 3 v1.32)
    <hint> typeName <objNull>; // OBJECT
    <hint> typeName <grpNull>; // GROUP
    <hint> typeName <controlNull>; // CONTROL
    <hint> typeName <teamMemberNull>; // TEAM_MEMBER (since Arma 2 v1.00)
    <hint> typeName <displayNull>; // DISPLAY
    <hint> typeName <taskNull>; // TASK (since Arma 2 v1.00)
    <hint> typeName <locationNull>; // LOCATION
    <hint> typeName <sideUnknown>; // SIDE
    <hint> typeName <text> ""; // TEXT
    <hint> typeName <configFile>; // CONFIG
    <hint> typeName <configNull>; // CONFIG (since Arma 3 v1.54)
    <hint> typeName <missionNamespace>; // NAMESPACE
    <hint> typeName <diaryRecordNull>; // DIARY_RECORD (since Arma 3 v2.00)
    <hint> typeName <createHashMap>; // HASHMAP (since Arma 3 v2.02)

Example 4:
:   <if> (typeName [_this](Magic_Variables#this) [!=](a____b) "ARRAY") <exitWith> { <hint> "_this is not an array!" };
    // is the same as
    <if> (typeName [_this](Magic_Variables#this) [!=](a____b) typeName []) <exitWith> { <hint> "_this is not an array!" };
    // same result but faster in Arma 3
    <if> [!](__a)([_this](Magic_Variables#this) <isEqualType> []) <exitWith> { <hint> "_this is not an array!" };

### Additional Information

See also:
:   [isEqualTypeAll](isEqualTypeAll "isEqualTypeAll") [isEqualType](isEqualType "isEqualType") [isEqualTypeParams](isEqualTypeParams "isEqualTypeParams") [isEqualTypeArray](isEqualTypeArray "isEqualTypeArray") [isEqualTypeAny](isEqualTypeAny "isEqualTypeAny") [typeOf](typeOf "typeOf") [isKindOf](isKindOf "isKindOf") [isClass](isClass "isClass") [isArray](isArray "isArray") [isNumber](isNumber "isNumber") [isText](isText "isText") [isNil](isNil "isNil") [isNull](isNull "isNull")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=typeName&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 25, 2016 - 11:14 (UTC)
:   typeName of [nil](nil "nil") is ANY, however this is not possible to test as script command is just ignored when any argument is [nil](nil "nil").

Retrieved from "<https://community.bistudio.com/wiki?title=typeName&oldid=369624>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")