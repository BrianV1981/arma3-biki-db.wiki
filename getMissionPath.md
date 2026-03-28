From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

Hover & click on the images for description

### Description

Description:
:   Returns mission root plus the filename in a form of filepath to be used with commands requiring absolute path such as [playSound3D](playSound3D "playSound3D"), [drawIcon3D](drawIcon3D "drawIcon3D"), [createSimpleObject](createSimpleObject "createSimpleObject"), etc.
    Any leading "\" in the filename will be stripped as the mission root includes one already.

Groups:
:   [System](offline_stub "Category:Command Group: System")[Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   getMissionPath filename

Parameters:
:   filename: [String](String "String")

Return Value:
:   [String](String "String") - absolute path

### Examples

Example 1:
:   // returns e.g "C:\Users\Username\Documents\Arma 3\missions\MissionName.Altis\icons\myIcon.paa"
    <private> _path [=](a___b) getMissionPath "icons\myIcon.paa";
    <private> _path [=](a___b) getMissionPath "\icons\myIcon.paa"; // leading \ is also fine

Example 2:
:   // returns e.g "C:\Users\Username\Documents\Arma 3\missions\MissionName.Altis\" with the trailing \
    <private> _root [=](a___b) getMissionPath "";

### Additional Information

See also:
:   [missionConfigFile](missionConfigFile "missionConfigFile") [playSound3D](playSound3D "playSound3D") [drawIcon3D](drawIcon3D "drawIcon3D") [createSimpleObject](createSimpleObject "createSimpleObject") [description.ext](Description.ext "Description.ext") [playSoundUI](playSoundUI "playSoundUI")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getMissionPath&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Apr 18, 2023 - 20:54 (UTC)
:   Before the introduction of getMissionPath, absolute mission directory could be obtained as follow in config:

    ```
    __EXEC(MISSION_DIRECTORY = __FILE__ select [0, count __FILE__ - 15])
    // ...
    texture = __EVAL(MISSION_DIRECTORY + "subDirectory\texture.paa");
    ```

Retrieved from "<https://community.bistudio.com/wiki?title=getMissionPath&oldid=339107>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")