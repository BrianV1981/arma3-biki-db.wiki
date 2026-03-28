From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Returns the timeline interp mode index.

Execution:
:   [call](call "call")

Groups:
:   [Timeline](offline_stub "Category:Function Group: Timeline")

### Syntax

Syntax:
:   [timeline] call BIS_fnc_timeline_getInterpMode

Parameters:
:   timeline: [Object](Object "Object") - the timeline object

Return Value:
:   [Number](Number "Number") - can return:

    * 0 - Linear
    * 1 - Cubic
    * 2 - EaseIn
    * 3 - EaseOut
    * 4 - EaseInOut
    * 5 - Hermite
    * 6 - Berp
    * 7 - BounceIn
    * 8 - BounceOut
    * 9 - BounceInOut
    * 10 - QuinticIn
    * 11 - QuinticOut
    * 12 - QuinticInOut
    * 13 - ElasticIn
    * 14 - ElasticOut
    * 15 - ElasticInOut

### Examples

Example 1:
:   <private> _interpolationMode [=](a___b) [timeline] <call> BIS_fnc_timeline_getInterpMode;

### Additional Information

See also:
:   [BIS_fnc_timeline_deleted](BIS_fnc_timeline_deleted "BIS fnc timeline deleted") [BIS_fnc_timeline_cleanup](BIS_fnc_timeline_cleanup "BIS fnc timeline cleanup") [BIS_fnc_timeline_finish](BIS_fnc_timeline_finish "BIS fnc timeline finish") [BIS_fnc_timeline_getAlpha](BIS_fnc_timeline_getAlpha "BIS fnc timeline getAlpha") [BIS_fnc_timeline_getCurrentTime](BIS_fnc_timeline_getCurrentTime "BIS fnc timeline getCurrentTime") [BIS_fnc_timeline_getLength](BIS_fnc_timeline_getLength "BIS fnc timeline getLength") [BIS_fnc_timeline_getPlayFromStart](BIS_fnc_timeline_getPlayFromStart "BIS fnc timeline getPlayFromStart") [BIS_fnc_timeline_getPlayRate](BIS_fnc_timeline_getPlayRate "BIS fnc timeline getPlayRate") [BIS_fnc_timeline_getPlayTime](BIS_fnc_timeline_getPlayTime "BIS fnc timeline getPlayTime") [BIS_fnc_timeline_getPosition](BIS_fnc_timeline_getPosition "BIS fnc timeline getPosition") [BIS_fnc_timeline_getSimulatedCurves](BIS_fnc_timeline_getSimulatedCurves "BIS fnc timeline getSimulatedCurves") [BIS_fnc_timeline_getStopTime](BIS_fnc_timeline_getStopTime "BIS fnc timeline getStopTime") [BIS_fnc_timeline_getTimeLeft](BIS_fnc_timeline_getTimeLeft "BIS fnc timeline getTimeLeft") [BIS_fnc_timeline_init](BIS_fnc_timeline_init "BIS fnc timeline init") [BIS_fnc_timeline_isFinished](BIS_fnc_timeline_isFinished "BIS fnc timeline isFinished") [BIS_fnc_timeline_isLooping](BIS_fnc_timeline_isLooping "BIS fnc timeline isLooping") [BIS_fnc_timeline_isPaused](BIS_fnc_timeline_isPaused "BIS fnc timeline isPaused") [BIS_fnc_timeline_isPlaying](BIS_fnc_timeline_isPlaying "BIS fnc timeline isPlaying") [BIS_fnc_timeline_play](BIS_fnc_timeline_play "BIS fnc timeline play") [BIS_fnc_timeline_setInterpMode](BIS_fnc_timeline_setInterpMode "BIS fnc timeline setInterpMode") [BIS_fnc_timeline_setLength](BIS_fnc_timeline_setLength "BIS fnc timeline setLength") [BIS_fnc_timeline_setLoop](BIS_fnc_timeline_setLoop "BIS fnc timeline setLoop") [BIS_fnc_timeline_setPause](BIS_fnc_timeline_setPause "BIS fnc timeline setPause") [BIS_fnc_timeline_setPlayRate](BIS_fnc_timeline_setPlayRate "BIS fnc timeline setPlayRate") [BIS_fnc_timeline_setPosition](BIS_fnc_timeline_setPosition "BIS fnc timeline setPosition") [BIS_fnc_timeline_simulateCurves](BIS_fnc_timeline_simulateCurves "BIS fnc timeline simulateCurves") [BIS_fnc_timeline_stop](BIS_fnc_timeline_stop "BIS fnc timeline stop") [BIS_fnc_timeline_tick](BIS_fnc_timeline_tick "BIS fnc timeline tick") [BIS_fnc_timeline_setReverse](BIS_fnc_timeline_setReverse "BIS fnc timeline setReverse") [BIS_fnc_timeline_isReverse](BIS_fnc_timeline_isReverse "BIS fnc timeline isReverse")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_timeline_getInterpMode&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_timeline_getInterpMode&oldid=348440>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Timeline](offline_stub "Category:Function Group: Timeline")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")