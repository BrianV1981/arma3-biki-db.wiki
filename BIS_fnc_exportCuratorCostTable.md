From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   ```
    /*

    	Description:
    	Generate spreadsheet with object classes and copy it to clipboard.
    	The table will generate export code to be used in BIS_fnc_curatorObjectRegisteredTable

    	Parameter(s):
    		0 (Optional): ARRAY of STRINGs - supported addons (classes from CfgPatches). When empty, all preloaded addons will be added. Use empty string to export just the cost calculation.
    		1 (Optional): STRING - format, can be "ods" or "xls"
    		2 (Optional): STRING - name of sheet with cost calculation. When empty, the calculation will be inserted on top of the table
    		3 (Optional): ARRAY of SIDEs or NUMBERs - filter only objects of listed sides or side IDs. Supported sides are west, east, resistance, civilian, sideUnknown and sideLogic
    		4 (Optional): CODE - condition for class to be listed. Config path to the class is passed as an argument (default: {true})
    		5 (Optional): CODE - default cost, must return STRING. When empty string is returned, no default cost will be used (default: {""})

    	Returns:
    	BOOL
    */
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

Execution:
:   [call](call "call")

Groups:
:   [Curator](offline_stub "Category:Function Group: Curator")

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
:   [BIS_fnc_curatorObjectRegisteredTable](BIS_fnc_curatorObjectRegisteredTable "BIS fnc curatorObjectRegisteredTable")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportCuratorCostTable&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportCuratorCostTable&oldid=281314>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Curator](offline_stub "Category:Function Group: Curator")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Syntax needed](offline_stub "Category:Maintenance/RV/Syntax needed")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")