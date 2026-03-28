Category: [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")

### Task details

**Task name** : Heightmap: Road Integration

**Dll plugin name** : BITasksPlugin.dll

**Geometry type** : Polyline, PolylineM, PolylineZ

**Heightmap** : Yes

### Description

Algorithm that modifies the heightmap data under the roads. It makes smooth and flat roads.

[![TerrainProcessor road1.png](_wikidata_images_thumb_3_3d_TerrainProcessor_road1.png_500px-TerrainProcessor_road1.png)](offline_stub)

[![TerrainProcessor road2.png](_wikidata_images_thumb_7_75_TerrainProcessor_road2.png_500px-TerrainProcessor_road2.png)](offline_stub)

### Task parameters

* **Road width** - Road width in meters.
* **Terrain affected range** - Distance from road center line to smooth terrain in meters.
* **Road maximal slope** - Maximal road slope in degrees.
* **Side maximal slope** - Maximal road side slope in degrees.

### Usage

Use wherever the terrain needs to be flattened under the roads. Extremely useful for adding roads to DEMs from public sources.

Retrieved from "<https://community.bistudio.com/wiki?title=Terrain_Processor:_Heightmap:_Road_Integration&oldid=349761>"

[Category](offline_stub "Special:Categories"):

* [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")