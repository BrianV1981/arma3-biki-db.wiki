From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Saves all variables stored in [profileNamespace](profileNamespace "profileNamespace") to the active [Profile](Profile "Profile").

    ⓘ

    This command should be used when it is likely that the game will not be closed the usual way (e.g. via `Alt` + `F4`) or when the data is important and must not be lost due to a game crash.

    ⚠

    * This command triggers a file operation. As file operations are slow (even on SSDs), it is not recommended to use this command too frequently (i.e. several times per second).
    * Do not save large amounts of data to the profile; the larger the profile file gets, the slower it loads!
    * The [profileNamespace](profileNamespace "profileNamespace") is saved automatically when the game is closed.

    [![Take On Helicopters](/wikidata/images/thumb/d/db/tkoh_logo_small.png/32px-tkoh_logo_small.png)](offline_stub "Take On Helicopters")

    Heliport status, used in the Career mode for example, is stored in the file that is modified by this command, so be mindful of this to avoid losing data and progress.

Groups:
:   [Namespaces](offline_stub "Category:Command Group: Namespaces")[Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   saveProfileNamespace

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <profileNamespace> <setVariable> ["TAG_lastPlayerLocation", <getPosASL> <player>];
    saveProfileNamespace; // Optional since namespace is saved when game is closed

### Additional Information

See also:
:   [saveMissionProfileNamespace](saveMissionProfileNamespace "saveMissionProfileNamespace") [save3DENPreferences](save3DENPreferences "save3DENPreferences") [profileNamespace](profileNamespace "profileNamespace") [Profile](Profile "Profile")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=saveProfileNamespace&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=saveProfileNamespace&oldid=369335>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Namespaces](offline_stub "Category:Command Group: Namespaces")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")