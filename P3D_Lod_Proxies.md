From Bohemia Interactive Community

Categories: [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")[ArmA: Armed Assault: File Formats](offline_stub "Category:ArmA: Armed Assault: File Formats")

[![bi symbol white.png](/wikidata/images/thumb/3/3c/bi_symbol_white.png/28px-bi_symbol_white.png)](Bohemia_Interactive "Bohemia Interactive")

**Disclaimer: This page describes internal undocumented structures of [Bohemia Interactive](Bohemia_Interactive "Bohemia Interactive") software.**  

This page contains unofficial information.

Some usage of this information may constitute a violation of the rights of Bohemia Interactive and is in no way endorsed or recommended by Bohemia Interactive.  
Bohemia Interactive is not willing to tolerate use of such tools if it contravenes any general licenses granted to end users of this community wiki or BI products.

# LodProxy

```
 struct
 {
   Asciiz          P3dProxyName;        //"\ca\a10\agm65" (.p3d is implied) <<note the leading filename backslash
   TransformMatrix Transform;           //see Generic FileFormat Data Types
   ulong           ProxySequenceId;     //
   ulong           NamedSelectionIndex; //see P3D Named Selections
   //////// ARMA ONLY (ODOLV4x) ///////
   long            BoneIndex;
   ulong           SectionIndex;        //see P3D_Lod_Sections
 }
```

Related Pages

[P3D File Format - ODOLV7](P3D_File_Format_-_ODOLV7 "P3D File Format - ODOLV7")

Retrieved from "<https://community.bistudio.com/wiki?title=P3D_Lod_Proxies&oldid=373400>"

[Categories](offline_stub "Special:Categories"):

* [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")
* [ArmA: Armed Assault: File Formats](offline_stub "Category:ArmA: Armed Assault: File Formats")