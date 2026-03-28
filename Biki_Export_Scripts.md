From Bohemia Interactive Community

Category: [Maintenance](offline_stub "Category:Maintenance")

This page contains all export scripts used to generate data on various pages on this wiki.

ⓘ

In order to quickly link to the export script used to generate data on a specific page use {{[Wiki](offline_stub "Template:Wiki")|extractionScript}} on that specific page.

ⓘ

The functions from this page (and more) are also available in [this mod](https://github.com/arma3/Biki-Mod).

# [Arma: Airport IDs](Arma__Airport_IDs "Arma: Airport IDs")

**Author:** [POLPOX](offline_stub "User:POLPOX")  
Show text

_world [=](a___b) "Enoch";
_cfg [=](a___b) (<configFile> [>>](config_greater_greater_name) "CfgWorlds" [>>](config_greater_greater_name) _world);
_r [=](a___b) [
'{| class="wikitable"',
"! ID !! Coordinates !! Description !! AI approach",
"|-"
];
_id [=](a___b) 0;
_addAirportInfo [=](a___b) {
_dir [=](a___b) <asin> ((<getArray> (_cfg [>>](config_greater_greater_name) "ilsDirection")) [#](a_hash_b) 0);
<if> (_dir [<](a_less_b) 0) <then>
{
_dir [=](a___b) <->_dir;
};
_compassDir [=](a___b) <call> {
_dir45 [=](a___b) <round> (_dir[/](a___b)45);
<if> (_dir45 [==](a____b) 1) <exitWith> { "NE" };
<if> (_dir45 [==](a____b) 2) <exitWith> { "E" };
<if> (_dir45 [==](a____b) 3) <exitWith> { "SE" };
<if> (_dir45 [==](a____b) 4) <exitWith> { "S" };
<if> (_dir45 [==](a____b) 5) <exitWith> { "SW" };
<if> (_dir45 [==](a____b) 6) <exitWith> { "W" };
<if> (_dir45 [==](a____b) 7) <exitWith> { "NW" };
"N"
};
_r <pushBack> "| " [+](_) <str> _id;
_r <pushBack> "| " [+](_) <mapGridPosition> (<getArray> (_cfg [>>](config_greater_greater_name) "ilsPosition"));
_r <pushBack> "| -";
_r <pushBack> "| " [+](_) <str> <round> _dir [+](_) " (" [+](_) _compassDir [+](_) ")";
_r <pushBack> "|-";
_id [=](a___b) _id [+](_) 1;
};
<if> (<count> <getArray> (_cfg [>>](config_greater_greater_name) "ilsPosition") [!=](a____b) 0) <exitWith>
{
<call> _addAirportInfo;
{
_cfg [=](a___b) [_x](Magic_Variables#x);
<call> _addAirportInfo;
} <forEach> ("true" <configClasses> (_cfg [>>](config_greater_greater_name) "SecondaryAirports"));
_r <pushBack> "|}";
<copyToClipboard> (_r <joinString> <endl>);
};

[↑ Back to spoiler's top](#bikisp69c1b12db3d03)

# [Arma 3: CfgFunctions](Arma_3__CfgFunctions "Arma 3: CfgFunctions")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

<private> _export [=](a___b) <format> ["Last updated: {{GVI|arma3|%1}}", (<productVersion> [#](a_hash_b) 2 [/](a___b) 100) <toFixed> 2] [+](_) <endl> [+](_) "{| class=""wikitable sortable"" cellpadding=""0.5em""
! Group
! Category
! Functions";
{ // Config
<private> _indexConfig [=](a___b) [_forEachIndex](Magic_Variables#forEachIndex);
<private> _nameConfig [=](a___b) [_x](Magic_Variables#x) [#](a_hash_b) 0;
{ // Tags
<private> _nameTAG [=](a___b) <configName> [_x](Magic_Variables#x);
<private> _valueTAG [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "tag");
<if> (_valueTAG [==](a____b) "") <then> { _valueTag [=](a___b) <configName> [_x](Magic_Variables#x) };
{ // Categories
<private> _nameCategory [=](a___b) <configName> [_x](Magic_Variables#x);
_export [=](a___b) _export [+](_) <endl> [+](_) "|-" [+](_) <endl> [+](_) "! " [+](_) _nameTAG [+](_) <endl> [+](_) "! " [+](_) _nameCategory [+](_) <endl> [+](_) "|";
<private> _pathCategory [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "file");
{ // Functions
<private> _prefix [=](a___b) ["BIS_fnc_", "BIN_fnc_"] <select> (_nameTAG <in> ["A3_Enoch", "A3_Contact"]);
_export [=](a___b) _export [+](_) <endl> [+](_) ": [[" [+](_) _prefix [+](_) (<configName> [_x](Magic_Variables#x)) [+](_) "]]";
} <forEach> ((_nameConfig [>>](config_greater_greater_name) "CfgFunctions" [>>](config_greater_greater_name) _nameTAG [>>](config_greater_greater_name) _nameCategory) <call> <BIS_fnc_returnChildren>);
} <forEach> ((_nameConfig [>>](config_greater_greater_name) "CfgFunctions" [>>](config_greater_greater_name) <configName> [_x](Magic_Variables#x)) <call> <BIS_fnc_returnChildren>);
} <forEach> ((_nameConfig [>>](config_greater_greater_name) "CfgFunctions") <call> <BIS_fnc_returnChildren>);
} <forEach> [[<configFile>, "configFile"]];
_export [=](a___b) _export [+](_) <endl> [+](_) "|}";
<copyToClipboard> _export;

# [Arma 3: CfgIdentities](Arma_3__CfgIdentities "Arma 3: CfgIdentities")

**Author:** [Lou Montana](offline_stub "User:Lou Montana") and [POLPOX](offline_stub "User:POLPOX")  
Show text

<private> _result [=](a___b) [
'{| class="sortable wikitable"',
'! className !! Name !! Note'
];
{
_result <pushBack> "|-";
_note [=](a___b) ["", "Hidden"] <select> (<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "disabled") [==](a____b) 1);
_result <pushBack> <format> ["| {{hl|%1}} || %2 || %3", <configName> [_x](Magic_Variables#x), <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName"), _note];
} <forEach> ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgFaces" [>>](config_greater_greater_name) "Man_A3"));
_result <pushBack> "|}";
_result <joinString> <endl>;

# [Arma 3: CfgMarkers](Arma_3__CfgMarkers "Arma 3: CfgMarkers")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

// Marker data to biki table
_classes [=](a___b) ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgMarkers"));
_classes [=](a___b) [_classes, [], {<configName> [_x](Magic_Variables#x)}, "ASCEND"] <call> <BIS_fnc_sortBy>;
_export [=](a___b) "{| class=""wikitable - sortable""
|-
! No. !! Class !! Name !! Icon Path !! Shadow !! Scope !! Added with
|-";
{
_addon [=](a___b) [_x](Magic_Variables#x) <call> ENH_fnc_getConfigSourceAddon <params> [["_addonClass", ""]];
<if> (_addonClass <isNotEqualTo> "") <then> { _addonClass [=](a___b) <format> ["{{Icon|%1|24}}", _addonClass] };
_shadow [=](a___b) ["{{Icon|checked}}", "{{Icon|unchecked}}"] <select> (<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "shadow"));
_export [=](a___b) _export [+](_) <endl> [+](_) "| " [+](_) <str> ([_forEachIndex](Magic_Variables#forEachIndex) [+](_) 1) [+](_) "." [+](_) " || " [+](_) "{{hl|" [+](_) <configName> [_x](Magic_Variables#x) [+](_) "}}" [+](_) " || " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name") [+](_) " || " [+](_) "{{hl|" [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "icon") [+](_) "}}" [+](_) " || " [+](_) _shadow [+](_) " || " [+](_) <str> <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "scope") [+](_) " || " [+](_) _addonClass [+](_) <endl> [+](_) "|-"
} <forEach> _classes;
<copyToClipboard> ((_export <trim> ["|-", 2]) [+](_) "|}");

Show text

// Marker icons screenshot
//Create a solid, grey area marker in the editor first. Set its size to 100000x100000
_startPos [=](a___b) [-33000, 20000, 0];
_classes [=](a___b) ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgMarkers"));
_classes [=](a___b) [_classes, [], {<configName> [_x](Magic_Variables#x)}, "ASCEND"] <call> <BIS_fnc_sortBy>;
{
<if> (_startPos [#](a_hash_b) 0 [>](a_greater_b) 30000) <then>
{
_startPos <set> [0, -33000];
_startPos [=](a___b) _startPos <vectorAdd> [0, -1600, 0];
};
_marker [=](a___b) <createMarker> [<configName> [_x](Magic_Variables#x) , _startPos];
_marker <setMarkerType> <configName> [_x](Magic_Variables#x);
_marker <setMarkerText> <format> [" %1.", [_forEachIndex](Magic_Variables#forEachIndex) [+](_) 1];
_startPos [=](a___b) _startPos <vectorAdd> [3500, 0, 0];
} <forEach> _classes;

# [Arma 3: CfgMarkerColors](Arma_3__CfgMarkerColors "Arma 3: CfgMarkerColors")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

<toFixed> 2;
<private> _markers [=](a___b) "true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgMarkerColors");
<private> _export [=](a___b) "";
_export [=](a___b) "{| class=""wikitable sortable""" [+](_) <endl>;
_export [=](a___b) _export [+](_) "! style= ""min-width: 100px"" | Preview !! Class Name !! Display Name !! RGBA (0..1) !! RGB (0..255) !! HTML" [+](_) <endl>;
{
<private> _classname [=](a___b) <configName> [_x](Magic_Variables#x);
<private> _name [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name");
<private> _colorRGBArma [=](a___b) <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "color");
_colorRGBArma [=](a___b) _colorRGBArma <apply>
{
<if> ([_x](Magic_Variables#x) <isEqualType> "") <then>
{
<call> <compile> [_x](Magic_Variables#x);
}
<else>
{
[_x](Magic_Variables#x);
};
};
<private> _colorRGB255 [=](a___b) _colorRGBArma <apply> {[_x](Magic_Variables#x) [*](a___b) 255};
_export [=](a___b) _export [+](_) "|-" [+](_) <endl> [+](_) <format> [
"| style=""background-color: %10"" | || %1 || ''%2'' || [%3, %4, %5, %6] || [%7, %8, %9] || %10",
_className,
_name,
_colorRGBArma [#](a_hash_b) 0, _colorRGBArma [#](a_hash_b) 1, _colorRGBArma [#](a_hash_b) 2, _colorRGBArma [#](a_hash_b) 3,
_colorRGB255 [#](a_hash_b) 0, _colorRGB255 [#](a_hash_b) 1, _colorRGB255 [#](a_hash_b) 2,
_colorRGBArma <call> <BIS_fnc_colorRGBtoHTML>
] [+](_) <endl>;
} <forEach> _markers;
_export [=](a___b) _export [+](_) "|}" [+](_) <endl> [+](_) <endl>;
<copyToClipboard> _export;

[↑ Back to spoiler's top](#bikisp69c1b12dbd203)

# [Arma 3: CfgMusic](Arma_3__CfgMusic "Arma 3: CfgMusic")

**Author:** [Killzone_Kid](offline_stub "User:Killzone Kid")  
Show text

<private> _cfgMusic [=](a___b) [];
_cfgMusic <pushBack> <format> ["Last updated: {{GVI|arma3|%1}}", ((<productVersion> <select> 2) [/](a___b) 100) <toFixed> 2];
_cfgMusic <pushBack> "{| class=""wikitable sortable"" width=""100%1""", "%";
_cfgMusic <pushBack> "! width=""5%"" | No.";
_cfgMusic <pushBack> "! width=""35%"" | Title";
_cfgMusic <pushBack> "! width=""30%"" | Class Name";
_cfgMusic <pushBack> "! width=""15%"" | Duration";
_cfgMusic <pushBack> "! width=""15%"" | DLC";
_cfgMusic <pushBack> "";
{
<private> _name [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name");
<private> _duration [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "duration");
_duration [=](a___b) <round> _duration;
<private> _minutes [=](a___b) <floor> (_duration [/](a___b) 60);
<private> _mod [=](a___b) _duration <mod> 60;
<private> _seconds [=](a___b) _mod [/](a___b) 1;
_minutesStr [=](a___b) <if> (_minutes [<](a_less_b) 10) <then> { <format> ["0%1", _minutes] } <else> { <format> ["%1", _minutes] };
_secondsStr [=](a___b) <if> (_seconds [<](a_less_b) 10) <then> { <format> ["0%1", _seconds] } <else> { <format> ["%1", _seconds] };
_duration [=](a___b) <format> ["%1:%2", _minutesStr, _secondsStr];
<private> _dlc [=](a___b) <if> (<configSourceMod> [_x](Magic_Variables#x) [==](a____b) "") <then>
{
"Arma 3";
}
<else>
{
<format> ["%1", (<modParams> [<configSourceMod> [_x](Magic_Variables#x), ["name"]]) <select> 0];
};
//Some work around to make wiki link work
<if> (_dlc <isEqualTo> "[[Arma 3 Contact (Platform)]]") <then>
{
_dlc [=](a___b) "Arma 3 Contact";
};
<if> (_dlc <isEqualTo> "[[Arma 3 Tac-Ops]]") <then>
{
_dlc [=](a___b) "[[Arma 3 Tac-Ops Mission Pack]]";
};
_cfgMusic <pushBack> "|-";
_cfgMusic <pushBack> <format> ["| %1", [_forEachIndex](Magic_Variables#forEachIndex) [+](_) 1];
_cfgMusic <pushBack> <format> ["| %1", <if> (_name [==](a____b) "") <then> { "N/A" } <else> { _name }];
_cfgMusic <pushBack> <format> ["| %1", <configName> [_x](Magic_Variables#x)];
_cfgMusic <pushBack> <format> ["| %1", <if> (_duration [==](a____b) "00:00") <then> { "N/A" } <else> { _duration }];
_cfgMusic <pushBack> <format> ["| %1", _dlc];
_cfgMusic <pushBack> "";
} <forEach> ("isClass _x" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgMusic"));
_cfgMusic <pushBack> "|}";
<copyToClipboard> (_cfgMusic <joinString> <toString>[10]);

[↑ Back to spoiler's top](#bikisp69c1b12dbf140)

# Arma 3: CfgVehicles

* [Arma 3: CfgVehicles_WEST](Arma_3__CfgVehicles_WEST "Arma 3: CfgVehicles WEST")
* [Arma 3: CfgVehicles_EAST](Arma_3__CfgVehicles_EAST "Arma 3: CfgVehicles EAST")
* [Arma 3: CfgVehicles_GUER](Arma_3__CfgVehicles_GUER "Arma 3: CfgVehicles GUER")
* [Arma 3: CfgVehicles_CIV](Arma_3__CfgVehicles_CIV "Arma 3: CfgVehicles CIV")

**Author:** [BIS_fnc_exportCfgVehiclesAssetDB](BIS_fnc_exportCfgVehiclesAssetDB "BIS fnc exportCfgVehiclesAssetDB") updated by [R3vo](offline_stub "User:R3vo")  
Show text

/*
AUTHOR: Asheara, updated by R3vo
USE CASE:
[0] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> OPFOR / CSAT
[1] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> BLUFOR / NATO
[2] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Independent / Guerrilla
[3, 0] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, Civilian
[3, 1] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, Structures
[3, 2] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, Ruins & Wrecks
[3, 3] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, Equipment
[3, 4] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, Objects
[3, 5] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, VR Objects
[3, 6] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Civilian side, Animals
[] spawn BIS_fnc_exportCfgVehiclesAssetDB; -> Other - Unknown, Enemy, Friendly, Modules, Empty, Ambient Life
*/
<private> _sides_param [=](a___b) <param> [0, [4, 5, 6, 7, 8, 9], [0, []]]; // first parameter, default value is "other" -> sides bigger than three, accepts array and numbers
<private> _categories_param [=](a___b) <param> [1, 0, [0]]; // second parameter, default value is 0 - representing "Civilians" category as first field of array, accepts numbers
<if> [!](__a)(_sides_param <isEqualType> []) <then> // if _side is not array, make it array
{
_sides_param [=](a___b) [_sides_param];
};
<if> (<count>(_sides_param) [>](a_greater_b) 1) <then>
{
_categories_param [=](a___b) 1;
};
<startLoadingScreen> [""];
_cfgVehicles [=](a___b) (<configFile> [>>](config_greater_greater_name) "cfgvehicles") <call> <BIS_fnc_returnChildren>; // gets all subclasses of cfgVehicles
_text [=](a___b) ""; // initialising the text variable
_product [=](a___b) <productVersion> <select> 0; // version of the product for purposes of the wiki links
_productShort [=](a___b) <productVersion> <select> 1; // version of the product for purposes of the wiki images
_scopes [=](a___b) ["Private", "Protected", "Public"]; // list of strings for scopes
_sides [=](a___b) ["OPFOR", "BLUFOR", "Independent", "Civilian", "Unknown", "Enemy", "Friendly", "Modules", "Empty", "Ambient Life"]; // list of strings for sides
_scopecolor [=](a___b) ["#E1C2C2", "#FFF3B2", "#C2E1C2"]; // list of colors for scopes
_sidecolor [=](a___b) ["#E1C2C2", "#C2D4E7", "#C2E1C2", "#DAC2E1", "#FFF3B2", "E1C2C2", "#C2E1C2", "#FDD3A6", "#DAC2E1", "#CCCCCC"]; // list of colors for sides
// listed subcategories for "civilian" side
_civilian [=](a___b) ["Civilians"];
_structures [=](a___b) ["Structures", "Structures (Altis)", "Structures (Tanoa)", "Walls", "Fences"];
_ruins_wrecks [=](a___b) ["Ruins", "Ruins (Altis)", "Ruins (Tanoa)", "Wrecks"];
_equipment [=](a___b) ["Equipment", "Weapons", "Weapon Attachements", "Supplies"];
_objects [=](a___b) ["Furniture", "Signs", "Things", "Other"];
_vr [=](a___b) ["VR Objects"];
_animals [=](a___b) ["Animals"];
_categories [=](a___b) [_civilian, _structures, _ruins_wrecks, _equipment, _objects, _vr, _animals];
_cfg_DLC [=](a___b) ["Curator", "Expansion", "Heli", "Kart", "Mark", "Orange", "Argo", "Tank"]; // list of values for DLCs from config
_icons_DLC [=](a___b) [
"Kart", "karts_icon_ca",
"Heli", "heli_icon_ca",
"Mark", "mark_icon_ca",
"Expansion", "apex_icon_ca",
"Jets", "jets_icon_ca",
"Orange", "orange_icon_ca",
"Argo", "malden_icon_ca",
"Tank", "tank_icon_ca"
];
_exclude_list [=](a___b) [];
// function returning appropriate string for the purpose of wiki links based on the item type passed as an argument
_fnc_getItemPage [=](a___b) {
<switch> ([_this](Magic_Variables#this)) <do> {
<case> "Weapon"[:](a___b) { "CfgWeapons Weapons" };
<case> "VehicleWeapon"[:](a___b) { "CfgWeapons Vehicle Weapons" };
<case> "Item"[:](a___b) { "CfgWeapons Items" };
<case> "Equipment"[:](a___b) { "CfgWeapons Equipment" };
<default> { "CfgWeapons" };
};
};
_text [=](a___b) <format> ["{{Navbox/A3Assets}}", _product] [+](_) <endl>;
// creating the wiki table header
_text [=](a___b) _text [+](_) "{| class=""wikitable sortable"" style=""font-size: 80%; margin: auto""" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Preview" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Class Name" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Display Name" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Side" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Category" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Subcategory" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Scope" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! DLC" [+](_) <endl>;
// Props do not need to have these parameters listed
<if> (_categories_param [==](a____b) 0) <then>
{
_text [=](a___b) _text [+](_) "! Weapons" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Magazines" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Items" [+](_) <endl>;
};
_text [=](a___b) _text [+](_) "! Addons" [+](_) <endl>;
_text [=](a___b) _text [+](_) "! Features" [+](_) <endl>;
_parsed [=](a___b) []; // initialising array for filtering the assets
// Applies only for "civilian" side - too many assets, had to be split into several categories
<if> (3 <in> _sides_param) <then>
{
{ // getting side and editor category text to ve verified for every asset
_side [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "side");
_editorcategory [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "cfgEditorCategories" [>>](config_greater_greater_name) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "editorCategory") [>>](config_greater_greater_name) "displayName");
<if> (_editorcategory [==](a____b) "") <then>
{
_editorcategory [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "cfgFactionClasses" [>>](config_greater_greater_name) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "faction") [>>](config_greater_greater_name) "displayName");
};
// excluding classes starting as "Supply"
<if> ((<configName> [_x](Magic_Variables#x) <select> [0, 6]) [==](a____b) "Supply") <then>
{
_exclude_list <pushBack> [_x](Magic_Variables#x);
};
// excluding carrier parts which are hidden from editor
<if> (((<configName> [_x](Magic_Variables#x) <select> [0, 15]) [==](a____b) "Land_Carrier_01") [&&](a____b) { <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "scope") [!=](a____b) 2 }) <then>
{
_exclude_list <pushBack> [_x](Magic_Variables#x);
};
// Verifying allegiance of an asset into chosen category
<if> (_side [==](a____b) 3 [&&](a____b) { _editorcategory <in> (_categories <select> _categories_param) } [&&](a____b) { [!](__a)([_x](Magic_Variables#x) <in> _exclude_list) }) <then>
{
_parsed <pushBack> [_x](Magic_Variables#x);
};
} <forEach> _cfgVehicles;
_cfgVehicles [=](a___b) _parsed;
};
_cfgVehiclesCount [=](a___b) <count> _cfgVehicles; // count of the subclasses for purpose of the loading screen progress
{
_scope [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "scope"); // getting the scope parameter of the asset
_side [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "side"); // getting the side parameter of the asset
<if> (_scope [>](a_greater_b) 0 [&&](a____b) _side <in> _sides_param) <then> // chooses only the classes with public or private scope (1 or 2)
{
_weapons [=](a___b) []; // initialising the array for the weapons
_magazines [=](a___b) []; // initialising the array for the magazines
_textSide [=](a___b) _sides <select> _side; // getting the display name of side - number from config is used as array index
_textScope [=](a___b) _scopes <select> _scope; // getting the display name of scope - number from config is used as array index
_textDLC [=](a___b) ""; // initialising the variable for DLC
_iconDLC [=](a___b) ""; // initialising the variable for the icon file
_textWeapons [=](a___b) ""; // initialising the text variable for weapons
_textMagazines [=](a___b) ""; // initialising the text variable for magazines
_textItems [=](a___b) ""; // initialising the text variable for items
_textAddons [=](a___b) ""; // initialising the text variable for addons
_textFeatures [=](a___b) ""; // initialising the text variable for features
/* features attribute variables */
_tmp_features_int [=](a___b) 0;
_tmp_features_array [=](a___b) [];
_count_textures [=](a___b) 0;
_count_animations [=](a___b) 0;
_count_hiddensel [=](a___b) 0;
_count_vehcapacity [=](a___b) 0;
_count_turrets [=](a___b) 0;
_array_turrets [=](a___b) [];
_count_slingload [=](a___b) 0;
_count_sling_ropes [=](a___b) 0;
_can_float [=](a___b) 0;
/* vehicle capacity details*/
_driver [=](a___b) 0;
_copilot [=](a___b) 0;
_commanders [=](a___b) 0;
_ffv_positions [=](a___b) 0;
_gunners [=](a___b) 0;
_cargo [=](a___b) 0;
/* vehicle roles details */
_veh_medic [=](a___b) 0;
_veh_repair [=](a___b) 0;
_veh_ammo [=](a___b) 0;
_veh_fuel [=](a___b) 0;
/* vehicle in vehicle tranport */
_veh_carrier [=](a___b) 0;
_veh_cargo [=](a___b) 0;
/* men roles details */
_men_medic [=](a___b) 0;
_men_repair [=](a___b) 0;
_men_mines [=](a___b) 0;
_men_uav [=](a___b) 0;
_classname [=](a___b) <configName> [_x](Magic_Variables#x); // getting the class name of the object
_displayname [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName"); // getting the display name of the object
_editorcategory [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "cfgEditorCategories" [>>](config_greater_greater_name) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "editorCategory") [>>](config_greater_greater_name) "displayName"); // getting editorcategory display name
_editorsubcategory [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "cfgEditorSubcategories" [>>](config_greater_greater_name) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "editorSubcategory") [>>](config_greater_greater_name) "displayName"); // getting editor subcategory display name
_items [=](a___b) ([<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "uniformClass")] [+](_) <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "linkedItems") [+](_) <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "items")) <-> [""]; // getting the list of the items
_addons [=](a___b) <unitAddons> _classname; // getting a list of addons required for the object
// if editorCategory is empty, variable is filled with faction instead
<if> (_editorcategory [==](a____b) "") <then>
{
_editorcategory [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "cfgFactionClasses" [>>](config_greater_greater_name) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "faction") [>>](config_greater_greater_name) "displayName");
};
// if editorsubcategory is empty, variable is filled with vehicleclass instead
<if> (_editorsubcategory [==](a____b) "") <then>
{
_editorsubcategory [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "cfgVehicleClasses" [>>](config_greater_greater_name) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "vehicleClass") [>>](config_greater_greater_name) "displayName");
};
// if the asset was released as part of DLC, there will be selected text for name of the expansion
_textDLC [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "DLC");
<if> ((_icons_DLC <find> _textDLC) [!=](a____b) -1) <then>
{
_iconDLC [=](a___b) _icons_DLC <select> ((_icons_DLC <find> _textDLC)[+](_)1);
};
// Props do not need to have these parameters listed
<if> (_categories_param [==](a____b) 0) <then>
{
// loop for adding the turret weapons and magazines to the variables for current object
{
_weapons [=](a___b) _weapons [+](_) <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "weapons");
_magazines [=](a___b) _magazines [+](_) <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "magazines");
} <forEach> (_classname <call> bis_fnc_getTurrets);
// formatting of the _weapons array to fit to the wiki table, adding links
{
_type [=](a___b) [_x](Magic_Variables#x) <call> <BIS_fnc_itemType>; // getting the type of the weapon
_page [=](a___b) (_type <select> 0) <call> _fnc_getItemPage; // getting and appropriate
_textWeapons [=](a___b) _textWeapons [+](_) <endl> [+](_) <format> [": [[%1: %3#%2|%2]]", _product, [_x](Magic_Variables#x), _page];
} <forEach> _weapons;
// formatting of the magazines - aggregating the duplicite magazines, adding links
<while> { _magazines <isNotEqualTo> [] } <do> {
_mag [=](a___b) _magazines <select> 0;
_textMagazines [=](a___b) _textMagazines [+](_) <endl> [+](_) <format> [":%1x&nbsp;[[%3: CfgMagazines#%2|%2]]", { [_x](Magic_Variables#x) [==](a____b) _mag } <count> _magazines, _mag, _product];
_magazines [=](a___b) _magazines <-> [_mag];
};
// formatting of the items
<while> { _items <isNotEqualTo> [] } <do> {
_item [=](a___b) _items <select> 0;
_type [=](a___b) _item <call> <BIS_fnc_itemType>;
_page [=](a___b) (_type <select> 0) <call> _fnc_getItemPage;
_textItems [=](a___b) _textItems [+](_) <endl> [+](_) <format> [": [[%4: %3#%2|%2]]", { [_x](Magic_Variables#x) [==](a____b) _item } <count> _items, _item, _page, _product];
_items [=](a___b) _items <-> [_item];
};
};
// formatting the addons list, adding links
{ // Addons starting with CuratorOnly shouldn't appear in the list
<if> (([_x](Magic_Variables#x) <find> "CuratorOnly") [==](a____b) -1) <then>
{
_textAddons [=](a___b) _textAddons [+](_) <endl> [+](_) <format> [": [[%1: CfgPatches CfgVehicles#%2|%2]]", _product, [_x](Magic_Variables#x)];
};
} <forEach> _addons;
/* FEATURES */
/* RANDOMISATION */
// Randomisation has two parts - textures and components
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "* '''Randomisation:''' ";
// parsing amount of skins, which have non-zero value
_tmp_features_array [=](a___b) <getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "TextureList");
<for> "_i" <from> 0 <to> (<count> _tmp_features_array <-> 1) <step> 2 <do>
{
<if> (_tmp_features_array <select> (_i [+](_) 1) [>](a_greater_b) 0) <then>
{
_count_textures [=](a___b) _count_textures [+](_) 1;
};
};
// parsing amount of components, which have probability to be random - values between 0 and 1
_tmp_features_array [=](a___b) <getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "animationList");
<for> "_i" <from> 0 <to> (<count> _tmp_features_array <-> 1) <step> 2 <do>
{
<if> (_tmp_features_array <select> (_i [+](_) 1) [>](a_greater_b) 0 [&&](a____b) _tmp_features_array <select> (_i [+](_) 1) [<](a_less_b) 1) <then>
{
_count_animations [=](a___b) _count_animations [+](_) 1;
};
};
// creating the final text for randomisation, based on the values obtained from before
<if> (_count_textures [>](a_greater_b) 1 [||](a_or_b) { _count_animations [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Yes";
// writing the amount of skins
<if> (_count_textures [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", " [+](_) <str> _count_textures [+](_) " skins";
};
// writing the amount of components
<if> (_count_animations [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", " [+](_) <str> _count_animations [+](_) " component";
<if> (_count_animations [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "s";
};
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl>;
}
<else>
{
_textFeatures [=](a___b) _textFeatures [+](_) "No" [+](_) <endl>;
};
/* CAMO SELECTIONS */
// getting the amount of hidden selections used for camouflage
_count_hiddensel [=](a___b) <count> <getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "hiddenSelections");
_textFeatures [=](a___b) _textFeatures [+](_) "* ''' Camo&nbsp;selections:'''&nbsp;" [+](_) <str> _count_hiddensel [+](_) <endl>;
/* VEHICLE SPECIFIC FEATURES */
<if> (<configName> [_x](Magic_Variables#x) <isKindOf> "Air" [||](a_or_b) { <configName> [_x](Magic_Variables#x) <isKindOf> "Car" } [||](a_or_b) { <configName> [_x](Magic_Variables#x) <isKindOf> "Tank" } [||](a_or_b) { <configName> [_x](Magic_Variables#x) <isKindOf> "Ship" }) <then>
{
/* VEHICLE CAPACITY */
// function to iterate through turrets, to get their count and list
_get_count_turrets [=](a___b)
{
<private> _config [=](a___b) [_this](Magic_Variables#this) <select> 0;
_count_turrets [=](a___b) _count_turrets [+](_) <count>("true" <configClasses> (_config [>>](config_greater_greater_name) "Turrets"));
{
_array_turrets <pushBack> [_x](Magic_Variables#x); // creates array of configs for the turrets, so they can be sorted out
[[_x](Magic_Variables#x)] <call> _get_count_turrets; // checks if the turret has any other turrets as children
} <forEach> ("true" <configClasses>(_config [>>](config_greater_greater_name) "Turrets"));
};
[[_x](Magic_Variables#x)] <call> _get_count_turrets; // call the function to count and list the turrets
_driver [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "hasDriver"); // getting value to determine whether there is a driver (but always should be)
_cargo [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "transportSoldier"); // getting value to determine amount of cargo positions
// iterating through the array of configs for turrets to determine their types
{ // whether the turret is a commander
<if> (<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "ProxyType") [==](a____b) "CPCommander") <then>
{
_commanders [=](a___b) _commanders [+](_) 1;
}
<else>
{ // whether the turret is a copilot
<if> ((<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "isCopilot") [==](a____b) 1) [&&](a____b) { <count>(<getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "weapons")) [==](a____b) 0 [||](a_or_b) <count>(<getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "magazines")) [==](a____b) 0 }) <then>
{
_copilot [=](a___b) _copilot [+](_) 1;
}
<else>
{ // whether the turret is a firing from the vehicle
<if> (<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "isPersonTurret") [==](a____b) 1 [&&](a____b) {<count>(<getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "weapons")) [==](a____b) 0 [||](a_or_b) {<count>(<getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "magazines")) [==](a____b) 0} [||](a_or_b) {<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "ProxyType") [==](a____b) "CPCargo"}}) <then>
{
_ffv_positions [=](a___b) _ffv_positions [+](_) 1;
} <else>
{ // anything else is a gunner
_gunners [=](a___b) _gunners [+](_) 1;
};
};
};
} <forEach> _array_turrets;
_count_vehcapacity [=](a___b) _driver [+](_) _cargo [+](_) _count_turrets; // capacity of vehicle is driver, amount of cargo positions and amount of turrets
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Vehicle&nbsp;capacity:'''&nbsp;";
// vehicles with parameter isUav have are remotely controlled
<if> (<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "isUav") [==](a____b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Remotely&nbsp;controlled, ";
};
_textFeatures [=](a___b) _textFeatures [+](_) <str> _count_vehcapacity;
// if capacity is more than a zero, we'll write more elaborate description
<if> (_count_vehcapacity [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures;
// "amount" of drivers (always just one)
<if> (_driver [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** " [+](_) <str> _driver [+](_) "&nbsp;driver";
};
// "amount" of copilots
<if> (_copilot [>](a_greater_b) 0) <then>
{
<if> (_driver [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** " [+](_) <str> _copilot [+](_) "&nbsp;copilot";
<if> (_copilot [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "s";
};
};
// amount of commanders
<if> (_commanders [>](a_greater_b) 0) <then>
{
<if> (_driver [>](a_greater_b) 0 [||](a_or_b) { _copilot [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** " [+](_) <str> _commanders [+](_) "&nbsp;commander";
<if> (_commanders [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "s";
};
};
// amount of gunners
<if> (_gunners [>](a_greater_b) 0) <then>
{
<if> (_driver [>](a_greater_b) 0 [||](a_or_b) { _copilot [>](a_greater_b) 0 } [||](a_or_b) { _commanders [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** " [+](_) <str> _gunners [+](_) "&nbsp;gunner";
<if> (_gunners [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "s";
};
};
// amount of positions for firing from vehicle
<if> (_ffv_positions [>](a_greater_b) 0) <then>
{
<if> ((_driver [>](a_greater_b) 0) [||](a_or_b) { _copilot [>](a_greater_b) 0 } [||](a_or_b) { _commanders [>](a_greater_b) 0 } [||](a_or_b) { _gunners [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** " [+](_) <str> _ffv_positions [+](_) "&nbsp;firing&nbsp;position";
<if> (_ffv_positions [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "s";
};
};
// amount of cargo positions
<if> (_cargo [>](a_greater_b) 0) <then>
{
<if> ((_driver [>](a_greater_b) 0) [||](a_or_b) { _copilot [>](a_greater_b) 0 } [||](a_or_b) { _commanders [>](a_greater_b) 0 } [||](a_or_b) { _gunners [>](a_greater_b) 0 } [||](a_or_b) { _ffv_positions [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** " [+](_) <str> _cargo [+](_) " cargo&nbsp;position";
<if> (_cargo [>](a_greater_b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "s";
};
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl>;
};
/* ROLES */
_veh_medic [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "attendant");
_veh_ammo [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "transportAmmo");
_veh_fuel [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "transportFuel");
_veh_repair [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "transportRepair");
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Roles:''' ";
// vehicle can heal, medic role
<if> (_veh_medic [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** can&nbsp;heal";
};
// vehicle can repair
<if> (_veh_repair [>](a_greater_b) 0) <then>
{
<if> (_veh_medic [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", " [+](_) <endl>;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** can&nbsp;repair";
};
// vehicle transports ammo, can replenish
<if> (_veh_ammo [>](a_greater_b) 0) <then>
{
<if> (_veh_medic [>](a_greater_b) 0 [||](a_or_b) { _veh_repair [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", ";
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** can&nbsp;replenish&nbsp;ammo";
};
// vehicle transports fuel, can replenish
<if> (_veh_fuel [>](a_greater_b) 0) <then>
{
<if> (_veh_medic [>](a_greater_b) 0 [||](a_or_b) { _veh_repair [>](a_greater_b) 0 } [||](a_or_b) { _veh_ammo [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", " [+](_) <endl>;
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** can&nbsp;replenish&nbsp;fuel";
};
// no roles
<if> ([!](__a)(_veh_fuel [>](a_greater_b) 0) [&&](a____b) {[!](__a)(_veh_medic [>](a_greater_b) 0)} [&&](a____b) {[!](__a)(_veh_repair [>](a_greater_b) 0)} [&&](a____b) {[!](__a)(_veh_ammo [>](a_greater_b) 0)}) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) <endl> [+](_) "** None";
};
_textFeatures [=](a___b) _textFeatures [+](_) <endl>;
/* FLOATING */
_can_float [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "canFloat");
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Can&nbsp;float:'''&nbsp;";
<if> (_can_float [==](a____b) 1) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Yes" [+](_) <endl>;
}
<else>
{
_textFeatures [=](a___b) _textFeatures [+](_) "No" [+](_) <endl>;
};
/* VEHICLE IN VEHICLE TRANSPORT */
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Vehicle&nbsp;in&nbsp;vehicle&nbsp;transport:''' ";
<if> (<isClass> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "VehicleTransport")) <then>
{
_veh_carrier [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "VehicleTransport" [>>](config_greater_greater_name) "Carrier" [>>](config_greater_greater_name) "maxLoadMass");
_veh_cargo [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "VehicleTransport" [>>](config_greater_greater_name) "Cargo" [>>](config_greater_greater_name) "canBeTransported");
}
<else>
{ // specific vehicles can be blacklisted and therefore can't be loaded, done with config parameter
// therefore if config parameter is missing, vehicle can be loaded
_veh_cargo [=](a___b) 1;
};
<if> (_veh_carrier [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Can&nbsp;transport, &nbsp;up&nbsp;to&nbsp;" [+](_) <str> _veh_carrier [+](_) "&nbsp;kg. ";
}
<else>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Cannot&nbsp;transport. ";
};
<if> (_veh_cargo [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Can be transported." [+](_) <endl>;
}
<else>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Cannot be transported." [+](_) <endl>;
};
/* SLINGLOAD */
_count_slingload [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "slingLoadMaxCargoMass");
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Slingload:''' ";
<if> (_count_slingload [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Yes, up&nbsp;to&nbsp;" [+](_) <str> _count_slingload [+](_) "&nbsp;kg" [+](_) <endl>;
}
<else>
{
_textFeatures [=](a___b) _textFeatures [+](_) "No" [+](_) <endl>;
};
};
/* MEN SPECIFIC FEATURES */
<if> (<configName> [_x](Magic_Variables#x) <isKindOf> "Man" [&&](a____b) { [!](__a)(<configName> [_x](Magic_Variables#x) <isKindOf> "Animal") }) <then>
{
/* ROLES */
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Roles:''' ";
_men_medic [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "attendant");
_men_repair [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "engineer");
_men_mines [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "canDeactivateMines");
_men_uav [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "uavHacker");
// man can heal, medic role
<if> (_men_medic [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "can&nbsp;heal";
};
// man can repair, engineer role
<if> (_men_repair [>](a_greater_b) 0) <then>
{
<if> (_men_medic [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", ";
};
_textFeatures [=](a___b) _textFeatures [+](_) "can&nbsp;repair";
};
// man can deactivate mines
<if> (_men_mines [>](a_greater_b) 0) <then>
{
<if> (_men_medic [>](a_greater_b) 0 [||](a_or_b) { _men_repair [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", ";
};
_textFeatures [=](a___b) _textFeatures [+](_) "can&nbsp;deactivate&nbsp;mines";
};
// vehicle transports fuel, can replenish
<if> (_men_uav [>](a_greater_b) 0) <then>
{
<if> (_men_medic [>](a_greater_b) 0 [||](a_or_b) { _men_repair [>](a_greater_b) 0 } [||](a_or_b) { _men_mines [>](a_greater_b) 0 }) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) ", ";
};
_textFeatures [=](a___b) _textFeatures [+](_) "can&nbsp;replenish&nbsp;fuel";
};
// no roles
<if> ([!](__a)(_men_medic [>](a_greater_b) 0) [&&](a____b) { [!](__a)(_men_repair [>](a_greater_b) 0) } [&&](a____b) { [!](__a)(_men_mines [>](a_greater_b) 0) } [&&](a____b) { [!](__a)(_men_uav [>](a_greater_b) 0) }) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "None";
};
};
/* FEATURES EXCLUDING MEN */
<if> [!](__a)(<configName> [_x](Magic_Variables#x) <isKindOf> "Man") <then>
{
/* SLINLOADABLE */
_textFeatures [=](a___b) _textFeatures [+](_) "* '''Slingloadable:''' ";
_count_sling_ropes [=](a___b) <count> <getArray>([_x](Magic_Variables#x) [>>](config_greater_greater_name) "slingLoadCargoMemoryPoints");
<if> (_count_sling_ropes [>](a_greater_b) 0) <then>
{
_textFeatures [=](a___b) _textFeatures [+](_) "Yes";
}
<else>
{
_textFeatures [=](a___b) _textFeatures [+](_) "No";
};
};
// Get editor preview
<private> _image [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) _classname [>>](config_greater_greater_name) "editorPreview");
<if> (_image [!=](a____b) "") <then>
{
_image [=](a___b) (_image <splitString> "\");
<reverse> _image;
_image [=](a___b) _image <param> [0, ""];
};
<if> (_image [!=](a____b) "") <then>
{
_image [=](a___b) <format> ["[[File:%1|150px]]", "arma3-" [+](_) <toLowerANSI> _image];
};
<diag_log> _image;
_text [=](a___b) _text [+](_) "|-" [+](_) <endl>;
_text [=](a___b) _text [+](_) "|" [+](_) (["", " " [+](_) _image] <select> (_image [!=](a____b) "") [+](_) <endl>; // preview
_text [=](a___b) _text [+](_) "| " [+](_) <format> ["<span id=""%1"">'''%1'''</span>", _classname] [+](_) <endl>; // class name
_text [=](a___b) _text [+](_) "| " [+](_) (<if> (_displayName [!=](a____b) "") <then> { "''" [+](_) _displayname [+](_) "''" } <else> { "" }) [+](_) <endl>; // display name
_text [=](a___b) _text [+](_) "| " [+](_) <format> ["style=""background-color: %2"" | %1", _textSide, _sideColor <select> _side] [+](_) <endl>; // side
_text [=](a___b) _text [+](_) "| " [+](_) _editorcategory [+](_) <endl>; // category
_text [=](a___b) _text [+](_) "| " [+](_) _editorsubcategory [+](_) <endl>; // subcategory
_text [=](a___b) _text [+](_) "| " [+](_) <format> ["style=""background-color: %2"" | %1", _textScope, _scopeColor <select> _scope] [+](_) <endl>; // scope
<if> (_iconDLC [!=](a____b) "") <then> // DLC
{
_text [=](a___b) _text [+](_) "| " [+](_) <format> ["[[File:%1.png|50px]]", _iconDLC] [+](_) <endl>;
}
<else>
{
_text [=](a___b) _text [+](_) "| " [+](_) _textDLC [+](_) <endl>;
};
// Props do not need to have these parameters listed
<if> (_categories_param [==](a____b) 0) <then>
{
_text [=](a___b) _text [+](_) "| " [+](_) _textWeapons [+](_) <endl>; // weapons
_text [=](a___b) _text [+](_) "| " [+](_) _textMagazines [+](_) <endl>; // magazines
_text [=](a___b) _text [+](_) "| " [+](_) _textItems [+](_) <endl> [+](_) <endl>; // items
};
_text [=](a___b) _text [+](_) "| " [+](_) _textAddons [+](_) <endl> [+](_) <endl>; // addons
_text [=](a___b) _text [+](_) "| " [+](_) _textFeatures [+](_) <endl>; // features
};
<progressLoadingScreen> (_foreachindex [/](a___b) _cfgVehiclesCount);
} <forEach> _cfgVehicles;
_text [=](a___b) _text [+](_) "|}" [+](_) <endl>; // wiki table ending
_text [=](a___b) _text [+](_) <format> [
"<div style=""color: grey; font-size: 0.9em; padding: 0.5em; text-align: center"">Generated in {{GVI|%1|%2|size= 0.75}} by ~~~~</div>",
<toLowerANSI> (<productVersion> <select> 0),
(<productVersion> <select> 2) [*](a___b) 0.01
] [+](_) <endl>;
_text [=](a___b) _text [+](_) "{{Navbox/A3Assets}}";
<copyToClipboard> _text; // copying the contents to the clipboard
<endLoadingScreen>;

[↑ Back to spoiler's top](#bikisp69c1b12dc2887)

# [Arma 3: Difficulty Settings](Arma_3__Difficulty_Settings "Arma 3: Difficulty Settings")

**Author:** [Killzone_Kid](offline_stub "User:Killzone Kid")  
Show text

"debug_console" <callExtension> <format> ["class Difficulties"];
"debug_console" <callExtension> <format> ["{"];
_cfg [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgDifficulties";
{
_class [=](a___b) <configName> [_x](Magic_Variables#x);
"debug_console" <callExtension> <format> [" class %1", _class];
"debug_console" <callExtension> <format> [" {"];
"debug_console" <callExtension> <format> [" class Flags"];
"debug_console" <callExtension> <format> [" {"];
_flags [=](a___b) _cfg [>>](config_greater_greater_name) _class [>>](config_greater_greater_name) "Flags";
_flagNames [=](a___b) [];
<for> "_i" <from> 0 <to> <count> _flags <-> 1 <do> {
_flag [=](a___b) _flags <select> _i;
_flagNames <pushBack> <configName> _flag;
};
_flagNames <sort> <true>;
{
<getArray> (_flags [>>](config_greater_greater_name) [_x](Magic_Variables#x)) <params> ["_current", "_canChange"];
<if> (_canChange [==](a____b) 1) <then>
{
"debug_console" <callExtension> <format> [
" %1 = %2;",
[_x](Magic_Variables#x), _current];
} <else> {
"debug_console" <callExtension> <format> [
" /* %1 = %2; - cannot be changed */",
[_x](Magic_Variables#x), _current];
}
} <forEach> _flagNames;
"debug_console" <callExtension> <format> [" };"];
{
"debug_console" <callExtension> <format> [
" %1 = %2;",
[_x](Magic_Variables#x), <getNumber>(_cfg [>>](config_greater_greater_name) _class [>>](config_greater_greater_name) [_x](Magic_Variables#x))];
} <forEach> [
"precisionEnemy",
"precisionFriendly",
"skillEnemy",
"skillFriendly"
];
"debug_console" <callExtension> <format> [" };"];
} <forEach> ("true" <configClasses> _cfg);
"debug_console" <callExtension> <format> ["};"];

[↑ Back to spoiler's top](#bikisp69c1b12de9e0c)

# [Arma 3: Display3DEN IDCs](Arma_3__Display3DEN_IDCs "Arma 3: Display3DEN IDCs")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

<private> _sqfTag [=](a___b) "sqf";
<private> _controls [=](a___b) "{| class=""wikitable sortable""
|-
! Config Name !! IDC !! Config Path" [+](_) <endl>;
<private> _fnc_scanConfig [=](a___b)
{
<params> ["_config"];
"true" <configClasses> _config <apply>
{
_idc [=](a___b) <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "idc");
<if> (_idc [>](a_greater_b) 0) <then>
{
_controls [=](a___b) _controls [+](_) "|-" [+](_) <endl> [+](_) "| " [+](_) "{{hl|" [+](_) <configName> [_x](Magic_Variables#x) [+](_) "}}" [+](_) " || " [+](_) <str> _idc [+](_) " || " [+](_) "<" [+](_) _sqfTag [+](_) ">" [+](_) ([[_x](Magic_Variables#x), ""] <call> <BIS_fnc_configPath>) [+](_) "</" [+](_) _sqfTag [+](_) ">" [+](_) <endl>;
};
[_x](Magic_Variables#x) <call> _fnc_scanConfig;
};
};
[<configFile> [>>](config_greater_greater_name) "display3DEN"] <call> _fnc_scanConfig;
<copyToClipboard> (_controls [+](_) <endl> [+](_) "|}");

# [Arma 3: Hitpoints](Arma_3__Hitpoints "Arma 3: Hitpoints")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

//If 3den Enhanced is installed, the script will also fill the "Name" column with available translations
[] <spawn>
{
<startLoadingScreen> ["Loading"];
<private> _hitPoints [=](a___b) [];
{
_veh [=](a___b) <configName> [_x](Magic_Variables#x) <createVehicle> [0, 0, 0];
{
_hitpoints <pushBackUnique> [_x](Magic_Variables#x);
} <forEach> (<getAllHitPointsDamage> _veh [#](a_hash_b) 0);
<deleteVehicle> _veh;
} <forEach> ("isClass (_x >> 'HitPoints') && getNumber (_x >> 'Scope') >= 1" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles"));
_hitpoints <sort> <true>;
<private> _text [=](a___b) "{| class=""wikitable sortable""" [+](_) <endl> [+](_)"|-" [+](_) <endl> [+](_) "! No. !! Hit Point !! Name";
{
_text [=](a___b) _text [+](_) <endl> [+](_) "|-" [+](_) <endl> [+](_) "| " [+](_) <str> ([_forEachIndex](Magic_Variables#forEachIndex) [+](_) 1) [+](_) " || " [+](_) [_x](Magic_Variables#x) [+](_) " || " [+](_) <localize> ("STR_ENH_DAMAGE_" [+](_) [_x](Magic_Variables#x));
} <forEach> _hitpoints;
<copyToClipboard> (_text [+](_) <endl> [+](_) "|}");
<systemChat> "Data copied!";
<endLoadingScreen>;
};

# [Arma 3: Moves](Arma_3__Moves "Arma 3: Moves")

**Author:** [Lou Montana](offline_stub "User:Lou Montana")  
Show text

<private> _allAnimConfigs [=](a___b) <toString> { <private> _name [=](a___b) <configName> [_x](Magic_Variables#x); <count> _name [>](a_greater_b) 7 [&&](a____b) { <toLowerANSI> (_name <select> [0, 8]) [==](a____b) "cfgmoves" } } <configClasses> <configFile>;
<private> _humanAnimConfigs [=](a___b) _allAnimConfigs <select> {
<private> _name [=](a___b) <configName> [_x](Magic_Variables#x);
<count> _name [>](a_greater_b) 11 [&&](a____b) { <toLowerANSI> (_name <select> [0, 12]) [==](a____b) "cfgmovesmale" }
[||](a_or_b) { <count> _name [>](a_greater_b) 12 [&&](a____b) { <toLowerANSI> (_name <select> [0, 13]) [==](a____b) "cfgmoveswomen" } }
};
<private> _humanActions [=](a___b) [];
<private> _humanStates [=](a___b) [];
{
_humanActions <append> ("true" <configClasses> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "Actions") <apply> { "* " [+](_) <configName> [_x](Magic_Variables#x) });
_humanStates <append> ("true" <configClasses> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "States") <apply> { "* " [+](_) <configName> [_x](Magic_Variables#x) });
} <forEach> _humanAnimConfigs;
<private> _result [=](a___b) "{{TOC|side||3}}" [+](_) <endl>
[+](_) "== All Human Animations ==" [+](_) <endl> [+](_) <endl>
[+](_) "=== Actions ===" [+](_) <endl> [+](_) <endl> [+](_) "{{Columns|2|" [+](_) <endl> [+](_) ((_humanActions <call> <BIS_fnc_sortAlphabetically>) <joinString> <endl>) [+](_) <endl> [+](_) "}}" [+](_) <endl> [+](_) <endl>
[+](_) "=== States ===" [+](_) <endl> [+](_) <endl> [+](_) "{{Columns|2|" [+](_) <endl> [+](_) ((_humanStates <call> <BIS_fnc_sortAlphabetically>) <joinString> <endl>) [+](_) <endl> [+](_) "}}" [+](_) <endl> [+](_) <endl>;
_result [=](a___b) _result [+](_) <endl> [+](_) "== All Animations ==" [+](_) <endl> [+](_) <endl>;
{
<if> (<count> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "Actions") [+](_) <count> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "States") [<](a_less_b) 1) <then> { <continue> };
_result [=](a___b) _result [+](_) <format> ["=== %1 ===", <configName> [_x](Magic_Variables#x)];
<if> (<count> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "Actions") [>](a_greater_b) 0) <then>
{
_result [=](a___b) _result [+](_) <endl> [+](_) <endl> [+](_) "==== Actions ====" [+](_) <endl> [+](_) "{{Columns|2|" [+](_) <endl> [+](_) ("true" <configClasses> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "Actions") <apply> { "* " [+](_) <configName> [_x](Magic_Variables#x) } <call> <BIS_fnc_sortAlphabetically> <joinString> <endl>) [+](_) <endl> [+](_) "}}";
};
<if> (<count> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "States") [>](a_greater_b) 0) <then>
{
_result [=](a___b) _result [+](_) <endl> [+](_) <endl> [+](_) "==== States ====" [+](_) <endl> [+](_) "{{Columns|2|" [+](_) <endl> [+](_) ("true" <configClasses> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "States") <apply> { "* " [+](_) <configName> [_x](Magic_Variables#x) } <call> <BIS_fnc_sortAlphabetically> <joinString> <endl>) [+](_) <endl> [+](_) "}}";
};
_result [=](a___b) _result [+](_) <endl> [+](_) <endl>;
} <forEach> _allAnimConfigs;
_result [=](a___b) _result [+](_) <endl> [+](_) "{{Wiki|extractionScript}}" [+](_) <endl> [+](_) <endl> [+](_) "[[Category:Moves]]" [+](_) <endl> [+](_) "{{GameCategory|arma3|Reference Lists}}"; // categories
<copyToClipboard> _result;

[↑ Back to spoiler's top](#bikisp69c1b12deee36)

# [Arma 3: createSimpleObject/objects](Arma_3__createSimpleObject_objects "Arma 3: createSimpleObject/objects")

**Author:** [Lou Montana](offline_stub "User:Lou Montana")  
Show text

<private> _result [=](a___b) [];
{ _result <append> <addonFiles> [[_x](Magic_Variables#x) <select> 0, ".p3d"] } <forEach> <allAddonsInfo>;
<copyToClipboard> <str> _result;

# [Arma 3: createVehicle/vehicles](Arma_3__createVehicle_vehicles "Arma 3: createVehicle/vehicles")

**light version (without hitpoints)**  
**Author:** [Lou Montana](offline_stub "User:Lou Montana")  
Show text

<private> _result [=](a___b) "";
"if (getNumber (_x >> 'scope') > 0) then
{
_result = format ['%1* %2\n', _result, configName _x];
}" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles");
<copyToClipboard> _result;
_result;

**heavy version (with hitpoints)**  
**Author:** [Killzone_Kid](offline_stub "User:Killzone Kid")  
Show text

<private> _result [=](a___b) "";
<toString> {
<if> (<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "scope") [>](a_greater_b) 0) <then>
{
_result [=](a___b) _result [+](_) "* " [+](_) <configName> [_x](Magic_Variables#x) [+](_) "\n";
<for> "_i" <from> 0 <to> <count> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "AnimationSources") <-> 1 <do>
{
_animSource [=](a___b) ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "AnimationSources") <select> _i;
_source [=](a___b) <getText> (_animSource [>>](config_greater_greater_name) "source");
<if> (_source [==](a____b) "hit") <then> { _source [=](a___b) "hit [" [+](_) <getText> (_animSource [>>](config_greater_greater_name) "hitpoint") [+](_) "]" };
<if> (_source [!=](a____b) "") <then> { _source [=](a___b) " => " [+](_) _source };
_result [=](a___b) _result [+](_) ("*# " [+](_) <configName> _animSource [+](_) _source) [+](_) "\n";
};
}
} <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles");
<copyToClipboard> _result;
_result;

**heavy version (with *hidden* hitpoints)**  
**Author:** [Lou Montana](offline_stub "User:Lou Montana") from the above one  
Show text

<private> _result [=](a___b) "";
<private> _tagName [=](a___b) "spoiler"; // cannot write the whole tag
<private> _classes [=](a___b) "getNumber (_x >> 'scope') > 0" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles");
_classes [=](a___b) [_classes, [], { <configName> [_x](Magic_Variables#x) }, "ASCEND"] <call> <BIS_fnc_sortBy>;
<private> _currentLetter [=](a___b) "";
<private> ["_configName", "_letter", "_config", "_animsCount", "_animSource", "_source"];
{
_configName [=](a___b) <configName> [_x](Magic_Variables#x);
_letter [=](a___b) <toUpperANSI> (_configName <select> [0, 1]);
<if> (_letter [!=](a____b) _currentLetter) <then>
{
_result [=](a___b) _result [+](_) <endl> [+](_) "=== " [+](_) _letter [+](_) " ===" [+](_) <endl> [+](_) <endl>;
_currentLetter [=](a___b) _letter;
};
_result [=](a___b) _result [+](_) "* " [+](_) _configName;
_config [=](a___b) ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "AnimationSources");
_animsCount [=](a___b) <count> _config;
<if> (_animsCount [>](a_greater_b) 0) <then>
{
_result [=](a___b) _result [+](_) " <" [+](_) _tagName [+](_) " text= ""Show AnimationSources"">";
<for> "_i" <from> 0 <to> _animsCount <-> 1 <do>
{
_animSource [=](a___b) _config <select> _i;
_source [=](a___b) <getText> (_animSource [>>](config_greater_greater_name) "source");
<if> (_source [==](a____b) "hit") <then> { _source [=](a___b) "hit [" [+](_) <getText> (_animSource [>>](config_greater_greater_name) "hitpoint") [+](_) "]" };
<if> (_source [!=](a____b) "") <then> { _source [=](a___b) " => " [+](_) _source };
_result [=](a___b) _result [+](_) <endl> [+](_) ("# " [+](_) <configName> _animSource [+](_) _source);
};
_result [=](a___b) _result [+](_) <endl> [+](_) "</" [+](_) _tagName [+](_) ">";
};
_result [=](a___b) _result [+](_) <endl>;
} <forEach> _classes;
_result [=](a___b) <trim> _result;
<copyToClipboard> _result;

[↑ Back to spoiler's top](#bikisp69c1b12e017cb)

# [Arma 3: DLC Restrictions](Arma_3__DLC_Restrictions "Arma 3: DLC Restrictions")

**Author:** [POLPOX](offline_stub "User:POLPOX")  
Show text

// use unicode to prevent export error
<forceUnicode> 0;
// 0: personal equipments 1: vehicles
<private> _mode [=](a___b) 0;
// create hashmap to check looked models
<private> _lookedModels [=](a___b) <createHashMap>;
// get classes
<private> "_classes";
<if> (_mode [==](a____b) 0) <then>
{
// get weapons, equipments, glasses, bags (in CfgVehicles)
_classes [=](a___b) (
<toString> {
<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) 'scope') [==](a____b) 2 [&&](a____b)
(([<configName> [_x](Magic_Variables#x)] <call> <BIS_fnc_baseWeapon>) [==](a____b) <configName> [_x](Magic_Variables#x)) [&&](a____b)
<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) 'type') [!=](a____b) 65536 [&&](a____b)
[!](__a)('UnknownEquipment' <in> (<configName> [_x](Magic_Variables#x) <call> <BIS_fnc_itemType>))
} <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgWeapons")
) [+](_)
("getNumber (_x >> 'scope') == 2" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgGlasses")) [+](_)
("getNumber (_x >> 'scope') == 2 && configName _x isKindOf 'Bag_Base'" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles"));
};
<if> (_mode [==](a____b) 1) <then>
{
// get vehicles, except Men
_classes [=](a___b) ("
getNumber (_x >> 'scope') == 2 &&
(configName _x isKindOf 'AllVehicles' &&
!(configName _x isKindOf 'Man'))
" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles"));
};
<private> _data [=](a___b) _classes <apply> {
<private> _class [=](a___b) <configName> [_x](Magic_Variables#x);
<private> _model [=](a___b) <toLower> (<call> {
// check if the thing is a uniform
<if> ((<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "itemInfo" [>>](config_greater_greater_name) "type")) [==](a____b) 801) <exitWith>
{
<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "itemInfo" [>>](config_greater_greater_name) "uniformClass")
};
// normalize model path to prevent errors
<private> _split [=](a___b) (<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "model") <splitString> "\");
<if> ((<count> _split [>=](a_greater__b) 2) [&&](a____b) { [!](__a)(".p3d" <in> <toLower> (_split [#](a_hash_b) (<count> _split-1))) }) <then>
{
_split <set> [<count> _split -1, (_split [#](a_hash_b) (<count> _split-1)) [+](_) ".p3d"];
};
(_split <joinString> "\")
});
// get DLC info per items
<if> (<isNil> { _lookedModels <get> _model }) <then>
{
<systemChat> _class;
// create a simple object and check the DLC via getObjectDLC
<private> _obj [=](a___b) <createSimpleObject> [_model, [0, 0, 0]];
<private> _dlc [=](a___b) <getObjectDLC> _obj;
// and remove the object. bye-bye
<deleteVehicle> _obj;
// if it is a part of the base game, -1, otherwise DLC id
<if> (<isNil> "_dlc") <then>
{
_lookedModels <set> [_model, -1];
[[_x](Magic_Variables#x), -1]
} <else> {
_lookedModels <set> [_model, _dlc];
[[_x](Magic_Variables#x), _dlc]
};
} <else> {
// Skip the generation if the model is already checked
<systemChat> ("simple object generate skipped: " [+](_) _class);
[[_x](Magic_Variables#x), _lookedModels <get> _model]
};
};
// return value preparation
<private> _return [=](a___b) [
'{| class="wikitable sortable"',
'|-'
];
<if> (_mode [==](a____b) 0) <then>
{
_return <pushBack> '! Type'
} <else> {
_return <pushBack> '! Faction'
};
_return <append> [
'! classname',
'! displayName',
'! Icon',
'! Restricted?'
];
// code to convert things to things
<private> _IDtoDLC [=](a___b) {
<switch> [_this](Magic_Variables#this) <do> {
<case> 275700[:](a___b) { "arma3zeus" };
<case> 288520[:](a___b) { "arma3karts" };
<case> 304380[:](a___b) { "arma3helicopters" };
<case> 332350[:](a___b) { "arma3marksmen" };
<case> 395180[:](a___b) { "arma3apex" };
<case> 571710[:](a___b) { "arma3lawsofwar" };
<case> 601670[:](a___b) { "arma3jets" };
<case> 612480[:](a___b) { "arma3malden" };
<case> 744950[:](a___b) { "arma3tacops" };
<case> 798390[:](a___b) { "arma3tanks" };
<case> 1021790[:](a___b) { "arma3contact" };
<case> 1325500[:](a___b) { "arma3artofwar" };
<default> { "" };
};
};
<private> _DLCToName [=](a___b) {
<switch> [_this](Magic_Variables#this) <do> {
<case> "arma3zeus"[:](a___b) { "Zeus" };
<case> "arma3karts"[:](a___b) { "Karts" };
<case> "arma3helicopters"[:](a___b) { "Helicopters" };
<case> "arma3marksmen"[:](a___b) { "Marksmen" };
<case> "arma3apex"[:](a___b) { "Apex" };
<case> "arma3lawsofwar"[:](a___b) { "Laws of War" };
<case> "arma3jets"[:](a___b) { "Jets" };
<case> "arma3malden"[:](a___b) { "Malden" };
<case> "arma3tacops"[:](a___b) { "Tac-Ops" };
<case> "arma3tanks"[:](a___b) { "Tanks" };
<case> "arma3contact"[:](a___b) { "Contact" };
<case> "arma3artofwar"[:](a___b) { "Art of War" };
<default> { "" };
};
};
<private> _MODtoDLC [=](a___b) {
<switch> <toLower> [_this](Magic_Variables#this) <do> {
<case> "curator"[:](a___b) { "arma3zeus" };
<case> "kart"[:](a___b) { "arma3karts" };
<case> "heli"[:](a___b) { "arma3helicopters" };
<case> "mark"[:](a___b) { "arma3marksmen" };
<case> "expansion"[:](a___b) { "arma3apex" };
<case> "orange"[:](a___b) { "arma3lawsofwar" };
<case> "jets"[:](a___b) { "arma3jets" };
<case> "argo"[:](a___b) { "arma3malden" };
<case> "tacops"[:](a___b) { "arma3tacops" };
<case> "tank"[:](a___b) { "arma3tanks" };
<case> "enoch"[:](a___b) { "arma3contact" };
<case> "aow"[:](a___b) { "arma3artofwar" };
<default> { "" };
};
};
{
[_x](Magic_Variables#x) <params> ["_class", "_dlc"];
<private> _dlcName [=](a___b) _dlc <call> _IDtoDLC;
// Make the BG red when is restricted
_return <pushBack> ("|-" [+](_) (["", " style=""background: #EDD; color: #333"""] <select> (_dlcName [!=](a____b) "")));
// Categorize personal equipments
<if> (_mode [==](a____b) 0) <then>
{
_return <pushBack> ("| " [+](_) <call> {
<if> ((<configHierarchy> ([_x](Magic_Variables#x) [#](a_hash_b) 0)) [#](a_hash_b) 1 [==](a____b) (<configFile> [>>](config_greater_greater_name) "CfgWeapons")) <exitWith>
{
_type [=](a___b) (<configName> ([_x](Magic_Variables#x) [#](a_hash_b) 0)) <call> <BIS_fnc_itemType>;
<if> (<configName> ([_x](Magic_Variables#x) <select> 0) <isKindOf> ["Rifle", <configFile> [>>](config_greater_greater_name) "CfgWeapons"]) <exitWith> { "Rifle" };
<if> (<configName> ([_x](Magic_Variables#x) <select> 0) <isKindOf> ["Pistol", <configFile> [>>](config_greater_greater_name) "CfgWeapons"]) <exitWith> { "Pistol" };
<if> (<configName> ([_x](Magic_Variables#x) <select> 0) <isKindOf> ["Launcher", <configFile> [>>](config_greater_greater_name) "CfgWeapons"]) <exitWith> { "Launcher" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "GPS") <exitWith> { "Terminal" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "UAVTerminal") <exitWith> { "Terminal" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "AccessoryMuzzle") <exitWith> { "Muzzle Attachment" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "AccessorySights") <exitWith> { "Sight" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "AccessoryPointer") <exitWith> { "Rail Attachment" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "AccessoryBipod") <exitWith> { "Bipod" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "LaserDesignator") <exitWith> { "Binocular" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "NVGoggles") <exitWith> { "NVGs" };
<if> (_type [#](a_hash_b) 1 [==](a____b) "Radio") <exitWith> { "Communication" };
<if> (
_type [#](a_hash_b) 1 [==](a____b) "FirstAidKit" [||](a_or_b)
_type [#](a_hash_b) 1 [==](a____b) "Medikit" [||](a_or_b)
_type [#](a_hash_b) 1 [==](a____b) "Toolkit" [||](a_or_b)
_type [#](a_hash_b) 1 [==](a____b) "MineDetector"
) <exitWith> { "Item" };
_type [#](a_hash_b) 1
};
<if> ((<configHierarchy> ([_x](Magic_Variables#x) [#](a_hash_b) 0)) [#](a_hash_b) 1 [==](a____b) (<configFile> [>>](config_greater_greater_name) "CfgGlasses")) <exitWith>
{
"Facewear"
};
<if> ((<configHierarchy> ([_x](Magic_Variables#x) [#](a_hash_b) 0)) [#](a_hash_b) 1 [==](a____b) (<configFile> [>>](config_greater_greater_name) "CfgVehicles") [&&](a____b) <configName> ([_x](Magic_Variables#x) [#](a_hash_b) 0) <isKindOf> "Bag_Base") <exitWith>
{
"Backpack"
};
});
} <else> {
_return <pushBack> ("| " [+](_) <getText> (configfile [>>](config_greater_greater_name) "CfgFactionClasses" [>>](config_greater_greater_name) (<getText> (_class [>>](config_greater_greater_name) "faction")) [>>](config_greater_greater_name) "displayName"));
};
_return <append> [
("| " [+](_) <configName> _class),
("| " [+](_) <getText> (_class [>>](config_greater_greater_name) "displayName"))
];
// DLC Icons
<private> _MOD [=](a___b) <call> {
<private> _return [=](a___b) "";
// emulate Arsenal icons
<if> (_mode [==](a____b) 0) <then>
{
<private> _addon [=](a___b) <configSourceAddonList> ([_x](Magic_Variables#x) [#](a_hash_b) 0);
<private> _MOD [=](a___b) configSourceMODList (<configFile> [>>](config_greater_greater_name) "CfgPatches" [>>](config_greater_greater_name) _addon [#](a_hash_b) 0);
<if> (<count> _MOD [>](a_greater_b) 0) <then>
{
_MOD [=](a___b) _MOD [#](a_hash_b) 0
} <else> {
_MOD [=](a___b) ""
};
_return [=](a___b) _MOD;
};
// emulate Eden Editor icons
<if> (_mode [==](a____b) 1) <then>
{
<private> _MOD [=](a___b) configSourceMODList ([_x](Magic_Variables#x) [#](a_hash_b) 0);
<if> (<count> _MOD [>](a_greater_b) 0) <then>
{
_MOD [=](a___b) _MOD [#](a_hash_b) 0
} <else> {
_MOD [=](a___b) ""
};
_return [=](a___b) _MOD;
};
_return;
};
_return <pushBack> ("| " [+](_) (["", <format> ["{{Icon|%1|25}}", _MOD <call> _MODtoDLC]] <select> (_MOD [!=](a____b) "")));
<if> (_dlcName [==](a____b) "") <then>
{
_return <pushBack> ("| No");
} <else> {
_return <pushBack> ("| " [+](_) (_dlcName <call> _DLCToName));
};
} <forEach> _data;
_return <pushBack> "|}";
// and finally done, use joinString to make line breaks and copy
<copyToClipboard> (_return <joinString> <endl>);

[↑ Back to spoiler's top](#bikisp69c1b12e043f7)

# [Arma 3: Shooting Targets](Arma_3__Shooting_Targets "Arma 3: Shooting Targets")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

popUpTargets [=](a___b) "{| class=""wikitable""
|-
! Display Name !! Class !! Animation Sources"
{
<private> _anims [=](a___b) "true" <configClasses> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "AnimationSources");
<if> (_anims <isNotEqualTo> []) <then>
{
<private> _animsStr [=](a___b) "";
{
_animsStr [=](a___b) _animsStr [+](_) "{{hl|" [+](_) <configName> [_x](Magic_Variables#x) [+](_) "}}" [+](_) "<br>" [+](_) <endl>;
} <forEach> _anims;
popUpTargets [=](a___b) popUpTargets [+](_) <endl> [+](_) "|-" [+](_) <endl> [+](_) "| " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName") [+](_) " || " [+](_) "{{hl|" [+](_) <configName> [_x](Magic_Variables#x) [+](_) "}}" [+](_) " || " [+](_) <endl> [+](_) _animsStr;
};
} <forEach> ("getNumber (_x >> 'scope') > 1 && getText (_x >> 'editorSubcategory') == 'EdSubcat_Targets'" <configClasses> (configfile [>>](config_greater_greater_name) "CfgVehicles"));
<copyToClipboard> (popUpTargets [+](_) <endl> [+](_) "|}");

# [Arma 3: Sound Files](Arma_3__Sound_Files "Arma 3: Sound Files")

**Author:** [Lou Montana](offline_stub "User:Lou Montana")  
Show text

0 <spawn> {
<private> _exts [=](a___b) [".wav", ".wss", ".ogg"];
<private> _spoilerTagThreshold [=](a___b) 30;
<private> _extractRadioDubbing [=](a___b) <false>;
<private> _addonPaths [=](a___b) <allAddonsInfo> <apply> { [_x](Magic_Variables#x) <select> 0 };
<if> ([!](__a)_extractRadioDubbing) <then>
{
_addonPaths [=](a___b) _addonPaths <select> { [!](__a)("dubbing_radio" <in> [_x](Magic_Variables#x)) };
};
_addonPaths <sort> <true>;
{
<private> _addonPath [=](a___b) [_x](Magic_Variables#x);
<private> _files [=](a___b) [];
{
_files <append> <addonFiles> [_addonPath, [_x](Magic_Variables#x)];
} <forEach> _exts;
<if> (_files <isEqualTo> []) <then> { <continue> };
<private> _showSpoiler [=](a___b) <count> _files [>](a_greater_b) _spoilerTagThreshold;
<diag_log> <text> "";
<diag_log> <text> ("=== " [+](_) (_addonPath <select> [3, <count> _addonPath <-> 4]) [+](_) " ===");
<diag_log> <text> "";
<if> (_showSpoiler) <then> { <diag_log> <text> ("<" [+](_) "spoiler>") };
_files <sort> <true>;
{
<diag_log> <text> (" """ [+](_) [_x](Magic_Variables#x) [+](_) """");
} <forEach> _files;
<if> (_showSpoiler) <then> { <diag_log> <text> ("</" [+](_) "spoiler>") };
} <forEach> _addonPaths;
};

[↑ Back to spoiler's top](#bikisp69c1b12e12e8b)

# [BIS_fnc_holdActionAdd](BIS_fnc_holdActionAdd "BIS fnc holdActionAdd")

**Author:** [Lou Montana](offline_stub "User:Lou Montana")  
Show text

<private> _result [=](a___b) [];
<private> _foundPaas [=](a___b) [];
<private> _splits [=](a___b) [];
{
_foundPaas [=](a___b) <addonFiles> [[_x](Magic_Variables#x) <select> 0, ".paa"] <select> {
[_x](Magic_Variables#x) [=](a___b) <toLower> [_x](Magic_Variables#x);
[_x](Magic_Variables#x) [=](a___b) [_x](Magic_Variables#x) <splitString> "\";
<if> (<count> [_x](Magic_Variables#x) [>](a_greater_b) 5 [&&](a____b) { [_x](Magic_Variables#x) <select> 2 [==](a____b) "data" [&&](a____b) [_x](Magic_Variables#x) <select> 3 [==](a____b) "igui" [&&](a____b) [_x](Magic_Variables#x) <select> 5 <in> ["actions", "holdactions"] }) <then>
{
<true>
}
<else>
{
[_x](Magic_Variables#x) [=](a___b) [_x](Magic_Variables#x) <select> (<count> [_x](Magic_Variables#x) <-> 1);
"action" <in> [_x](Magic_Variables#x) [&&](a____b) { [!](__a)("faction" <in> [_x](Magic_Variables#x)) [&&](a____b) { [!](__a)("interaction" <in> [_x](Magic_Variables#x)) } };
};
};
_result <append> _foundPaas;
} <forEach> <allAddonsInfo>;
<copyToClipboard> <str> _result;

# [CfgGroups](offline_stub "Category:CfgGroups")

**Author:** [Lou Montana](offline_stub "User:Lou Montana")

* [Arma 2: CfgGroups](Arma_2__CfgGroups "Arma 2: CfgGroups")  
  Show text

  <local> _result [=](a___b) "";
  <local> _addLine [=](a___b) {
  _result [=](a___b) _result [+](_) [_this](Magic_Variables#this) [+](_) (<toString> [10]);
  };
  <local> _maxGroupWidth [=](a___b) 5;
  <local> _cfgGroups [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgGroups";
  "{{TOC|horizontal}}" <call> _addLine;
  <for> "_sideindex" <from> 0 <to> (<count> _cfgGroups -1) <do>
  { // side level
  <local> _sideConfig [=](a___b) _cfgGroups <select> _sideindex;
  <if> (<isClass> _sideConfig) <then>
  {
  <if> (_sideindex [>](a_greater_b) 0) <then>
  {
  "" <call> _addLine;
  };
  "" <call> _addLine;
  "== " [+](_) <getText> (_sideConfig [>>](config_greater_greater_name) "name") [+](_) " ==" <call> _addLine;
  "" <call> _addLine;
  "config: " [+](_) <configName> _sideConfig <call> _addLine;
  "" <call> _addLine;
  <for> "_factionindex" <from> 0 <to> <count> _sideConfig -1 <do>
  { // faction level
  <local> _factionConfig [=](a___b) _sideConfig <select> _factionindex;
  <if> (<isClass> _factionConfig) <then>
  {
  "=== " [+](_) <getText> (_factionConfig [>>](config_greater_greater_name) "name") [+](_) " ===" <call> _addLine;
  "" <call> _addLine;
  "config: " [+](_) <configName> _factionConfig <call> _addLine;
  "" <call> _addLine;
  "{| class=""wikitable""" <call> _addLine;
  <for> "_grouptypeindex" <from> 0 <to> <count> _factionConfig -1 <do>
  { // groupType level
  <local> _groupTypeConfig [=](a___b) _factionConfig <select> _grouptypeindex;
  <if> (<isClass> _groupTypeConfig) <then>
  {
  <local> _count [=](a___b) 0;
  <for> "_cnt" <from> 0 <to> <count> _groupTypeConfig -1 <do> { <if> (<isClass> (_groupTypeConfig <select> _cnt)) <then> { _count [=](a___b) _count [+](_) 1; }; };
  <local> _groupLines [=](a___b) <ceil> (_count [/](a___b) _maxGroupWidth);
  "|- style=""vertical-align: top""" <call> _addLine;
  "! style=""vertical-align: middle; white-space: pre""" [+](_) (["", <format> [" rowspan=""%1""", _groupLines]] <select> (_groupLines [>](a_greater_b) 1)) [+](_) " | " [+](_) <getText> (_groupTypeConfig [>>](config_greater_greater_name) "name") <call> _addLine;
  "<div style=""font-weight: normal"">config: " [+](_) <configName> _groupTypeConfig [+](_) "</div>" <call> _addLine;
  <local> _groupRow [=](a___b) 1;
  <for> "_groupindex" <from> 0 <to> <count> _groupTypeConfig -1 <do>
  { // group level
  <local> _groupConfig [=](a___b) _groupTypeConfig <select> _groupindex;
  <if> (<isClass> _groupConfig) <then>
  {
  "| <div style=""white-space: pre"">'''" [+](_) <getText> (_groupConfig [>>](config_greater_greater_name) "name") [+](_) "'''<br>config: " [+](_) <configName> _groupConfig [+](_) "</div>" <call> _addLine;
  "Composition:<div style=""" [+](_) (["", "columns: 2; "] <select> (<count> _groupConfig [>](a_greater_b) 600 /* if needed */)) [+](_) "font-size: small"" class=""mw-collapsible mw-collapsed""><div style=""margin-right: 5em; padding-top: 1em"">" <call> _addLine;
  <for> "_unitindex" <from> 0 <to> <count> _groupConfig -1 <do>
  {
  <local> _unitClass [=](a___b) _groupConfig <select> _unitindex;
  <if> (<isClass> _unitClass) <then>
  {
  ("# " [+](_) <getText> (_unitClass [>>](config_greater_greater_name) "vehicle")) <call> _addLine;
  };
  };
  "</div></div>" <call> _addLine;
  _groupRow [=](a___b) _groupRow [+](_) 1;
  <if> (_groupRow [>](a_greater_b) _maxGroupWidth) <then>
  {
  "|-" <call> _addLine;
  _groupRow [=](a___b) 1;
  };
  };
  };
  "|-" <call> _addLine;
  };
  };
  "|}" <call> _addLine;
  };
  };
  };
  };
  "" <call> _addLine;
  "" <call> _addLine;
  "[[Category: CfgGroups]]" <call> _addLine;
  "" <call> _addLine;
  <copyToClipboard> _result;
  _result;

  [↑ Back to spoiler's top](#bikisp69c1b12e165a9)
* [Arma 2: Operation Arrowhead: CfgGroups](Arma_2__Operation_Arrowhead__CfgGroups "Arma 2: Operation Arrowhead: CfgGroups")  
  Show text

  <local> _result [=](a___b) "";
  <local> _addLine [=](a___b) {
  _result [=](a___b) _result [+](_) [_this](Magic_Variables#this) [+](_) (<toString> [10]);
  };
  <local> _maxGroupWidth [=](a___b) 5;
  <local> _cfgGroups [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgGroups";
  "{{TOC|horizontal|||y}}" <call> _addLine;
  <for> "_sideindex" <from> 0 <to> (<count> _cfgGroups -1) <do>
  { // side level
  <local> _sideConfig [=](a___b) _cfgGroups <select> _sideindex;
  <if> (<isClass> _sideConfig) <then>
  {
  <if> (_sideindex [>](a_greater_b) 0) <then>
  {
  "" <call> _addLine;
  };
  "" <call> _addLine;
  "== " [+](_) <getText> (_sideConfig [>>](config_greater_greater_name) "name") [+](_) " ==" <call> _addLine;
  "" <call> _addLine;
  "config: " [+](_) <configName> _sideConfig <call> _addLine;
  "" <call> _addLine;
  <for> "_factionindex" <from> 0 <to> <count> _sideConfig -1 <do>
  { // faction level
  <local> _factionConfig [=](a___b) _sideConfig <select> _factionindex;
  <if> (<isClass> _factionConfig) <then>
  {
  "=== " [+](_) <getText> (_factionConfig [>>](config_greater_greater_name) "name") [+](_) " ===" <call> _addLine;
  "" <call> _addLine;
  "config: " [+](_) <configName> _factionConfig <call> _addLine;
  "" <call> _addLine;
  "{| class=""wikitable""" <call> _addLine;
  <for> "_grouptypeindex" <from> 0 <to> <count> _factionConfig -1 <do>
  { // groupType level
  <local> _groupTypeConfig [=](a___b) _factionConfig <select> _grouptypeindex;
  <if> (<isClass> _groupTypeConfig) <then>
  {
  <local> _count [=](a___b) 0;
  <for> "_cnt" <from> 0 <to> <count> _groupTypeConfig -1 <do> { <if> (<isClass> (_groupTypeConfig <select> _cnt)) <then> { _count [=](a___b) _count [+](_) 1; }; };
  <local> _groupLines [=](a___b) <ceil> (_count [/](a___b) _maxGroupWidth);
  "|- style=""vertical-align: top""" <call> _addLine;
  "! style=""vertical-align: middle; white-space: pre""" [+](_) (["", <format> [" rowspan=""%1""", _groupLines]] <select> (_groupLines [>](a_greater_b) 1)) [+](_) " | " [+](_) <getText> (_groupTypeConfig [>>](config_greater_greater_name) "name") <call> _addLine;
  "<div style=""font-weight: normal"">config: " [+](_) <configName> _groupTypeConfig [+](_) "</div>" <call> _addLine;
  <local> _groupRow [=](a___b) 1;
  <for> "_groupindex" <from> 0 <to> <count> _groupTypeConfig -1 <do>
  { // group level
  <local> _groupConfig [=](a___b) _groupTypeConfig <select> _groupindex;
  <if> (<isClass> _groupConfig) <then>
  {
  "| <div style=""white-space: pre"">'''" [+](_) <getText> (_groupConfig [>>](config_greater_greater_name) "name") [+](_) "'''<br>config: " [+](_) <configName> _groupConfig [+](_) "</div>" <call> _addLine;
  "Composition:<div style=""" [+](_) (["", "columns: 2; "] <select> (<count> _groupConfig [>](a_greater_b) 600 /* if needed */)) [+](_) "font-size: small"" class=""mw-collapsible mw-collapsed""><div style=""margin-right: 5em; padding-top: 1em"">" <call> _addLine;
  <for> "_unitindex" <from> 0 <to> <count> _groupConfig -1 <do>
  {
  <local> _unitClass [=](a___b) _groupConfig <select> _unitindex;
  <if> (<isClass> _unitClass) <then>
  {
  ("# " [+](_) <getText> (_unitClass [>>](config_greater_greater_name) "vehicle")) <call> _addLine;
  };
  };
  "</div></div>" <call> _addLine;
  _groupRow [=](a___b) _groupRow [+](_) 1;
  <if> (_groupRow [>](a_greater_b) _maxGroupWidth) <then>
  {
  "|-" <call> _addLine;
  _groupRow [=](a___b) 1;
  };
  };
  };
  "|-" <call> _addLine;
  };
  };
  "|}" <call> _addLine;
  };
  };
  };
  };
  "" <call> _addLine;
  "" <call> _addLine;
  "[[Category: CfgGroups]]" <call> _addLine;
  "" <call> _addLine;
  <copyToClipboard> _result;
  _result;

  [↑ Back to spoiler's top](#bikisp69c1b12e1c077)
* [Arma 3: CfgGroups](Arma_3__CfgGroups "Arma 3: CfgGroups")  
  Show text

  <private> _lines [=](a___b) [];
  <private> _maxGroupWidth [=](a___b) 5;
  <private> _groupSides [=](a___b) "true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgGroups");
  // _lines pushBack "" + (_groupSides apply { format ["[%1](#%1)", getText (_x >> "name")] } joinString "") + "";
  _lines <pushBack> "{{TOC|horizontal|||y}}";
  { // side level
  <if> ([_forEachIndex](Magic_Variables#forEachIndex) [>](a_greater_b) 0) <then>
  {
  _lines <pushBack> "";
  };
  _lines <pushBack> "";
  _lines <pushBack> "== " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name") [+](_) " ==";
  _lines <pushBack> "";
  _lines <pushBack> "config: " [+](_) <configName> [_x](Magic_Variables#x);
  _lines <pushBack> "";
  <private> _factions [=](a___b) "true" <configClasses> [_x](Magic_Variables#x);
  { // faction level
  _lines <pushBack> "=== " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name") [+](_) " ===";
  _lines <pushBack> "";
  _lines <pushBack> "config: " [+](_) <configName> [_x](Magic_Variables#x);
  _lines <pushBack> "";
  _lines <pushBack> "{| class=""wikitable""";
  <private> _groupTypes [=](a___b) "true" <configClasses> [_x](Magic_Variables#x);
  { // groupType level
  <private> _groups [=](a___b) "true" <configClasses> [_x](Magic_Variables#x);
  <private> _groupLines [=](a___b) <ceil> (<count> _groups [/](a___b) _maxGroupWidth);
  _lines <pushBack> "|- style=""vertical-align: top""";
  _lines <pushBack> "! style=""vertical-align: middle; white-space: pre""" [+](_) (["", <format> [" rowspan=""%1""", _groupLines]] <select> (_groupLines [>](a_greater_b) 1)) [+](_) " | " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name");
  _lines <pushBack> "<div style=""font-weight: normal"">config: " [+](_) <configName> [_x](Magic_Variables#x) [+](_) "</div>";
  <private> _groupRow [=](a___b) 1;
  { // group level
  _lines <pushBack> "| <div style=""white-space: pre"">'''" [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name") [+](_) "'''<br>config: " [+](_) <configName> [_x](Magic_Variables#x) [+](_) "</div>";
  <private> _units [=](a___b) "true" <configClasses> [_x](Magic_Variables#x);
  _lines <pushBack> "Composition:<div style=""" [+](_) (["", "columns: 2; "] <select> (<count> _units [>](a_greater_b) 600 /* if needed */)) [+](_) "font-size: small"" class=""mw-collapsible mw-collapsed""><div style=""margin-right: 5em; padding-top: 1em"">";
  {
  _lines <pushBack> ("# " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "vehicle"));
  } <forEach> _units;
  _lines <pushBack> "</div></div>";
  _groupRow [=](a___b) _groupRow [+](_) 1;
  <if> (_groupRow [>](a_greater_b) _maxGroupWidth) <then>
  {
  _lines <pushBack> "|-";
  _groupRow [=](a___b) 1;
  }
  } <forEach> _groups;
  _lines <pushBack> "|-";
  } <forEach> _groupTypes;
  _lines <pushBack> "|}";
  } <forEach> _factions;
  } <forEach> _groupSides;
  _lines <pushBack> "";
  _lines <pushBack> "";
  _lines <pushBack> "[[Category: CfgGroups]]";
  _lines <pushBack> "";
  <private> _result [=](a___b) _lines <joinString> <endl>;
  <copyToClipboard> _result;
  _result;

  [↑ Back to spoiler's top](#bikisp69c1b12e20f9b)

# CfgWorlds/Group*

**Author:** [Killzone_Kid](offline_stub "User:Killzone Kid")  
Show text

"if ((configName _x) select [0, 5] == 'group') then
{
diag_log ('%' + configName _x);
for '_i' from 0 to count _x - 1 do {
diag_log ('* ""' + configName (_x select _i) + '"" &amp;rarr; ' + getText ((_x select _i) >> "<name>"));
};
}; false" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgWorlds");

# [inputAction/actions](inputAction_actions "inputAction/actions")

**Author:** [POLPOX](offline_stub "User:POLPOX")  
Show text

_r [=](a___b) [];
{
_r <pushBack> [<getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "name"), []];
_index [=](a___b) [_forEachIndex](Magic_Variables#forEachIndex);
{
<private> _actionName [=](a___b) <actionName> [_x](Magic_Variables#x);
(_r [#](a_hash_b) _index [#](a_hash_b) 1) <pushBack> [[_x](Magic_Variables#x), _actionName];
} <forEach> <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "group");
} <forEach> ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "UserActionGroups"));
_rFinal [=](a___b) [
'{| class="sortable wikitable"'
];
_presets [=](a___b) ("configName _x != 'Empty'" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgDefaultKeysPresets"));
_str [=](a___b) '! Type !! actionName !! Name';
{
_str [=](a___b) _str [+](_) " !! " [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName");
<if> (<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "default") [==](a____b) 1) <then>
{
_str [=](a___b) _str [+](_) "<br/>(Default)";
};
} <forEach> _presets;
_rFinal <pushBack> <format> ['! colspan="3" | Action information !! colspan="%1" | Presets', <count> _presets];
_rFinal <pushBack> "|-";
_rFinal <pushBack> _str;
{
_type [=](a___b) [_x](Magic_Variables#x) [#](a_hash_b) 0;
{
_rFinal <pushBack> "|-";
[_x](Magic_Variables#x) <params> ["_actionName", "_name"/*, "_tooltip"*/];
<if> (_name <isEqualTo> "") <then>
{
_name [=](a___b) "{{n/a}}";
};
_str [=](a___b) <format> ["| %1 || {{hl|%2}} || %3 ", _type, _actionName, _name];
{
_keys [=](a___b) <getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "Mappings" [>>](config_greater_greater_name) _actionName);
<if> (<count> _keys [!=](a____b) 0) <then>
{
_keys [=](a___b) _keys <apply> {
<call> {
<if> (<typeName> [_x](Magic_Variables#x) [==](a____b) "STRING") <exitWith>
{
<keyName> <call> <compile> [_x](Magic_Variables#x);
};
<if> (<typeName> [_x](Magic_Variables#x) [==](a____b) "ARRAY") <exitWith>
{
_r [=](a___b) [];
{
<if> (<typeName> [_x](Magic_Variables#x) [==](a____b) "STRING") <then>
{
_r <pushBack> ((<keyName> <call> <compile> [_x](Magic_Variables#x)) <splitString> """") [#](a_hash_b) 0;
};
_r <pushBack> ((<keyName> [_x](Magic_Variables#x)) <splitString> """") [#](a_hash_b) 0;
} <forEach> [_x](Magic_Variables#x);
_r [=](a___b) (_r <joinString> "+");
_r
};
<keyName> [_x](Magic_Variables#x)
};
};
_str [=](a___b) _str [+](_) <format> ["|| %1 ", (_keys <joinString> ", " <splitString> """") [#](a_hash_b) 0];
} <else> {
_str [=](a___b) _str [+](_) "|| ";
};
} <forEach> _presets;
_rFinal <pushBack> _str;
} <forEach> ([_x](Magic_Variables#x) [#](a_hash_b) 1);
} <forEach> _r;
_rFinal <pushBack> "|}";
<copyToClipboard> (_rFinal <joinString> <endl>);

[↑ Back to spoiler's top](#bikisp69c1b12e26950)

# [Mission Parameters](Mission_Parameters "Mission Parameters")

**Author:** [Lou Montana](offline_stub "User:Lou Montana")  
Show text

<private> _addLine [=](a___b) { _result [=](a___b) _result [+](_) [_this](Magic_Variables#this) [+](_) <endl>; };
<private> _result [=](a___b) "";
<if> (<not> <isNull> <getMissionConfig> "titleParam1") <then>
{
("titleParam1 = """ [+](_) <getText> <getMissionConfig> "titleParam1" [+](_) """; // " [+](_) <getTextRaw> (<getMissionConfig> "titleParam1")) <call> _addLine;
("textsParam1[] = { """ [+](_) (<getArray> (<getMissionConfig> "textsParam1") <joinString> """, """) [+](_) """ };") <call> _addLine;
("valuesParam1[] = { " [+](_) (<getArray> (<getMissionConfig> "valuesParam1") <joinString> ", ") [+](_) " };") <call> _addLine;
("defValueParam1 = " [+](_) <str> <getNumber> <getMissionConfig> "defValueParam1" [+](_) ";") <call> _addLine;
};
<if> (<not> <isNull> <getMissionConfig> "titleParam2") <then>
{
("titleParam2 = """ [+](_) <getText> <getMissionConfig> "titleParam2" [+](_) """; // " [+](_) <getTextRaw> (<getMissionConfig> "titleParam2")) <call> _addLine;
("textsParam2[] = { """ [+](_) (<getArray> (<getMissionConfig> "textsParam2") <joinString> """, """) [+](_) """ };") <call> _addLine;
("valuesParam2[] = { " [+](_) (<getArray> (<getMissionConfig> "valuesParam2") <joinString> ", ") [+](_) " };") <call> _addLine;
("defValueParam2 = " [+](_) <str> <getNumber> <getMissionConfig> "defValueParam2" [+](_) ";") <call> _addLine;
};
<if> (<not> <isNull> <getMissionConfig> "Params") <then>
{
{
("class " [+](_) <configName> [_x](Magic_Variables#x)) <call> _addLine;
"{" <call> _addLine;
(" title = """ [+](_) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "title") [+](_) """; // " [+](_) <getTextRaw> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "title")) <call> _addLine;
(" texts[] = { """ [+](_) (<getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "texts") <joinString> """, """) [+](_) """ };") <call> _addLine;
(" values[] = { " [+](_) (<getArray> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "values") <joinString> ", ") [+](_) " };") <call> _addLine;
(" default = " [+](_) <str> <getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "default") [+](_) ";") <call> _addLine;
"};" <call> _addLine;
} <forEach> ("true" <configClasses> <getMissionConfig> "Params");
};
<copyToClipboard> _result;
<systemChat> "Mission Params copied to clipboard";

[↑ Back to spoiler's top](#bikisp69c1b12e2a532)

# [Modules](Modules "Modules")

**Author:** [R3vo](offline_stub "User:R3vo")  
Show text

<private> _version [=](a___b) <format> ["Last updated: {{GVI|arma3|%1}}", (<productVersion> [#](a_hash_b) 2 [/](a___b) 100) <toFixed> 2];
<private> _counter [=](a___b) 0;
<private> _export [=](a___b) _version [+](_) <endl> [+](_) "{| class=""wikitable""" [+](_) <endl> [+](_) "! Module Name !! Category !! Addon !! Function !! Description" [+](_) <endl> [+](_) "|-" [+](_) <endl>;
<private> _modules [=](a___b) "(configName inheritsFrom _x) == 'Module_F'" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles");
{
<if> ((<getNumber> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "scope") [>](a_greater_b) 1)) <then>
{
<private> _name [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "displayName");
<private> _cat [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "category");
<private> _mod [=](a___b) <configSourceMod> [_x](Magic_Variables#x);
<private> _fnc [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "function");
<if> [!](__a)(_fnc <isEqualTo> "") <then>
{
_fnc [=](a___b) _fnc <select> [7];
_fnc [=](a___b) "[[BIS_fnc" [+](_) _fnc [+](_) "]]";
};
<private> _desc [=](a___b) <getText> ([_x](Magic_Variables#x) [>>](config_greater_greater_name) "ModuleDescription" [>>](config_greater_greater_name) "Description");
<if> (_desc <isEqualTo> "") <then> { _desc [=](a___b) "" };
<if> (_mod [==](a____b) "") <then> { _mod [=](a___b) "A3" };
<private> _modName [=](a___b) <modParams> [_mod, ["name"]];
_modName [=](a___b) _modName <select> 0;
_cat [=](a___b) <getText> (<configFile> [>>](config_greater_greater_name) "CfgFactionClasses" [>>](config_greater_greater_name) _cat [>>](config_greater_greater_name) "displayName");
<if> (_cat <isEqualTo> "") <then> { _cat [=](a___b) "Others" };
_export [=](a___b) _export [+](_) "| " [+](_) _name [+](_) <endl> [+](_) "| " [+](_) _cat [+](_) <endl> [+](_) "| " [+](_) _modName [+](_) <endl> [+](_) "| " [+](_) _fnc [+](_) <endl> [+](_) "| " [+](_) _desc [+](_) <endl> [+](_) "|-" [+](_) <endl>;
};
_counter [=](a___b) _counter [+](_) 1;
} <forEach> _modules;
_export [=](a___b) _export [+](_) "|}" [+](_) <endl> [+](_) <format> ["Total number of modules: %1", _counter];
<copyToClipboard> _export;

[↑ Back to spoiler's top](#bikisp69c1b12e2d808)

# [nearestTerrainObjects](nearestTerrainObjects "nearestTerrainObjects")

**Author:** [R3vo](offline_stub "User:R3vo")

Show text

[] <spawn>
{
<private> _types [=](a___b) ["TREE", "SMALL TREE", "BUSH", "BUILDING", "HOUSE", "FOREST BORDER", "FOREST TRIANGLE", "FOREST SQUARE", "CHURCH", "CHAPEL",
"CROSS", "BUNKER", "FORTRESS", "FOUNTAIN", "VIEW-TOWER", "LIGHTHOUSE", "QUAY", "FUELSTATION", "HOSPITAL", "FENCE", "WALL", "HIDE", "BUSSTOP",
"ROAD", "FOREST", "TRANSMITTER", "STACK", "RUIN", "TOURISM", "WATERTOWER", "TRACK", "MAIN ROAD", "ROCK", "ROCKS", "POWER LINES", "RAILWAY",
"POWERSOLAR", "POWERWAVE", "POWERWIND", "SHIPWRECK", "TRAIL"];
_types <sort> <true>;
<private> _counts [=](a___b) [];
<private> _countTypes [=](a___b) <count> _types;
["R3vo_GetNearestTerrainObjects", ""] <call> <BIS_fnc_startLoadingScreen>;
{
<private> _terrainObjects [=](a___b) <nearestTerrainObjects> [
[<worldSize> [/](a___b) 2, <worldSize> [/](a___b) 2],
[[_x](Magic_Variables#x)],
<worldSize> [/](a___b) 2 [*](a___b) <sqrt> 2,
<false>
];
<if> (<count> _terrainObjects [>](a_greater_b) 0) <then>
{
_counts <pushBack> [[_x](Magic_Variables#x), <count> _terrainObjects <toFixed> 0];
};
(([_forEachIndex](Magic_Variables#forEachIndex) [+](_) 1) [/](a___b) _countTypes) <call> <BIS_fnc_progressLoadingScreen>;
} <forEach> _types;
"R3vo_GetNearestTerrainObjects" <call> <BIS_fnc_endLoadingScreen>;
<private> _export [=](a___b) "<big>[[" [+](_) <getText> (<configFile> [>>](config_greater_greater_name) "CfgWorlds" [>>](config_greater_greater_name) <worldName> [>>](config_greater_greater_name) "description") [+](_) "]]</big>" [+](_) <endl> [+](_) "{{Columns|5|";
{
_export [=](a___b) _export [+](_) <endl> [+](_) "* " [+](_) ([_x](Magic_Variables#x) [#](a_hash_b) 0) [+](_) ": " [+](_) ([_x](Magic_Variables#x) [#](a_hash_b) 1);
} <forEach> _counts;
_export [=](a___b) _export [+](_) <endl> [+](_) "}}";
<copyToClipboard> _export;
};

[↑ Back to spoiler's top](#bikisp69c1b12e30936)

# [Side Relations](Side_Relations "Side Relations")

**Author: [Lou Montana](offline_stub "User:Lou Montana")**

Show text

<private> _func [=](a___b) <BIS_fnc_sideIsFriendly>; // change here with BIS_fnc_sideIsEnemy for the other table
<private> _sidesAsString [=](a___b) ["east", "west", "resistance", "civilian", "sideAmbientLife", "sideUnknown", "sideEnemy", "sideFriendly", "sideEmpty", "sideLogic"];
<private> _sideResults [=](a___b) [];
{
<private> _sideAsString [=](a___b) [_x](Magic_Variables#x);
<private> _side [=](a___b) <call> <compile> _sideAsString;
_sideResults <pushBack> ([_sideAsString] [+](_) (_sidesAsString <apply> { [_side, <call> <compile> [_x](Magic_Variables#x)] <call> _func }));
} <forEach> _sidesAsString;
<private> _result [=](a___b) "{| class=""wikitable align-center""\n|-\n";
{
_result [=](a___b) _result [+](_) "! [[" [+](_) [_x](Magic_Variables#x) [+](_)"]]\n";
} <forEach> _sidesAsString;
{
<private> _results [=](a___b) [_x](Magic_Variables#x);
{
<if> ([_x](Magic_Variables#x) <isEqualType> <true>) <then>
{
<if> ([_x](Magic_Variables#x)) <then>
{
_result [=](a___b) _result [+](_) "| {{Icon|checked}}\n";
}
<else>
{
_result [=](a___b) _result [+](_) "| {{Icon|unchecked}}\n";
}
}
<else>
{
_result [=](a___b) _result [+](_) ("| [[" [+](_) [_x](Magic_Variables#x) [+](_) "]]\n");
}
} <forEach> _results;
_result [=](a___b) _result [+](_) "|-\n";
} <forEach> _sideResults;
_result [=](a___b) _result [+](_) "|}";
_result;

[↑ Back to spoiler's top](#bikisp69c1b12e32dd6)

Retrieved from "<https://community.bistudio.com/wiki?title=Biki_Export_Scripts&oldid=376823>"

[Category](offline_stub "Special:Categories"):

* [Maintenance](offline_stub "Category:Maintenance")