From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.12") [1.12](offline_stub "Category:Introduced with Arma 3 version 1.12")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   This command is designed for MP. Hides object on all connected clients as well as JIP. Can be used on static objects. In singleplayer this command behaves just like [hideObject](hideObject "hideObject").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   hideObjectGlobal object

Parameters:
:   object: [Object](Object "Object") - object to hide

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   object hideObjectGlobal hidden

Parameters:
:   object: [Object](Object "Object")
:   hidden: [Boolean](Boolean "Boolean") - [true](true "true") → hidden; [false](false "false") → visible

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   hideObjectGlobal myObject; // hides myObject
    hideObjectGlobal <nearestBuilding> [2500, 2500, 0];

Example 2:
:   myObject hideObjectGlobal <true>; // hides myObject
    myObject hideObjectGlobal <false>; // shows myObject

Example 3:
:   [myObject, <true>] <remoteExec> ["hideObjectGlobal", 2]; // remote-executes hideObjectGlobal from a client to the server

### Additional Information

See also:
:   [hideObject](hideObject "hideObject") [isObjectHidden](isObjectHidden "isObjectHidden") [deleteCollection](deleteCollection "deleteCollection")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=hideObjectGlobal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Jun 27, 2015 - 18:14 (UTC)
:   [hideObject](hideObject "hideObject") and hideObjectGlobal disable object collision in addition to rendering. **A3 1.45.131175**
    (tested by hiding buildings and running through, driving through, flying through, and shooting through where the building used to be)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Sep 01, 2016 - 12:04 (UTC)
:   As of **A3 1,62.134494** running **hideObjectGlobal** in big loop may cause some objects not to be hidden for a players already connected or passed **JIP**. To avoid players rendering desync consider running that in **preInit** schedule of a server.

[DrSova](offline_stub "User:DrSova") - [c](offline_stub "Special:Contributions/DrSova")
:   Posted on Aug 07, 2017 - 12:44 (UTC)
:   In **A3 1.72.142342** when you hide object via hideObjectGlobal, model sounds still be audible.
    For e.g. if you delete apex house from map, you still hear a conditioner sound at this spot

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Oct 13, 2018 - 18:36 (UTC)
:   Eventhandlers such as "explosion" will work on hidden objects

Retrieved from "<https://community.bistudio.com/wiki?title=hideObjectGlobal&oldid=369350>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.12](offline_stub "Category:Introduced with Arma 3 version 1.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")