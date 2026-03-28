From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns what surface type is at the given position. For surface texture see [surfaceTexture](surfaceTexture "surfaceTexture") command.  
      

    ⓘ

    The command returns surface type of the ground, even underneath objects such as buildings and roads

    Show surface types (Armed Assault)

    * #GRASSSOUTH
    * #GRASSGENERAL
    * #SANDGENERAL

    Show surface types (Arma 2)

    * #UTGRASS - for natural surfaces
    * #UTCONCRETE - for urban surfaces

    Show surface types (Arma 3)

    * BuildingRubble
    * BuildingRubble_exp
    * cardboard
    * cardboard_exp
    * carpet
    * carpet_exp
    * carpet_inside
    * carpet_in_exp
    * concrete
    * concrete_exp
    * concrete_hall
    * concrete_hall_exp
    * concrete_inside
    * concrete_in_exp
    * concrete_out
    * Default
    * dirtrunway
    * floor
    * floor_exp
    * floor_inside
    * floor_in_exp
    * GdtAsphalt
    * GdtBeach
    * GdtCliff
    * GdtConcrete
    * GdtDead
    * GdtDesert
    * GdtDirt
    * GdtField
    * GdtForest
    * GdtForestMalden
    * GdtForestPine
    * GdtGrassDry
    * GdtGrassGreen
    * GdtGrassLong
    * GdtGrassShort
    * GdtGrassTall
    * GdtGrassWild
    * GdtKLCobblestone
    * GdtKLDirt
    * GdtKlField
    * GdtKLForestCon
    * GdtKLForestDec
    * GdtKLGrass1
    * GdtKLGrass2
    * GdtKlSoil
    * GdtKlStubble
    * GdtKlTarmac
    * GdtKlWeatheredTarmac
    * GdtMarsh
    * GdtMud
    * GdtRedDirt
    * GdtRock
    * GdtRubble
    * GdtSeabed
    * GdtSeabedExp
    * GdtSoil
    * GdtStony
    * GdtStonyThistle
    * GdtStratisBeach
    * GdtStratisConcrete
    * GdtStratisDirt
    * GdtStratisDryGrass
    * GdtStratisForestPine
    * GdtStratisGreenGrass
    * GdtStratisRocky
    * GdtStratisSeabed
    * GdtStratisSeabedCluttered
    * GdtStratisThistles
    * GdtThorn
    * GdtVolcano
    * GdtVolcanoBeach
    * GdtVRsurface01
    * GdtWeed
    * GdtWildField
    * grid
    * grid_exp
    * lino
    * lino_exp
    * lino_in_exp
    * mat_in_exp
    * metalPlate
    * metalPlatePressed_exp
    * metalPlate_exp
    * metalPlate_in_exp
    * mud
    * mud_exp
    * parquet
    * planks
    * planks_exp
    * planks_inside
    * planks_in_exp
    * road
    * road_exp
    * roof_tiles_exp
    * rubble
    * rubble_exp
    * sand
    * sand_exp
    * softwood_in_exp
    * steel
    * steel_exp
    * stones
    * stones_exp
    * straw_exp
    * SurfIntConcrete
    * SurfIntMetal
    * SurfIntTiles
    * SurfIntWood
    * surfint_concrete
    * surfint_metal
    * surfint_tiles
    * surfint_wood
    * SurfMetal
    * SurfRoadConcrete
    * SurfRoadConcrete_exp
    * SurfRoadDirt
    * SurfRoadDirt_Enoch
    * SurfRoadDirt_exp
    * SurfRoadTarmac
    * SurfRoadTarmac1_Enoch
    * SurfRoadTarmac2_Enoch
    * SurfRoadTarmac3_Enoch
    * SurfRoadTarmac_exp
    * SurfRoofTiles
    * SurfRoofTin
    * SurfTrailDirt_Enoch
    * SurfTrailDirt_exp
    * SurfWater
    * SurfWood
    * surf_metal
    * surf_roadconcrete
    * surf_roaddirt
    * surf_roadtarmac
    * surf_rooftiles
    * surf_rooftin
    * surf_wood
    * TEST_SurfNormal
    * tiling
    * trash
    * trash_exp
    * Water
    * wavyMetal
    * wavyMetal_exp
    * woodenFloor

    [↑ Back to spoiler's top](#bikisp69c292a806476)

Groups:
:   [Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   surfaceType [x, y, z or useLayerMask]

Parameters:
:   x: [Number](Number "Number") - world x coordinate of the position
:   y: [Number](Number "Number") - world y coordinate of the position

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
:   z or useLayerMask: [Number](Number "Number") or [Boolean](Boolean "Boolean") - (Optional) When a number is provided (Z in 3D positions), it is ignored. When a boolean is provided, it defines whether the layer mask should be used. Using the layer mask is more accurate but slightly slower.

    [![](/wikidata/images/thumb/8/8a/Capture.png/256px-Capture.png)](offline_stub)

    The patches of "dirt" are defined using a layer mask. The "concrete" is the primary surface texture.

Return Value:
:   [String](String "String") - Surface type

### Examples

Example 1:
:   <private> _surface [=](a___b) surfaceType [4500, 4500];

Example 2:
:   <hint> surfaceType <getPosWorld> <player>;

Example 3:
:   <private> _pos [=](a___b) <getPosWorld> <player>;
    _pos <set> [2, <true>]; // use layer mask
    surfaceType _pos;

### Additional Information

See also:
:   [surfaceTexture](surfaceTexture "surfaceTexture") [surfaceIsWater](surfaceIsWater "surfaceIsWater") [surfaceNormal](surfaceNormal "surfaceNormal") [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=surfaceType&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=surfaceType&oldid=376354>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")