From Bohemia Interactive Community

Category: [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")

### Task details

**Task name** : Mask: Area

**Dll plugin name** : BITasksPlugin.dll

**Geometry type** : Polygon, PolygonM, PolygonZ

**Heightmap** : No

### Description

Algorithm removes all objects in features database which are inside / outside given shapefile polygons.

### Task parameters

* **Remove objects** - where remove objects (Inside, Outside).

### Usage

This task removes objects inside/outside given areas. You can use it for removing trees in roads buffer, where there are water bodies or in areas you would want to edit manually.

### Algorithm

1. Algorithm finds all objects inside / outside polygons and removes them from feature database.

Retrieved from "<https://community.bistudio.com/wiki?title=Terrain_Processor:_Line:_Mask:_Area&oldid=201445>"

[Category](offline_stub "Special:Categories"):

* [Terrain Processor Manual](offline_stub "Category:Terrain Processor Manual")