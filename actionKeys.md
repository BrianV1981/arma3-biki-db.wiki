From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns [Array](Array "Array") containing [dikCodes](DIK_KeyCodes "DIK KeyCodes") of keys, buttons and combos assigned to the given user action. Action names could be found in config class ControllerSchemes or [user action names](offline_stub "Category:Key Actions") or user profile, for example:

    ```
    keyWatch[] = { 24 };
    ```

    To retrieve the value, use the property name without 'key':

    actionKeys "Watch"; // 24

    In addition, some of the actions are also listed in here: [inputAction/actions](inputAction_actions "inputAction/actions")

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   actionKeys userAction

Parameters:
:   userAction: [String](String "String")

Return Value:
:   [Array](Array "Array") of [Numbers](Number "Number")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

### Alternative Syntax

Syntax:
:   actionKeys [userAction]

Parameters:
:   userAction: [String](String "String")

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   _arrayOfNumbers [=](a___b) actionKeys "ReloadMagazine";

Example 2:
:   From Arma 3 v2.08:

    _arrayOfStrings [=](a___b) actionKeys ["ReloadMagazine"];

### Additional Information

See also:
:   [actionKeysNames](actionKeysNames "actionKeysNames") [actionKeysNamesArray](actionKeysNamesArray "actionKeysNamesArray") [actionKeysImages](actionKeysImages "actionKeysImages") [actionName](actionName "actionName") [inputAction](inputAction "inputAction") [addUserActionEventHandler](addUserActionEventHandler "addUserActionEventHandler")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=actionKeys&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on May 11, 2016 - 02:36 (UTC)
:   If an action key is configured with a modifier (e.g. "Right Ctrl + M" for "MiniMapToggle"), the DIK code returned by this command has a weird value, equivalent to the following:  

    :   Left Ctrl + Key = 486539264 + DIK
    :   Left Shift + Key = 704643072 + DIK
    :   Left Alt + Key = 939524096 + DIK
    :   Right Ctrl + Key = -1660944384 + DIK
    :   Right Shift + Key = 905969664 + DIK
    :   Right Alt + Key = -1207959552 + DIK</sqf>

    This increases the difficulty of accurately comparing key codes to actionKeys in [UI event handlers](User_Interface_Event_Handlers "User Interface Event Handlers"). Those strange numbers are probably due to bit flags being added to the DIK value by the game engine for easier storage in the [ArmaProfile](Profile "Profile").  
    In case of mouse buttons, actionKeys will also return values that are different from those in "MouseButton" UI events:  

    :   LMB: MouseButton 0 = actionKeys 65536
    :   RMB: MouseButton 1 = actionKeys 65665 (65536 + 1 + 128)
    :   MMB: MouseButton 2 = actionKeys 65538 (65536 + 2)
    :   4MB: MouseButton 3 = actionKeys 65539 (65536 + 3)
    :   5MB: MouseButton 4 = actionKeys 65540 (65536 + 4)

    The values above are valid for a right-handed mouse configuration, and may or may not differ for a left-handed config.
      
    *Note edited by [R3vo](offline_stub "User:R3vo") ([talk](User_talk_R3vo "User talk:R3vo")) 13:04, 19 March 2021 (CET)*

[Commy2](offline_stub "User:Commy2") - [c](offline_stub "Special:Contributions/Commy2")
:   Posted on Aug 06, 2016 - 12:24 (UTC)
:   **The values described by [AgentRev](offline_stub "User:AgentRev") cannot be compared reliably.** All numbers in SQF are floats and those are only precise up to 7 digits.  

    486539264 [+](_) 19 [==](a____b) 486539264 [+](_) 20 // returns true

    The DIK codes for LCtrl + R and LCtrl + T are indistinguishable.
      
    *Note edited by [R3vo](offline_stub "User:R3vo") ([talk](User_talk_R3vo "User talk:R3vo")) 13:04, 19 March 2021 (CET)*

Retrieved from "<https://community.bistudio.com/wiki?title=actionKeys&oldid=330779>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")