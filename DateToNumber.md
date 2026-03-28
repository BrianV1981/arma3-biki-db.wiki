From Bohemia Interactive Community

(Redirected from [DateToNumber](index "DateToNumber"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Convert a date to a float number, based on Jan 1st 00:00:00 = 0 and Dec 31st 23:59:59 = 1.
    The same day and time in leap year will be different after 28th of February and 23:59 on 31st of December will be 1.00274.  
      
    This is how this command works. The 365 days of the year are presented in range 0..1. So each day will be:

    1 [/](a___b) 365 [=](a___b) 0.00273973

    In a leap year there are 366 days, so the range will increase by 1 day:

    1 [/](a___b) 365 [*](a___b) 366 [=](a___b) 1.00274

    In short, in a normal year the command returns in range 0...1 in a leap year it will return in range 0...1.00274.

Groups:
:   [Environment](offline_stub "Category:Command Group: Environment")

### Syntax

Syntax:
:   dateToNumber date

Parameters:
:   date: [Date](Date "Date")

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   _float [=](a___b) dateToNumber [2035, 7, 6, 12, 0]; // 0.510959

Example 2:
:   dateToNumber <date>; // returns float number for the current date

Example 3:
:   Calculate days from 1/1/1970:

    _fnc_daysFromEpoch [=](a___b)
    {
    <private> _year [=](a___b) <param> [0];
    <private> _days [=](a___b) 0;
    <for> "_i" <from> 1970 <to> _year <-> 1 <do>
    {
    _days [=](a___b) _days [+](_) <round> <linearConversion> [0, 1, dateToNumber [_i, 12, 31, 23, 59], 0, 365, <false>];
    };
    _days [+](_) <linearConversion> [0, 1, dateToNumber [_this](Magic_Variables#this), 0, 365, <false>];
    };
    <hint> <str> (<date> <call> _fnc_daysFromEpoch);

### Additional Information

See also:
:   [date](date "date") [dayTime](dayTime "dayTime") [time](time "time") [numberToDate](numberToDate "numberToDate")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=dateToNumber&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=dateToNumber&oldid=378087>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Environment](offline_stub "Category:Command Group: Environment")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")