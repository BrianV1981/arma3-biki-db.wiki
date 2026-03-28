From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

Hover & click on the images for description

### Description

Description:
:   Sets tooltip on the item with the given row and column of [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX").

    ⚠

    By default, tooltips are added for all columns no matter what column index is provided.

    This behaviour can be overwritten since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") by setting the control's property tooltipPerColumn to [true](true "true").

    See [CT_LISTNBOX documentation](CT_LISTNBOX#tooltipPerColumn "CT LISTNBOX").

Groups:
:   [GUI Control - ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")

### Syntax

Syntax:
:   lnbSetTooltip [idc, [row, column], text]

Parameters:
:   idc: [Number](Number "Number") - control's IDC
:   row: [Number](Number "Number") - row where the tooltip should be shown
:   column: [Number](Number "Number") - column where tooltip should be shown. By default it is set for every column, see description
:   text: [String](String "String") - tooltip text

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   ctrl lnbSetTooltip [[row, column], text]

Parameters:
:   ctrl: [Control](Control "Control") - control
:   row: [Number](Number "Number") - row where the tooltip should be shown
:   column: [Number](Number "Number") - column where tooltip should be shown. By default it is set for every column, see description
:   text: [String](String "String") - tooltip text

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   lnbSetTooltip [1234, [1,0], "tip"];

Example 2:
:   _ctrl lnbSetTooltip [[3,0], "top"];

### Additional Information

See also:
:   [lbSetTooltip](lbSetTooltip "lbSetTooltip") [lnbSetData](lnbSetData "lnbSetData") [lnbAddArray](lnbAddArray "lnbAddArray") [lnbAddColumn](lnbAddColumn "lnbAddColumn") [lnbAddRow](lnbAddRow "lnbAddRow") [lnbClear](lnbClear "lnbClear") [lnbColor](lnbColor "lnbColor") [lnbCurSelRow](lnbCurSelRow "lnbCurSelRow") [lnbData](lnbData "lnbData") [lnbDeleteColumn](lnbDeleteColumn "lnbDeleteColumn") [lnbDeleteRow](lnbDeleteRow "lnbDeleteRow") [lnbGetColumnsPosition](lnbGetColumnsPosition "lnbGetColumnsPosition") [lnbPicture](lnbPicture "lnbPicture") [lnbSetColor](lnbSetColor "lnbSetColor") [lnbSetColumnsPos](lnbSetColumnsPos "lnbSetColumnsPos") [lnbSetCurSelRow](lnbSetCurSelRow "lnbSetCurSelRow") [lnbSetPicture](lnbSetPicture "lnbSetPicture") [lnbSetText](lnbSetText "lnbSetText") [lnbSetValue](lnbSetValue "lnbSetValue") [lnbSize](lnbSize "lnbSize") [lnbText](lnbText "lnbText") [lnbValue](lnbValue "lnbValue")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lnbSetTooltip&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=lnbSetTooltip&oldid=349264>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")