From Bohemia Interactive Community

(Redirected from [name location](index "name location"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   When argument is [Object](Object "Object"), the command returns the name given to a unit using the [setIdentity](setIdentity "setIdentity") instruction or selected randomly by the game engine if [setIdentity](setIdentity "setIdentity") has not been used on the unit.
    If used on vehicle, name of first crew member (in order commander, driver, gunner). If used on an object, "Error: No unit" is being returned.

Multiplayer:
:   name returns [profileName](profileName "profileName"), eventually suffixed by the server in the event of identical names, e.g username/username (2).

Problems:
:   ⚠

    If the provided unit is dead and has been removed from its group, its identity has then been purged to save memory and using name on it will result in a logged error.

Groups:
:   [Unit Identity](offline_stub "Category:Command Group: Unit Identity")[Locations](offline_stub "Category:Command Group: Locations")

### Syntax 1

Syntax:
:   name object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [String](String "String")

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")

### Syntax 2

Syntax:
:   name location

Parameters:
:   location: [Location](Location "Location")

Return Value:
:   [String](String "String") - the location's *name*. To get its textual value, use [text](text "text") (see [Example 3](#Example_3))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Syntax 3

Syntax:
:   name namespace

Parameters:
:   namespace: [Namespace](Namespace "Namespace")

Return Value:
:   [String](String "String") - namespace's *name*. Possible values:

    * "mission" - for [missionNamespace](missionNamespace "missionNamespace")
    * "profile" - for [profileNamespace](profileNamespace "profileNamespace")
    * "ui" - for [uiNamespace](uiNamespace "uiNamespace")
    * "parsing" - for [parsingNamespace](parsingNamespace "parsingNamespace")
    * "local" - for [localNamespace](localNamespace "localNamespace")
    * "missionprofile" - for [missionProfileNamespace](missionProfileNamespace "missionProfileNamespace")
    * "server" - for [serverNamespace](serverNamespace "serverNamespace")
    * "" - for some unnamed namespaces like temporary or server config for example.
    * "null" - null namespace (this should never happen)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 4

Syntax:
:   name scriptHandle

Parameters:
:   scriptHandle: [Script Handle](Script_Handle "Script Handle")

Return Value:
:   [String](String "String") - The name given to the script via [scriptName](scriptName "scriptName") or the name passed to [spawn](spawn "spawn") when creating a ["Empty Handle"](Script_Handle#Promise_Handles "Script Handle")

### Examples

Example 1:
:   _name [=](a___b) name <player>;

Example 2:
:   _locationName [=](a___b) name myLocation;

Example 3:
:   name <nearestLocation> [<position> <player>, "Hill"]; // ""
    <text> <nearestLocation> [<position> <player>, "Hill"]; // "Lesnoy Khrebet"

Example 4:
:   _currentNamespace [=](a___b) name <currentNamespace>;

### Additional Information

See also:
:   [profileName](profileName "profileName") [setName](setName "setName") [setIdentity](setIdentity "setIdentity") [nameSound](nameSound "nameSound") [setNameSound](setNameSound "setNameSound") [createLocation](createLocation "createLocation") [deleteLocation](deleteLocation "deleteLocation") [locationPosition](locationPosition "locationPosition") [nearestLocation](nearestLocation "nearestLocation") [nearestLocations](nearestLocations "nearestLocations") [nearestLocationWithDubbing](nearestLocationWithDubbing "nearestLocationWithDubbing")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=name&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kju](offline_stub "User:Kju") - [c](offline_stub "Special:Contributions/Kju")
:   Posted on Jan 30, 2017 - 19:42 (UTC)
:   [Location](Location "Location") variant appears to be only for the 3d editor.

[Alef](offline_stub "User:Alef") - [c](offline_stub "Special:Contributions/Alef")
:   Posted on Apr 14, 2009 - 01:41 (UTC)
:   Will return Error: No vehicle for [JIP](Multiplayer_Scripting#Join_In_Progress "Multiplayer Scripting") players in [init.sqf](init.sqf "init.sqf"), if no [sleep](sleep "sleep") were performed.

Retrieved from "<https://community.bistudio.com/wiki?title=name&oldid=373980>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Identity](offline_stub "Category:Command Group: Unit Identity")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")