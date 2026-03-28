From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   **FTL** (**F**riendly **T**o **L**ocal) manager tracks relationship between player and civilian side.  
    **FTL State** can be one of the following: "LOW", "NEUTRAL", "HIGH". See [FriendlyToLocal System](FriendlyToLocal_System "FriendlyToLocal System").

Execution:
:   [call](call "call")

Groups:
:   [Sides](offline_stub "Category:Function Group: Sides")

### Syntax

Syntax:
:   [functionCalled, type] call BIS_fnc_FTLmanager

Parameters:
:   functionCalled: [String](String "String") - one of the following:

    * "Init" - initialises the FTL manager  
      Return: [Number](Number "Number") - FTL State
    * "Destroy" - destroys the current FTL manager instance  
      Return:
    * "GetFTLState" - returns current FTL state  
      Return: [String](String "String") - FTL state: "LOW", "NEUTRAL" or "HIGH"
    * "SetFTLState" - computes and sets the new FTLValue and FTLState afterwards  
      Return:
    * "GetNearestTownRespect" - Returns nearest (in 500m radius) town respect for player  
      Return: [Number](Number "Number") - respect
:   type: [String](String "String") - can be one of the following:

    * "sysUpdate" (internal use)
    * "NONE" (no change)
    * "CivKilled" (-0.5)
    * "VIPCivKilled" (-0.7)
    * "RebelKilled" (-0.3)
    * "TaskSmallRefused" (-0.05)
    * "TaskSmallDone" (+0.4)
    * "TaskSmallFailed" (-0.4)
    * "TaskGreatRefused" (-0.1)
    * "TaskGreatDone" (+0.6)
    * "TaskGreatFailed" (-0.6)
    * "CivHouseDestroyed" (-0.5)
    * "GreatHouseDestroyed" (-0.8)

Return Value:
:   [Boolean](Boolean "Boolean") - [false](false "false") if the manager is not initialised yet

### Examples

Example 1:
:   ["Init"] <call> BIS_fnc_FTLmanager;

### Additional Information

See also:
:   [FriendlyToLocal System](FriendlyToLocal_System "FriendlyToLocal System")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_FTLmanager&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_FTLmanager&oldid=348927>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sides](offline_stub "Category:Function Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")