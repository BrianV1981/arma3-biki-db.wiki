From Bohemia Interactive Community

(Redirected from [BIS fnc PlaneEjection](index "BIS fnc PlaneEjection"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Hover & click on the images for description

### Description

Description:
:   ```
    /*
    	Author: Bravo Zero One development
    	- John_Spartan

    	Description:
    	- This function is designed to implement semi-authenthic ejection system on fixed wing aircrfat that have such functionality enabled/configured.

    	Exucution:
    	- Call the function via user action added to the aircrfat itself.

    			class Plane_Eject_UserActionExample
    			{
    				priority = 0.05;
    				shortcut = "Eject";
    				displayName = "$STR_A3_action_eject";
    				condition = "player in this";
    				statement = "[this] spawn BIS_fnc_planeEjection";
    				position = "pilotcontrol";
    				radius = 10;
    				onlyforplayer = 1;
    				showWindow = 0;
    		                hideOnUse = 1;
    			};

    	Requirments:
    	- Compatible aircrfat must have a config definition for all sub-sytems that will be invoked by this function.
    		1. Old legacy ejection must be disabled in aircrfat's cfgVehicles configuration.
    		driverCanEject = 0;
    		gunnerCanEject = 0;
    		cargoCanEject = 0;

    		2. Aircrfat must have a set of parameters defined in CfgVehicles subClass (EjectionSystem) for ejection system. Theese parameters will affect the ejection behaviour.
    		example of cfgVehicles subclass definitions;

    		class EjectionSystem
    		{
    			EjectionSeatEnabled = 1;										//enable advanced ejection system
    			EjectionDual = 0;											//currently only single seat aircraft ejectiion supported (to do for latter)
    			EjectionSeatClass = "B_Ejection_Seat_Plane_Fighter_01_F";								//class name of ejector seat to use (separate vehicle/object)
    			CanopyClass = "Plane_Fighter_01_Canopy_F";								//class name of canopy to use (separate vehicle/object)
    			EjectionSeatHideAnim = "ejection_seat_hide";								//name of the hide animation that will hide ejector seat mesh in plane
    			EjectionSeatRailAnim = "ejection_seat_motion";								//name of the animation that will be played to start a smooth ejection motion out of cockpit
    			CanopyHideAnim = "canopy_hide";										//name of the hide animation that will hide canopy mesh in plane
    			EjectionSeatPos = "pos_eject";										//position memory point whwre to attach ejector seat
    			CanopyPos = "pos_eject_canopy";										//position memory point where to attach dummy canopy
    			EjectionSoundExt = "Plane_Fighter_01_ejection_ext_sound";						//sound to play when ejection trigered (external)
    			EjectionSoundInt = "Plane_Fighter_01_ejection_in_sound";						//sound to play when ejection trigered (in-ternal)
    			EjectionParachute = "Steerable_Parachute_F";								//class name parachute used in ejection
    			EjectionSeatForce = 50;											//ejection seat blast force
    			CanopyForce = 30;											//canopy bast force

    		};

    		3. Aircrfat model must have momory points definig positions where to attach new vehicle ejector seat, new vehicle canopy.
    		4. Aircrfat model (in model cfg & class AnimationSources) must have a set of hide animations defined to hide ejector seat and canopy in model when new seaparate vehicles are spawned.

    		In model.cfg
    		class canopy_hide
    		{
    			type="hide";
    			source="user";
    			selection="canopy_hide";
    			minValue = 0.0;
    			maxValue = 1.0;
    			minPhase = 0.0;
    			maxPhase = 1.0;
    			initPhase = 0;
    			hideValue = 0.001;
    		};

    		class ejection_seat_hide
    		{
    			type="hide";
    			source="user";
    			selection="ejection_seat";
    			minValue = 0.0;
    			maxValue = 1.0;
    			minPhase = 0.0;
    			maxPhase = 1.0;
    			initPhase = 0;
    			hideValue = 0.001;
    		}

    		In cfgVehicles >> class AnimationSources
    		class canopy_hide
    		{
    			source = "user";
    			animPeriod = 0.001;
    			initPhase = 0;
    		};

    		class ejection_seat_hide
    		{
    			source = "user";
    			animPeriod = 0.001;
    			initPhase = 0;
    		};

    		5. Aircrfat model must have an animation for initial ejection stage, where new ejector seat with pilot is pushed gradualy out of cockpit (done to avaoid PhysX colisions and make this feature look good, rathre than spawnig ejetor seat above plane).
    		New ejector seat with pilot will be attached to this animation (via animated meory point).
    		Memory point EjectionSeatPos must be part of this animated selection.

    		In model.cfg
    		class ejection_seat_motion
    		{
    			type = "translation";
    			source = "user";
    			selection = "ejection_seat";
    			begin = "tns_ejection_seat";
    			end = "tns_ejection_seat_e";
    			animPeriod = 0;
    			memory = 1;
    			minValue = 0.0;
    			maxValue = 1.0;
    			offset0 = 0.0;
    			offset1 = 3.0;
    		};

    		In cfgVehicles >> class AnimationSources
    		class ejection_seat_motion
    		{
    			source = "user";
    			animPeriod = 0.25;
    			initPhase = 0;
    		};

    		6. Ejector seat and canopy must be created/defined as separate objects. Can be reused.

    	Parameter(s):
    		_this select 0: mode (Scalar)
    		0: plane/object

    		other parameters are gathered from configuration files.

    	Returns: nothing
    	Result: Pilot will be ejected from aircraft. Semi-authenthic behaviour.

    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")

### Syntax

Syntax:
:   [plane, delay] spawn BIS_fnc_planeEjection

Parameters:
:   plane: [Object](Object "Object") - living vehicle with a pilot and with ejection systems set up in its config
:   delay: [Number](Number "Number") - (Optional, default -1) delay in seconds between function execution and when the ejection actually happens. 0 or lower means no delay.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [_plane, 2] <spawn> BIS_fnc_planeEjection;

### Additional Information

See also:
:   [BIS_fnc_planeAiEject](BIS_fnc_planeAiEject "BIS fnc planeAiEject") [BIS_fnc_planeEjectionFX](BIS_fnc_planeEjectionFX "BIS fnc planeEjectionFX") [BIS_fnc_ejectionSeatRelease](BIS_fnc_ejectionSeatRelease "BIS fnc ejectionSeatRelease")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_planeEjection&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_planeEjection&oldid=376186>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Aircraft Functionality](offline_stub "Category:Function Group: Aircraft Functionality")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")