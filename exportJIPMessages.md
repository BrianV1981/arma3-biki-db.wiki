From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Creates a log file containing an overview on all JIP (network) messages currently in the JIP queue.
    The file is created in the same directory as [.rpt file](Crash_Files "Crash Files").

    ⓘ

    [BattlEye](BattlEye "BattlEye")'s RCON variant of this command is #exportJIPqueue (see also [Multiplayer Server Commands](Multiplayer_Server_Commands "Multiplayer Server Commands")).

    File name examples:

    * jipqueue_12024_2024-10-25_11-31-11.log (using #exportJIPqueue chat command)
    * jipqueue-12024-2024-10-25_11-31-11.fileNameParameter.log (using exportJIPMessages sqf command)

    File content example: Show example

    ```
    time = 78814.063

    ==================================================================================================
    Objects: 
    ---------------------------------------------------------------------------------------------
    	Type_96 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_107 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_109 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_113 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_118 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Unknown creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_332 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_334 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_198 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Unknown creator:4 networkId:0 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_332 creator:4 networkId:1 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_334 creator:4 networkId:2 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_96 creator:2 networkId:ID - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_109 creator:2 networkId:ID - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_113 creator:2 networkId:ID - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_118 creator:2 networkId:ID - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_195 creator:2 networkId:ID - owner __SERVER__ (2)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:4 networkId:3 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:4 networkId:4 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:4 networkId:5 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:4 networkId:6 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:4 networkId:7 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_99 creator:4 networkId:8 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_96 creator:4 networkId:12 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_96 creator:4 networkId:13 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_96 creator:4 networkId:15 - owner NAME (1c7f3773)
    ---------------------------------------------------------------------------------------------
    	Type_96 creator:4 networkId:49 - owner NAME (1c7f3773)

    ==================================================================================================
    _initMessages - Total: 7601
    	            Type_330 :     4
    	             Type_60 :     6
    	            Type_272 :    31
    	            Type_273 :    31
    	            Type_274 :  4481
    	             Type_64 :   435
    	            Type_291 :   147
    	            Type_292 :     1
    	            Type_187 :    50
    	            Type_248 :  1846
    	             Type_53 :    70
    	             Type_54 :   341
    	            Type_294 :     3
    	             Type_10 :    69
    	            Type_385 :     1
    	            Type_295 :     1
    	            Type_296 :    16
    	            Type_328 :     4
    	            Type_329 :     4
    	             Type_59 :    60

    ==================================================================================================
    _initMessagesRE - Total: 0

    ==================================================================================================
    _jipMarkerInfos - Total: 0
    ```

    [↑ Back to spoiler's top](#bikisp69c20451b5475)

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   exportJIPMessages fileName

Parameters:
:   fileName: [String](String "String") - file where to store the list

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   exportJIPMessages "myFileNameWithoutExtension";

### Additional Information

See also:
:   [didJIP](didJIP "didJIP") [didJIPOwner](didJIPOwner "didJIPOwner") [logEntities](logEntities "logEntities") [diag_captureFrame](diag_captureFrame "diag captureFrame")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=exportJIPMessages&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Oct 16, 2019 - 19:31 (UTC)
:   *Note: this may have only applied to earlier versions of the game; as of [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") no such problems are reported.*  
    Exporting JIP might crash a populated server. This doesn't seem to be exactly related to amount of data to export, since results don't vary much against unpopulated server.

Retrieved from "<https://community.bistudio.com/wiki?title=exportJIPMessages&oldid=370220>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")