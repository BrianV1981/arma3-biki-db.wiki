From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   ```
    /*

    	Description:
    	* Get array of attribute values out of the parent config class.
    	* Attributes need to be in this format: "_n", where n is an index number (starting from 0).
    	* If any discrepancy in indexing is detected, loading will stop and only the correctly indexed values will be returned.
    	* Max. index supported is 99.
    	* If more then 9 attributes used, 0-9 need to use leading zeroes.

    	CFG example:

    	class Timeline
    	{
    		class StageA
    		{
    			_0[] = {2035,7,7,04,30};
    			_1[] = {2035,7,7,06,15};
    			_2[] = {2035,7,7,18,35};
    			_3[] = {2035,7,8,09,05};
    			_4[] = {2035,7,8,13,25};
    			_5[] = {2035,7,8,17,10};
    			_6[] = {2035,7,8,21,40};
    			_7[] = {2035,7,9,19,55};
    		};
    	};

    	Remark(s):
    	* Can by called 2 ways:
    		* 1st way (general) works for any config.
    		* 2nd way is for comfortable working with mission description.ext.

    	Parameter(s):
    		_this: CFG
    		_this: ARRAY of STRINGS - missionConfigFile classes.

    	Example:

    	* 1st way of calling:

    		_array = (configfile >> "BulletBubbles" >> "BulletBubbles1") call BIS_fnc_getCfgData;
    		_array = (missionconfigfile >> "Timeline" >> "StageA") call BIS_fnc_getCfgData;

    	* 2nd way of calling:

    		_array = ["Timeline","StageA"] call BIS_fnc_getCfgData;

    	Returns:
    		ARRAY or nil, if parent class is not found
    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [Configs](offline_stub "Category:Function Group: Configs")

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
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_getCfgDataPool&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_getCfgDataPool&oldid=309841>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Configs](offline_stub "Category:Function Group: Configs")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Syntax needed](offline_stub "Category:Maintenance/RV/Syntax needed")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")