From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets simul cloud cover. This command does not affect overcast value.  
      
    This command was not implemented up until [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")[Broken Commands](offline_stub "Category:Command Group: Broken Commands")

### Syntax

Syntax:
:   simulSetHumidity humidity

Parameters:
:   humidity: [Number](Number "Number") - 0 (min): clear sky, 1 (max): heavy cloud cover

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   simulSetHumidity 1;

Example 2:
:   When combined with [setOvercast](setOvercast "setOvercast") 1 this command will also start random strength rain.

    <skipTime> -24;
    86400 <setOvercast> 1;
    <skipTime> 24;
    simulSetHumidity 1;

    Creates rainy looking weather, followed by thunder in about 10 seconds and rain in about 20.

### Additional Information

See also:
:   [overcast](overcast "overcast") [setOvercast](setOvercast "setOvercast")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=simulSetHumidity&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on Mar 18, 2025 - 15:57 (UTC)
:   setOvercast 1 and simulSetHumidity 0, can cause thunderstorm with lightning on a clear sky.  
    You can also setOvercast 0 to have a cloudless sky, but use SetHumidity to bring the clouds back

Retrieved from "<https://community.bistudio.com/wiki?title=simulSetHumidity&oldid=373025>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")
* [Command Group: Broken Commands](offline_stub "Category:Command Group: Broken Commands")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")