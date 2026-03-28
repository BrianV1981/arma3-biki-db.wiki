From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Used to internationalise text messages. The provided translation key is looked up in [Stringtable.xml](Stringtable.xml "Stringtable.xml") (or [Stringtable.csv](Stringtable.csv "Stringtable.csv")).

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")[Localization](offline_stub "Category:Command Group: Localization")

### Syntax

Syntax:
:   localize stringName

Parameters:
:   stringName: [String](String "String") - string which leads to localisation. Casing does not matter. [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04") A string starting with "$" is supported

Return Value:
:   [String](String "String") - text found in corresponding entry in stringtable file. If the key could not be found an empty string "" is returned and an entry is added to .rpt file, for example String STR_DN_SNAKE not found

### Examples

Example 1:
:   <hint> localize "STR_West"; // returns "BLUFOR"
    <hint> localize "STR_WEST"; // returns "BLUFOR"
    <hint> localize "STR_weSt"; // returns "BLUFOR"
    <hint> localize "STR_NonExistentString"; // returns "" and logs "String STR_NonExistentString not found"

Example 2:
:   <hint> <format> ["Go %1", localize "STR_Q_NORTH"]; // returns "Go North"

Example 3:
:   <hint> <format>
    [
    localize "STR_ACTION_DROP_WEAPON", // "STR_ACTION_DROP_WEAPON" contains "Drop %1"
    localize "STR_SN_RIFLE" // "STR_SN_RIFLE" contains "Rifle"
    ]; // returns "Drop Rifle"

Example 4:
:   localize "$STR_USRACT_ADJUST"; // returns "Adjust" since Arma 3 v2.04

### Additional Information

See also:
:   [isLocalized](isLocalized "isLocalized") [diag_localized](diag_localized "diag localized") [getTextRaw](getTextRaw "getTextRaw") [BIS_fnc_localize](BIS_fnc_localize "BIS fnc localize") [WFSideText](WFSideText "WFSideText") [parseText](parseText "parseText") [Stringtable.csv](Stringtable.csv "Stringtable.csv") [Stringtable.xml](Stringtable.xml "Stringtable.xml")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=localize&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 12, 2014 - 11:55 (UTC)
:   The command localize will strip all HTML tags from your [Stringtable.xml](Stringtable.xml "Stringtable.xml") entries, however there is a way to trick it by substituting tags with HTML code instead:

    ```
    <?xml version="1.0" encoding="utf-8"?>
    <Key ID="STR_TEST_KK">
    	<Original><![CDATA[<t color='#ff0000'>This doesn't work</t>]]></Original>
    </Key>
    <Key ID="STR_TEST_KK2">
    	<Original>&lt;t color='#ff0000'&gt;This works&lt;/t&gt;</Original>
    </Key>
    ```

    <hint> <parseText> localize "str_test_kk"; // no change of colour
    <hint> <parseText> localize "str_test_kk2"; // hint content is in red

Retrieved from "<https://community.bistudio.com/wiki?title=localize&oldid=340342>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")
* [Command Group: Localization](offline_stub "Category:Command Group: Localization")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")