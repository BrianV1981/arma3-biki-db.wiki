From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Converts values to a target system of units.

Execution:
:   [call](call "call")

Groups:
:   [Math](offline_stub "Category:Function Group: Math")

### Syntax

Syntax:
:   [value, from, to, mode, precision] call BIS_fnc_convertUnits

Parameters:
:   value: [Number](Number "Number") - source value
:   from: [Number](Number "Number") - source unit. Can be one of:

    * 0: m (meters)
    * 1: km (kilometers)
    * 2: ms (meters per second)
    * 3: kmh (kilometers per hour)
    * 4: ft (feet)
    * 5: mi (miles)
    * 6: fts (feet per second)
    * 7: mph (miles per hour)
    * 8: nm (nautical miles)
    * 9: kts (knots)
:   to: [Number](Number "Number") - (Optional, default detected system of units via [systemOfUnits](systemOfUnits "systemOfUnits")) destination unit. See *from*.
:   mode: [Number](Number "Number") - (Optional, default 0) can be one of:

    * 0: destination value (Scalar)
    * 1: destination text long (String) e.g "5 meters"
    * 2: destination text short (String) e.g "5 m"
:   precision: [Number](Number "Number") - (Optional, default 1) destination precision factor, -1 for no precision change. **cannot be 0**

Return Value:
:   [Number](Number "Number") or [String](String "String") - converted value

### Examples

Example 1:
:   <private> _distString [=](a___b) [500, 0, 5, 1, -1] <call> BIS_fnc_convertUnits;

### Additional Information

See also:
:   [systemOfUnits](systemOfUnits "systemOfUnits")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_convertUnits&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_convertUnits&oldid=370880>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Math](offline_stub "Category:Function Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")