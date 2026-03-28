From Bohemia Interactive Community

(Redirected from [addMagazine array](index "addMagazine array"))

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Adds a magazine to a person. Infantry units can only carry a specific number of magazines, once the magazine slots are filled (or uniform/vest/bagpack are full in Arma 3), any further addMagazine commands are ignored.
    If class of magazine does not exist, an error message is printed in [.rpt](Crash_Files "Crash Files"):

    <player> addMagazine "dasdsa"; // .rpt: Given magazine[dasdsa] not found

    ⓘ

    Use addMagazine *before* [addWeapon](addWeapon "addWeapon") for the weapon to be loaded with the magazine automatically.

Groups:
:   [Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   unitName addMagazine magazineName  
    [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Parameters:
:   unitName: [Object](Object "Object") - person to add the magazines to
:   magazineName: [String](String "String") - magazine name. See the topic [Category:Weapons](offline_stub "Category:Weapons") for reference about possible values.

Return Value:
:   [Nothing](Nothing "Nothing")

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62")

### Alternative Syntax

Syntax:
:   unitName addMagazine [magazineName, ammoCount]  
    [![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [1.62](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.62") [LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")  
    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00") [GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Parameters:
:   unitName: [Object](Object "Object") - person to add the magazines to
:   magazineName: [String](String "String") - magazine name. See the topic [Category:Weapons](offline_stub "Category:Weapons") for reference about possible values.
:   ammoCount: [Number](Number "Number") - ammo quantity to be added to magazine. If it goes beyond maximum magazine capacity, the magazine will be given full and not overloaded.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> addMagazine "30Rnd_556x45_STANAG";

Example 2:
:   <player> addMagazine ["30Rnd_556x45_STANAG", 15]; // since Arma 2:OA 1.62

Example 3:
:   nonLocalUnit addMagazine ["30Rnd_556x45_STANAG", 15]; // global argument since Arma 3

Example 4:
:   <player> addMagazine ["30Rnd_556x45_STANAG", 9999]; // will give a 30 rounds magazine anyway

### Additional Information

See also:
:   [addMagazineGlobal](addMagazineGlobal "addMagazineGlobal") [addMagazines](addMagazines "addMagazines") [addMagazineCargo](addMagazineCargo "addMagazineCargo") [addMagazineCargoGlobal](addMagazineCargoGlobal "addMagazineCargoGlobal") [addMagazinePool](addMagazinePool "addMagazinePool") [addMagazineTurret](addMagazineTurret "addMagazineTurret") [removeMagazine](removeMagazine "removeMagazine") [removeMagazines](removeMagazines "removeMagazines") [addWeapon](addWeapon "addWeapon") [loadMagazine](loadMagazine "loadMagazine")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addMagazine&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hoz](offline_stub "User:Hoz") - [c](offline_stub "Special:Contributions/Hoz")
:   Posted on Aug 02, 2006 - 06:59 (UTC)
:   If the unit has magazines already, you may need to use the commands [removeMagazine](removeMagazine "removeMagazine") or [removeMagazines](removeMagazines "removeMagazines") to make space for the mags you want to add.

[PhilippRauch](offline_stub "User:PhilippRauch") - [c](offline_stub "Special:Contributions/PhilippRauch")
:   Posted on Feb 21, 2010 - 20:13 (UTC)
:   In turreted vehicles the magazine is added to the first turret with >> primaryGunner = 1; << set in the Vehicles turret config part (and the magazine is ONLY added to the very first turret if more than one is configged with >> primaryGunner = 1; << ).

[Inkompetent](offline_stub "User:Inkompetent") - [c](offline_stub "Special:Contributions/Inkompetent")
:   Posted on May 12, 2010 - 20:09 (UTC)
:   When wanting to add many magazines to an object's init-line it can be easier to use loops than to just repeat the addMagazine command.
    If you want to add N magazines to an object either of the two below ways are handy, the first for fewer magazines, and the latter when you want to add many since it then is the easiest of the two to read.

    { [this](Magic_Variables#this_2) addMagazine "magazineClassName" } <forEach> [1,2,3, /*..., */ N];
    <for> "_i" <from> 1 <to> N <do> { [this](Magic_Variables#this_2) addMagazine "magazineClassName" };

[Pisces_72](offline_stub "User:Pisces 72 (page does not exist)") - [c](offline_stub "Special:Contributions/Pisces 72")
:   Posted on Nov 28, 2017 - 13:10 (UTC)
:   If adding a magazine to an empty artillery support with this command in Arma 3, use [reload](reload "reload"). If you do not reload, Artillery calls will not fire rounds, because the AI won't reload automatically (tested with 82mm mortar)

Retrieved from "<https://community.bistudio.com/wiki?title=addMagazine&oldid=369393>"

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
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")