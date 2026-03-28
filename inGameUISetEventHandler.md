From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets given event handler of in-game UI. If EH function returns [true](true "true"), performed action is overridden. Event handlers available are:

    * "PrevAction" - mouse scroll up
    * "Action" - action key press
    * "NextAction" - mouse scroll down

    In order to remove a previously added event handler, set it again with an empty *code* string "".

    ⚠

    This is a "set" command, which means event handlers are not stackable and will replace previously set event handlers of the same type.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 v1.50 the event handler receives an array of the selected/activated action's arguments in _this variable:

    <params> ["_target", "_caller", "_index", "_engineName", "_text", "_priority", "_showWindow", "_hideOnUse", "_shortcut", "_visibleMenu", "_eventName"];

    * _target: [Object](Object "Object") - target object to which action is attached
    * _caller: [Object](Object "Object") - caller object, basically [player](player "player")
    * _index: [Number](Number "Number") - index of the action in action menu (0 - top most)
    * _engineName: [String](String "String") - engine based action name ("User" for user added actions)
    * _text: [String](String "String") - [localized](localize "localize") action plain text as seen by the caller
    * _priority: [Number](Number "Number") - action *priority* value
    * _showWindow: [Boolean](Boolean "Boolean") - action *showWindow* value
    * _hideOnUse: [Boolean](Boolean "Boolean") - action *hideOnUse* value
    * _shortcut: [String](String "String") - action *shortcut* name or ""
    * _visibleMenu: [Boolean](Boolean "Boolean") - [action menu visibility](isActionMenuVisible "isActionMenuVisible") - on first scroll or action press the menu is still invisible, the menu is shown but no action is performed
    * _eventName: [String](String "String") - event name

Groups:
:   [GUI Control - Event Handlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")[Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   inGameUISetEventHandler [handlerName, code]

Parameters:
:   handlerName: [String](String "String")
:   code: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   inGameUISetEventHandler ["Action", "hint 'Lights, Camera, Action!'; true"];
    <sleep> 10;
    inGameUISetEventHandler ["Action", ""]; // removes the "Action" EH

Example 2:
:   inGameUISetEventHandler ["PrevAction", "hint str _this; false"];
    inGameUISetEventHandler ["NextAction", "hint str _this; false"];
    inGameUISetEventHandler ["Action", "hint str _this; false"];

Example 3:
:   Deny any weapon disassembly:

    inGameUISetEventHandler ["Action", "
    if (_this select 3 == 'DisAssemble') then {
    hint 'You are not allowed to do this';
    true
    }
    "];

Example 4:
:   Detect explosive/mine placement:

    <private> _onMagazineUse [=](a___b) '
    params ["_target", "", "", "_action", "", "", "", "", "", "", "_event"];
    if (_action == "UseMagazine") then {
    if (_event == "Action") then {
    _target spawn {
    waitUntil {!(all_magazines isEqualTo magazines _this)};
    {
    0 = all_magazines deleteAt (all_magazines find _x);
    } count magazines _this;
    hint format ["Magazine Used: %1", all_magazines select 0];
    };
    } else {
    all_magazines = magazines _target;
    };
    };
    false
    ';
    inGameUISetEventHandler ["PrevAction", _onMagazineUse];
    inGameUISetEventHandler ["NextAction", _onMagazineUse];
    inGameUISetEventHandler ["Action", _onMagazineUse];

### Additional Information

See also:
:   [isActionMenuVisible](isActionMenuVisible "isActionMenuVisible") [addEventHandler](addEventHandler "addEventHandler") [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler") [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [showHUD](showHUD "showHUD") [inputAction](inputAction "inputAction") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action") [enableWeaponDisassembly](enableWeaponDisassembly "enableWeaponDisassembly")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inGameUISetEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on May 12, 2016 - 20:51 (UTC)
:   In case of the "Action" event, (*_showWindow* || *_visibleMenu*) also denotes if the action is performed or not. For example, if the action menu is closed or fading off, pressing Spacebar will bring it up and trigger an "Action" event; in that case, *_visibleMenu* is false. But if the action menu is open, and Spacebar is pressed to perform the selected action, then *_visibleMenu* will be true. If *_showWindow* is true, then it means the action was performed, regardless of *_visibleMenu*.

Retrieved from "<https://community.bistudio.com/wiki?title=inGameUISetEventHandler&oldid=369378>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Event Handlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")