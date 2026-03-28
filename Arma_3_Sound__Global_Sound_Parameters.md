From Bohemia Interactive Community

(Redirected from [Arma 3 Sound: Global Sound Parameters](index "Arma 3 Sound: Global Sound Parameters"))  

Category: [Arma 3: Sound](offline_stub "Category:Arma 3: Sound")

Definition of default sound properties, which are applied on every sound if not overridden by custom definition within [SoundSet](Arma_3__Sound__SoundSet "Arma 3: Sound: SoundSet").

Configured in the base class **CfgSoundGlobals**.

| Parameter | Unit/Values | Default | Description |
| --- | --- | --- | --- |
| defaultDistanceFilter | class name | N/A | global [Distance filter](Arma_3__Sound__Filters "Arma 3: Sound: Filters"), used on every sound unless specified differently in the soundSet (meaning vehicles which do not yet have soundSet configuration always are filtered by the defaultDistanceFilter) |
| defaultSound3DProcessingType | class name | N/A | global [Sound Processing Type](Arma_3__Sound__Processing_Types "Arma 3: Sound: Processing Types") |
| defaultVolumeCurve | class name | N/A | global amplitude [attenuation curve](Arma_3__Sound__Sound_Curves "Arma 3: Sound: Sound Curves") |
| defaultWeaponVolumeCurve | class name | N/A | global amplitude [attenuation curve](Arma_3__Sound__Sound_Curves "Arma 3: Sound: Sound Curves") for weapons shooting |
| defaultLFEVolumeCurve | class name | N/A | global LFE (subwoofer) amplitude [attenuation curve](Arma_3__Sound__Sound_Curves "Arma 3: Sound: Sound Curves") |
| OldConfigurationVolumeFactor | float (0..n) or [dBFS] | db0 | volume attenuation of sounds which are configured using the old way (not [SoundSets](Arma_3__Sound__SoundSet "Arma 3: Sound: SoundSet")) |
| defaultSpatialityRange | [m] | 0 | [innerRadius](https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.x3daudio.x3daudio_emitter(v=vs.85).aspx) value - distance, where signal starts bleeding into "opposite" channels |
| defaultSpatialityRangeAngle | [radians] (0..pi/4) | 0.785 (pi/4) | [innerRadiusAngle](https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.x3daudio.x3daudio_emitter(v=vs.85).aspx) |

```
class CfgSoundGlobals
{
	defaultDistanceFilter = "defaultDistanceFreqAttenuationFilter";
	defaultVolumeCurve = "defaultAmpAttenuationCurve";
	defaultWeaponVolumeCurve = "defaultWeaponAmpAttenuationCurve";
	defaultLFEVolumeCurve = "defaultLFECurve";
	defaultSound3DProcessingType = "default3DProcessingType";
	defaultSpatialityRange = 0.005;
	defaultSpatialityRangeAngle = 0.785; // pi/4
	OldConfigurationVolumeFactor = db-4;
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Sound:_Global_Sound_Parameters&oldid=376712>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Sound](offline_stub "Category:Arma 3: Sound")