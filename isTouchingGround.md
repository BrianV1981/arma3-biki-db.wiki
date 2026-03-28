From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns true if object is touching the ground.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   isTouchingGround object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (isTouchingGround <player>) <then> { <hint> "Terraferma!" };

Example 2:
:   A full "is safely parked" method for air, ground and water vehicles:

    // get if a vehicle is properly parked - covers e.g helicopter landed on a building, boat (beached or not) and underwater or not submarine
    // return false on null, disabled or destroyed vehicle
    <private> _isSafelyParked [=](a___b) {
    <params> [
    ["_vehicle", <objNull>, [<objNull>]], // 0: OBJECT - vehicle - a null object returns false
    ["_altitudeTolerance", 0.1, [0]], // 1: NUMBER - altitude tolerance - in metre
    ["_velocityTolerance", 0.01, [0]] // 2: NUMBER - velocity tolerance - in km/h
    ];
    <if> (<not> <canMove> _vehicle) <exitWith> { <false> }; // returns false for null as well
    <if> (_vehicle <isKindOf> "Ship") <then>
    {
    // surfaceIsWater getPosASL _vehicle // a beached boat is fine
    <velocity> _vehicle <params> ["_velX", "_velY"];
    <sqrt> (_velX [*](a___b) _velX [+](_) _velY [*](a___b) _velY) [<](a_less_b) _velocityTolerance // only 2D speed matters (think waves)
    [&&](a____b) {
    <getPosASLW> _vehicle <select> 2 [<](a_less_b) _altitudeTolerance // underwater submarines are OK
    [||](a_or_b) { <getPos> _vehicle <select> 2 [<](a_less_b) _altitudeTolerance } // beached boat
    };
    }
    <else>
    {
    // over -a- ground and not over ocean
    (isTouchingGround _vehicle [||](a_or_b) {
    <getPosASLW> _vehicle <select> 2 [>=](a_greater__b) _altitudeTolerance // not in water
    [&&](a____b) { <getPos> _vehicle <select> 2 [<](a_less_b) _altitudeTolerance }
    })
    [&&](a____b) { <vectorMagnitude> <velocity> _vehicle [*](a___b) 3.6 [<](a_less_b) _velocityTolerance }
    }
    };
    <objectParent> <player> <call> _isSafelyParked;

### Additional Information

See also:
:   [underwater](underwater "underwater")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isTouchingGround&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Jun 01, 2014 - 01:23 (UTC)
:   If you are using this command as a validation method, it should not be the sole thing you are checking for, as the result is often inaccurate.
    For example, it returns false for some helicopters when landed on the roof of certain buildings, and it always returns false for boats, even if they are beached.

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Sep 29, 2016 - 08:28 (UTC)
:   In addition to previous statement: That behaviour is true, simply because isTouchingGround applied to a player unit (or any unit) is frozen to a last state when unit enters vehicle.
    To get proper return from this command you should go for units [vehicle](vehicle "vehicle"):

    _var [=](a___b) isTouchingGround <player>; // unreliable
    _var [=](a___b) isTouchingGround (<vehicle> <player>); // pretty reliable

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Nov 10, 2016 - 20:57 (UTC)
:   This command returns always true if the falling object is attached to some other object with the [attachTo](attachTo "attachTo") command, like for vehicle air drop with parachute.

[Gippo](offline_stub "User:Gippo") - [c](offline_stub "Special:Contributions/Gippo")
:   Posted on Apr 26, 2017 - 20:02 (UTC)
:   Be aware: it is not reliable on remote objects.

Retrieved from "<https://community.bistudio.com/wiki?title=isTouchingGround&oldid=376406>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")