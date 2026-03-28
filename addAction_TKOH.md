From Bohemia Interactive Community

(Redirected from [addAction TKOH](index "addAction TKOH"))

![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/24px-Logo_A0.png) Operation Flashpoint **to** ![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.10") [1.10](offline_stub "Category:Introduced with Operation Flashpoint version 1.10")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds an entry to the action menu of an object. The action can only be activated when in proximity to the object **and** looking at it. Adding an action to the player makes that action available to the player at all times. For event handling of user interaction see [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler").

Multiplayer:
:   The command will be ignored on dedicated servers, probably because no UI exists.

Problems:
:   [![Operation Flashpoint](/wikidata/images/thumb/0/04/Logo_A0.png/48px-Logo_A0.png)](offline_stub "Operation Flashpoint")

    Due to a bug in Operation Flashpoint, actions added via addAction do not get properly updated after mounting vehicles. When several actions are available while mounting a vehicle and it drives away from the actions' position, they will still be shown in the menu until dismounting/boarding the vehicle again.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   object addAction [title, script, arguments, priority, showWindow, hideOnUse, shortcut, condition, positionInModel, radius, radiusView, showIn3D, available, textDefault, textToolTip]

Parameters:
:   **object**: [Object](Object "Object") - unit, vehicle or static object. **No [agents](createAgent "createAgent")!**
:   **title**: [String](String "String") - the action name which is displayed in the action menu, may contain [Structured Text](Structured_Text "Structured Text"). Because of that **<** and **>** symbols will be interpreted as opening and closing XML tags. To avoid this use &lt; for **<** and &gt; for **>**. The title text appearance can be changed with [setUserActionText](setUserActionText "setUserActionText")
:   **script**: [String](String "String") or [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/22px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [Code](Code "Code") - path to the script file relative to the mission folder, or code to execute. It will run in [scheduled environment](Scheduler#Scheduled_Environment "Scheduler"), i.e. it is ok to use [sleep](sleep "sleep"). Parameters array passed to the script upon activation in *[_this](Magic_Variables#this "Magic Variables")* variable is:

    <params> ["_target", "_caller", "_actionId", "_arguments"];

    * **target**: [Object](Object "Object") - the object which the action is assigned to
    * **caller**: [Object](Object "Object") - the unit that activated the action
    * **actionID**: [Number](Number "Number") - activated action's ID (same as addAction's return value)
    * **arguments**: [Anything](Anything "Anything") - arguments given to the script if you are using the extended syntax

since [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/25px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
:   **arguments**: [Anything](Anything "Anything") - (Optional, default [nil](nil "nil")) arguments to pass to the script. Accessible with [_this](Magic_Variables#this) <select> 3 inside the script. If [Array](Array "Array") is used as an argument for example, its first element reference would be [_this](Magic_Variables#this) <select> 3 <select> 0

since [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/25px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
:   **priority**: [Number](Number "Number") - (Optional, default 1.5) priority value of the action. Actions will be arranged in descending order according to this value. Every game action has a preset priority value. Value can be negative or decimal fraction. Actions with same values will be arranged in order which they were made, newest at the bottom. The bigger the number the higher the action will be positioned on the menu. Typical range is 0 to 6

since [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/25px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
:   **showWindow**: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if set to [true](true "true"), players see "Titletext" at mid-lower screen, as they approach the object. Only the title text for the action with highest priority and *showWindow* set to [true](true "true") will be shown

since [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/25px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
:   **hideOnUse**: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if set to [true](true "true"), it will hide the action menu after selecting it. If set to [false](false "false"), it will leave the action menu open and visible after selecting the action, leaving the same action highlighted, for the purpose of allowing you to re-select that same action quickly, or to select another action

since [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/25px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
:   **shortcut**: [String](String "String") - (Optional, default "") one of the [key names](offline_stub "Category:Key Actions") defined in bin.pbo (e.g. "moveForward"). Adding available shortcut will bind corresponding keyboard key to this action. Shortcut availability can be tested with [inputAction](inputAction "inputAction") command

since [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/25px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
:   **condition**: [String](String "String") - (Optional, default "true") expression that must return [true](true "true") for the action to be shown. **Special variables** passed to the script code are:

    * *_target*: [Object](Object "Object") - The object to which action is attached or, if the object is a unit inside of vehicle, the vehicle
    * *_this*: [Object](Object "Object") - Caller person to whom the action is shown (or not shown if *condition* returns [false](false "false"))
    * *_originalTarget*: [Object](Object "Object") - The original object to which the action is attached, regardless if the object/unit is in a vehicle or not

    ⚠

    * *condition* is evaluated on each frame in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler").
    * *condition* is **not** evaluated if a dialog is open.
    * If action is added to an object and not to the [player](player "player"), *condition* will only get evaluated if the player is closer than ~50m to the object surface and is looking at the object.
    * If action is added to [player](player "player"), *condition* is evaluated all the time.

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **positionInModel**: [String](String "String") - (Optional, default "") name of the named selection in the model for positioning the action in 3D space; typically a memory point

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **radius**: [Number](Number "Number") - (Optional, default 50) maximum 3D [distance](distance "distance") in meters between the activating unit's [eyePos](eyePos "eyePos") and the *object's* *memoryPoint*, *selection* or [position](position "position"). -1 disables the radius

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **radiusView**: [Number](Number "Number") - (Optional, default **unknown**) maximum distance in meters the cursor can be away from the 3D action to activate it. -1 disables this radius

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **showIn3D**: [Number](Number "Number") - (Optional, default **unknown**) condition for showing the action in 3D space. Can be combined e.g. 2 [+](_) 32

    * 1 - show
    * 2 - draw if unit is pilot
    * 4 - draw if unit is inside vehicle
    * 8 - draw if unit is outside vehicle
    * 16 - draw if not in external camera
    * 32 - draw if not in internal camera
    * 64 - draw if not in gunner camera (turret optics)

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **available**: [Number](Number "Number") - (Optional, default **unknown**) condition for being able to activate the action. Can be combined e.g. 1 [+](_) 4

    * 0 - disabled
    * 1 - unit is pilot or copilot
    * 2 - unit is inside target
    * 4 - unit is not inside target

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **textDefault**: [String](String "String") - (Optional, default "") structured Text which is shown as the 3D action (so it can be an icon), or in the center of the screen when the action is highlighted in the action menu for a 2D action

since [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/25px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
:   **textToolTip**: [String](String "String") - (Optional, default "") structured Text which is faded in under the textDefault when hovering over the action in 3D space

Return Value:
:   [Number](Number "Number") - the added action's ID. Action can be removed with [removeAction](removeAction "removeAction") (see also [removeAllActions](removeAllActions "removeAllActions")). IDs are incrementing, the first given action to each unit has the ID 0, the second the ID 1, etc. IDs are also passed to the called script (see the [*script* parameter](#Syntax))

### Examples

Example 1:
:   // short and sweet
    <player> addAction ["a useless action that does nothing", {}];
    <player> addAction ["<t color='#FF0000'>This Useless Action Is RED</t>", { <hint> "RED" }];
    <player> addAction ["Hint Hello!", { <hint> <format> ["Hello %1!", <name> <player>] }];
    <player> addAction ["String Exec", "hint 'this is also compiled'"];

Example 2:
:   _actionID [=](a___b) <player> addAction ["Exec the file", "scriptFile.sqf"];

    **scriptFile.sqf:**

    <hint> <str> [_this](Magic_Variables#this);

Example 3:
:   Take On Helicopters:

    _heli addAction
    [
    "Test",
    "myTest.sqf",
    "",
    1,
    <true>,
    <true>,
    "",
    "true",
    "display1",
    2,
    0.25,
    9,
    0,
    "<img image='\HSim\UI_H\data\ui_action_autohover_ca.paa' size='1.8' shadow=0 />",
    "<br />My test tooltip"
    ];

### Additional Information

See also:
:   [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [inputAction](inputAction "inputAction") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds an entry to the action menu of an object. The action can only be activated when in proximity to the object **and** looking at it. Adding an action to the player makes that action available to the player at all times. For event handling of user interaction see [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler").

Multiplayer:
:   The command will be ignored on dedicated servers, probably because no UI exists.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   object addAction [title, script, arguments, priority, showWindow, hideOnUse, shortcut, condition, radius, unconscious, selection, memoryPoint]

Parameters:
:   **object**: [Object](Object "Object") - unit, vehicle or static object. **No [agents](createAgent "createAgent") and [simple objects](Arma_3__Simple_Objects "Arma 3: Simple Objects")!**
:   **title**: [String](String "String") - the action name displayed in the action menu, may contain [Structured Text](Structured_Text "Structured Text"). Because of that **<** and **>** symbols will be interpreted as opening and closing XML tags. To avoid this use &lt; for **<** and &gt; for **>**. The title text appearance can be changed with [setUserActionText](setUserActionText "setUserActionText")
:   **script**: [String](String "String") or [Code](Code "Code") - either path to the script file, relative to the mission folder or string with code or the actual script code. If the string is a path to script file, the script file **must** have extension .[SQS](SQS_Syntax "SQS Syntax") or .[SQF](SQF_Syntax "SQF Syntax"). The script, whether it is a file or a code, will run in [scheduled environment](Scheduler#Scheduled_Environment "Scheduler"), i.e. it is ok to use [sleep](sleep "sleep"). Parameters array passed to the script upon activation in *[_this](Magic_Variables#this "Magic Variables")* variable is:

    <params> ["_target", "_caller", "_actionId", "_arguments"];

    * **target**: [Object](Object "Object") - the object which the action is assigned to
    * **caller**: [Object](Object "Object") - the unit that activated the action
    * **actionID**: [Number](Number "Number") - activated action's ID (same as addAction's return value)
    * **arguments**: [Anything](Anything "Anything") - arguments given to the script if you are using the extended syntax
:   **arguments**: [Anything](Anything "Anything") - (Optional, default [nil](nil "nil")) arguments to pass to the script. Accessible with [_this](Magic_Variables#this) <select> 3 inside the script. If [Array](Array "Array") is used as an argument for example, its first element reference would be [_this](Magic_Variables#this) <select> 3 <select> 0
:   **priority**: [Number](Number "Number") - (Optional, default 1.5) priority value of the action. Actions will be arranged in descending order according to this value. Every game action has a preset priority value. Value can be negative or decimal fraction. Actions with same values will be arranged in order which they were made, newest at the bottom. The bigger the number the higher the action will be positioned on the menu. Typical range is 0 to 6
:   **showWindow**: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if set to [true](true "true"), players see "Titletext" at mid-lower screen, as they approach the object. Only the title text for the action with highest priority and *showWindow* set to [true](true "true") will be shown
:   **hideOnUse**: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) if set to [true](true "true"), it will hide the action menu after selecting it. If set to [false](false "false"), it will leave the action menu open and visible after selecting the action, leaving the same action highlighted, for the purpose of allowing you to re-select that same action quickly, or to select another action
:   **shortcut**: [String](String "String") - (Optional, default "") one of the [key names](offline_stub "Category:Key Actions") defined in bin.pbo (e.g. "moveForward"). Adding available shortcut will bind corresponding keyboard key to this action. Shortcut availability can be tested with [inputAction](inputAction "inputAction") command
:   **condition**: [String](String "String") - (Optional, default "true") expression that must return [true](true "true") for the action to be shown. **Special variables** passed to the script code are:

    * *_target*: [Object](Object "Object") - The object to which action is attached or, if the object is a unit inside of vehicle, the vehicle
    * *_this*: [Object](Object "Object") - Caller person to whom the action is shown (or not shown if *condition* returns [false](false "false"))
    * *_originalTarget*: [Object](Object "Object") - The original object to which the action is attached, regardless if the object/unit is in a vehicle or not
    * *_actionId*: [Number](Number "Number") - checked action's ID (same as addAction's return value)

    ⚠

    If the player is the group leader, has an action added to them, and selects a subordinate, *_this* alternatively switches between the player and this selected unit - RPT logging Unknown attribute itemsCmd in the process.

    ⚠

    * *condition* is evaluated on each frame in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler").
    * *condition* is **not** evaluated if a dialog is open.
    * If action is added to an object and not to the [player](player "player"), *condition* will only get evaluated if the player is closer than ~50m to the object surface and is looking at the object.
    * If action is added to [player](player "player"), *condition* is evaluated all the time.

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
:   **radius**: [Number](Number "Number") - (Optional, default 50) maximum 3D [distance](distance "distance") in meters between the activating unit's [eyePos](eyePos "eyePos") and *object*'s *memoryPoint*, *selection* or [position](position "position"). -1 disables the radius; hardcoded limit is **50**

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
:   **unconscious**: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) if [true](true "true") will be shown to incapacitated player. See also [setUnconscious](setUnconscious "setUnconscious") and [lifeState](lifeState "lifeState")

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
:   **selection**: [String](String "String") - (Optional, default "") *object*'s geometry LOD's named selection

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")
:   **memoryPoint**: [String](String "String") - (Optional, default "") *object*'s memory point. If *selection* is supplied, *memoryPoint* is not used

Return Value:
:   [Number](Number "Number") - the added action's ID. Action can be removed with [removeAction](removeAction "removeAction") (see also [removeAllActions](removeAllActions "removeAllActions")). IDs are incrementing, the first given action to each unit has the ID 0, the second the ID 1, etc. IDs are also passed to the called script (see the [*script* parameter](#Syntax_2))

### Examples

Example 1:
:   // short and sweet
    <player> addAction ["a useless action that does nothing", {}];
    <player> addAction ["<t color='#FF0000'>This Useless Action Is RED</t>", { <hint> "RED" }];
    <player> addAction ["Hint Hello!", { <hint> <format> ["Hello %1!", <name> <player>] }];
    <player> addAction ["String Exec", "hint 'this is also compiled'"];

Example 2:
:   _actionID [=](a___b) <player> addAction ["Exec the file", "scriptFile.sqf"];

    **scriptFile.sqf:**

    <hint> <str> [_this](Magic_Variables#this);

Example 3:
:   // create object on the server and add action to the object on every client
    <if> (<isServer>) <then>
    {
    <private> _object [=](a___b) "some_obj_class" <createVehicle> [1234, 1234, 0];
    [_object, ["Greetings!", { <hint> "Hello!"; }]] <remoteExec> ["addAction"]; // Note: does not return action id
    };

Example 4:
:   Default parameters:

    [this](Magic_Variables#this_2) addAction
    [
    "title",
    {
    <params> ["_target", "_caller", "_actionId", "_arguments"];
    },
    <nil>,
    1.5,
    <true>,
    <true>,
    "",
    "true",
    50,
    <false>,
    "",
    ""
    ];

Example 5:
:   Default parameters with comments:

    [this](Magic_Variables#this_2) addAction
    [
    "title", // title
    {
    <params> ["_target", "_caller", "_actionId", "_arguments"]; // script
    },
    <nil>, // arguments
    1.5, // priority
    <true>, // showWindow
    <true>, // hideOnUse
    "", // shortcut
    "true", // condition
    50, // radius
    <false>, // unconscious
    "", // selection
    "" // memoryPoint
    ];

### Additional Information

See also:
:   [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [inputAction](inputAction "inputAction")
    [removeAction](removeAction "removeAction")[removeAllActions](removeAllActions "removeAllActions")[action](action "action")[BIS_fnc_holdActionAdd](BIS_fnc_holdActionAdd "BIS fnc holdActionAdd")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on May 02, 2018 - 13:44 (UTC)
:   If you want to replicate vanilla Actions like "Treat yourself" where the scroll menu only shows text and it displays the icon mid-screen you can use

    <private> _actionId [=](a___b) <player> addAction ["Heal", {}];
    <player> <setUserActionText> [_actionId, "Heal", "<img size='2' image='\a3\ui_f\data\IGUI\Cfg\Actions\heal_ca'/>"];

[PierreMGI](offline_stub "User:PierreMGI") - [c](offline_stub "Special:Contributions/PierreMGI")
:   Posted on May 12, 2020 - 10:42 (UTC)
:   addAction on unit or player stays on corpse after kill. So this action is lost for the new body after respawn. If you want a persistent addAction, you need to add it in the respawn script ([onPlayerRespawn.sqf](Event_Scripts#onPlayerRespawn.sqf "Event Scripts") or [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") "entityRespawned" or addMPEventHandler "MPrespawn"...
    You can use [removeAllActions](removeAllActions "removeAllActions") on corpse.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Aug 28, 2022 - 21:52 (UTC)
:   If the server blocks [execVM](execVM "execVM") in [CfgRemoteExec](Arma_3__CfgRemoteExec "Arma 3: CfgRemoteExec"), you can't use path to script:

    _obj addAction ["Test", "path\script.sqf"]; // "path\script.sqf" won't execute

    You can, however, do this:

    _obj addAction ["Test", { [_this](Magic_Variables#this) <spawn> <compile> <preprocessFileLineNumbers> "path\script.sqf" }];

    But it's recommended to use functions if the script is called frequently.

Retrieved from "<https://community.bistudio.com/wiki?title=addAction&oldid=370885>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.10](offline_stub "Category:Introduced with Operation Flashpoint version 1.10")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")