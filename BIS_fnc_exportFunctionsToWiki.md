From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Export function descriptions to Community Wiki. Exported text will be copied to clipboard in XML format.  
    **Wiki Admins** can import them using **[Special:Import](offline_stub "Special:Import")**.  
    If the page already exists, it will be replaced only when *timestamp* is newer.

    ⚠

    This function should no longer be used to mass-import functions since the template for function pages has changed drastically!

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [filter, timestamp] spawn BIS_fnc_exportFunctionsToWiki

Parameters:
:   filter: [Array](Array "Array") - (Optional, default []) functions filter in format [tags, categories, functions]:

    * tags: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - CfgFunctions tags (e.g., "A3_Oldman"). Use empty string for all of them
    * categories: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - categories (e.g., "Debug"). Use empty string for all of them
    * functions: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - specific function names (e.g., "BIS_fnc_log"). Use empty string for all of them
:   timestamp: [String](String "String") - (Optional, default "2006-04-03T17:42:00Z") in format "2013-09-12T16:00:00Z"

Return Value:
:   [String](String "String") - exported text

### Examples

Example 1:
:   [] <spawn> BIS_fnc_exportFunctionsToWiki; // export all functions

Example 2:
:   [["", "Arrays"]] <spawn> BIS_fnc_exportFunctionsToWiki; // export all Array functions

Example 3:
:   [["", "", ["BIS_fnc_log", "BIS_fnc_param"]]] <spawn> BIS_fnc_exportFunctionsToWiki; // export specific functions

### Additional Information

See also:
:   [BIS_fnc_diagWiki](BIS_fnc_diagWiki "BIS fnc diagWiki")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_exportFunctionsToWiki&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_exportFunctionsToWiki&oldid=352115>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")