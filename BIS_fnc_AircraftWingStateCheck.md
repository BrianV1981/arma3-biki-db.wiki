From Bohemia Interactive Community

(Redirected from [BIS fnc AircraftWingStateCheck](index "BIS fnc AircraftWingStateCheck"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   ```
    /*
    	Author: Bravo Zero One development
    	- John_Spartan

    	Description:
    	- This function is designed to prevent take off with folded wings on the Jets DLC aircraft that have such useraction/function enabled.

    	Exucution:
    	- Call the function via int EH on each aircrfat config
    		class Eventhandlers : Eventhandlers
    		{
    			init = "_this call BIS_fnc_AircraftSystemsInit";
    		};

    	Requirments:
    	- Compatible aircrfat must have a config definition for all subsytems that will be invoked by this function

    		example of cfgVehicles subclass definitions;
    		class AircraftAutomatedSystems
    		{
    			wingStateControl = 1;											//enable automated wing state control to prevent player to take off with folded wings
    			wingFoldAnimations[] = {"wing_fold_l","wing_fold_r","wing_fold_cover_l", "wing_fold_cover_r"};		//foldable wing animation list
    			wingStateFolded = 1;											//animation state when folded
    			wingStateUnFolded = 0;											//animation state when un-folded
    			wingAutoUnFoldSpeed = 40;										//speed treshold when triger this feature, and unfold wings for player

    		};

    	Parameter(s):
    		_this select 0: mode (Scalar)
    		0: plane/object

    	Returns: nothing
    	Result: Aircrfat should not be able to take off/ fly with wings folded

    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")

### Syntax

Syntax:
:   *[Syntax needed](offline_stub "Category:Maintenance/RV/Syntax needed")*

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
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_aircraftWingStateCheck&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_aircraftWingStateCheck&oldid=351472>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Syntax needed](offline_stub "Category:Maintenance/RV/Syntax needed")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")