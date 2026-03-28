From Bohemia Interactive Community

(Redirected from [Jukebox](index "Jukebox"))  

Category: [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

[![Arma 2: Operation Arrowhead](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/48px-A2_OA_Logo.png)](offline_stub "Arma 2: Operation Arrowhead")

Only available in Arma 2: Operation Arrowhead.

The **Jukebox** plays random [Arma 2: CfgMusic](Arma_2__CfgMusic "Arma 2: CfgMusic").

## Initialization

### Startup

*F7 > Jukebox*

### Optional parameters

#### Set variables to jukebox logic with desired values

* **trackList = <array>;** - List of played music tracks

:   :   Example: *this setvariable ["trackList",["EP1_Track","EP1_Track01D"]];*
    :   Default value: All songs in config

* **delay = <number>;** - Delay between songs

:   :   Example: *this setvariable ["delay",0];*
    :   Default value: 3

### Alternative startup (without module)

```
[<trackList>,<delay>] spawn BIS_fnc_music;
```

Both params are optional

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_Jukebox_Module&oldid=286063>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")