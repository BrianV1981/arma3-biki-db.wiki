From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

Hover & click on the images for description

### Description

Description:
:   Returns [Array](Array "Array") with params for given user action id (similar to [addAction](addAction "addAction") param array).

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   entity actionParams id

Parameters:
:   entity: [Object](Object "Object") - entity with added user actions
:   id: [Number](Number "Number") - id of existing user action (returned by [addAction](addAction "addAction") or [actionIDs](actionIDs "actionIDs"))

Return Value:
:   [Array](Array "Array") with [title, script, arguments, priority, showWindow, hideOnUse, shortcut, condition, radius, unconscious, textWindowBackground, textWindowForeground, selection, memoryPoint]

    * title: [String](String "String") - action title text
    * script: [String](String "String") - script file or script expression assigned to the action
    * arguments: [Anything](Anything "Anything") or [nil](nil "nil") - arguments passed to the action
    * priority: [Number](Number "Number") - action priority on the action menu
    * showWindow: [Boolean](Boolean "Boolean") - whether the action is shown in the center of the screen too
    * hideOnUse: [Boolean](Boolean "Boolean") - whether the action menu should close after selecting the action
    * shortcut: [String](String "String") - action bindings to some existing engine action if any
    * condition: [String](String "String") - expression returning [true](true "true") or [nil](nil "nil") for action to appear on the action menu
    * radius: [Number](Number "Number") - max distance to entity at which action becomes available. -1 means it is engine default (~15m)
    * unconscious: [Boolean](Boolean "Boolean") - whether the action is available to [unconscious](setUnconscious "setUnconscious") person
    * textWindowBackground: [String](String "String") - same as textWindowBackground in [setUserActionText](setUserActionText "setUserActionText")
    * textWindowForeground: [String](String "String") - same as textWindowForeground in [setUserActionText](setUserActionText "setUserActionText")
    * selection: [String](String "String") - named selection in Geometry LOD to which the action is attached
    * memoryPoint: [String](String "String") - memory point on the object to which the action is attached

    If *entity* is [objNull](objNull "objNull"), the following array is returned:

    ["", "", <nil>, 1.5, <true>, <true>, "", "", 50, <false>, "", "", "", ""]

    (returned [Nothing](Nothing "Nothing") until Arma 3 v1.94)

### Examples

Example 1:
:   _params [=](a___b) <player> actionParams 0;

### Additional Information

See also:
:   [actionIDs](actionIDs "actionIDs") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [inputAction](inputAction "inputAction") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=actionParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=actionParams&oldid=377675>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")