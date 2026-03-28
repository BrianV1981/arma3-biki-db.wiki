From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Returns all throwables in unit inventory in [currentThrowable](currentThrowable "currentThrowable") format.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")[Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

### Syntax

Syntax:
:   throwables unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [magazineName, muzzleName, id, ammoCount]

    * magazineName: [String](String "String")
    * muzzleName: [String](String "String")
    * id: [Array](Array "Array") with [itemWorldID, creatorID]
      + itemWorldID: [Number](Number "Number") - unique ID of the item in the world
      + creatorID: [Number](Number "Number") - unique ID of the player who created the item
    * ammoCount: [Number](Number "Number") magazine ammo (Since Arma 3 2.22)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   throwables [unit, includeEmpty]

Parameters:
:   unit: [Object](Object "Object")
:   includeEmpty: [Boolean](Boolean "Boolean") - (Optional, default: [false](false "false")) when [true](true "true") returns empty throwables as well.

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [magazineName, muzzleName, id, ammoCount]

    * magazineName: [String](String "String")
    * muzzleName: [String](String "String")
    * id: [Array](Array "Array") with [itemWorldID, creatorID]
      + itemWorldID: [Number](Number "Number") - unique ID of the item in the world
      + creatorID: [Number](Number "Number") - unique ID of the player who created the item
    * ammoCount: [Number](Number "Number") magazine ammo (Since Arma 3 2.22)

### Examples

Example 1:
:   throwables <player>;
    /*
    [
    ["HandGrenade","HandGrenadeMuzzle",[1e+007,0],1],
    ["SmokeShell","SmokeShellMuzzle",[1e+007,0],1],
    ["SmokeShellGreen","SmokeShellGreenMuzzle",[1e+007,0],1],
    ["Chemlight_green","ChemlightGreenMuzzle",[1e+007,0],1],
    ["Chemlight_green","",[1e+007,0],1],
    ["HandGrenade","",[1e+007,0],1]
    ]
    */

### Additional Information

See also:
:   [selectThrowable](selectThrowable "selectThrowable") [currentThrowable](currentThrowable "currentThrowable") [isThrowable](isThrowable "isThrowable") [selectWeapon](selectWeapon "selectWeapon") [currentWeapon](currentWeapon "currentWeapon") [currentMagazine](currentMagazine "currentMagazine") [currentMuzzle](currentMuzzle "currentMuzzle") [BIS_fnc_isThrowable](BIS_fnc_isThrowable "BIS fnc isThrowable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=throwables&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=throwables&oldid=377684>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")
* [Command Group: Unit Inventory](offline_stub "Category:Command Group: Unit Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")