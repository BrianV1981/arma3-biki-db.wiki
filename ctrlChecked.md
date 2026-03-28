From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the current state of given [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") control. Since Arma 3 v1.72 it is possible to query multiple checkboxes by providing checkbox index. For more information see [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES").

    ⓘ

    The "CheckBoxesSelChanged" control EH returns the control, index of changed checkbox and its current checked state. The checked state however is not a [Boolean](Boolean "Boolean") but [Number](Number "Number") 0 or 1. To convert ctrlChecked command output into number as well, use [parseNumber](parseNumber "parseNumber") command

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   ctrlChecked control

Parameters:
:   control: [Control](Control "Control") - [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") control. If control contain multiple checkboxes, only checkbox with index 0 is queried.

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") checked, [false](false "false") unchecked

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

### Alternative Syntax

Syntax:
:   control ctrlChecked index

Parameters:
:   control: [Control](Control "Control") - [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") control
:   index: [Number](Number "Number") - checkbox index

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") checked, [false](false "false") unchecked

### Examples

Example 1:
:   ctrlChecked _control;

Example 2:
:   _control ctrlChecked 3;

### Additional Information

See also:
:   [ctrlSetChecked](ctrlSetChecked "ctrlSetChecked") [cbChecked](cbChecked "cbChecked") [cbSetChecked](cbSetChecked "cbSetChecked")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlChecked&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlChecked&oldid=353343>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")