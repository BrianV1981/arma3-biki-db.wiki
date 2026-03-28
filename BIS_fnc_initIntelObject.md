From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   This function sets up an object as intel retrievable by the players by adding a "Take Intel" [addAction](addAction "addAction") to it.  
    When a player uses the action, they will play an animation to pick the object up and the object will be deleted from the mission.  
    The player and any defined recipients will then receive a diary entry which can contain a *title*, *description* and *picture*.  
    The diary entry will also contain a marker shortcut showing where the intel was found.  
      
    This function is similar to placing an intel object as Zeus, but the Zeus interface provides some extra options like:  

    * Which sides can interact with the action
    * The picture, title and description used in the diary entry

      
    When using this function from script there are several variables that need to be set up to acquire the same results (see the examples below).  
    Without this extra setup the functionality provided is minimal and only includes:

    * The "Take Intel" action on the object
    * The object can be picked up by a player from any side
    * When picked up it will have no title or description and the picture will be a default exclamation mark
    * The diary entry will only be given to the person who picked it up

      
    There are some optional features of intel objects that can be used:

    * The diary entry's *description* can be further enhanced by using the supported tags found on the [createDiaryRecord](createDiaryRecord "createDiaryRecord") page.
    * There is also a [scripted eventhandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler") called *"IntelObjectFound"* that can be registered on the intel object. The event provides the parameters [object, caller] where *object* is the intel object and *caller* the person who picked it up.
    * A Zeus who has the intel object registered as a curator editable object can also receive feedback that the intel has been picked up if the [scripted eventhandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler") called *"intelObjectFound"* was registered on the curator module. The event provides the parameters [zeus, caller, object] where *zeus* is the curator module, *caller* the person who picked it up and *object* is the intel object.

    The usage of these scripted event handlers is shown in [Example 3](#Example_3).

Execution:
:   [call](call "call")

Groups:
:   [Interaction](offline_stub "Category:Function Group: Interaction")

### Syntax

Syntax:
:   [object] call BIS_fnc_initIntelObject

Parameters:
:   object: [Object](Object "Object") - object to place intel action on

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   Setup an object as intel from its init attribute in the editor.  
    Basic version including *picture*, *title*, *description*, *recipients* and *sides that can interact with it*:

    [[this](Magic_Variables#this_2)] <call> BIS_fnc_initIntelObject;
    <if> (<isServer>) <then>
    {
    // Diary picture:
    [this](Magic_Variables#this_2) <setVariable> [
    "RscAttributeDiaryRecord_texture",
    "a3\structures_f_epc\Items\Documents\Data\document_secret_01_co.paa", // Path to picture
    <true>
    ];
    // Diary Title and Description:
    [
    [this](Magic_Variables#this_2),
    "RscAttributeDiaryRecord",
    ["New Intel", "The enemies have a cave troll!"] // Array in format [Title, Description]
    ] <call> <BIS_fnc_setServerVariable>;
    // Diary entry shared with (follows BIS_fnc_MP target rules):
    [this](Magic_Variables#this_2) <setVariable> ["recipients", <west>, <true>];
    // Sides that can interact with the intel object:
    [this](Magic_Variables#this_2) <setVariable> ["RscAttributeOwners", [<west>], <true>];
    };

Example 2:
:   To set up an object as intel from its init attribute in the editor with a custom [addAction](addAction "addAction") title, replace the first line of [Example 1](#Example_1) with the following:

    <if> (<hasInterface>) <then>
    {
    [this](Magic_Variables#this_2) <addAction> [
    "Pick up laptop", // custom addAction title
    { [[_this](Magic_Variables#this), "action"] <spawn> BIS_fnc_initIntelObject },
    [],
    10,
    <true>,
    <true>,
    "",
    "isPlayer _this && { _this distance _target < 2 } &&
    { (side group _this) in (_target getVariable ['RscAttributeOwners', [west, east, resistance, civilian]]) }"
    ];
    };

Example 3:
:   Set up an object as intel from its init attribute in the editor.  
    Basic version plus curator and scripted event handlers:

    [[this](Magic_Variables#this_2)] <call> BIS_fnc_initIntelObject;
    <if> (<isServer>) <then>
    {
    // Diary picture:
    [this](Magic_Variables#this_2) <setVariable> [
    "RscAttributeDiaryRecord_texture",
    "a3\structures_f_epc\Items\Documents\Data\document_secret_01_co.paa", // Path to picture
    <true>
    ];
    // Diary Title and Description:
    [
    [this](Magic_Variables#this_2),
    "RscAttributeDiaryRecord",
    ["New Intel", "The enemies have a cave troll!"] // Array in format [Title, Description]
    ] <call> <BIS_fnc_setServerVariable>;
    // Diary entry shared with (follows BIS_fnc_MP target rules):
    [this](Magic_Variables#this_2) <setVariable> ["recipients", <west>, <true>];
    // Sides that can interact with the intel object:
    [this](Magic_Variables#this_2) <setVariable> ["RscAttributeOwners", [<west>], <true>];
    // Register intel object with Zeus as curator editable (_zeus is the curator module):
    _zeus <addCuratorEditableObjects> [[[this](Magic_Variables#this_2)], <false>];
    // Add Zeus scripted event:
    [_zeus, "IntelObjectFound", {<hint> "Intel found"}] <call> <BIS_fnc_addScriptedEventHandler>;
    // Add a scripted event that notifies all clients via systemChat when the intel is found:
    [
    [this](Magic_Variables#this_2),
    "IntelObjectFound",
    {
    <params> ["", "_foundBy"];
    <private> _msg [=](a___b) <format> ["Intel found by %1", <name> _foundBy];
    _msg <remoteExec> ["systemChat", 0];
    }
    ] <call> <BIS_fnc_addScriptedEventHandler>;
    };

    Although both scripted event handlers supply a reference to the intel object, it is deleted from the mission almost immediately, so it could already be [null](objNull "objNull") when queried.

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_initIntelObject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_initIntelObject&oldid=349474>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interaction](offline_stub "Category:Function Group: Interaction")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")