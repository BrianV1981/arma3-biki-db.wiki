From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

Hover & click on the images for description

### Description

Description:
:   Returns the state of mouse button action, alone or in combination with key presses. For more information on codes and combos see [Arma_3:_Modded_Keybinding](Arma_3__Modded_Keybinding "Arma 3: Modded Keybinding") and [DIK_KeyCodes](DIK_KeyCodes "DIK KeyCodes") but here are some examples of how codes could be hand constructed:

    * KEYBOARD_COMBO 16777216 (0x1000000)
    * DEVICE_MOUSE 65536 (0x10000)
    * HOLD_OFFSET 0
    * CLICK_OFFSET 128 (0x80)
    * DOUBLE_CLICK_OFFSET 256 (0x100)
    * SPECIAL_COMBINATIONS 1114112 (0x110000)

    ```
    Click + Hold: BUTTON + DEVICE_MOUSE + HOLD_OFFSET = BUTTON + 65536 + 0
    Click: BUTTON + DEVICE_MOUSE + CLICK_OFFSET = BUTTON + 65536 + 128 
    Double Click: BUTTON + DEVICE_MOUSE + DOUBLE_CLICK_OFFSET = BUTTON + 65536 + 256

    RMB Click + Hold:  1 + 65536 + 0 = 65537
    RMB Click: 1 + 65536 + 128 = 65665
    RMB Double Click: 1 + 65536 + 256 = 65793

    Combo + Click + Hold: DIK * KEYBOARD_COMBO + SPECIAL_COMBINATIONS + BUTTON + HOLD_OFFSET = DIK * 16777216 + 1114112 + BUTTON + 0
    Combo + Click: DIK * KEYBOARD_COMBO + SPECIAL_COMBINATIONS + BUTTON + CLICK_OFFSET = DIK * 16777216 + 1114112 + BUTTON + 128
    Combo + Double Click: DIK * KEYBOARD_COMBO + SPECIAL_COMBINATIONS + BUTTON + DOUBLE_CLICK_OFFSET = DIK * 16777216 + 1114112 + BUTTON + 256

    LShift + RMB Click + Hold: 42 * 16777216 + 1114112 + 1 + 0 = 705757185
    LShift + RMB Click: 42 * 16777216 + 1114112 + 1 + 128 = 705757313
    LShift + RMB Double Click: 42 * 16777216 + 1114112 + 1 + 256 = 705757441
    ```

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   inputMouse button

Parameters:
:   button: [Number](Number "Number") - button number 0..7: 0-LMB, 1-RMB, 2-MMB

Return Value:
:   [Number](Number "Number") - the state of the button:

    * 0 - released
    * 1 - click
    * 2 - click + hold
    * 3 - double click
    * 4 - double click + hold

### Alternative Syntax

Syntax:
:   inputMouse combocode

Parameters:
:   combocode: [String](String "String") - code or combination (see [actionKeys](actionKeys "actionKeys"))

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if given code/combination detected, [false](false "false") otherwise

### Examples

Example 1:
:   State of the RMB:

    <onEachFrame> { <hintSilent> <str> inputMouse 1 };

Example 2:
:   Detect LCtrl + 2xRMB:

    <onEachFrame> { <hintSilent> <str> inputMouse "487653633" };

### Additional Information

See also:
:   [inputController](inputController "inputController") [inputAction](inputAction "inputAction") [actionKeys](actionKeys "actionKeys") [actionKeysImages](actionKeysImages "actionKeysImages") [actionKeysNames](actionKeysNames "actionKeysNames") [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [action](action "action")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=inputMouse&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=inputMouse&oldid=309128>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")