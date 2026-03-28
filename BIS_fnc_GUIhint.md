From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   ```
    /*

    	Description:
    	Creates advanced hintC dialog

    	Parameter(s):
    	_this select 0: ARRAY in format
    		[text,picture]
    			* text: STRING - hint text
    			* picture: STRING - picture
    		[item1,item2...] - Listbox item ARRAYs in format
    			[itemText,itemDescription,picture,icon]
    				* itemText: STRING - Text displayed in listbox
    				* itemDescription (Optional): STRING - text displayed after clicking on item
    				* picture (Optional): STRING - picture displayed after clicking on item
    				* icon (Optional): STRING - icon displayed in listbox left from text
    	_this select 1 (Optional): STRING - hint header
    	_this select 2 (Optional): ARRAY - [STRING,CODE,NUMBER] - text on left button (when "", button is hidden), code executed upon clicking and fade out delay. If only text is present, button is disabled.
    	_this select 3 (Optional): ARRAY - [STRING,CODE,NUMBER] - STRING - text on right button and code executed upon clicking
    	_this select 4 (Optional): ARRAY - [STRING,CODE,NUMBER] - STRING - text on middle button and code executed upon clicking
    	_this select 5 (Optional): NUMBER or ARRAY - width or [width,height] of picture (in grid coordinates). Width > 17 means only picture is used.

    	Returns:
    	ARRAY - [endState(,lbId)]
    		* endState: NUMBER - 1 when clicked on right button, -1 when clicked on left button, 0 when escaped
    		* lbId: NUMBER - selected listbox item (when listbox was used)
    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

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
:   [BIS_fnc_GUImessage](BIS_fnc_GUImessage "BIS fnc GUImessage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_GUIhint&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_GUIhint&oldid=364353>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Syntax needed](offline_stub "Category:Maintenance/RV/Syntax needed")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")