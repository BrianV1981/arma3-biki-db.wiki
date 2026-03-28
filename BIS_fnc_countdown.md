From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.02") [1.02](offline_stub "Category:Introduced with Arma 3 version 1.02")

Hover & click on the images for description

### Description

Description:
:   Triggers a countdown.

    ⓘ

    The **initial** countdown can be accessed via [missionNamespace](missionNamespace "missionNamespace")'s variable **BIS_fnc_countdown_time**.  

    The initial value is either <serverTime> [+](_) timeInSeconds (if set globally) or <time> [+](_) timeInSeconds (if set locally).

    To return the left-over time see [Example 4](#Example_4).

Execution:
:   [call](call "call")

Groups:
:   [Missions](offline_stub "Category:Function Group: Missions")

### Syntax

Syntax:
:   [timeInSeconds, global] call BIS_fnc_countdown

Parameters:
:   timeInSeconds - can be:

    * [Number](Number "Number"):
      + Any number to set the length of the countdown in seconds
      + -1 to set the countdown to [nil](nil "nil")
      + 0 to return the left-over time
    * [Boolean](Boolean "Boolean"):
      + [true](true "true") to find out if countdown is active and if there is left-over time
:   global - [Boolean](Boolean "Boolean"): True to set it globally (Optional) Default: [true](true "true")

Return Value:
:   * [Number](Number "Number"):
      + If set locally: [time](time "time") + timeInSeconds (see [Example 1](#Example_1))
      + If set globally [serverTime](serverTime "serverTime") + timeInSeconds (see [Example 2](#Example_2))
      + Returns -1 if countdown is set to [nil](nil "nil") (see [Example 3](#Example_3))
      + Return left-over time (see [Example 4](#Example_4))
    * [Boolean](Boolean "Boolean"): returns [true](true "true") when countdown is > 0 else [false](false "false") (see [Example 5](#Example_5))

### Examples

Example 1:
:   <private> _initialCountdown [=](a___b) [50,<false>] <call> BIS_fnc_countdown; // sets countdown to 50 seconds where function is executed

Example 2:
:   <private> _initialCountdown [=](a___b) [50] <call> BIS_fnc_countdown; // sets countdown to 50 seconds globally

Example 3:
:   [-1] <call> BIS_fnc_countdown; // sets BIS_fnc_countdown_time to nil

Example 4:
:   <private> _timeLeft [=](a___b) [0] <call> BIS_fnc_countdown; // returns the left over-time

Example 5:
:   <private> _isTimeLeft [=](a___b) [<true>] <call> BIS_fnc_countdown; // returns true if countdown is greater than 0

### Additional Information

See also:
:   [BIS_fnc_VRTimer](BIS_fnc_VRTimer "BIS fnc VRTimer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_countdown&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_countdown&oldid=370879>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.02](offline_stub "Category:Introduced with Arma 3 version 1.02")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Missions](offline_stub "Category:Function Group: Missions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")