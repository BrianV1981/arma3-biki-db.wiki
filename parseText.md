From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Creates a structured text by parsing the given XML description. Do not use parseText when displaying a localized text from [Stringtable.xml](Stringtable.xml "Stringtable.xml").  
    A detailed explanation of all formatting possibilities can be found at [Structured Text](Structured_Text "Structured Text").

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Structured Text](offline_stub "Category:Command Group: Structured Text")

### Syntax

Syntax:
:   parseText text

Parameters:
:   text: [String](String "String")

Return Value:
:   [Structured Text](Structured_Text "Structured Text")

### Examples

Example 1:
:   <private> _Stxt [=](a___b) parseText "First line<img image='data\isniper.paa'/><br/>Second line";

Example 2:
:   <hintSilent> parseText <format>["<t size='1.25' font='Zeppelin33' color='#ff0000'>%1 lives remaining.</t>", 12];

Example 3:
:   <private> _clickableLink [=](a___b) parseText "<a href='http://arma3.com'>A3</a>";

### Additional Information

See also:
:   [Structured Text](Structured_Text "Structured Text") [composeText](composeText "composeText") [text](text "text") [localize](localize "localize") [ctrlSetStructuredText](ctrlSetStructuredText "ctrlSetStructuredText")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=parseText&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dr_Eyeball](offline_stub "User:Dr Eyeball") - [c](offline_stub "Special:Contributions/Dr Eyeball")
:   Posted on Sep 01, 2016 - 06:47 (UTC)
:   To convert a structured text back to a string type, just use:

    _str [=](a___b) <str> parseText _structuredText;

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Sep 01, 2017 - 13:23 (UTC)
:   If you are parsing user-defined strings like player names, you may want to convert special characters to their [XML entities](https://en.wikipedia.org/wiki/Character_encodings_in_HTML#XML_character_references) as a precaution beforehand, otherwise the result might be corrupted.

    <private> _escapeXML [=](a___b)
    {
    [_this](Magic_Variables#this)
    <regexReplace> ["&", "&amp;"]
    <regexReplace> ["<", "&lt;"]
    <regexReplace> [">", "&gt;"]
    <regexReplace> ['"', "&quot;"]
    <regexReplace> ["'", "&apos;"]
    };
    <private> _name [=](a___b) '<A&M> Paul "Bear" Bryant';
    <private> _escapedName [=](a___b) _name <call> _escapeXML;
    <private> _redName [=](a___b) parseText <format> ["<t color='#ff0000'>%1</t>", _escapedName];

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Oct 13, 2023 - 12:02 (UTC)
:   Here is a useful script snippet to safely use angled braces and ampersand in structured texts:

    _string <regexReplace> ["&", "&amp;"] <regexReplace> ["<", "&lt;"]

Retrieved from "<https://community.bistudio.com/wiki?title=parseText&oldid=364995>"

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
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Structured Text](offline_stub "Category:Command Group: Structured Text")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")