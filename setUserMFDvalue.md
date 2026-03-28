From Bohemia Interactive Community

(Redirected from [setUserMFDvalue](index "setUserMFDvalue"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

Hover & click on the images for description

### Description

Description:
:   When MFD is using user controllers, this command can set values on them. For example, MFD config for Blackfoot has an entry

    ```
    // ...
    class Draw
    {
    	alpha = "user3";
    	color[] = {"user0","user1","user2"};
    // ...
    ```

    which could control color of the MFD. See Example 2-3-4 on how to set different colors of the Blackfoot MFD

    [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

    Vehicles can be configured to support more than 50 user sources with "mfdMaxUserValues = 50" entry in CfgVehicles config class. As of 2.20 the limit is 256. It is recommended to configure this also for vehicles that use fewer MFD sources, it improves performance to only set as many as are being used.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   vehicle setUserMFDValue [index, value]

Parameters:
:   vehicle: [Object](Object "Object") - an vehicle with MFD
:   index: [Number](Number "Number") - index of custom MFD user actions
:   value: [Number](Number "Number") - value which should custom source return in MFD

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   BIS_Plane setUserMFDValue [0,1]; // user0 in MFD will return 1

Example 2:
:   Set MFD Red:

    Blackfoot setUserMFDValue [0, 1]; // "user0" - 1
    Blackfoot setUserMFDValue [1, 0]; // "user1" - 0
    Blackfoot setUserMFDValue [2, 0]; // "user2" - 0
    Blackfoot setUserMFDValue [3, 1]; // "user3" - 1

Example 3:
:   Set MFD pale Blue:

    Blackfoot setUserMFDValue [0, 0]; // "user0" - 0
    Blackfoot setUserMFDValue [1, 0]; // "user1" - 0
    Blackfoot setUserMFDValue [2, 1]; // "user2" - 1
    Blackfoot setUserMFDValue [3, 0.1]; // "user3" - 0.1

Example 4:
:   Hide MFD:

    Blackfoot setUserMFDValue [3, 0]; // "user3" - 0

Example 5:
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72") multiple changes at once:

    myPlane setUserMFDValue [10, 16, 404, 64]; // "user10" - 16
    // "user11" - 404
    // "user12" - 64

### Additional Information

See also:
:   [getUserMFDValue](getUserMFDValue "getUserMFDValue") [setUserMFDText](setUserMFDText "setUserMFDText") [getUserMFDText](getUserMFDText "getUserMFDText")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setUserMFDValue&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setUserMFDValue&oldid=373032>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")