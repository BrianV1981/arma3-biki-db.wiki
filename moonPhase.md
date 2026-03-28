From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Returns the phase of the in-game Moon on the given date.
    According to this command, the fullest Moon in Arma 3 at midnight is on <setDate> [4804, 7, 13, 0, 0];.
    Use the [Moon Phase Utility](Arma_3__Utilities#Moon_Phases "Arma 3: Utilities") to find out a scenario date with desired moon.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   moonPhase date

Parameters:
:   date: [Date](Date "Date")

Return Value:
:   [Number](Number "Number") in 0..1 range - 0 = new Moon, 1 = full Moon

### Examples

Example 1:
:   <private> _currentMoonPhase [=](a___b) moonPhase <date>;

Example 2:
:   // Returns array of dates for given year when moon is at its fullest
    fnc_fullMoonDates [=](a___b)
    {
    <private> _year [=](a___b) <param> [0, 2035];
    <private> ["_date", "_phase", "_fullMoonDate"];
    <private> _fullMoonPhase [=](a___b) 1;
    <private> _waxing [=](a___b) <false>;
    <private> _fullMoonDates [=](a___b) [];
    <for> "_i" <from> <dateToNumber> [_year, 1, 1, 0, 0] <to> <dateToNumber> [_year, 12, 31, 23, 59] <step> 1 [/](a___b) 365 <do>
    {
    _date [=](a___b) <numberToDate> [_year, _i];
    _phase [=](a___b) moonPhase _date;
    <call>
    {
    <if> (_phase [>](a_greater_b) _fullMoonPhase) <exitWith>
    {
    _waxing [=](a___b) <true>;
    _fullMoonDate [=](a___b) _date;
    };
    <if> (_waxing) <exitWith>
    {
    _waxing [=](a___b) <false>;
    _fullMoonDates <pushBack> _fullMoonDate;
    };
    };
    _fullMoonPhase [=](a___b) _phase;
    };
    _fullMoonDates;
    };
    //set random full moon date in year 1970
    <setDate> <selectRandom> (1970 <call> fnc_fullMoonDates);

### Additional Information

See also:
:   [moonIntensity](moonIntensity "moonIntensity") [sunOrMoon](sunOrMoon "sunOrMoon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=moonPhase&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=moonPhase&oldid=377266>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")