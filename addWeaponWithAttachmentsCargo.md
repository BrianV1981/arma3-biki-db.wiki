From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds a weapon into the cargo space of a vehicle / box with given attachments / magazines. Ignores available cargo space. If the weapon class has any pre-attached items (LinkedItems), they are removed and new items, supplied via command arguments, are added.

Groups:
:   [Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")

### Syntax

Syntax:
:   container addWeaponWithAttachmentsCargo [weaponConfiguration, weaponsCount]

Parameters:
:   container: [Object](Object "Object") - container to add the weapon to. Might be a backpack, ammobox or vehicle.
:   weaponConfiguration: [Array](Array "Array") with [weapon, muzzle, flashlight, optics, primaryMuzzle, secondaryMuzzle, bipod]

    * weapon: [String](String "String") - Weapon class name from [CfgWeapons](offline_stub "Category:CfgWeapons")
    * muzzle: [String](String "String") - Muzzle attachment class name. Use "" if not needed.
    * flashlight: [String](String "String") - Side rail attachment class name. Use "" if not needed.
    * optics: [String](String "String") - Top rail attachment class name. Use "" if not needed.
    * primaryMuzzle: [Array](Array "Array") with [primaryMuzzleMagazine, primaryAmmoCount] - Use [] if not needed
      + primaryMuzzleMagazine: [String](String "String") - Magazine class name
      + primaryAmmoCount: [Number](Number "Number") - Ammo count in magazine (will be clipped to values between 0 and the maximum capacity of the magazine class)
    * secondaryMuzzle: [Array](Array "Array") with [secondaryMuzzleMagazine, secondaryAmmoCount] - Use [] if not needed
      + secondaryMuzzleMagazine: [String](String "String") - Magazine class name
      + secondaryAmmoCount: [Number](Number "Number") - Ammo count in magazine (will be clipped to values between 0 and the maximum capacity of the magazine class)
    * bipod: [String](String "String") - Underbarrel rail attachment class name. Use "" if not needed.

    This array has the same format as the array returned by the [weaponsItems](weaponsItems "weaponsItems") command.
:   weaponsCount: [Number](Number "Number") - number of weapons to add

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <cursorObject> addWeaponWithAttachmentsCargo [["arifle_MX_GL_F", "muzzle_snds_H", "", "optic_aco", ["30Rnd_65x39_caseless_mag", 15], ["3Rnd_HE_Grenade_shell", 2], ""], 2];

Example 2:
:   Add five MX GL rifles, each with flashlight side attachment, a full 30 rounds magazine loaded into the gun and a full 3Rnd HE grenade magazine loaded into the grenade launcher:

    <cursorObject> addWeaponWithAttachmentsCargo [["arifle_MX_GL_F", "", "acc_flashlight", "", ["30Rnd_65x39_caseless_mag", 30], ["3Rnd_HE_Grenade_shell", 2], ""], 5];

Example 3:
:   Add one MX rifle without any attachments or magazines event though the class has linked items:

    <cursorObject> addWeaponWithAttachmentsCargo [["arifle_MX_Holo_pointer_F", "", "", "", [], [], ""], 1];

Example 4:
:   Add all weapons on player with attachments:

    { <cursorObject> addWeaponWithAttachmentsCargo [[_x](Magic_Variables#x), 1] } <forEach> <weaponsItems> <player>;

### Additional Information

See also:
:   [addWeaponWithAttachmentsCargoGlobal](addWeaponWithAttachmentsCargoGlobal "addWeaponWithAttachmentsCargoGlobal") [weaponsItems](weaponsItems "weaponsItems") [addWeaponCargo](addWeaponCargo "addWeaponCargo") [addWeaponCargoGlobal](addWeaponCargoGlobal "addWeaponCargoGlobal") [clearWeaponCargo](clearWeaponCargo "clearWeaponCargo") [getWeaponCargo](getWeaponCargo "getWeaponCargo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addWeaponWithAttachmentsCargo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Andrew_S90](offline_stub "User:Andrew S90 (page does not exist)") - [c](offline_stub "Special:Contributions/Andrew S90")
:   Posted on Oct 28, 2020 - 21:03 (UTC)
:   This command also allows you to add a weapon with attachments directly to the players backpack.

    (<backpackContainer> <player>) addWeaponWithAttachmentsCargo [["arifle_MX_F","muzzle_snds_H","acc_pointer_IR","optic_Hamr",["30Rnd_65x39_caseless_mag",30],[],"bipod_03_F_blk"], 1];

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Apr 02, 2022 - 02:52 (UTC)
:   This command will let you add millions of weapons across multiple vehicles, but be warned, weird things start happening in-game:

    (<vehicle> <player>) <addWeaponWithAttachmentsCargoGlobal> [["arifle_MX_F","","","",[],[],""],1000000];

    I don't recommend running the above too many times in the console

Retrieved from "<https://community.bistudio.com/wiki?title=addWeaponWithAttachmentsCargo&oldid=377612>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Vehicle Inventory](offline_stub "Category:Command Group: Vehicle Inventory")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")