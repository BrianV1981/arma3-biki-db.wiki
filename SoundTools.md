From Bohemia Interactive Community

(Redirected from [SoundTools](index "SoundTools"))  

Categories: [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")[Arma 2: Official Tools](offline_stub "Category:Arma 2: Official Tools")[Arma 3: Official Tools](offline_stub "Category:Arma 3: Official Tools")

### Basic information

Author:
:   [Bohemia Interactive](offline_stub "Category:Projects")

Compatibility:
:   [Armed Assault](offline_stub "Category:ArmA: Armed Assault"), [Arma 2](offline_stub "Category:Arma 2") and [Arma 3](offline_stub "Category:Arma 3")

Download:
:   Included in [BI Tools](BI_Tools "BI Tools"), [BI Tools 2](BI_Tools_2 "BI Tools 2"), [BI Tools 2.5](BI_Tools_2.5 "BI Tools 2.5") and [part of Arma 3 Tools package on Steam](http://store.steampowered.com/app/233800/)

### Description

Description:
:   SoundTools allow to convert various sound formats used by Bohemia Interactive's games and also create information necessary for lip sync.

### Usage

Line call:
:   WaveToLip.exe source_file  
    WaveToWSS.exe options source_file

Options:
:   8b deltapack

    * -d8

    4b deltapack (voice)

    * -d4

    play the sound instead converting it

    * -play

### Licenses

Licensing:
:   [Bohemia Interactive End User License Agreement](End_User_License_Agreement_for_BI_s_Tools "End User License Agreement for BI's Tools")

See also:
:   [Sound Tools Manual](Sound_Tools_Manual "Sound Tools Manual"), [Wave2Lip](Wave2Lip "Wave2Lip"), [WSSDecoder](WSSDecoder "WSSDecoder"), [WaveToWss](WaveToWss "WaveToWss")

### Additional information

WaveToLip is an application that generates a lip files (*.lip) from wav, ogg or wss audio files supported by RV engine.

A lip file accompanies a sound file meant for spoken words in a mission. The file lip-syncs the month of the charter to the spoken words in a sound file. It shares the same name of the sound file and must be in the same folder.

**Example:**

talking1.ogg

talking1.lip

talking2.ogg

talking2.lip

**NOTE:**

ogg files are actually sound files encoded with the Ogg Vorbis codec developed by Xiphophorus software

wss files are proprietary BI sound files created by WaveToSSS. Wss files are optimal for the engine except a long audio that needs to be streamed - for that ogg format is best.

To use, simply drag a 16-bit mono aduio file into the WaveToLip.exe. It will then generate the lip file to the same directory/folder as the source audio files.

**Tip:**

Add a short-cut of the WavToLip program to Windows Send To folder (C:\Documents and Settings\<your user name>\SendTo ). This will let you simply right click on a supported audio file wav and select "send to" and WaveToLip.

Retrieved from "<https://community.bistudio.com/wiki?title=Sound_Tools&oldid=336721>"

[Categories](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Official Tools](offline_stub "Category:ArmA: Armed Assault: Official Tools")
* [Arma 2: Official Tools](offline_stub "Category:Arma 2: Official Tools")
* [Arma 3: Official Tools](offline_stub "Category:Arma 3: Official Tools")