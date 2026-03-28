From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Convert seconds to formatted string.

Execution:
:   [call](call "call")

Groups:
:   [Strings](offline_stub "Category:Function Group: Strings")

### Syntax

Syntax:
:   [totalSeconds, format, returnArray] call BIS_fnc_secondsToString

Parameters:
:   totalSeconds: [Number](Number "Number") - time in seconds (see [time](time "time"))
:   format: [String](String "String") - (Optional, default "HH:MM:SS") can be one of:

    * "HH"
    * "HH:MM"
    * "HH:MM:SS"
    * "HH:MM:SS.MS"
    * "MM"
    * "MM:SS"
    * "MM:SS.MS"
    * "SS.MS"

    *HH = Hours, MM = Minutes, SS = Seconds, MS = Milliseconds*
:   returnArray: [Boolean](Boolean "Boolean") - (Optional, default false)

Return Value:
:   [String](String "String") or [Array](Array "Array") of [Strings](String "String") if *returnArray* is set to [true](true "true")

### Examples

Example 1:
:   <hint> <format> ["Hi, it is currently %1.", [<time>, "HH:MM"] <call> BIS_fnc_secondsToString];

### Additional Information

See also:
:   [time](time "time") [BIS_fnc_showTime](BIS_fnc_showTime "BIS fnc showTime") [BIS_fnc_timeToString](BIS_fnc_timeToString "BIS fnc timeToString")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_secondsToString&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_secondsToString&oldid=328375>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Strings](offline_stub "Category:Function Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")