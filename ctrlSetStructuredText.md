From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Set the [Structured Text](Structured_Text "Structured Text") which will be displayed in [structured text control](DialogControls-Text#CT_STRUCTURED_TEXT.3D13 "DialogControls-Text").

Problems:
:   Using this command will modify the provided *structuredText* - a way to circumvent this issue is to [parseText](parseText "parseText") in-line. See [Notes](#Notes).

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")[Structured Text](offline_stub "Category:Command Group: Structured Text")

### Syntax

Syntax:
:   control ctrlSetStructuredText structuredText

Parameters:
:   control: [Control](Control "Control")
:   structuredText: [Structured Text](Structured_Text "Structured Text")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _control ctrlSetStructuredText <parseText> "First line<img image=data\isniper.paa /><br />Second line"

Example 2:
:   To adjust text vertically, add extra line above with blank space (&#160;) and set its size accordingly:

    <with> <uiNamespace> <do> {
    button [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscShortcutButton", -1];
    button <ctrlSetPosition> [0,0,0.3,0.1];
    button <ctrlCommit> 0;
    button ctrlSetStructuredText <parseText>
    "<t size='0.5'>&#160;</t><br/><t size='1' align='center'>Button Text&#160;&#160;</t>";
    };

Example 3:
:   There is a bug with valign that requires adding 1 extra trailing space per line to the displayed text in order to keep it centered horizontally:

    <disableSerialization>;
    <private> _ctrl [=](a___b) <findDisplay> 46 <ctrlCreate> ["RscStructuredText", -1];
    _ctrl <ctrlSetPosition> [0, 0, 0.5, 0.5];
    _ctrl <ctrlSetBackgroundColor> [0, 0, 0, 1];
    _ctrl <ctrlCommit> 0;
    <private> _lineHeight [=](a___b) <getNumber> (<configFile> [>>](config_greater_greater_name) "RscStructuredText" [>>](config_greater_greater_name) "size");
    <private> _linesTotal [=](a___b) (<ctrlPosition> _ctrl <select> 2) [/](a___b) _lineHeight;
    <private> _trailingSpace [=](a___b) "";
    <for> "_i" <from> 1 <to> _linesTotal <do> { _trailingSpace [=](a___b) _trailingSpace [+](_) " " };
    _ctrl ctrlSetStructuredText <parseText> <format> ["<t size='%1'><t size='1' align='center' valign='middle'>%2%3</t> </t>", _linesTotal, "------ Centered Text ------", _trailingSpace];

### Additional Information

See also:
:   [Structured Text](Structured_Text "Structured Text") [composeText](composeText "composeText") [parseText](parseText "parseText") [text](text "text")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlSetStructuredText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dscha](offline_stub "User:Dscha") - [c](offline_stub "Special:Contributions/Dscha")
:   Posted on Mar 20, 2020 - 19:48 (UTC)
:   When using [parseText](parseText "parseText") on an RscStructuredText control, with **custom Attributes** set (extra config Class), it needs to be in the same line as ctrlSetStructuredText:

    _text [=](a___b) "abc";
    _ctrl ctrlSetStructuredText <parseText> _text;

      
    The following Code would use **none** of the custom Attributes of the selected Control, instead it falls back to Standard Values (Font, Size, Color, Align, etc)

    _text [=](a___b) <parseText> "abc";
    _ctrl ctrlSetStructuredText _text;

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlSetStructuredText&oldid=321026>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Command Group: Structured Text](offline_stub "Category:Command Group: Structured Text")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")