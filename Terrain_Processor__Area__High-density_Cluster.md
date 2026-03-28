From Bohemia Interactive Community

Category: [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")

### Task details

**Task name** : Area: Hight-density Cluster

**Dll plugin name** : BITasksPlugin.dll

**Geometry type** : Polygon, PolygonM, PolygonZ

**Heightmap** : No

### Description

Random placement of multiple objects inside the polygons specified in the given shapefile.
First step is to create lifegrid.
Lifegrid is 2D table where every cell has information about its Object prototype.
Algorithm puts some first seeds. Counts and types of seeds depends on input parameters. Ideal for high density areas like forest.
See [Example](#Example) below.

### Task parameters

* **Random seed** - number used to initialise pseudorandom number generator.
* **Hectare density** - density of the filling, in number of objects for hectare. For example 100 objects per hectare means an average distance of 10 metres between each object.
* **Fraction** - initial seeds count for smallest probability object prototype on hectare.
* **Blend distance** - distance to get object prototype.

### Object prototype parameters

* **OBJECT** - Object's prototype name
* **PROB** - Object's probability
* **MINHEIGHT** - Minimal size in %
* **MAXHEIGHT** - Maximal size in %
* **MINDIST** - Minimal distance in metres

### Usage

Use for areas with high objects density, where particular object types tend to aggregate in groups, e.g. in mixed forests.

### Algorithm

For each shape (areal) do:

1. Create and populate "lifegrid"
   1. Find shape bounding.
   2. Create empty "lifegrid" for this area.
   3. Generate base seeds (for each object prototype)
      1. seeds_count = HECTARES * CDENSHA
      2. Randomly generate seeds_count in shape and set this grid item prototype.
2. instances_count = HECTARES * DENSHA
3. For instances_count try to find position:
   1. Random position in bounding box.
   2. If position is not inside shape, restart
   3. If minimal distance to other objects is not ok, restart
   4. Find object prototype - random grid item in radius 50 metres. This grid item has information about object prototype.

If this loop has no new output for the last 100 attempts, area is considered full and iteration of this shape will end.

### Example

Example with **85%** spruce, **10%** pine, **5%** larch

|  |  |  |  |
| --- | --- | --- | --- |
| Preview [TerrainProcessor HightFragLegend.png](offline_stub) | [TerrainProcessor HightFrag1.png](offline_stub) | [TerrainProcessor HightFrag2.png](offline_stub) | [TerrainProcessor HightFrag3.png](offline_stub) |
| Fragmentation | 1 | 2 | 5 |
| Spruce seeds count | 17 | 34 | 85 |
| Pine seeds count | 2 | 4 | 10 |
| Larch seeds count | 1 | 2 | 5 |

Retrieved from "<https://community.bistudio.com/wiki?title=Terrain_Processor:_Area:_High-density_Cluster&oldid=377917>"

[Category](offline_stub "Special:Categories"):

* [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")