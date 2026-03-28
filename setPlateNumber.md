From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.82") [1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Change the license plates on any vehicle which has plates configured. Max 15 characters are allowed!

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle setPlateNumber string

Parameters:
:   vehicle: [Object](Object "Object")
:   string: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <vehicle> <player> setPlateNumber "K2000";

Example 2:
:   Reset plate to the world's randomised template:

    <private> _return [=](a___b) "";
    <private> _cfg [=](a___b) (<configFile> [>>](config_greater_greater_name) "CfgWorlds" [>>](config_greater_greater_name) <worldName>);
    {
    _return [=](a___b) _return [+](_) (<call> {
    <if> ([_x](Magic_Variables#x) [==](a____b) "$") <exitWith> {
    <selectRandom> (<getText> (_cfg [>>](config_greater_greater_name) "plateLetters") <splitString> "")
    };
    <if> ([_x](Magic_Variables#x) [==](a____b) "#") <exitWith> {
    <selectRandom> ["0","1","2","3","4","5","6","7","8","9"]
    };
    [_x](Magic_Variables#x)
    });
    } <forEach> (<getText> (_cfg [>>](config_greater_greater_name) "plateFormat") <splitString> "");
    _car setPlateNumber _return;

### Additional Information

See also:
:   [getPlateNumber](getPlateNumber "getPlateNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setPlateNumber&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Apr 19, 2018 - 05:34 (UTC)
:   **NOTICE**: If this command is performed where the argument is remote, the plate will change and [getPlateNumber](getPlateNumber "getPlateNumber") will also return the new value, until vehicle owner sync it back to original in ~10 seconds after.

Retrieved from "<https://community.bistudio.com/wiki?title=setPlateNumber&oldid=353037>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.82](offline_stub "Category:Introduced with Arma 3 version 1.82")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")