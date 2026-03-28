From Bohemia Interactive Community

Category: [Mission Editing](offline_stub "Category:Mission Editing")

**Game type** is a simplified category describing what a mission is about. It helps player to navigate through potentially large number of available missions and pick the one they would like to play.

Number of available types is limited to a range of well recognized and easily understandable entries like Deathmatch or Sector Control.

* [![Names visible in the quick play menu](/wikidata/images/thumb/4/41/MissionTypesQuickPlay.jpg.jpg/480px-MissionTypesQuickPlay.jpg.jpg)](offline_stub "Names visible in the quick play menu")

  Names visible in the quick play menu
* [![Shortcuts visible in the server browser](/wikidata/images/6/69/MissionTypes_serverList.jpg)](offline_stub "Shortcuts visible in the server browser")

  Shortcuts visible in the server browser
* [![Names visible in the server filter](/wikidata/images/d/df/MissionTypes_filters.jpg)](offline_stub "Names visible in the server filter")

  Names visible in the server filter
* [![Name visible above the mission name in the loading screen](/wikidata/images/thumb/6/66/MissionTypes_loading.jpg/534px-MissionTypes_loading.jpg)](offline_stub "Name visible above the mission name in the loading screen")

  Name visible above the mission name in the loading screen

### Mission Configuration

Game type can be defined [Eden Editor scenario attributes](Eden_Editor__Scenario_Attributes "Eden Editor: Scenario Attributes") or in [Description.ext](Description.ext "Description.ext") file.

```
class Header
{
	gameType =  CTF;	// Game type
	minPlayers =  1;	// minimum number of players the mission supports
	maxPlayers = 10;	// maximum number of players the mission supports
};
```

When type is not defined or misconfigured (e.g., using non-existent type), default "Unknown" is used instead.

### Available Types

Icon denotes version in which changes were introduced. Game types are defined in CfgMPGameTypes

| [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00") | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[Logo A1 black.png](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[Logo A2.png](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[tkoh logo small.png](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") |
| --- | --- |
| | Class | Name | Shortcut | | --- | --- | --- | | Unknown | Undefined Game Mode | Undefined | | DM | Deathmatch | DM | | CTF | Capture The Flag | CTF | | Coop | Cooperative Mission | Coop | | CTI | Capture The Island | CTI | | SC | Sector Control | SC | | TDM | Team Deathmatch | TDM | | RPG | Role-Playing Game | RPG | | Sandbox | Sandbox | Sandbox | | KOTH | King Of The Hill | KOTH | | LastMan | Last Man Standing | Last Man | | Survive | Survival | Survival | | Zeus | [Zeus](Arma_3_Curator "Arma 3 Curator") | Zeus | | Support | Support | Support | | EndGame | [End Game](Arma_3_MP_End_Game "Arma 3 MP End Game") | End Game | | Apex | Campaign - Apex Protocol | Apex Protocol | | Escape | Escape | Escape | | Patrol | [Combat Patrol](Arma_3_MP_Combat_Patrol "Arma 3 MP Combat Patrol") | Patrol | | Vanguard | [Vanguard](Arma_3_MP_Vanguard "Arma 3 MP Vanguard") | Vanguard | | Warlords | [Warlords](Arma_3_MP_Warlords "Arma 3 MP Warlords") | Warlords | | | Class | Name | Shortcut | | --- | --- | --- | | Unknown | Unknown | Unknown | | Coop | Cooperative Mission | Coop | | DM | Death Match | DM | | Team | Team Mission | Team | | CTF | Capture the Flag | CTF | | SCont | Sector Control | Scontrol | | CTI | Capture The Island | CTI | | FF | Flag Fight | FF | | Hold | Hold Location | Hold | |

Retrieved from "<https://community.bistudio.com/wiki?title=Multiplayer_Game_Types&oldid=295478>"

[Category](offline_stub "Special:Categories"):

* [Mission Editing](offline_stub "Category:Mission Editing")