From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   ```
    /*
    	Author: Nelson Duarte

    	Description:
    	Spawns object of given class and makes it travel, hooming towards the target
    	To be used with CfgAmmo type of entity, but can be used with virtually any kind of object

    	Parameters:
    		_startPos: 		ARRAY 			The initial position of the projectile (ASL)
    		_class: 		STRING or OBJECT	The class name of the object to spawn or an object entity already existing
    		_target:		OBJECT			The target object the projectile will be hooming towards to
    		_speed:			SCALAR			The speed the object should assume
    		_destroyTarget:		BOOL			Whether to force destruction of the target object on detonation
    		_localOffset:		ARRAY			The model space position offset that projectile should be hooming towards to
    		_minDistanceToTarget:	SCALAR			The minimal distance projectile needs to be from target position to enter ballistic mode
    		_function		STRING			The function to execute on the created object with params [<object>]
    		_isGlobalFunction	BOOL			Whether the executed function should be executed on all connected machine, false to execute only on the server

    	Returns:
    		NOTHING
    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [Campaign](offline_stub "Category:Function Group: Campaign")

### Syntax

Syntax:
:   [] call BIS_fnc_EXP_camp_guidedProjectile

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
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_guidedProjectile&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_guidedProjectile&oldid=278997>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Campaign](offline_stub "Category:Function Group: Campaign")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")