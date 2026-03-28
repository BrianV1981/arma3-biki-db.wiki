From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.75") [1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets the desired  [terrain resolution](getTerrainGrid "getTerrainGrid") in meters.

Groups:
:   [System](offline_stub "Category:Command Group: System")[Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   setTerrainGrid grid

Parameters:
:   grid: [Number](Number "Number") - for default landscapes the supported resolutions are:

    * **50** - smoothest, less lag
    * **25** - default in multiplayer
    * **12.5** - default in single player
    * **6.25**
    * **3.125** - bumpiest, higher lag

    ⓘ

    If unsupported resolution is selected, the nearest supported resolution is used instead. Higher number means less vertices are used for terrain rendering, making distant hills less smooth. Value 12.5 corresponds to selecting Terrain Detail Normal in Video options, 50 to Very Low, 3.125 to Very High. In older games like [Armed Assault](offline_stub "Category:ArmA: Armed Assault") terrain resolution is fixed, determined by the world created.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   setTerrainGrid 12.5;

### Additional Information

See also:
:   [getTerrainGrid](getTerrainGrid "getTerrainGrid") [setViewDistance](setViewDistance "setViewDistance") [viewDistance](viewDistance "viewDistance") [setDetailMapBlendPars](setDetailMapBlendPars "setDetailMapBlendPars") [getObjectViewDistance](getObjectViewDistance "getObjectViewDistance") [setObjectViewDistance](setObjectViewDistance "setObjectViewDistance")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTerrainGrid&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 04, 2006 - 12:02 (UTC)
:   *Notes from before the conversion:*
    This is like opening up your video preferences and changing "terrain detail", i.e.: setTerrainGrid 50 = lowest detail
    setTerrainGrid 3.125 = highest detail It is similar to the command [setViewDistance](setViewDistance "setViewDistance").

[WGL.Q](offline_stub "User:WGL.Q") - [c](offline_stub "Special:Contributions/WGL.Q")
:   Posted on Aug 18, 2007 - 09:46 (UTC)
:   *Effects on grass:*

    * 50: disables/removes grass altogether.
    * 25: grass is visible.
    * Lower values make grass drawn a bit further at distance. However the effect is decreasing rapidly: Grass radius of 25 is 100%. 12.5 is now like 100% + 20%, 6.25 is like 100% + 20% + 5% and 3.125 is 100% + 20% + 5% + 1%. Note these are estimates!

    [Demo Mission Test_VD_TD.Sara.rar](http://ofpc.de/wargames//files/arma/biki/Test_VD_TD.Sara.rar): ViewDistance and TerrainGrid can be changed via RadioTriggers

[Rommel](offline_stub "User:Rommel") - [c](offline_stub "Special:Contributions/Rommel")
:   Posted on Dec 15, 2019 - 05:50 (UTC)
:   *Arma 2 Supported Reso:*
    In Arma 2 you are not stuck to 50, 25, 12 etc. 45 is a lower setting than 25!

[Galzohar](offline_stub "User:Galzohar") - [c](offline_stub "Special:Contributions/Galzohar")
:   Posted on Mar 13, 2013 - 17:05 (UTC)
:   *Arma 3 Multiplayer default:*
    Some testing indicates that the default value for Arma 3 multiplayer is 10 - just like before. 10 is between "Normal" and "High".
    An user's terrain detail setting is ignored in multiplayer just like in Arma 2.

[MrPineapple](offline_stub "User:MrPineapple") - [c](offline_stub "Special:Contributions/MrPineapple")
:   Posted on Nov 19, 2014 - 17:44 (UTC)
:   **TerrainGrid values for Arma 3 1.34:**  
    Low = 50 (NoGrass)  
    Standard = 25  
    High = 12.5  
    Very High = 6.25  
    Ultra = 3.125

Retrieved from "<https://community.bistudio.com/wiki?title=setTerrainGrid&oldid=364727>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.75](offline_stub "Category:Introduced with Operation Flashpoint version 1.75")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")