From Bohemia Interactive Community

(Redirected from [BIS fnc Destroyer01Init](index "BIS fnc Destroyer01Init"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.84") [1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")

Hover & click on the images for description

### Description

Description:
:   ```
    /*
    	Author: Bravo Zero One development
    	- John_Spartan

    	Description:
    	- This is a main function designed to assemble dynamic ship (multi-part structure). Ship consists of multiple sub-objects that are linked together based on precise memory point positions in 3D space.

    	Execution:
    	- Call from EH on the main ship's base model (blank model with memory points and reference config).

    		Example:
    		class Eventhandlers
    		{
    			init = "_this call BIS_fnc_Destroyer01Init";								//main init fnc, will assemble ship in game
    			AttributesChanged3DEN = "_this call BIS_fnc_Destroyer01EdenInit";			//function to update objects position in EDEN editor if attributes changed by player
    			Dragged3DEN = "_this call BIS_fnc_Destroyer01PosUpdate";					//function to update objects position in EDEN editor if attributes changed by player
    			RegisteredToWorld3DEN = "_this call BIS_fnc_Destroyer01EdenInit";			//initial EDEN init fnc (main init is still called)
    			UnregisteredFromWorld3DEN = "_this call BIS_fnc_Destroyer01EdenDelete";		//function  to delete all ship objects in EDEN editor
    		};

    	Requirements:
    	- Compatible object (carrier/ship) must have a base model with reference memory points and set of parts defined as separate objects in cfgVehicles config with their own models.
    	Main ship base must have a definition of all listed sub parts and memory point position to reference it is placement in 3D space.

    		Example in cfgVehicles class for ship base
    		multiStructureParts[] = {
    						{"Land_Destroyer_01_hull_01_F","pos_hull_1"},
    						{"Land_Destroyer_01_hull_02_F","pos_hull_2"},
    						{"Land_Destroyer_01_hull_03_F","pos_hull_3"},
    						{"Land_Destroyer_01_hull_04_F","pos_hull_4"},
    						{"Land_Destroyer_01_hull_05_F","pos_hull_5"},
    						{"Land_Destroyer_01_interior_02_F","pos_hull_2"},
    						{"Land_Destroyer_01_interior_03_F","pos_hull_3"},
    						{"Land_Destroyer_01_interior_04_F","pos_hull_4"},
    						{"Land_HelipadEmpty_F","pos_heliPad"},
    						{"ShipFlag_US_F","pos_Flag"}

    					};

    	Parameter(s):
    		_this select 0: mode (Scalar)
    		0: ship Base/object

    		and parameters from config

    	Returns: exposes and array of objects (ship parts) to other scripts for easy access as variable in it is own object name-space.
    	Result: Destroyer (ship) is assembled

    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [Destroyer](offline_stub "Category:Function Group: Destroyer")

### Syntax

Syntax:
:   [] call BIS_fnc_destroyer01Init

Return Value:
:   *[Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")*

### Examples

Examples:
:   *[Example needed](offline_stub "Category:Maintenance/RV/Example needed")*

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_destroyer01Init&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_destroyer01Init&oldid=286071>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Destroyer](offline_stub "Category:Function Group: Destroyer")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")