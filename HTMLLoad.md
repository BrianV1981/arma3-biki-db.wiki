From Bohemia Interactive Community

(Redirected from [HTMLLoad](index "HTMLLoad"))

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Load [HTML](HTML_File_Format "HTML File Format") from file or URI using given control. File path is relative to current mission dir or an absolute path (with drive letter etc.).
    The command is subject to restrictions, imposed by [CfgCommands](CfgCommands "CfgCommands") class.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") the 'title' attribute is supported within <img> and <a> html tags

    ⚠

    For unknown reasons, URL's length is limited to 255 characters.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   control htmlLoad filename

Parameters:
:   control: [Control](Control "Control")
:   filename: [String](String "String") - local file name or remote file URL

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _control htmlLoad "briefing.html";

Example 2:
:   _control htmlLoad "http://www.bistudio.com/newsfeed/arma3_news.php?build=main&language=English";

Example 3:
:   Display news item:

    0 <spawn> {
    <disableSerialization>;
    <private> _html [=](a___b) <findDisplay> 46 <createDisplay> "RscCredits" <ctrlCreate> ["RscHTML", -1];
    _html <ctrlSetBackgroundColor> [0,0,0,0.8];
    _html <ctrlSetPosition> [<safeZoneX>, <safeZoneY>, <safeZoneW>, <safeZoneH>];
    _html <ctrlCommit> 0;
    _html htmlLoad "http://www.bistudio.com/newsfeed/arma3_news.php?build=main&language=English";
    };

### Additional Information

See also:
:   [ctrlHTMLLoaded](ctrlHTMLLoaded "ctrlHTMLLoaded") [loadFile](loadFile "loadFile") [preprocessFile](preprocessFile "preprocessFile") [preprocessFileLineNumbers](preprocessFileLineNumbers "preprocessFileLineNumbers") [HTML File Format](HTML_File_Format "HTML File Format")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=htmlLoad&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[BrotherhoodOfHam](offline_stub "User:BrotherhoodOfHam") - [c](offline_stub "Special:Contributions/BrotherhoodOfHam")
:   Posted on Sep 07, 2014 - 18:02 (UTC)
:   htmlLoad works with URLs as well as html files.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Sep 07, 2014 - 19:35 (UTC)
:   While htmlLoad surprisingly does work with URLs as pointed above, the operation is blocking, meaning the whole game will freeze until the operation is complete.
    It is therefore not recommended to use this command in such way.

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Apr 21, 2015 - 18:08 (UTC)
:   Example use of URL can be found in [BIS_fnc_GUInewsfeed](BIS_fnc_GUInewsfeed "BIS fnc GUInewsfeed") with the function browser.

[Tupolov](offline_stub "User:Tupolov") - [c](offline_stub "Special:Contributions/Tupolov")
:   Posted on Oct 07, 2015 - 22:03 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

    (Arma 3) In order to use URLs, they must be included in CfgCommands -> allowedHTMLLoadURIs. In order to use URIs with params a wildcard * character is supported:
    **Script**

    _newsOnline [=](a___b) "http://alivemod.com/alive_news.php?map=" [+](_) _map [+](_) "&amp;mission=" [+](_) _mission [+](_) "&amp;player=" [+](_) _player;
    _ctrlHTML htmlLoad _newsOnline;

    **Config**

    ```
    class CfgCommands {
    	allowedHTMLLoadURIs[] += {
    		"http://alivemod.com/alive_news.php*"
    	};
    };
    ```

Retrieved from "<https://community.bistudio.com/wiki?title=htmlLoad&oldid=369066>"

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

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")