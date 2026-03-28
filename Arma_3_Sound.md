From Bohemia Interactive Community

(Redirected from [Arma 3 Sound](index "Arma 3 Sound"))  

Category: [Arma 3: Sound](offline_stub "Category:Arma 3: Sound")

[![A3 SoundMainScheme.jpg](/wikidata/images/4/4c/A3_SoundMainScheme.jpg)](offline_stub)

## General Sound Configuration

* [SoundShader](Arma_3__Sound__SoundShader "Arma 3: Sound: SoundShader")
* [SoundSet](Arma_3__Sound__SoundSet "Arma 3: Sound: SoundSet")
* [Sound Curves](Arma_3__Sound__Sound_Curves "Arma 3: Sound: Sound Curves")
* [SoundShapes](Arma_3__Sound__SoundShapes "Arma 3: Sound: SoundShapes")
* [Filters](Arma_3__Sound__Filters "Arma 3: Sound: Filters")
* [Processing Types](Arma_3__Sound__Processing_Types "Arma 3: Sound: Processing Types")
* [Global Sound Parameters](Arma_3__Sound__Global_Sound_Parameters "Arma 3: Sound: Global Sound Parameters")

Arma 3's sound system became much more complex with the release of the [Eden Update](https://dev.arma3.com/post/sitrep-00144). Sound is not anymore a single sample (array respectively) with parameters, but a structure assembled from several layers with embedded audio features.

Process of sound configuration unification is still in progress (not all gameplay features use this system), information about new implementations will be continuously updated.

**This wiki page serves as a hub - linking you to the different elements of the system.**

ⓘ

You may at some point find volume defined with **db** (e.g db-40). The formula for db-based volume is: 10^(*number**(1/20)).  
The db value is expressed in dBFS ([Decibels relative to full scale](https://en.wikipedia.org/wiki/DBFS)). See also [Arma 3 Sound: cfgSoundShaders - volume](Arma_3_Sound__cfgSoundShaders#volume "Arma 3 Sound: cfgSoundShaders").

### See Also

* An [example configuration](Arma_3__Sound__ExampleWeaponConfig "Arma 3: Sound: ExampleWeaponConfig") for a weapon
* An [overview on SoundControllers](Arma_3__Sound__SoundControllers "Arma 3: Sound: SoundControllers") which can be used to build [Simple Expressiond](Simple_Expression "Simple Expression") for volume/frequency calculation.

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Sound&oldid=373289>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Sound](offline_stub "Category:Arma 3: Sound")