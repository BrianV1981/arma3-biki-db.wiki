From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns a list of button names assigned to the given user action. You can find the action names in config class ControllerSchemes or [user action names](offline_stub "Category:Key Actions").

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   actionKeysNamesArray userAction

Parameters:
:   userAction: [String](String "String") - name of the action

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Alternative Syntax

Syntax:
:   actionKeysNamesArray [userAction, maxKeys, inputDevicePriority]

Parameters:
:   userAction: [String](String "String") - name of the action
:   maxKeys: [Number](Number "Number") - maximum number of keys to return

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.36") [1.36](offline_stub "Category:Introduced with Arma 3 version 1.36")
:   inputDevicePriority: [String](String "String") - (Optional) result sorted by inputDevicePriority with values:

    * "Mouse"
    * "Keyboard"
    * "Stick"
    * "Gamepad"
    * "Tracker"
    * "Combo" (mouse and keyboard combinations)
    * "Controler"[sic](offline_stub "Template:sic") (any controller other than mouse or keyboard)

    Other values are considered as:

    * "Unsorted"

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   _actionList [=](a___b) actionKeysNamesArray "ReloadMagazine";

Example 2:
:   _actionList [=](a___b) actionKeysNamesArray ["ReloadMagazine", 1];

### Additional Information

See also:
:   [actionKeys](actionKeys "actionKeys") [actionKeysImages](actionKeysImages "actionKeysImages") [actionKeysNames](actionKeysNames "actionKeysNames") [actionName](actionName "actionName") [inputAction](inputAction "inputAction")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=actionKeysNamesArray&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=actionKeysNamesArray&oldid=376357>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")