From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Returns information about all loaded modifications.

    ⓘ

    The first 7 values are equal to what is printed in [RPT](Crash_Files "Crash Files") on game startup in the ======== mods ======= category.

Groups:
:   [Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

### Syntax

Syntax:
:   getLoadedModsInfo

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") in format [modName, modDir, isDefault, isOfficial, origin, hash, hashShort, itemID]:

    * modName: [String](String "String") - user-friendly mod name
    * modDir: [String](String "String") - mod directory name
    * isDefault: [Boolean](Boolean "Boolean") - [true](true "true") for base DLC, [false](false "false") for optional
    * isOfficial: [Boolean](Boolean "Boolean") - [true](true "true") for official content, [false](false "false") for user-generated content
    * origin: [String](String "String") - either "GAME DIR" or "NOT FOUND" (for the base game or on error)
    * hash: [String](String "String")
    * hashShort: [String](String "String")
    * itemID: [String](String "String") - either DLC appId or Steam Workshop itemID, "0" for the base game

### Examples

Example 1:
:   <private> _loadedMods [=](a___b) getLoadedModsInfo;
    /*
    [
    ["Community Base Addons v3.18.1","@cba_a3",false,false,"GAME DIR","b256a972cc3a9bde93988e243ad5db85887dece0","7de4bd5c","450814997"],
    ["Arma 3 Art of War","aow",true,true,"GAME DIR","c6afb04056f1cea283c60e13b6d5ac8049140341","2ed2ccad","1325500"],
    ["Arma 3 Contact (Platform)","enoch",true,true,"GAME DIR","72172fe806a8cd128d5dd5f224dbf754b69af881","32ed0446","1021790"],
    ["Arma 3 Tanks","tank",true,true,"GAME DIR","35ef3b19b5ebd31d7da21565717f6d5c768edd59","9c4a0882","798390"],
    ["Arma 3 Tac-Ops","tacops",true,true,"GAME DIR","e03d923a8391d527d34c3a2d311e6f2554df18c8","e6729774","744950"],
    ["Arma 3 Laws of War","orange",true,true,"GAME DIR","71940c7021e27b4ae72cd6a527ff56784725850a","d27bf111","571710"],
    ["Arma 3 Malden","argo",true,true,"GAME DIR","230aad2992427ef22b803e177bdedda7b3f1727d","2e502f53","639600"],
    ["Arma 3 Jets","jets",true,true,"GAME DIR","d58526aaa24a73aa53d11b82f00cf49dc3ef3216","d39b144d","601670"],
    ["Arma 3 Apex","expansion",true,true,"GAME DIR","dded307173ad9bb62fe09a5084bb7d70c81639d3","57f2ccad","395180"],
    ["Arma 3 Marksmen","mark",true,true,"GAME DIR","eb956eb99f1a33cef4f825f8d52bc9ca9ef3d4cd","d605b72","332350"],
    ["Arma 3 Helicopters","heli",true,true,"GAME DIR","0e14ac1e91df7c56725b1dc9a939c50c5d93fd4c","a6e7077f","304380"],
    ["Arma 3 Karts","kart",true,true,"GAME DIR","f9bac1340520fc3a25c3c4c7b6c48efdba32d535","9b1d75e8","288520"],
    ["Arma 3 Zeus","curator",true,true,"GAME DIR","5cfb449d86e7b7e8529909ec1c0656d70e2cfda0","4ccdcca0","275700"],
    ["Arma 3","A3",true,true,"GAME DIR","","","0"]]
    ]
    */

Example 2:
:   <private> _modInfo [=](a___b) getLoadedModsInfo <select> 0;
    _modInfo <params> ["_modname", "_modDir", "_isDefault", "_isOfficial", "_origin", "_hash", "_hashShort", "_itemID"];

### Additional Information

See also:
:   [allAddonsInfo](allAddonsInfo "allAddonsInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getLoadedModsInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getLoadedModsInfo&oldid=373357>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")