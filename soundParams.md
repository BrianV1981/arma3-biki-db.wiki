From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

Hover & click on the images for description

### Description

Description:
:   Returns various params for the given sound

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   soundParams id

Parameters:
:   id: [Number](Number "Number") - id returned by [playSoundUI](playSoundUI "playSoundUI") and [playSound3D](playSound3D "playSound3D") commands, -1 to return all currently playing ids

Return Value:
:   * *id* != -1: [Array](Array "Array") with [path, curPos, length, time, volume]
      + path: [String](String "String") - the path to the played sound file
      + curPos: [Number](Number "Number") - current play position in 0...1 range
      + length: [Number](Number "Number") - total sound duration in seconds
      + time: [Number](Number "Number") - time passed since the start of playback
      + volume: [Number](Number "Number") - playback volume
      + [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") loop: [Boolean](Boolean "Boolean") - [true](true "true") if the sound is looping
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") *id* == -1: [Array](Array "Array") with [sid1, sid2, sid3..., sidn], where sid is sound id returned by [playSoundUI](playSoundUI "playSoundUI") and [playSound3D](playSound3D "playSound3D")

### Examples

Example 1:
:   <private> _params [=](a___b) soundParams 10;

Example 2:
:   Wait for sound to end:

    <private> _sound [=](a___b) <playSound3D> ["A3\Sounds_F\sfx\blip1.wss", <player>];
    <waitUntil> { soundParams _sound <isEqualTo> [] };

### Additional Information

See also:
:   [playSoundUI](playSoundUI "playSoundUI") [playSound3D](playSound3D "playSound3D") [stopSound](stopSound "stopSound")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=soundParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=soundParams&oldid=377672>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")