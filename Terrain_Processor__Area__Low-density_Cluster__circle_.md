From Bohemia Interactive Community

Category: [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")

### Task details

**Task name** : Area: Low-density Cluster (circle)

**Dll plugin name** : BITasksPlugin.dll

**Geometry type** : Polygon, PolygonM, PolygonZ

**Heightmap** : No

### Description

Algorithm used for populating low-density areas. Objects are organized in circle clusters.

### Task parameters

* **RANDOM SEED** - number used to initialize pseudorandom number generator.
* **CDENSHA** - The density of the filling in number of clusters for hectare.

### Object prototype parameters

* **OBJECT** - Object's prototype name
* **MINHEIGHT** - Minimal size in %
* **MAXHEIGHT** - Maximal size in %
* **MINDIST** - Minimal distance in meters
* **GROUPID** - Cluster group id
* **MINCOUNT** - Minimal count of objects in one cluster
* **MAXCOUNT** - Maximal count of objects in one cluster

### Usage

Use this algorithm for placing small object clusters in open areas. Suitable for "peeppering" the landscape with occasional small group of bushes with occassional tree in it, or clusters of small stones with bigger ones closer to the cluster centers.

### Algorithm

For each shape (areal) do :

1. clusters_count = HECTARES * CDENSHA
2. For clusters_count :
   1. Get random prototypes group.
   2. Find position inside shape = cluster_center.
   3. For each object prototype do :
      1. prototypes_count = random MINCOUNT - MAXCOUNT
      2. For prototypes_count :
         1. Get random direction_vector with random length (0 - MAXCRADIUS) from cluster_center.
         2. If position = cluster_center + direction_vector id inside shape and condition MINDIST[n] is ok, then 3. else 1.
         3. Create new instance for object prototype in position.

### Sample

[![TerrainProcessor CircleClusterSettings.png](/wikidata/images/2/2d/TerrainProcessor_CircleClusterSettings.png)](offline_stub)

[![TerrainProcessor CircleCluster.png](/wikidata/images/5/59/TerrainProcessor_CircleCluster.png)](offline_stub)

Retrieved from "<https://community.bistudio.com/wiki?title=Terrain_Processor:_Area:_Low-density_Cluster_(circle)&oldid=349809>"

[Category](offline_stub "Special:Categories"):

* [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")