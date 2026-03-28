From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.72") [1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Adds an [Easter egg](offline_stub "Category:Easter Eggs") to the laptop, that is active only if the mission date is set to **2001-06-22**.

    ⓘ

    Best used with the Old Laptop.

Execution:
:   [call](call "call")

Groups:
:   [Scripts](offline_stub "Category:Function Group: Scripts")

### Syntax

Syntax:
:   laptop call BIS_fnc_laptopInit

Parameters:
:   laptop: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing") or [Number](Number "Number") (action ID)

### Examples

Example 1:
:   <private> _actionId [=](a___b) _myLaptop <call> BIS_fnc_laptopInit;

### Additional Information

See also:
:   [BIS_fnc_laptopPlayVideo](BIS_fnc_laptopPlayVideo "BIS fnc laptopPlayVideo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_laptopInit&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Poslovitch](offline_stub "User:Poslovitch") - [c](offline_stub "Special:Contributions/Poslovitch")
:   Posted on Apr 22, 2020 - 19:29 (UTC)
:   On **Arma 3 1.98.146303**:

    * As specified in the description, if the mission's date is not set to 2001-06-22, this function won't have any effects.
    * If the mission's date is set to 2001-06-22, there is no need to call this function on Old Laptops. The hold action is already applied to them on mission start.
    * This function does not have any effects on (open variants of) modern laptops (Land_Laptop_unfolded_F, Land_Laptop_device_F, Land_Laptop_Intel_01_F, Land_Laptop_Intel_02_F, Land_Laptop_Intel_03_F), except for Rugged laptops (Land_Laptop_03_sand_F, Land_Laptop_03_black_F, Land_Laptop_03_olive_F): the hold action is available and, when completed, causes the laptops to become graphically glitched and to use the Easter Egg video as their textures.

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_laptopInit&oldid=364479>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.72](offline_stub "Category:Introduced with Arma 3 version 1.72")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Scripts](offline_stub "Category:Function Group: Scripts")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")
* [Easter Eggs](offline_stub "Category:Easter Eggs")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")