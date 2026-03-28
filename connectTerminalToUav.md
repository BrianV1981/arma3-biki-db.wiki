From Bohemia Interactive Community

(Redirected from [connectTerminalToUav](index "connectTerminalToUav"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.76") [0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Connect person with UAV terminal to UAV unit. UAV Terminal item needs to be assigned to GPS slot. In MP the connection is handled [locally](local "local"), therefore it is possible for multiple MP clients to connect to the same UAV. However, each UAV can only have one connection to a terminal per MP client, so if UAV is already connected to another terminal on the same MP client, this new connection will fail.

Groups:
:   [Remote Control](offline_stub "Category:Command Group: Remote Control")

### Syntax

Syntax:
:   person connectTerminalToUAV uav

Parameters:
:   person: [Object](Object "Object")
:   uav: [Object](Object "Object")

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") on success

### Examples

Example 1:
:   bool [=](a___b) <player> connectTerminalToUAV uav1;

Example 2:
:   <player> connectTerminalToUAV <objNull>; //disconnect

### Additional Information

See also:
:   [allUnitsUAV](allUnitsUAV "allUnitsUAV") [getConnectedUAV](getConnectedUAV "getConnectedUAV") [isUAVConnected](isUAVConnected "isUAVConnected") [UAVControl](UAVControl "UAVControl") [showUAVFeed](showUAVFeed "showUAVFeed") [shownUAVFeed](shownUAVFeed "shownUAVFeed")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=connectTerminalToUAV&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=connectTerminalToUAV&oldid=363209>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.76](offline_stub "Category:Introduced with Arma 3 version 0.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Remote Control](offline_stub "Category:Command Group: Remote Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")