From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

Hover & click on the images for description

### Description

Description:
:   ```
    #define POINT_W			(0.03)
    #define POINT_H			(POINT_W / 0.75)
    #define RESOLUTION		50
    #define MAX_POINTS		16
    #define GRIDS			10
    #define REFRESH			([_ctrlParent] call (_ctrlArea getvariable "fnc_draw"))
    #define POINTS			(_ctrlArea getvariable "points")
    #define LINES			(_ctrlArea getvariable "lines")
    #define CURVE			(_ctrlArea getvariable "curve")
    #define BUTTONS			(_ctrlArea getvariable "buttons")
    #define HOVER			(_ctrlArea getvariable "hover")
    #define SELECTED		(_ctrlArea getvariable "selected")
    #define SET_HOVER(CTRL)		_ctrlArea setvariable ["hover",CTRL]; CTRL ctrlsettextcolor COLOR_SELECTED
    #define SET_SELECTED(CTRL)	_ctrlArea setvariable ["selected",CTRL]
    #define COLOR_BACKGROUND	[0.4,0.4,0.4,1]
    #define COLOR			[0,0,0,1]
    #define COLOR_SELECTED		[1,1,1,1]
    #define COLOR_CURVE		[1,0,0,1]
    #define COLOR_LINE		[0,0,0,0.2]
    #define COLOR_TIMELINE		[1,1,1,1]
    #define COLOR_GRID		[1,1,1,0.3]
    #define POINT_POS		[\
    					(_posX - POINT_W / 2) max 0 min ((ctrlposition _ctrlArea select 2) - POINT_W),\
    					(_posY - POINT_H / 2) max 0 min ((ctrlposition _ctrlArea select 3) - POINT_H),\
    					POINT_W,\
    					POINT_H\
    				]
    ```

    🏗

    [Placeholder description](offline_stub "Category:Maintenance/RV/Description needed") extracted from the function header by [BIS_fnc_exportFunctionsToWiki](BIS_fnc_exportFunctionsToWiki "BIS fnc exportFunctionsToWiki").

    [![enoch icon ca.png](/wikidata/images/thumb/7/76/enoch_icon_ca.png/32px-enoch_icon_ca.png)](Arma_3_Contact "Arma 3 Contact")

    This content is exclusive to the [Arma 3 Contact](Arma_3_Contact "Arma 3 Contact") Expansion.

Execution:
:   [call](call "call")

Groups:
:   [Interpolation](offline_stub "Category:Function Group: Interpolation")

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
    [Add Note](https://community.bistudio.com/wiki?title=BIN_fnc_bezierEditor&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIN_fnc_bezierEditor&oldid=363747>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interpolation](offline_stub "Category:Function Group: Interpolation")

Hidden categories:

* [Maintenance/RV/Description needed](offline_stub "Category:Maintenance/RV/Description needed")
* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Syntax needed](offline_stub "Category:Maintenance/RV/Syntax needed")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")