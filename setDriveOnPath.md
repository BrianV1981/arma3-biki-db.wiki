From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

Hover & click on the images for description

### Description

Description:
:   Sets the path to follow for AI driver. Note that [unitReady](unitReady "unitReady") will return [true](true "true") even if AI is still driving through the points.  
    Using any other *move* command (e.g _vehicle <move> <getPosATL> _vehicle) or [doStop](doStop "doStop") will stop the effect of this command.

    ⚠

    This command does **not** work if the vehicle doesn't have an [AI steering component](useAISteeringComponent "useAISteeringComponent") defined in its config, or if the component is disabled. Thus, it never works on air vehicles and boats which don't use steering components. Only land vehicles may be compatible. (cars, tanks, APCs, etc.)

    ⓘ

    For the command to work properly, the unit must either be an [agent](createAgent "createAgent"), or in the case of normal AI, have been stopped using [doStop](doStop "doStop").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicleName setDriveOnPath points

Parameters:
:   vehicleName: [Object](Object "Object")
:   points: [Array](Array "Array") - list of [Positions](Position "Position") to format [x,y,z] OR to format [x,y,z, speed], speed being **in m/s**.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myVehicle setDriveOnPath [<getMarkerPos> "wp1", <getMarkerPos> "wp2"];

Example 2:
:   <private> _points [=](a___b) <allMapMarkers> <apply> { <getMarkerPos> [_x](Magic_Variables#x); }; // getting all marker positions
    { [_x](Magic_Variables#x) <pushBack> 15; } <forEach> _points; // setting speed
    myVehicle setDriveOnPath _points;

### Additional Information

See also:
:   [move](move "move") [forceSpeed](forceSpeed "forceSpeed") [limitSpeed](limitSpeed "limitSpeed") [Waypoint](Waypoint "Waypoint") [useAISteeringComponent](useAISteeringComponent "useAISteeringComponent")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setDriveOnPath&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Jun 25, 2021 - 07:42 (UTC)
:   To use this command, the AI must not have a [formLeader](formLeader "formLeader"). The easiest way to achieve this is to use [doStop](doStop "doStop") to stop the AI (warning! it'll break the AI waypoints)

Retrieved from "<https://community.bistudio.com/wiki?title=setDriveOnPath&oldid=347683>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")