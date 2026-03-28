From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

### Description

Description:
:   Returns the list of object or model [LODs](LOD "LOD").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   allLODs objectOrModel

Parameters:
:   objectOrModel: [Object](Object "Object") or [String](String "String")

    * [Object](Object "Object") - object
    * [String](String "String") - model path (see [getModelInfo](getModelInfo "getModelInfo"))

Return Value:
:   [Array](Array "Array") with [LODindex, LODname, LODresolution, countNamedSelections]

    * LODindex: [Number](Number "Number") - direct index of the LOD for fast access
    * LODname: [String](String "String") - LOD description name for LOD identification
    * LODresolution: [Number](Number "Number") - the actual [LOD resolution](LOD_resolutions "LOD resolutions"), could be used to select LOD in [selectionNames](selectionNames "selectionNames") and [selectionPosition](selectionPosition "selectionPosition")
    * countNamedSelections: [Number](Number "Number") - number of named selections in this LOD, could be returned with [selectionNames](selectionNames "selectionNames") command

### Examples

Example 1:
:   allLODs <player>;
    /*
    [
    [0,"1",1,91],
    [1,"2",2,91],
    [2,"3",3,84],
    [3,"4",4,43],
    [4,"5",5,34],
    [5,"VIEW_PILOT",1100,89],
    [6,"shadow(0)",10000,80],
    [7,"shadow(10)",10010,33],
    [8,"geometry",1e+013,42],
    [9,"memory",1e+015,55],
    [10,"landContact",2e+015,0],
    [11,"hitpoints",5e+015,33],
    [12,"geometryView",6e+015,19],
    [13,"geometryFire",7e+015,57],
    [14,"shadow(1000)",11000,80],
    [15,"shadow(1010)",11010,33]
    ]
    */

Example 2:
:   allLODs <getText> (<configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) "arifle_MX_F" [>>](config_greater_greater_name) "model");
    /*
    [
    [0,"1",1,17],
    [1,"2",2,17],
    [2,"3",3,16],
    [3,"4",4,14],
    [4,"5",5,12],
    [5,"6",6,9],
    [6,"VIEW_PILOT",1100,16],
    [7,"shadow(0)",10000,2],
    [8,"shadow(10)",10010,0],
    [9,"geometry",1e+013,0],
    [10,"geometrySimple",2e+013,0],
    [11,"memory",1e+015,13],
    [12,"geometryView",6e+015,2],
    [13,"shadow(1000)",11000,2],
    [14,"shadow(1010)",11010,0]
    ]
    */

### Additional Information

See also:
:   [createSimpleObject](createSimpleObject "createSimpleObject") [hideSelection](hideSelection "hideSelection") [selectionNames](selectionNames "selectionNames") [selectionPosition](selectionPosition "selectionPosition") [namedProperties](namedProperties "namedProperties") [animationNames](animationNames "animationNames") [LOD resolutions](LOD_resolutions "LOD resolutions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allLODs&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allLODs&oldid=377653>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")