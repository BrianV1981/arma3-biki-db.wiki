From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Randomly play provided tracks defined in [CfgMusic](Description.ext#CfgMusic "Description.ext") and does a 3 seconds [fade out](fadeMusic "fadeMusic"). This function takes [accTime](accTime "accTime") into account. See also [BIS_fnc_jukebox](BIS_fnc_jukebox "BIS fnc jukebox").

    ⓘ

    The function stores the script handle in the BIS_fnc_music_spawn variable that can be used to stop the function; see [Example 3](#Example_3) for its usage example.

Execution:
:   [call](call "call")

Groups:
:   [Sound](offline_stub "Category:Function Group: Sound")

### Syntax

Syntax:
:   [tracklist, delay] call BIS_fnc_music

Parameters:
:   tracklist: [Array](Array "Array") of [Strings](String "String") - (Optional, default all game musics) a list of [CfgMusic](Description.ext#CfgMusic "Description.ext") classes
:   delay: [Number](Number "Number") - (Optional, default 3) delay in seconds between tracks

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [["myMusic1", "myMusic2"], 1] <call> BIS_fnc_music; // play the two musics in a random order

Example 2:
:   [] <call> BIS_fnc_music; // play all game tracks randomly

Example 3:
:   [] <call> BIS_fnc_music;
    <private> _startingPos [=](a___b) <getPosWorld> <player>;
    <private> _timeLimit [=](a___b) <time> [+](_) 30;
    <waitUntil> { <sleep> 1; <getPosWorld> <player> <distance> _startingPos [>](a_greater_b) 50 [||](a_or_b) <time> [>](a_greater_b) _timeLimit };
    <if> ([!](__a)<isNil> "BIS_fnc_music_spawn") <then> { <terminate> BIS_fnc_music_spawn };
    <playMusic> "";

### Additional Information

See also:
:   [playMusic](playMusic "playMusic") [BIS_fnc_jukebox](BIS_fnc_jukebox "BIS fnc jukebox")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_music&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_music&oldid=351904>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sound](offline_stub "Category:Function Group: Sound")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")