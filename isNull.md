From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Checks whether the tested item is null.  
    Which null type the item has to be equal to depends on the type of game entity tested:

    |  |  |  |  |  |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | [Type](offline_stub "Category:Data Types") | [Object](Object "Object") | [Group](Group "Group") | [Control](Control "Control") | [Display](Display "Display") | [Location](Location "Location") | [Task](Task "Task") | [Script](Script_Handle "Script Handle") | [Config](Config "Config") | [Diary Record](Diary_Record "Diary Record") | [Team Member](Team_Member "Team Member") |
    | Null value | [objNull](objNull "objNull") | [grpNull](grpNull "grpNull") | [controlNull](controlNull "controlNull") | [displayNull](displayNull "displayNull") | [locationNull](locationNull "locationNull") | [taskNull](taskNull "taskNull") | [scriptNull](scriptNull "scriptNull") | [configNull](configNull "configNull") | [diaryRecordNull](diaryRecordNull "diaryRecordNull") | [teamMemberNull](teamMemberNull "teamMemberNull") |
    | Since | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") | | [Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00") | | [Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") | | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.30") [1.30](offline_stub "Category:Introduced with Arma 3 version 1.30 (page does not exist)") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") |

    ⚠

    A test via [==](a____b "a == b") does **not** work because a null value is not equal to anything, not even itself ([configNull](configNull "configNull") being the exception).
    See also [isEqualTo](isEqualTo "isEqualTo").

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   isNull entity

Parameters:
:   entity: [Object](Object "Object"), [Control](Control "Control"), [Display](Display "Display"), [Group](Group "Group"), [Location](Location "Location"), [Task](Task "Task"), [Script Handle](Script_Handle "Script Handle"), [Config](Config "Config") or [Diary Record](Diary_Record "Diary Record")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (<isNil> "obj") <exitWith> { <hint> "obj variable is undefined" };
    <if> (isNull obj) <then>
    {
    <hint> "obj variable is defined but is null";
    }
    <else>
    {
    <hint> "obj variable is defined and is not null";
    };

Example 2:
:   [Diary Record](Diary_Record "Diary Record") support before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00"):

    <private> _nullRecord [=](a___b) <objNull> <createDiaryRecord> []; // wrong parameters = failure to create a record = null value
    <private> _createdRecord [=](a___b) <player> <createDiaryRecord> ["Diary", ["title", "description"]];
    <if> (_createdRecord <isEqualTo> _nullRecord) <then> { <hint> "Failed" };

    [Team Member](Team_Member "Team Member") support before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10"):

    <private> _isNull [=](a___b) _teamMember <isEqualTo> <teamMemberNull>;

### Additional Information

See also:
:   [controlNull](controlNull "controlNull") [displayNull](displayNull "displayNull") [grpNull](grpNull "grpNull") [locationNull](locationNull "locationNull") [objNull](objNull "objNull") [taskNull](taskNull "taskNull") [teamMemberNull](teamMemberNull "teamMemberNull") [scriptNull](scriptNull "scriptNull") [configNull](configNull "configNull") [typeName](typeName "typeName")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isNull&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=isNull&oldid=370892>"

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
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")