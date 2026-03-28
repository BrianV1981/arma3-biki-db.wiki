From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Gives a broken down version of [actionKeys](actionKeys "actionKeys") return. Returns an [Array](Array "Array") containing the breakdowns of the [dikCodes](DIK_KeyCodes "DIK KeyCodes") of keys, buttons and combos assigned to the given user action.  
    Action names can be found in config class ControllerSchemes or [user action names](offline_stub "Category:Key Actions") or user profile (see [Example 1](#Example_1)).  
    In addition, some of the actions are also listed here: [inputAction/actions](inputAction_actions "inputAction/actions")
    The Key Device can be one of several types:

    * "KEYBOARD"
    * "MOUSE_BUTTON"
    * "MOUSE_AXIS"
    * "JOYSTICK_BUTTON"
    * "JOYSTICK_AXIS"
    * "JOYSTICK_POV"
    * "XINPUT" - (Xbox) Controller Input
    * "TRACKER" - Motion Tracking (TrackIR, Tobii etc)

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   actionKeysEx userAction

Parameters:
:   userAction: [String](String "String") - user action name (see [inputAction/actions](inputAction_actions "inputAction/actions"))

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format [mainKeyArray, comboKeyArray, isDoubleTap]:

    * mainKeyArray: [Array](Array "Array") with [dikCode, device, deviceId]
      + dikCode: [Number](Number "Number")
      + device: [String](String "String")
      + deviceId: [Number](Number "Number") - only given if the device is a Joystick type
    * comboKeyArray: [Array](Array "Array") identical to *mainKeyArray* - filled only if the action key is a key combination
      + dikCode: [Number](Number "Number")
      + device: [String](String "String")
      + deviceId: [Number](Number "Number") - identical to *mainKeyArray*'s *deviceId* as it is impossible to use two different Joystick devices in a key combination
    * isDoubleTap: [Boolean](Boolean "Boolean") - is the action key a double-tap. In case of a combination key this applies to the main key.

### Examples

Example 1:
:   To retrieve the following key's data, use the property name without 'key':

    ```
    keyWatch[] = { 24 };
    ```

    actionKeysEx "Watch"; // [[[24, "KEYBOARD"], [], false]]

Example 2:
:   <private> _result [=](a___b) actionKeysEx "OpticsMode"; // [[[129,"MOUSE_BUTTON"],[29,"KEYBOARD"],false],[[181,"KEYBOARD"],[],false]]

### Additional Information

See also:
:   [actionKeys](actionKeys "actionKeys") [actionKeysNames](actionKeysNames "actionKeysNames") [actionKeysNamesArray](actionKeysNamesArray "actionKeysNamesArray")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=actionKeysEx&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=actionKeysEx&oldid=377679>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")