From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.58") [0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")

Hover & click on the images for description

### Description

Description:
:   Sets tooltip for item with given index of the listbox or combobox with id idc of the topmost user dialog to the given data.

Groups:
:   [GUI Control - ListBox](offline_stub "Category:Command Group: GUI Control - ListBox")

### Syntax

Syntax:
:   lbSetTooltip [idc, index, tooltip]

Parameters:
:   idc: [Number](Number "Number")
:   index: [Number](Number "Number")
:   tooltip: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   control lbSetTooltip [index, tooltip]

Parameters:
:   control: [Control](Control "Control")
:   index: [Number](Number "Number")
:   tooltip: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   lbSetTooltip [101, 1, "tooltip"];

Example 2:
:   _control lbSetTooltip [0, "another tooltip"];

### Additional Information

See also:
:   [lbTooltip](lbTooltip "lbTooltip") [lnbSetTooltip](lnbSetTooltip "lnbSetTooltip") [lbAdd](lbAdd "lbAdd") [lbClear](lbClear "lbClear") [lbColor](lbColor "lbColor") [lbCurSel](lbCurSel "lbCurSel") [lbData](lbData "lbData") [lbDelete](lbDelete "lbDelete") [lbIsSelected](lbIsSelected "lbIsSelected") [lbPicture](lbPicture "lbPicture") [lbSelection](lbSelection "lbSelection") [lbSetColor](lbSetColor "lbSetColor") [lbSetCurSel](lbSetCurSel "lbSetCurSel") [lbSetData](lbSetData "lbSetData") [lbSetPicture](lbSetPicture "lbSetPicture") [lbSetSelected](lbSetSelected "lbSetSelected") [lbSetValue](lbSetValue "lbSetValue") [lbSize](lbSize "lbSize") [lbSort](lbSort "lbSort") [lbSortByValue](lbSortByValue "lbSortByValue") [lbText](lbText "lbText") [lbValue](lbValue "lbValue")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lbSetTooltip&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted: Sep 10 2014

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5")
:   More information on the [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") command family can be found [here](CT_LISTBOX#Scripting_Example "CT LISTBOX").

[Nelis75733126](offline_stub "User:Nelis75733126") - [c](offline_stub "Special:Contributions/Nelis75733126")
:   Posted on Aug 09, 2017 - 13:03 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

    if you want to put linebreaks into a tooltip, use this method:

    <format> ["%1,%2%3", "Hi", <parseText> "\n", "my name is Will"];

Retrieved from "<https://community.bistudio.com/wiki?title=lbSetTooltip&oldid=364888>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.58](offline_stub "Category:Introduced with Arma 3 version 0.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - ListBox](offline_stub "Category:Command Group: GUI Control - ListBox")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")