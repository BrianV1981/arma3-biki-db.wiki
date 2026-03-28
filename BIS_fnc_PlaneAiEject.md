From Bohemia Interactive Community

(Redirected from [BIS fnc PlaneAiEject](index "BIS fnc PlaneAiEject"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Hover & click on the images for description

### Description

Description:
:   ```
    /*
    	Author: Bravo Zero One development
    	- John_Spartan

    	Description:
    	- This function is designed as part of set of functions to implement semi-authenthic ejection system on fixed wing aircrfat that have such functionality enabled/configured.
    	- AI behaviour handler.

    	Exucution:
    	- Call the function via attached EH to the aircrfat itself.

    		Example:
    		class Eventhandlers : Eventhandlers
    		{
    			Hit = "_this call BIS_fnc_planeAiEject";
    		};

    	Requirments:
    	- Compatible aircrfat must have a config definition for all subsytems that will be invoked by ejection system (see BIS_fnc_PlaneEjection).

    	Parameter(s):
    		_this select 0: mode (Scalar)
    		0: plane/object

    	Returns: nothing
    	Result: AI pilot will be forced to eject from aircrfat upon damage treshold reached. Semi-authenthic behaviour.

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
:   plane call BIS_fnc_planeAiEject

Parameters:
:   plane: [Object](Object "Object") - living vehicle with a pilot and with ejection systems set up in its config

Return Value:
:   [Nothing](Nothing "Nothing") if plane was invalid or no ejection was needed, otherwise [Script Handle](Script_Handle "Script Handle") - script handle of spawned [BIS_fnc_planeEjection](BIS_fnc_planeEjection "BIS fnc planeEjection")

### Examples

Example 1:
:   _myPlane <call> BIS_fnc_planeAiEject;

### Additional Information

See also:
:   [BIS_fnc_planeEjection](BIS_fnc_planeEjection "BIS fnc planeEjection") [BIS_fnc_planeEjectionFX](BIS_fnc_planeEjectionFX "BIS fnc planeEjectionFX") [BIS_fnc_ejectionSeatRelease](BIS_fnc_ejectionSeatRelease "BIS fnc ejectionSeatRelease")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_planeAiEject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_planeAiEject&oldid=376187>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")