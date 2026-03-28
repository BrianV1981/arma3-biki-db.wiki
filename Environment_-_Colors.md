From Bohemia Interactive Community

Categories: [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")[Take On Helicopters: Editor Modules](offline_stub "Category:Take On Helicopters: Editor Modules")

## [Arma 2: Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead")

[![arma2oa 1.51.gif](/wikidata/images/6/6b/arma2oa_1.51.gif)](offline_stub)

Module changes colors and brightness with [ppEffectCreate](ppEffectCreate "ppEffectCreate") depending on [overcast](overcast "overcast") and  [time of day](dayTime "dayTime"). Colors will be desaturated during the night.

### Initialization

#### Startup

*F7 > Environment - Colors*

#### Optional parameters

##### Set variables to module with desired values

* **intensity = <number>;** - Intensity, range is probably from 0 to 1. Works backwards, 1 is lowest intensity.

:   :   Example: *this setvariable ["intensity",0.5];*
    :   Default value: 0.8

## [Take On Helicopters](Take_On_Helicopters "Take On Helicopters")

[![TKOH 1.00.gif](/wikidata/images/e/ec/TKOH_1.00.gif)](offline_stub)

Initializes default world specific post-process effects.

Module executes [BIS_fnc_ambientPostprocess](BIS_fnc_ambientPostprocess "BIS fnc ambientPostprocess") with default params.

Retrieved from "<https://community.bistudio.com/wiki?title=Environment_-_Colors&oldid=290146>"

[Categories](offline_stub "Special:Categories"):

* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")
* [Take On Helicopters: Editor Modules](offline_stub "Category:Take On Helicopters: Editor Modules")