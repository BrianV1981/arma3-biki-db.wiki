From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Gets the side of an airport, set by [setAirportSide](setAirportSide "setAirportSide"). Default side is [sideUnknown](sideUnknown "sideUnknown").

    ⓘ

    See [Arma: Airport IDs](Arma__Airport_IDs "Arma: Airport IDs") for a list of airport ids.

Problems:
:   When used on a non-existent airport id:

    * negative numbers will always return [sideUnknown](sideUnknown "sideUnknown")
    * positive numbers may return [east](east "east"), [west](west "west"), [resistance](resistance "resistance"), [sideEmpty](sideEmpty "sideEmpty"), [sideUnknown](sideUnknown "sideUnknown"), [sideAmbientLife](sideAmbientLife "sideAmbientLife"), or 'ERROR' (see [Notes](#Notes)).

Groups:
:   [Sides](offline_stub "Category:Command Group: Sides")[Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

### Syntax

Syntax:
:   airportSide id

Parameters:
:   id: [Number](Number "Number")

Return Value:
:   [Side](Side "Side")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Alternative Syntax

Syntax:
:   airportSide target

Parameters:
:   target: [Object](Object "Object")

Return Value:
:   [Side](Side "Side")

### Examples

Example 1:
:   <private> _airportSide [=](a___b) airportSide 0;

### Additional Information

See also:
:   [Arma: Airport IDs](Arma__Airport_IDs "Arma: Airport IDs") [setAirportSide](setAirportSide "setAirportSide") [land](land "land") [landAt](landAt "landAt") [assignToAirport](assignToAirport "assignToAirport") [allAirports](allAirports "allAirports")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=airportSide&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2020-03-12 23:01 (UTC)

[Lou Montana](offline_stub "User:Lou Montana")
:   Weird behaviour encountered on various (Arma 3) terrains (n/a is 'ERROR'):

    | Terrain | 0 (airport id) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 | 48 | 49 | 50 | 51 | 52 | 53 | 54 | 55 | 56 | 57 | 58 | 59 | 60 | 61 | 62 | 63 | 64 | 65 | 66 | 67 | 68 | 69 | 70 | 71 | 72 | 73 | 74 | 75 | 76 | 77 | 78 | 79 | 80 | 81 | 82 | 83 | 84 | 85 | 86 | 87 | 88 | 89 | 90 | 91 | 92 | 93 | 94 | 95 | 96 | 97 | 98 | 99 |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | VR | [sideUnknown](sideUnknown "sideUnknown") | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [east](east "east") | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") |
    | Stratis | [sideUnknown](sideUnknown "sideUnknown") | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [sideUnknown](sideUnknown "sideUnknown") | [east](east "east") | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A |
    | Altis | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [resistance](resistance "resistance") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | [sideEmpty](sideEmpty "sideEmpty") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | [west](west "west") | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") |
    | Livonia | [sideUnknown](sideUnknown "sideUnknown") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [resistance](resistance "resistance") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [sideUnknown](sideUnknown "sideUnknown") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | N/A | [east](east "east") | N/A |
    | Malden | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [resistance](resistance "resistance") | N/A | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [sideAmbientLife](sideAmbientLife "sideAmbientLife") | N/A | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | [resistance](resistance "resistance") | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A |
    | Tanoa | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | [sideUnknown](sideUnknown "sideUnknown") | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | N/A | N/A | N/A | [east](east "east") | [west](west "west") | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | N/A | [east](east "east") | N/A | N/A | N/A | N/A | [east](east "east") | N/A | [east](east "east") | [east](east "east") | [east](east "east") | [east](east "east") | N/A | N/A | [east](east "east") | [east](east "east") | N/A | N/A | N/A | N/A | N/A | [east](east "east") | N/A | N/A | N/A | N/A |

Retrieved from "<https://community.bistudio.com/wiki?title=airportSide&oldid=353294>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")
* [Command Group: Roads and Airports](offline_stub "Category:Command Group: Roads and Airports")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")