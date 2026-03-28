From Bohemia Interactive Community

(Redirected from [Arma 3 Arsenal](index "Arma 3 Arsenal"))  

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

[![a3 arsenal.png](/wikidata/images/thumb/9/94/a3_arsenal.png/400px-a3_arsenal.png)](offline_stub)

Arsenal is, essentially, a character, equipment and weapon viewer which has been added to [Arma 3](offline_stub "Category:Arma 3") in the Bootcamp update.
This tool offers an overview of the available content, and enables customized loadouts to be exported to script, which can be used in the editor, other game modes, such as [Zeus](Arma_3_Zeus "Arma 3 Zeus"), and by community scenarios/mods.

You can access it from the main menu by clicking on **LEARN > VIRTUAL ARSENAL**.

## Using

### Export

#### Export to SQF

Clicking on EXPORT button or pressing `Ctrl` + `C` will copy the current loadout to clipboard in [SQF](SQF_Syntax "SQF Syntax") format. You can paste it to soldier's init field or use it in a script.

You can take the same code and import it via `Ctrl` + `V` back to Arsenal. Use this to share loadouts with other players.

**Example:**
Show text

<comment> "Exported from Arsenal by DavidArmstrong85";
<comment> "Remove existing items";
<removeAllWeapons> [this](Magic_Variables#this_2);
<removeAllItems> [this](Magic_Variables#this_2);
<removeAllAssignedItems> [this](Magic_Variables#this_2);
<removeUniform> [this](Magic_Variables#this_2);
<removeVest> [this](Magic_Variables#this_2);
<removeBackpack> [this](Magic_Variables#this_2);
<removeHeadgear> [this](Magic_Variables#this_2);
<removeGoggles> [this](Magic_Variables#this_2);
<comment> "Add containers";
[this](Magic_Variables#this_2) <forceAddUniform> "U_I_CombatUniform";
<for> "_i" <from> 1 <to> 4 <do> {[this](Magic_Variables#this_2) <addItemToUniform> "30Rnd_556x45_Stanag";};
[this](Magic_Variables#this_2) <addItemToUniform> "16Rnd_9x21_Mag";
[this](Magic_Variables#this_2) <addVest> "V_PlateCarrierIA2_dgtl";
<for> "_i" <from> 1 <to> 4 <do> {[this](Magic_Variables#this_2) <addItemToVest> "FirstAidKit";};
<for> "_i" <from> 1 <to> 6 <do> {[this](Magic_Variables#this_2) <addItemToVest> "HandGrenade";};
<for> "_i" <from> 1 <to> 3 <do> {[this](Magic_Variables#this_2) <addItemToVest> "16Rnd_9x21_Mag";};
[this](Magic_Variables#this_2) <addBackpack> "B_TacticalPack_oli";
<for> "_i" <from> 1 <to> 2 <do> {[this](Magic_Variables#this_2) <addItemToBackpack> "SatchelCharge_Remote_Mag";};
<for> "_i" <from> 1 <to> 4 <do> {[this](Magic_Variables#this_2) <addItemToBackpack> "DemoCharge_Remote_Mag";};
[this](Magic_Variables#this_2) <addHeadgear> "H_Cap_headphones";
[this](Magic_Variables#this_2) <addGoggles> "G_Bandanna_oli";
<comment> "Add weapons";
[this](Magic_Variables#this_2) <addWeapon> "arifle_Mk20C_F";
[this](Magic_Variables#this_2) <addPrimaryWeaponItem> "muzzle_snds_M";
[this](Magic_Variables#this_2) <addPrimaryWeaponItem> "acc_flashlight";
[this](Magic_Variables#this_2) <addPrimaryWeaponItem> "optic_MRCO";
[this](Magic_Variables#this_2) <addWeapon> "hgun_P07_F";
<comment> "Add items";
[this](Magic_Variables#this_2) <linkItem> "ItemMap";
[this](Magic_Variables#this_2) <linkItem> "ItemCompass";
[this](Magic_Variables#this_2) <linkItem> "ItemWatch";
[this](Magic_Variables#this_2) <linkItem> "ItemRadio";
[this](Magic_Variables#this_2) <linkItem> "ItemGPS";
<comment> "Set identity";
[this](Magic_Variables#this_2) <setFace> "GreekHead_A3_03";
[this](Magic_Variables#this_2) <setSpeaker> "Male03GRE";
[[this](Magic_Variables#this_2), "TFAegis"] <call> <BIS_fnc_setUnitInsignia>;

[↑ Back to spoiler's top](#bikisp69c0bb11f3dac)

#### Export to CPP

Pressing `Ctrl` + `⇧ Shift` + `C` will export the loadout in **config format**, which can then be used in [CfgRespawnInventory](Arma_3__Respawn "Arma 3: Respawn").
**Example:**

```
// Exported from Arsenal by R3vo
uniform = "U_B_CombatUniform_mcam_tshirt";
backpack = "B_AssaultPack_rgr_Medic";
weapons[] = { "arifle_MX_F", "hgun_P07_F", "Throw", "Put" };
magazines[] = { "30Rnd_65x39_caseless_mag", "30Rnd_65x39_caseless_mag", "Chemlight_green", "30Rnd_65x39_caseless_mag",
"30Rnd_65x39_caseless_mag", "30Rnd_65x39_caseless_mag", "16Rnd_9x21_Mag", "16Rnd_9x21_Mag", "SmokeShell",
"SmokeShellGreen", "SmokeShellBlue", "SmokeShellOrange", "Chemlight_green" };
items[] = { "FirstAidKit", "Medikit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit", "FirstAidKit" };
linkedItems[] = { "V_PlateCarrierSpec_rgr", "H_HelmetB_light_desert", "G_Combat", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio", "NVGoggles" };
```

### Zeus Ammo Box

[![a3 ammobox infinite.jpg](/wikidata/images/thumb/1/10/a3_ammobox_infinite.jpg/200px-a3_ammobox_infinite.jpg)](offline_stub)

As Zeus, you can create virtual ammo box where players can endlessly resupply. Instead going through the classic inventory screen, they'll be able to access Arsenal and select any item you'll give them.

1. Play a scenario as Zeus
2. Place an ammo box (*Units > Empty > Other > Ammo > [anything from the list]*)
3. Select an item you want to make available in the Arsenal
4. Decrease number of items to 0. Button on the left should change from '-' to '∞'
5. Click on the button once more. Number of items should now be infinite
6. After confirming, players will be able to access Arsenal through a new action attached to the box.

### Zeus Unit Arsenal

[![a3 arsenal module.png](/wikidata/images/thumb/6/63/a3_arsenal_module.png/200px-a3_arsenal_module.png)](offline_stub)

Zeus can use **Arsenal** module to quickly customize gear of any AI soldier. It doesn't work on players, dead units or vehicles.

1. Play a scenario as Zeus
2. Find a unit you want to customize
3. Select *Modules > Zeus > Arsenal*
4. Place the module on top of the unit
5. Arsenal interface will be opened. You can either set specific items, or you can load previously saved loadout.

### Zeus Respawn Loadouts

[![a3 arsenal loadout save.png](/wikidata/images/thumb/e/e2/a3_arsenal_loadout_save.png/200px-a3_arsenal_loadout_save.png)](offline_stub)

[![a3 arsenal loadout load.png](/wikidata/images/thumb/1/15/a3_arsenal_loadout_load.png/200px-a3_arsenal_loadout_load.png)](offline_stub)

Saved loadout can be given to players as respawn loadouts by Zeus. Works only in scenarios with [MenuInventory](Arma_3__Respawn#Respawn_Templates "Arma 3: Respawn") respawn template enabled.

1. Save your loadout
2. Play a scenario as Zeus
3. Place *Modules > Respawn > Loadouts*
4. Select side tab
5. Expand *Arsenal* category
6. Select the saved loadout.
7. After confirming, players of the given side will be able to respawn with your loadout.

### Shortcuts

| Shortcut | Description |
| --- | --- |
| `Ctrl` + `C` | Exports current loadout in script format |
| `Ctrl` + `⇧ Shift` + `C` | Copies current loadout in config format to the clipboard, can be used for CfgRespawnInventory |
| `Ctrl` + `V` | Applies loadout from clipboard to currently viewed unit |
| `Ctrl` + `O` | Opens the Load interface |
| `Ctrl` + `S` | Opens the Save interface |
| `⟵` | Hide UI |
| `Return ↵` | Start preview |
| `Ctrl` + `R` | Randomise loadout |
| `N` | Toggle view mode (normal/night vision/thermals) |
| `Esc` | Leave Arsenal |

## Modding

### Blacklisting Items

You can prevent players from loading saved loadouts that contain unwanted items by blacklisting. This is possible by defining the [arsenalRestrictedItems](Description.ext#arsenalRestrictedItems "Description.ext") property in [Description.ext](Description.ext "Description.ext").

`arsenalRestrictedItems[] = { /* unwanted classes */ };`

### Access

You can use Arsenal in a scenario you're designing simply by calling the following [function](Functions "Functions"):

[] <spawn> <BIS_fnc_arsenal>;

This version has several limitations as opposed to the Virtual one:

* Voice, Face and Insignia are not available (to avoid clashing with profile)
* Not all assets are automatically present, designer has to whitelist allowed classes. By default, only player's current equipment is available.

To open Arsenal with full options, execute:

["Open", <true>] <spawn> <BIS_fnc_arsenal>;

### Virtual Ammo Box

You can also use Arsenal as virtual inventory, allowing players to get unlimited number of items of given types from an ammo box. Action to access the Arsenal will be added automatically on all clients, you don't need to use [addAction](addAction "addAction") to enable it.

**Syntax** (shared by all mentioned functions):

["AmmoboxInit", ammoBox] <spawn> <BIS_fnc_arsenal>;

or

["AmmoboxInit", [ammoBox, allowAll, condition]] <spawn> <BIS_fnc_arsenal>;

* ammoBox: [Object](Object "Object") - ammo box on which the action will be added
* allowAll: [Boolean](Boolean "Boolean") - (Optional) true to add all available weapons, magazines, items and backpacks in the box
* condition: [Code](Code "Code") - (Optional, default { <true> }) condition for showing the Arsenal action
  + Passed arguments are the same as in [addAction](addAction "addAction") condition, i.e., *_target* - the box, *_this* - caller

**Returned value:**
[Nothing](Nothing "Nothing")

**Example** (paste it into init field of a box)

["AmmoboxInit", [[this](Magic_Variables#this_2), <true>]] <spawn> <BIS_fnc_arsenal>;

To set which specific items should be available, use functions mentioned below.

ⓘ

You can preview all functions in in-game Functions viewer (while in editor, press Functions button or `Ctrl` + `F`)

#### Add

Functions:

* [BIS_fnc_addVirtualBackpackCargo](BIS_fnc_addVirtualBackpackCargo "BIS fnc addVirtualBackpackCargo")
* [BIS_fnc_addVirtualItemCargo](BIS_fnc_addVirtualItemCargo "BIS fnc addVirtualItemCargo")
* [BIS_fnc_addVirtualMagazineCargo](BIS_fnc_addVirtualMagazineCargo "BIS fnc addVirtualMagazineCargo")
* [BIS_fnc_addVirtualWeaponCargo](BIS_fnc_addVirtualWeaponCargo "BIS fnc addVirtualWeaponCargo")

**Syntax** (shared by all mentioned functions):

[target, classes, isGlobal, doAddAction] <call> <BIS_fnc_addVirtualWeaponCargo>;

* target: [Object](Object "Object") or [Namespace](Namespace "Namespace") - ammo box to which classes will be added. When [missionNamespace](missionNamespace "missionNamespace") is used, they will be available across all boxes.
* classes: [Boolean](Boolean "Boolean") or [Array](Array "Array") of [Strings](String "String") - whitelisted classes. Alternatiovely, use [true](true "true") to whitelist everything of the given type
* isGlobal: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to add classes globally
* doAddAction: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to add "Arsenal" action which players can access the Arsenal

**Returned value:**
[Array](Array "Array") of Arrays: All virtual items within the target's space in format [<items>, <weapons>, <magazines>, <backpacks>]

**Example:**

[myBox, ["arifle_MX_F", "arifle_MX_SW_F", "arifle_MXC_F"], <true>] <call> <BIS_fnc_addVirtualWeaponCargo>;

To add everything, use:

[myBox, <true>, <true>] <call> <BIS_fnc_addVirtualWeaponCargo>;
// or the equivalent:
[myBox, ["%ALL"], <true>] <call> <BIS_fnc_addVirtualWeaponCargo>; // note that %ALL is ALL CAPITAL LETTERS

#### Remove

Functions:

* [BIS_fnc_removeVirtualBackpackCargo](BIS_fnc_removeVirtualBackpackCargo "BIS fnc removeVirtualBackpackCargo")
* [BIS_fnc_removeVirtualItemCargo](BIS_fnc_removeVirtualItemCargo "BIS fnc removeVirtualItemCargo")
* [BIS_fnc_removeVirtualMagazineCargo](BIS_fnc_removeVirtualMagazineCargo "BIS fnc removeVirtualMagazineCargo")
* [BIS_fnc_removeVirtualWeaponCargo](BIS_fnc_removeVirtualWeaponCargo "BIS fnc removeVirtualWeaponCargo")

ⓘ

Only specifically whitelisted cargo can be removed via these commands e.g creating an arsenal container with a whitelist of true (<allowAll>) and then trying to remove "arifle_MX_ACO_pointer_F" will not work.

**Syntax** (shared by all mentioned functions):

[target, classes, isGlobal] <call> <BIS_fnc_removeVirtualWeaponCargo>;

* target: [Object](Object "Object") or [Namespace](Namespace "Namespace") - ammo box from which classes will be removed.
* classes: [Array](Array "Array") of [Stringss](String "String") - removed classes
* isGlobal: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to remove classes globally

**Returned value:**
[Array](Array "Array") of Arrays: All virtual items within the target's space in format [<items>, <weapons>, <magazines>, <backpacks>]

**Example:**

[myBox, ["arifle_MXC_F"], <true>] <call> <BIS_fnc_removeVirtualWeaponCargo>;

If an arsenal container has been created by using true as the whitelist (<allowAll>) then a string of "%ALL" (ALL CAPITAL LETTERS) will be inserted into the category array. To remove this kind of whitelist instead use..

[myBox, <true>, <true>] <call> <BIS_fnc_removeVirtualWeaponCargo>;
// or the equivalent:
[myBox, ["%ALL"], <true>] <call> <BIS_fnc_removeVirtualWeaponCargo>; // note that %ALL is ALL CAPITAL LETTERS

#### Get

Functions:

* [BIS_fnc_getVirtualBackpackCargo](BIS_fnc_getVirtualBackpackCargo "BIS fnc getVirtualBackpackCargo")
* [BIS_fnc_getVirtualItemCargo](BIS_fnc_getVirtualItemCargo "BIS fnc getVirtualItemCargo")
* [BIS_fnc_getVirtualMagazineCargo](BIS_fnc_getVirtualMagazineCargo "BIS fnc getVirtualMagazineCargo")
* [BIS_fnc_getVirtualWeaponCargo](BIS_fnc_getVirtualWeaponCargo "BIS fnc getVirtualWeaponCargo")

**Syntax** (shared by all mentioned functions):

[target] <call> <BIS_fnc_getVirtualWeaponCargo>;

* target: [Object](Object "Object") or [Namespace](Namespace "Namespace")

**Returned value:**
[Array](Array "Array") of Arrays: All virtual items within the target's space in format [<items>, <weapons>, <magazines>, <backpacks>]

**Example:**

myBox <call> <BIS_fnc_getVirtualWeaponCargo>;

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Arsenal&oldid=370888>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")