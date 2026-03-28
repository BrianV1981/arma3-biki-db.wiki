From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Returns the width of the control text including left and right margins (0.008 each). Supported control [types](ctrlType "ctrlType") are:

    * [CT_STATIC](CT_STATIC "CT STATIC") 0
    * [CT_EDIT](CT_EDIT "CT EDIT") 2
    * [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") 13
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") 40
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") 41
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") 16
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [CT_BUTTON](CT_BUTTON "CT BUTTON") 1
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06") [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") 11

    ⓘ

    For control-independent text width estimate see [getTextWidth](getTextWidth "getTextWidth").

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   ctrlTextWidth control

Parameters:
:   control: [Control](Control "Control")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   <private> _w [=](a___b) ctrlTextWidth _ctrl;

### Additional Information

See also:
:   [getTextWidth](getTextWidth "getTextWidth") [ctrlTextHeight](ctrlTextHeight "ctrlTextHeight") [ctrlSetText](ctrlSetText "ctrlSetText") [ctrlType](ctrlType "ctrlType") [Arma: GUI Configuration](Arma__GUI_Configuration "Arma: GUI Configuration")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlTextWidth&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Oct 28, 2020 - 22:10 (UTC)
:   When working with multiline controls ctrlTextWidth or [getTextWidth](getTextWidth "getTextWidth") will not return a proper value since the text will be treated as one long line.  
    **Solution (Execute in [Eden Editor](offline_stub "Category:Eden Editor")):**

    <disableSerialization>;
    <private> _display [=](a___b) <findDisplay> 313 <createDisplay> "RscDisplayEmpty";
    <private> _edit [=](a___b) _display <ctrlCreate> ["RscEditMulti", -1];
    _edit <ctrlSetPosition> [0,0,1,1];
    _edit <ctrlSetBackgroundColor> [0,0,0,1];
    _edit <ctrlSetFont> "EtelkaMonospacePro";
    _edit <ctrlSetFontHeight> 0.03;
    _edit <ctrlCommit> 0;
    <private> _longestLineWidth [=](a___b) 0;
    <private> _exampleString [=](a___b) "abcdefghijklmnopqrstuvxyz0134567890";
    <private> _text [=](a___b) "";
    <for> "_lines" <from> 1 <to> 400 <do> // loop through all lines and find the longest one
    {
    _lineText [=](a___b) _exampleString <select> [<round> <random> 35];
    _longestLineWidth [=](a___b) _longestLineWidth <max> (_lineText <getTextWidth> ["EtelkaMonospacePro", 0.03]);
    _text [=](a___b) _text [+](_) _lineText [+](_) <endl>;
    };
    _edit <ctrlSetPositionW> (_longestLineWidth [+](_) 2 [*](a___b) 0.008); // width of longest line + left and right margin set in engine
    _edit <ctrlCommit> 0;
    _edit <ctrlSetText> _text;

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Jun 20, 2025 - 04:57 (UTC)
:   If you have [ui2textures](Procedural_Textures#UI_On_Texture "Procedural Textures") in the text, there is a slight change this command can return NaN if texture is bugged, can be checked with [finite](finite "finite") for these rare cases.

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlTextWidth&oldid=373703>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")