From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.08") [1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")

Hover & click on the images for description

### Description

Description:
:   Function that counts amount of seats, both for crew and cargo seats.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   param call BIS_fnc_crewCount

Parameters:
:   [String](String "String") - classname of vehicle.
:   [Boolean](Boolean "Boolean") - true if cargo seats should be included (see notes)

Return Value:
:   [Number](Number "Number") - amount of seats in vehicle.

### Examples

Example 1:
:   crewCount [=](a___b) ["B_Heli_Light_01_F", <false>] <call> BIS_fnc_crewCount; // Counts all available seats excluding cargo slots. Returns 6 (see notes).

Example 2:
:   crewCount [=](a___b) ["B_Heli_Transport_01_F", <true>] <call> BIS_fnc_crewCount; // Counts all available seats including cargo slots. Returns 12.

### Additional Information

See also:
:   [crew](crew "crew")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_crewCount&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-10-01 - 20:12 (UTC)

[Tryteyker-](offline_stub "User:Tryteyker-")
:   This function goes through config values and as such is dependant on these. In some instances, this can lead to weird results; the user may, for example, expect the skids on the Littlebird to be cargo slots.   
    However, in reality, they are not and as such will be counted even if the boolean value is set to false.
      
    If the bool value is set to true, it will return the **total** amount of seats available. To get the cargo seats only, running this function twice (once with false and once with true as bool values), and then subtracting the total with crew-only will yield the cargo (F^cargo = Ftotal - Fcrew) slots.   
    Crew slots include gunners and in some instances some cargo slots. The above may not work for every vehicle.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_crewCount&oldid=349180>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")