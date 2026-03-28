From Bohemia Interactive Community

Category: [Community Tools](offline_stub "Category:Community Tools")

[![bi symbol white.png](/wikidata/images/thumb/3/3c/bi_symbol_white.png/28px-bi_symbol_white.png)](Bohemia_Interactive "Bohemia Interactive")

**Disclaimer: This page describes an unofficial tool created without permission or support of [Bohemia Interactive](Bohemia_Interactive "Bohemia Interactive").**  

The product itself and its usage may be violating rights of Bohemia Interactive and is in no way endorsed or recommended by Bohemia Interactive.

See also **[Official Tools](offline_stub "Category:Official Tools")**.

[![](/wikidata/images/f/f1/ARmAtEcNew_Icon.png)](offline_stub)

ArmATechSquad

| ArmAtechSquad Dedicated Server Tool | |
| --- | --- |
| ArmATech | |
| 3D | ArmaTech |
| Missions | N/A |
| Released | 02.07.08 |
| Version | 1.9.1.0 |
| Link | [Download](http://www.armatechsquad.com/ArmAHost/file/36/ArMaTeC-Dedicated-Server-Tool-setup-7z) |

|  |  |  |
| --- | --- | --- |
| |  |  | | --- | --- | | **ArmA Demo Support** | Just added ArmA Demo mode this will help u fully setup a demo server. | |

|  |  |  |
| --- | --- | --- |
| |  |  | | --- | --- | | **Updated 21.05 02.07.08** | Added Server Info anf also changed all options to run form the reg | |

ArmAtechSquad Dedicated Server Tool

## Introduction

This is a tool to help you manage your Armed Assault Server.

I created this as I thought it might help some people to contribute some of there servers for the Armed Assault Community.

## What can it Do

### ArmA Control Options

* Start Server - Start the Armed Assault Server. (Note: Default Start EXE is ArmA_Server.exe but ArmA.exe is also supported)

* Start Single Player - Start ArmA.exe in single player mode. (Note: See Single Player window for Direct Play options)

* Close ArmA - Kill the ArmA_Server.exe.

* Close Server - Kill the ArmA.exe.

### Dedicated Server Options

#### Main Server Info

This is for all the server main options

[![techImage1.jpg](/wikidata/images/thumb/9/9f/techImage1.jpg/400px-techImage1.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

* Auto Start - This option when checked will automatically start the server when the tool is loaded. (Note: Add to windows startup to load when you logon)

* Hide Server - This option when checked will hide the server window from the desktop. (Note: You will need to use the "Close Server" button)

* Server Name - Server Hostname, the one visible in the game browser.

* Server Password - Password required when connecting to server.

* Admin password - Password to protect admin access.

* Message of the day - Server welcome message.

* Port - Port for the server to use.

* Max Players = the maximum number of players that can connect to one server.

* ArmA Reporting Location -private server - no reporting ("armedass.master.gamespy.com" to report to the master server).

* Restart On Error - When checked will load the ArmA server via a batch (restart.bat) in the ArmA directory selected.

[![636px 193px](/wikidata/images/0/04/armatecautorestart.gif)](offline_stub "636px 193px")

* Check ID's - When checked will not allow duplicate game ids.

* Persistent Battlefield - Enables or disables the persistent battlefield. Default 0.

* Check add-ons Signature - Enables or disables the signature verification for add-ons. Default = 0.

* Disable VoN - Enables or disables the Voice over Net. Default = 0.

* Netlog - Don’t think this works yet but it don’t error so hey its there.

* Mod Check - Require users have the same mods as the server.

|  |  |  |
| --- | --- | --- |
| |  |  | | --- | --- | | **Mod Check Warning** | With this option enabled the server will only let you join if you are matching its loaded mods. | |

* Vote Threshold - When one third agrees, this is enough to confirm a vote.

* Vote Mission Players - Start voting for missions when 3 players connect.

* MOTD Interval - If Message of the day has multiple lines, how fast to show these in succession.

#### Missions and Mods

[![armatecdsmonmissionsandmods.jpg](/wikidata/images/thumb/a/ae/armatecdsmonmissionsandmods.jpg/400px-armatecdsmonmissionsandmods.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

ArmA Server Missions window

* Cadet Mode - (not only AI, but radar, map etc)

* Veteran Mode - Same as above.

* Insert - Mission name and both params that are filled in
  + Mission name = the full mp mission file name but with out the .pbo at end
    - e.g. UNA(C38)_Coalition.Sara.pbo would be inserted as UNA(C38)_Coalition.Sara
  + Params 1 & 2 = Defualt Pre Defined mission settings

* Load Defaults - Load a list default missions

#### File Check

[![armatecdsmonfilecheck.jpg](/wikidata/images/thumb/2/2e/armatecdsmonfilecheck.jpg/400px-armatecdsmonfilecheck.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

This window is for the ArmA server file checking system

* Remove - Remove selected file from checker.

* Insert - Insert selected file to checker.

* Load Defaults - Load defaults Add-ons that came with the game.

#### Server Ban List

[![armatecdsmonserverbans.jpg](/wikidata/images/thumb/2/21/armatecdsmonserverbans.jpg/400px-armatecdsmonserverbans.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

This window is for the ArmA server file checking system

* Remove - Remove selected ban from list.

* Insert - Insert typed ban to list. (Note: you need the player ID, Username and reason)

#### Performance

[![armatecdsmonperformance.jpg](/wikidata/images/thumb/4/4a/armatecdsmonperformance.jpg/400px-armatecdsmonperformance.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

To setup the server settings file see picture for info

### Mission Vault

This is a section for all the server admin to grab a selection of missions to help setup a new server or to update current servers there is also an upload option where you can upload your custom missions. (Note: Accepted extensions are rar, zip and pbo.)

[![armatecdmissionvault.jpg](/wikidata/images/thumb/e/e8/armatecdmissionvault.jpg/400px-armatecdmissionvault.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

### Single Player Options

This is for all the single player options

[![armatecdsmonSP.jpg](/wikidata/images/thumb/b/b0/armatecdsmonSP.jpg/400px-armatecdsmonSP.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

### Server Check Options

This is for checking sever settings live

[![armatecdsmonServercheckinfo.jpg](/wikidata/images/thumb/6/6a/armatecdsmonServercheckinfo.jpg/400px-armatecdsmonServercheckinfo.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

### Server Check List

This will retrieve a list of current ArmA Servers.

[![armatecdsmonServerchecklist.jpg](/wikidata/images/thumb/0/05/armatecdsmonServerchecklist.jpg/400px-armatecdsmonServerchecklist.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

### Single Player options

This is for all the Translation options (note: if u can help me send me a message)

[![armatecdsmonlang.jpg](/wikidata/images/thumb/e/e8/armatecdsmonlang.jpg/400px-armatecdsmonlang.jpg)](offline_stub)

[ArmAtec](offline_stub "User:ArmAtec")

### Misc options

* Grab IP - This will retrieve your IP from [whatismyip](http://whatismyip.com).

* Bug Report - This will take u to the forums

## External Resources

[ArmAtechSquad Dedicated Server Tool Homepage](http://www.armatechsquad.com/index.php)

[ArmAtechSquad Dedicated Server Tool Instaler](http://www.armatechsquad.com/setup.exe)

[.NET Framework 2.0](http://armatechsquad.com/dotnetfx/)

[Windows Installer 3.1](http://armatechsquad.com/windowsinstaller3_1/)

[Help with install error (XML)](http://armatechsquad.com/help.php)

[Visit the forums](http://armatechsquad.com/forum/)

More to Come When I have time away for playing ArmA sorry about spelling mistakes if u can help correct them hehe

[ArmAtec](offline_stub "User:ArmAtec")

## Produced config

`password ="Welcome";`

```` ```
  passwordAdmin ="password";
  reportingIP ="armedass.master.gamespy.com";
  maxPlayers=65;
  hostname="ArmaTechSquad.com Test Server";
  verifySignatures=1;
``` `````motd[]=
{````` ```
  "Welcoem to ArmATech's Server",
  "visit us ast armatechsquad.com",
``` `````};````` ```
  voteMissionPlayers=3;
  motdInterval=1;
  voteThreshold=0.33;
  disableVoN=1;
  kickduplicate=0;
  equalModRequired=0;
  persistent=1;
``` `````checkfiles[]={
"AddOns\wheeled.pbo",
"AddOns\weapons.pbo",
"AddOns\water.pbo",
"AddOns\ui.pbo",
"AddOns\tracked.pbo",
"AddOns\sara.pbo",
"AddOns\roads.pbo",
"AddOns\misc.pbo",
"AddOns\characters.pbo",
"AddOns\Ca.pbo",
"AddOns\buildings.pbo",
"AddOns\Anims.pbo",
"AddOns\air.pbo",
"AddOns\voice.pbo",
"AddOns\sounds.pbo",
"AddOns\signs.pbo",
"AddOns\rocks.pbo",
"AddOns\plants.pbo",
"AddOns\desert.pbo",
"AddOns\animals.pbo",
"AddOns\Civilians.pbo",
"AddOns\LANGUAGE.PBO",
"Dta\BIN.PBO",
"Dta\core.pbo",
};
class Missions
{
class Mission0
{````` ```
  template=MP01SEIZETHECITY.SARA;
  param1=1;
  param2=2;
  cadetMode = 0;
``` `````};
class Mission1
{````` ```
  template=M02CaptureTheFlag.Sara;
  param1=2;
  param2=3;
  cadetMode = 0;
``` `````};
class Mission2
{````` ```
  template=MP03ARMOREDFIST.SARA;
  param1=3;
  param2=7;
  cadetMode = 0;
``` `````};
class Mission3
{````` ```
  template=MP04CLEANSWEEP.SARA;
  param1=6;
  param2=3;
  cadetMode = 0;
``` `````};
class Mission4
{````` ```
  template=MP15SECTORCONTROL.SARA;
  param1=2;
  param2=1;
  cadetMode = 0;
``` `````};
class Mission5
{````` ```
  template=MP13FLAGFIGHT2.SARA;
  param1=2;
  param2=3;
  cadetMode = 0;
``` ````

`};
};`

## Credits

### Coding

* ArmAtech

### Translations

* + Bence
  + Gunichou
  + [UNA-A1]Luke

### Beta Testing

* + Binkster

## Disclaimer

|  |  |  |
| --- | --- | --- |
| |  |  | | --- | --- | | **Disclaimer** | This Application is in no way supported by BIS I created it on my own without help other than in this *Biki* it is coded in visual basics 2005 by me armatech for the ArmA Community. Any damage or loss of work can not be placed at me but with u the users I can certify that there is no harmful or damaging content with in this application. | |

## Download

[Download](http://www.armatechsquad.com/ArmAHost/file/36/ArMaTeC-Dedicated-Server-Tool-setup-7z)

Retrieved from "<https://community.bistudio.com/wiki?title=ArmAtechSquad_Dedicated_Server_Tool&oldid=351612>"

[Category](offline_stub "Special:Categories"):

* [Community Tools](offline_stub "Category:Community Tools")