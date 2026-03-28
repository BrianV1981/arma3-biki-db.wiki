From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return the state of input devices mapped to given input action.
      
    For Arma 3 inputActions and its bindings see: [inputAction/actions](inputAction_actions "inputAction/actions").
      
    For earlier Arma editions see [Category:Key Actions](offline_stub "Category:Key Actions").

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   inputAction name

Parameters:
:   name: [String](String "String") - name of the action

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   inputAction "leanLeft";

    Returns 1 if the button mapped to "leanLeft" is pressed currently else 0.

Example 2:
:   0 <spawn> {
    <waitUntil> {inputAction "reloadMagazine" [>](a_greater_b) 0};
    <hint> "Reload Key Pressed";
    };

### Additional Information

See also:
:   [inputMouse](inputMouse "inputMouse") [inputController](inputController "inputController") [actionKeys](actionKeys "actionKeys") [actionKeysImages](actionKeysImages "actionKeysImages") [actionKeysNames](actionKeysNames "actionKeysNames") [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inputAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 07:38, 15 October 2010 (CEST)

[Worldeater](offline_stub "User:Worldeater")
:   This command also returns values other than 0 and 1 (like 0.02 or 1.3). Any value greater than zero usually signals that the key or button is pressed. inputAction does not work reliably when used in RscDisplayMission's onKeyDown event handler (the same is probably true for other input related event handlers).
:   Posted on 2014-05-08 - 15:18 (UTC)

[FlannelMouth](offline_stub "User:FlannelMouth (page does not exist)")
:   inputAction does not return the actual state of the queried key when a dialog screen is open. Instead, it will always return 0.

:   Posted on 2015-07-31 - 05:33 (UTC)

[Waffle SS.](offline_stub "User:Waffle SS.")
:   **inputAction** is capable of returning the state of analog inputs. This includes mouse, joystick, and even TrackIR. A joystick axis will return a value from 0 to 1, while mouse movement returns the rate of change, which can be > 1.
      
      
    Right mouse click is currently not supported, but right mouse hold is: <https://feedback.bistudio.com/T83382>

Retrieved from "<https://community.bistudio.com/wiki?title=inputAction&oldid=369187>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")