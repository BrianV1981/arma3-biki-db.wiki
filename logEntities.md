From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.18") [1.18](offline_stub "Category:Introduced with Arma 3 version 1.18")

Hover & click on the images for description

### Description

Description:
:   Creates a log file containing the list of all game entities in scene.
    The file is created in the same directory as [.rpt file](Crash_Files "Crash Files").

    ⓘ

    [BattlEye](BattlEye "BattlEye")'s RCON variant of this command is #logEntities (see also [Multiplayer Server Commands](Multiplayer_Server_Commands "Multiplayer Server Commands")).

    File name example: logEntities_4688_12-04-2014_12-19-39.log

    File content example: Show example

    ```
    ====================== Vehicles =======================

    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:1, Out: 0, NetID:2:3, Pos: [2476.243896][73.782043], N:B_Soldier_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2471.500977][62.477680], N:Snake_random_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2489.192383][73.935181], N:Snake_random_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2487.953857][73.828362], N:Snake_random_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2800.174805][96.234093], N:Rabbit_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2825.378418][2.068635], N:Rabbit_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2888.919434][6.837101], N:Rabbit_F
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:0:0, Pos: [2910.756104][16.089361], N:Rabbit_F
    > Loc:0, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 1, AnyPl:0, Out: 0, NetID:2:0, Pos: [9.000000][9.000000], N:Logic

    Total objects: 9
    Statistics objects: 9

    IsLocal: 8
    IsMarkedToDelete: 0
    IsDestroyed: 0
    IsDamageDestroyed: 0
    IsDamageDead: 0
    IsNotSimulated: 9
    IsVisible: 1
    IsAnyPlayer: 1
    IsOutsideMap: 0

    =================== Slow vehicles =====================

    Total objects: 214
    Statistics objects: 0

    Static objects are accounted in total object count but not included in statistics

    IsLocal: 0
    IsMarkedToDelete: 0
    IsDestroyed: 0
    IsDamageDestroyed: 0
    IsDamageDead: 0
    IsNotSimulated: 0
    IsVisible: 0
    IsAnyPlayer: 0
    IsOutsideMap: 0

    =================== Out vehicles ====================

    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:2:1, Pos: [2476.243896][73.782043], N:Supply40
    > Loc:1, ForDel:0, Dstr:0, DmgDstr:0, DmgDead:0, Sim:1, Inv: 0, AnyPl:0, Out: 0, NetID:2:2, Pos: [2476.243896][73.782043], N:Supply140

    Total objects: 2
    Statistics objects: 2

    IsLocal: 2
    IsMarkedToDelete: 0
    IsDestroyed: 0
    IsDamageDestroyed: 0
    IsDamageDead: 0
    IsNotSimulated: 2
    IsVisible: 0
    IsAnyPlayer: 0
    IsOutsideMap: 0
    ```

    [↑ Back to spoiler's top](#bikisp69c23ce5c7348)

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")

### Syntax

Syntax:
:   logEntities

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   logEntities;

### Additional Information

See also:
:   [entities](entities "entities") [nearEntities](nearEntities "nearEntities") [diag_log](diag_log "diag log") [diag_fps](diag_fps "diag fps") [diag_fpsmin](diag_fpsmin "diag fpsmin") [diag_frameno](diag_frameno "diag frameno") [diag_tickTime](diag_tickTime "diag tickTime") [diag_captureFrame](diag_captureFrame "diag captureFrame") [exportJIPMessages](exportJIPMessages "exportJIPMessages")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=logEntities&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=logEntities&oldid=369445>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.18](offline_stub "Category:Introduced with Arma 3 version 1.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")