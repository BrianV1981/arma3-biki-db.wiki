From Bohemia Interactive Community

(Redirected from [fnc scriptName](index "fnc scriptName"))  

Category: [Scripting Topics](offline_stub "Category:Scripting Topics")

Magic variables are engine-maintained [variables](Variables "Variables") that serve a specific purpose within a given scope and are often used by the engine to provide data to a [script](Script_File "Script File") or [code](Code "Code") fragment.  
They are usually no longer present after leaving the scope (e.g. after code execution or after a [forEach](forEach "forEach")-statement).

### _this

Used to make the arguments of a script call ([call](call "call"), [exec](exec "exec"), [execVM](execVM "execVM"), [spawn](spawn "spawn")) visible and accessible to the script. Also used by [Event Handlers](offline_stub "Category:Event Handlers") to provide parameters.

### _x

Represents the current element during iteration with [apply](apply "apply"), [count](count "count"), [configClasses](configClasses "configClasses"), [configProperties](configProperties "configProperties"), [findIf](findIf "findIf"), [forEach](forEach "forEach") and [select](select "select").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

### _y

Iterating over a [HashMap](HashMap "HashMap") with [forEach](forEach "forEach") will return the key as [_x](#x) and the value as [_y](#y).

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

### _exception

[Exception handling](Exception_handling "Exception handling") using a [try](try "try")-[catch](catch "catch")-statement declares this variable which contains details about the [thrown](throw "throw") exception in the [try](try "try")-block.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

### _fnc_scriptName

ⓘ

Not engine-maintained, but added by functions_f/initFunctions.sqf – see [scriptName](scriptName "scriptName").

Within a [Function](offline_stub "Category:Functions"), the TAG_fnc_functionName function name (e.g. "myTag_fnc_myFunction").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

### _fnc_scriptNameParent

ⓘ

Not engine-maintained, but added by functions_f/initFunctions.sqf – see [scriptName](scriptName "scriptName").

Within a [Function](offline_stub "Category:Functions"), the name of the function that called the current function (same as [_fnc_scriptName](#fnc_scriptName) if the function was not called by another function).

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55") [1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")

### _forEachIndex

Represents the (zero-based) index of a [forEach](forEach "forEach")- / [forEachReversed](forEachReversed "forEachReversed")-loop.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### _self

Available in HashMapObject methods. Contains the HashMapObject instance that the method was invoked on (see [createHashMapObject](createHashMapObject "createHashMapObject")).

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")

### _thisArgs

Additional Event Handler arguments available with [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### _thisEvent

The name of the Event added with [addEventHandler](addEventHandler "addEventHandler"), [addMPEventHandler](addMPEventHandler "addMPEventHandler"), [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler"),[addUserActionEventHandler](addUserActionEventHandler "addUserActionEventHandler"), [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") and [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler"), as well as for config types EHs.

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

### _thisEventHandler

The index for Event Handlers added with [addEventHandler](addEventHandler "addEventHandler"), [addMPEventHandler](addMPEventHandler "addMPEventHandler"), [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler"), [addUserActionEventHandler](addUserActionEventHandler "addUserActionEventHandler"), [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler") and [displayAddEventHandler](displayAddEventHandler "displayAddEventHandler").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

### _thisFSM

The [FSM](FSM "FSM") ID for FSMs executed with [execFSM](execFSM "execFSM").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

### _thisScript

The [Script Handle](Script_Handle "Script Handle") of a script started with [execVM](execVM "execVM"), [call](call "call") or [spawn](spawn "spawn").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### _thisScriptedEventHandler

The index for Scripted Event Handlers added with [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler").

### _time

⚠

[SQS](SQS_Syntax "SQS Syntax") only.

The time elapsed since the script started running.

### this

* **Addon Config Files** (e.g. UserActions, onInit, etc.)**:** The object to which the entry belongs.
* **Dialogs:** The player unit that activated control (e.g. via mouseEnter). [false](false "false") if non-activated.
* **Object Init Fields:** The object to which the init field belongs.
* **Triggers:**
  + *Condition*: The [Boolean](Boolean "Boolean") return value of the [Trigger](Trigger "Trigger")'s condition (e.g. "East Not Present").
  + *On Activation* and *On Deactivation*: Seems to always return [false](false "false").
* **Waypoints:**
  + *Condition*, *On Activation* and *On Deactivation*: The group leader that completed the waypoint (or the driver, if the waypoint is assigned to a vehicle).

### thisList

* **Triggers:**
  + Accessible in the *Condition*, *On Activation* and *On Deactivation* code.
  + Defines an array of objects that have been detected by the trigger (same as what is returned by the [list](list "list") command).
  + Seems to be undefined in the *On Deactivation* expression and should not be used. It will either be an empty array, or possibly the contents of a different trigger.
* **Waypoints:**
  + Accessible within the *Condition* or *On Activation* code.
  + Defines an array containing all group members that completed the waypoint.

### thisTrigger

Refers to the [trigger](Triggers "Triggers") object itself - accessible within the *Condition*, *On Activation* and *On Deactivation* code.

Retrieved from "<https://community.bistudio.com/wiki?title=Magic_Variables&oldid=373247#fnc_scriptName>"

[Category](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")