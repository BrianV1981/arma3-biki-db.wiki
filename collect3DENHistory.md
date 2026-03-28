From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Execute a block of code in which all Eden Editor operations will be recorded as one history step. For example creating an entity, setting its attributes and then connections would normally be recorded as three different steps. Calling them all within single **collect3DENHistory** block will group them together and the user will need to undo only once to revert the changes. Use [ignore3DENHistory](ignore3DENHistory "ignore3DENHistory") to ignore history entry creation.

    ⓘ

    In order to only change the 2nd or 3rd parameter of the alternative syntax use [nil](nil "nil") as the preceding parameters.

    Some useful icons are:

    Show texture paths

    * "\a3\3den\data\cfg3den\history\addtolayer_ca.paa"
    * "\a3\3den\data\cfg3den\history\changeattributes_ca.paa"
    * "\a3\3den\data\cfg3den\history\changeseat_ca.paa"
    * "\a3\3den\data\cfg3den\history\connectitems_ca.paa"
    * "\a3\3den\data\cfg3den\history\create_ca.paa"
    * "\a3\3den\data\cfg3den\history\createcomment_ca.paa"
    * "\a3\3den\data\cfg3den\history\deleteitems_ca.paa"
    * "\a3\3den\data\cfg3den\history\disconnectitems_ca.paa"
    * "\a3\3den\data\cfg3den\history\makenewlayer_ca.paa"
    * "\a3\3den\data\cfg3den\history\missionnew_ca.paa"
    * "\a3\3den\data\cfg3den\history\moveitems_ca.paa"
    * "\a3\3den\data\cfg3den\history\multipleoperations_ca.paa"
    * "\a3\3den\data\cfg3den\history\pasteitems_ca.paa"
    * "\a3\3den\data\cfg3den\history\removefromlayer_ca.paa"
    * "\a3\3den\data\cfg3den\history\rotateitems_ca.paa"
    * "\a3\3den\data\cfg3den\history\scaleitems_ca.paa"

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   collect3DENHistory code

Parameters:
:   code: [Code](Code "Code") - code that is executed in **[Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler")**

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Alternative Syntax

Syntax:
:   [text, tooltip, icon] collect3DENHistory code

Parameters:
:   text: [String](String "String") or [Nothing](Nothing "Nothing") - text of the entry that is added to the history list
:   tooltip: [String](String "String") - (Optional, default "Batch Change" ([localized](isLocalized "isLocalized"))) - tooltip of the entry
:   icon: [String](String "String") - (Optional, default "a3\3den\data\cfg3den\history\multipleoperations_ca.paa") - path to the icon that is displayed left of the *text*. **Must not start with a \!**
:   code: [Code](Code "Code") - code that is executed in **[Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler")**

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   collect3DENHistory
    {
    _logic [=](a___b) <create3DENEntity> ["Logic", "Logic", <position> <player>];
    <add3DENConnection> ["Sync", [_logic], <player>];
    }; // Creates a logic and connects it to player in one history step.

Example 2:
:   ["Create Entity", "B_Soldier_F", "a3\3den\data\cfg3den\history\create_ca.paa"] collect3DENHistory
    {
    <create3DENEntity> ["Object","B_Soldier_F", <screenToWorld> [0.5,0.5]];
    };

Example 3:
:   [<nil>, <nil>, "a3\3den\data\cfg3den\history\moveitems_ca.paa"] collect3DENHistory
    {
    <create3DENEntity> ["Object","B_Soldier_F", <screenToWorld> [0.5,0.5]];
    }; // Change only the icon

### Additional Information

See also:
:   [ignore3DENHistory](ignore3DENHistory "ignore3DENHistory") [add3DENConnection](add3DENConnection "add3DENConnection") [create3DENComposition](create3DENComposition "create3DENComposition") [create3DENEntity](create3DENEntity "create3DENEntity") [delete3DENEntities](delete3DENEntities "delete3DENEntities") [do3DENAction](do3DENAction "do3DENAction") [remove3DENConnection](remove3DENConnection "remove3DENConnection") [set3DENAttributes](set3DENAttributes "set3DENAttributes") [set3DENObjectType](set3DENObjectType "set3DENObjectType")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=collect3DENHistory&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[7erra](offline_stub "User:7erra") - [c](offline_stub "Special:Contributions/7erra")
:   Posted on Oct 26, 2020 - 01:15 (UTC)
:   Contrary to other code block structures ([call](call "call"), [if](if "if")/[then](then "then")/[exitWith](exitWith "exitWith"), [switch](switch "switch")/[case](case "case")/[default](default "default"), etc.) the code block of collect3DENHistory will not return any value:

    _unit [=](a___b) collect3DENHistory {
    <create3DENEntity> ["Object", "C_Protagonist_VR_F", <screenToWorld> [0.5, 0.5]];
    };
    _unit // <null>

Retrieved from "<https://community.bistudio.com/wiki?title=collect3DENHistory&oldid=376415>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")