From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

Hover & click on the images for description

### Description

Description:
:   Returns the state of controller inputs. The controller is a standard XBOX controller which is selected with Windows XBOX controller scheme. The input can be:

    * XBOX_A 0
    * XBOX_B 1
    * XBOX_X 2
    * XBOX_Y 3
    * XBOX_Up 4
    * XBOX_Down 5
    * XBOX_Left 6
    * XBOX_Right 7
    * XBOX_Start 8
    * XBOX_Back 9
    * XBOX_LeftBumper 10
    * XBOX_RightBumper 11
    * XBOX_LeftTrigger 12
    * XBOX_RightTrigger 13
    * XBOX_LeftThumb 14
    * XBOX_RightThumb 15
    * XBOX_LeftThumbXRight 16
    * XBOX_LeftThumbYUp 17
    * XBOX_RightThumbXRight 18
    * XBOX_RightThumbYUp 19
    * XBOX_LeftThumbXLeft 20
    * XBOX_LeftThumbYDown 21
    * XBOX_RightThumbXLeft 22
    * XBOX_RightThumbYDown 23

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   inputController input

Parameters:
:   input: [Number](Number "Number") - controller input 0...31 (see description) or -1 for controller detection.

Return Value:
:   [Number](Number "Number") - value of the controller input 0...1. When input is -1, return is 1 if controller is available, 0 - if controller is unavailable

### Examples

Example 1:
:   State of the fire trigger:

    <onEachFrame> { <hintSilent> <str> inputController 13 };

### Additional Information

See also:
:   [inputMouse](inputMouse "inputMouse") [inputAction](inputAction "inputAction") [actionKeys](actionKeys "actionKeys") [actionKeysImages](actionKeysImages "actionKeysImages") [actionKeysNames](actionKeysNames "actionKeysNames") [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inputController&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=inputController&oldid=338923>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")