From Bohemia Interactive Community

Category: [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")

### Task details

**Task name** : Heightmap: Create from Geodetic .asc

**Dll plugin name** : BITasksPlugin.dll

**Geometry type** : None

**Heightmap** : Yes

### Description

Algorithm creates UTM ASCII heightmap from geodetic .ASC digital elevation models.

[![TerrainProcessor Heightmaps.png](/wikidata/images/9/98/TerrainProcessor_Heightmaps.png)](offline_stub)

* **Orange**  - regular **geodetic** heightmap
* **Blue** - new terrain **UTM** heightmap

### Task parameters

* **Easting** - UTM easting coordinate
* **Northing** - UTM northing coordinate
* **Zone** - UTM zone
* **Hemisphere** - UTM hemisphere (Northern, Southern)
* **Rows & columns count** - Rows and columns count
* **Cell size** - Cell size in meters.

### Usage

Conversion tool, creating UTM heightmap from Geodetic heightmap.

### Algorithm

1. Load geodetic ASCII DEM.
2. Prepare heightmap with size and position in UTM.
3. For each cell in heightmap:
   1. Get its UTM coordinate
   2. Convert UTM coordinate to geodetic coordinate.
   3. Get height from geodetic ASCII heightmap with bi-cubic spline function.

Retrieved from "<https://community.bistudio.com/wiki?title=Terrain_Processor:_Heightmap:_ASCII_DEM_Convert&oldid=349997>"

[Category](offline_stub "Special:Categories"):

* [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")