From Bohemia Interactive Community

(Redirected from [Environment - Effects](index "Environment - Effects"))  

Category: [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

[![Arma 2: Operation Arrowhead](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/48px-A2_OA_Logo.png)](offline_stub "Arma 2: Operation Arrowhead")

Only available in Arma 2: Operation Arrowhead.

Module creates environmental effects such as dust, mist, snow and clouds. The effects depend on the time of the day and season (summer, winter etc).

## Method used to determine current time of day

```
_daytime = 0.5 - abs (dayTime - 12) / 12
```

Commented by module maker: 0 = night, 1 = day, 0.5 = sunset/sunrise

## Default requirements for specific effect to be enabled

* Snow
  + [overcast](overcast "overcast") > 0.35
  + winter: November - February

* Dust
  + not winter: March - September
  + [overcast](overcast "overcast") < 0.5
  + [abs](abs "abs") _daytime >= 0.1

* Mist
  + [abs](abs "abs") _daytime < 0.1

* Clouds
  + [overcast](overcast "overcast") > 0.5
  + altitude > 5, altitude [player](player "player")/player's [vehicle](vehicle "vehicle")'s Z-coordinate (height) measured with [getPos](getPos "getPos")

## Initialization

### Startup

*F7 > Environment - Effects*

### Optional parameters

#### Set variables to module with desired values

* **intensity = <number>;** - Intensity, range is probably from 0 to 1.

:   :   Example: *this setvariable ["intensity",0.5];*
    :   Default value: 0.8

* **delay = <number>;** - Delay in seconds before effects are enabled.

:   :   Example: *this setvariable ["delay",30];*
    :   Default value: 1

* **particleEffects = <array>;** - List of enabled effects. 0 = snow, 1 = dust, 2 = clouds and 3 = mist

:   :   Example: *this setvariable ["particleEffects",[1,2]];*
    :   Default value: [0,1,2,3]

* **center = <object>;** - Object the effects will be center to.

:   :   Example: *this setvariable ["object",player];*
    :   Default value: [cameraOn](cameraOn "cameraOn") (which usually means [player](player "player"))

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Environment_-_Effects&oldid=290144>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")