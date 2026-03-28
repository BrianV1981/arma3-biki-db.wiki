From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.02") [1.02](offline_stub "Category:Introduced with Arma 2 version 1.02")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Return a UniqueID of the given unit (player).

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    The returned string is the player's steamID64: <private> _steamProfileUrl [=](a___b) "http://steamcommunity.com/profiles/" [+](_) (getPlayerUID <player>);

    ⚠

    Prior to [Arma 2: Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead") v1.60, the result always consisted of a [stringified](str "str") number (see [getPlayerUIDOld](getPlayerUIDOld "getPlayerUIDOld")), but always had to be considered and processed as a [String](String "String"). Converting it to a [Number](Number "Number") could cause precision problems, as [Number](Number "Number") cannot accurately represent integers above 16777216 (224). Moreover, games since [Arma 2: Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead") v1.61 provide a value that is not all-numeric.

    ⓘ

    Prior to [Arma 3](Arma_3 "Arma 3") v2.02, in some cases the identity of certain player units could fail to propagate to other clients and the server, which caused [isPlayer](isPlayer "isPlayer") and getPlayerUID to incorrectly return [false](false "false") and "" respectively, where the affected units were [not](not "not") [local](local "local"). See [this bug report (GitHub)](https://github.com/michail-nikolaev/task-force-arma-3-radio/issues/1096) for more info. This was supposedly fixed, but you should remain vigilant toward false negatives nonetheless.

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   getPlayerUID unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [String](String "String") - can be "_SP_AI_" or "_SP_PLAYER_" in SP, "" or UID in MP

    * The unique ID may be up to 100 characters long and may contain numbers, uppercase letters and underscores
    * The value can be used to construct a valid variable name by appending to another valid variable name, e.g <missionNamespace> <setVariable> ["TAG_player" [+](_) _uid, _unit];

### Examples

Example 1:
:   <private> _uid [=](a___b) getPlayerUID <player>;

### Additional Information

See also:
:   [BIS_fnc_getUnitByUID](BIS_fnc_getUnitByUID "BIS fnc getUnitByUID") [getPlayerUIDOld](getPlayerUIDOld "getPlayerUIDOld") [getClientState](getClientState "getClientState") [getClientStateNumber](getClientStateNumber "getClientStateNumber")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getPlayerUID&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getPlayerUID&oldid=353295>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.02](offline_stub "Category:Introduced with Arma 2 version 1.02")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")