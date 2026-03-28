From Bohemia Interactive Community

(Redirected from [BIS fnc BoatRack01InitAdjustZOffsets](index "BIS fnc BoatRack01InitAdjustZOffsets"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.84") [1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")

Hover & click on the images for description

### Description

Description:
:   ```
    /*
    	Author: Bravo Zero One development
    	- John_Spartan

    	Description:
    	- This is sub function for 'boat recovery' functionality.

    	Execution:
    	- Call from Init EH script that is added to object (boat rack).

    	Example:
    		[_boatRack] spawn BIS_fnc_boatRack01InitAdjustZOffsets;

    	Required:
    		Object (boat rack) must have vehicle in vehicle behavior configured (https://community.bistudio.com/wiki/Arma_3_Vehicle_in_Vehicle_Transport).
    		Object (boat rack) must have triggers set up with continuous actions.
    		Object (boat rack) must have set of Z offset's predefined in cfgVehicles for know/supported boat types.

    		Parameters used from cfgVehicles configuration:
    		cargoBayAnimationSelection 		= "CargoBay_Move_Z";
    		supportedVehicleOffsetsZ[]		= {{"C_Boat_Civil_01_F",0.55}};

    	Parameter(s):
    		_this select 0: mode (Scalar)
    		0: boat rack object
    		and
    		other parameters from boat rack's cfgVehicles configuration.

    	Returns: nothing
    	Result: On mission startup adjusts the hight (Z offset) of boat rack suspension to prevent different boats clipping with visual mesh.

    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [Boat Recovery](offline_stub "Category:Function Group: Boat Recovery")

### Syntax

Syntax:
:   [] call BIS_fnc_boatRack01InitAdjustZOffsets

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
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_boatRack01InitAdjustZOffsets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_boatRack01InitAdjustZOffsets&oldid=286058>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Boat Recovery](offline_stub "Category:Function Group: Boat Recovery")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")