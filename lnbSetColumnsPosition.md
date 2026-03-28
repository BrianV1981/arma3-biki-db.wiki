From Bohemia Interactive Community

(Redirected from [lnbSetColumnsPosition](index "lnbSetColumnsPosition"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets relative screen X for ListNBox control columns positions. Setter for [lnbGetColumnsPosition](lnbGetColumnsPosition "lnbGetColumnsPosition").

Groups:
:   [GUI Control - ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")

### Syntax

Syntax:
:   lnbSetColumnsPos [idc, positions]

Parameters:
:   idc: [Number](Number "Number") - idc of the control
:   positions: [Array](Array "Array") - positions of the columns

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   ctrl lnbSetColumnsPos positions

Parameters:
:   ctrl: [Control](Control "Control") - lnb control
:   positions: [Array](Array "Array") - positions of the columns

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   lnbSetColumnsPos [101, [0.1,0.5,0.7]];

Example 2:
:   _ctrl lnbSetColumnsPos [0.1,0.5,0.7];

### Additional Information

See also:
:   [lnbAddArray](lnbAddArray "lnbAddArray") [lnbAddColumn](lnbAddColumn "lnbAddColumn") [lnbAddRow](lnbAddRow "lnbAddRow") [lnbClear](lnbClear "lnbClear") [lnbColor](lnbColor "lnbColor") [lnbCurSelRow](lnbCurSelRow "lnbCurSelRow") [lnbData](lnbData "lnbData") [lnbDeleteColumn](lnbDeleteColumn "lnbDeleteColumn") [lnbDeleteRow](lnbDeleteRow "lnbDeleteRow") [lnbGetColumnsPosition](lnbGetColumnsPosition "lnbGetColumnsPosition") [lnbPicture](lnbPicture "lnbPicture") [lnbSetColor](lnbSetColor "lnbSetColor") [lnbSetCurSelRow](lnbSetCurSelRow "lnbSetCurSelRow") [lnbSetData](lnbSetData "lnbSetData") [lnbSetPicture](lnbSetPicture "lnbSetPicture") [lnbSetText](lnbSetText "lnbSetText") [lnbSetValue](lnbSetValue "lnbSetValue") [lnbSize](lnbSize "lnbSize") [lnbText](lnbText "lnbText") [lnbValue](lnbValue "lnbValue")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lnbSetColumnsPos&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Sep 09, 2014 - 16:52 (UTC)
:   See: [List Box#LISTNBOX](List_Box#LISTNBOX "List Box")

Retrieved from "<https://community.bistudio.com/wiki?title=lnbSetColumnsPos&oldid=341220>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - ListNBox](offline_stub "Category:Command Group: GUI Control - ListNBox")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")