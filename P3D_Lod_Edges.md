From Bohemia Interactive Community

Categories: [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")[ArmA: Armed Assault: File Formats](offline_stub "Category:ArmA: Armed Assault: File Formats")

[![bi symbol white.png](/wikidata/images/thumb/3/3c/bi_symbol_white.png/28px-bi_symbol_white.png)](Bohemia_Interactive "Bohemia Interactive")

**Disclaimer: This page describes internal undocumented structures of [Bohemia Interactive](Bohemia_Interactive "Bohemia Interactive") software.**  

This page contains unofficial information.

Some usage of this information may constitute a violation of the rights of Bohemia Interactive and is in no way endorsed or recommended by Bohemia Interactive.  
Bohemia Interactive is not willing to tolerate use of such tools if it contravenes any general licenses granted to end users of this community wiki or BI products.

# LodEdges

```
struct
{
   LodEdge   LodEdge1;  //MlodIndex  
   LodEdge   LodEdge2;  //VertexIndex same Count as any of the VertexTable.Counts (odol7)
}
```

## LodEdge

```
CompressedArray
{
 ulong   nEdges; //always zero for type 53&54 dayz o3ds
 ushort  Edges[nEdges];
};
```

Every vertex in the vertaxtable is owned only by 1 face.

These tables are used to join vertices. Each face has got 3 (or 4) vertices that are unique for each face

For each VertexIndex there is a lookup into the MlodIndex

```
MLODvertexindex = MlodIndex[VertexIndex[Count]];
```

Note that compression has not been seen in arma. (not large enough)

Related:

[Model File Formats](BIS_File_Formats#3D_Model_File_Formats "BIS File Formats")

Retrieved from "<https://community.bistudio.com/wiki?title=P3D_Lod_Edges&oldid=373414>"

[Categories](offline_stub "Special:Categories"):

* [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")
* [ArmA: Armed Assault: File Formats](offline_stub "Category:ArmA: Armed Assault: File Formats")