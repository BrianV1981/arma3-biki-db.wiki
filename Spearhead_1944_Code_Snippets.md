From Bohemia Interactive Community

Category: [Spearhead 1944](offline_stub "Category:Spearhead 1944")

## Determine positions of craters on terrain

The craters that are part of the terrain, are not objects.

[![Normandy-Crater.jpg](/wikidata/images/thumb/0/09/Normandy-Crater.jpg/300px-Normandy-Crater.jpg)](offline_stub)

They usually have crater decals in them but the once present on the terrain do not link to the config versions which makes detecting them is harder.

In order to detect craters within 10 meters around the player, use the following code:

(<nearestObjects> [<player>, [], 10]) <select>
{
((<getModelInfo> [_x](Magic_Variables#x)) [#](a_hash_b) 0) <in> ["spe_crater_decal_large.p3d","spe_crater_decal_small.p3d"]
};

## Enable revive system on AI joining the player group

Certain scripts/missions/mods allow the player to recruit AI to his group or add reinforcements to the player group.

⚠

The enhanced revive module needs to be put into the mission (or the scripted setup used).

// initPlayerLocal.sqf/init.sqf with if (hasInterface) then { ... };
(<group> <player>) <addEventHandler> ["UnitJoined",
{
<params> ["_group", "_newUnit"];
[_newUnit] <call> SPE_MissionUtilityFunctions_fnc_ReviveToksaInit;
[_newUnit] <call> SPE_MissionUtilityFunctions_fnc_ReviveToksaActionsInit;
}];

## Highlight Rivers in [Eden Editor](offline_stub "Category:Eden Editor")

<if> <is3DEN> <then>
{
<collect3DENHistory>
{
<private> _layerID [=](a___b) -1 <add3DENLayer> "River Objects";
<private> _riverObjects [=](a___b) <nearestTerrainObjects> [[0.5 [*](a___b) <worldSize>, 0.5 [*](a___b) <worldSize>, 0], ["RIVER"], <sqrt> 2 [/](a___b) 2 [*](a___b) <worldSize>];
_riverObjects <apply>
{
(<create3DENEntity> ["Comment", "", <getPosATL> [_x](Magic_Variables#x)]) <set3DENLayer> _layerID;
};
};
};

## Highlight Bridges in [Eden Editor](offline_stub "Category:Eden Editor")

<if> <is3DEN> <then>
{
<collect3DENHistory>
{
<private> _layerID [=](a___b) -1 <add3DENLayer> "Bridge Objects";
<private> _bridges [=](a___b) <nearestTerrainObjects> [[0.5 [*](a___b) <worldSize>, 0.5 [*](a___b) <worldSize>, 0], ["ROAD", "MAIN ROAD", "TRACK"], <sqrt> 2 [/](a___b) 2 [*](a___b) <worldSize>];
_bridges <apply>
{
<if> ("bridge" <in> <toLower> (<str> [_x](Magic_Variables#x))) <then>
{
<private> _entity [=](a___b) <create3DENEntity> ["Comment", "", <getPosATL> [_x](Magic_Variables#x)];
_entity <set3DENAttribute> ["Description", <str> [_x](Magic_Variables#x)];
_entity <set3DENLayer> _layerID;
};
};
};
};

## Highlight Strongpoints in [Eden Editor](offline_stub "Category:Eden Editor")

<if> <is3DEN> <then>
{
<collect3DENHistory>
{
<private> _layerID [=](a___b) -1 <add3DENLayer> "Strongpoints";
<private> _strongpoints [=](a___b) <nearestLocations> [[0.5 [*](a___b) <worldSize>, 0.5 [*](a___b) <worldSize>, 0], ["StrongpointArea"], <sqrt> 2 [/](a___b) 2 [*](a___b) <worldSize>];
_strongpoints <apply>
{
<private> _pos [=](a___b) <locationPosition> [_x](Magic_Variables#x);
_pos <set> [2, 0];
<private> _entity [=](a___b) <create3DENEntity> ["Comment", "", _pos];
_entity <set3DENLayer> _layerID;
};
};
};

Retrieved from "<https://community.bistudio.com/wiki?title=Spearhead_1944_Code_Snippets&oldid=363629>"

[Category](offline_stub "Special:Categories"):

* [Spearhead 1944](offline_stub "Category:Spearhead 1944")