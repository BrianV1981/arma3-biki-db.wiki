From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Return particle params of CfgCloudlets class.

Execution:
:   [call](call "call")

Groups:
:   [Systems](offline_stub "Category:Function Group: Systems")

### Syntax

Syntax:
:   [cfgCloudletClass] call BIS_fnc_getCloudletParams

Parameters:
:   cfgCloudletClass: [String](String "String") - wanted class in cfgCloudlets

Return Value:
:   [Array](Array "Array") - format [[setParticleParams](setParticleParams "setParticleParams"), [setParticleRandom](setParticleRandom "setParticleRandom"), [setDropInterval](setDropInterval "setDropInterval")]  
    Show format

    ```
    [
    	[
    		[particleShape, particleFSNtieth, particleFSIndex, particleFSFrameCount, particleFSLoop],
    		animationName,
    		particleType,
    		timerPeriod,
    		lifeTime,
    		position,
    		moveVelocity,
    		rotationVelocity,
    		weight,
    		volume,
    		rubbing,
    		size,
    		color,
    		animationSpeed,
    		randomDirectionPeriod,
    		randomDirectionIntensity,
    		onTimerScript,
    		beforeDestroyScript,
    		"",
    		angle,
    		onSurface,
    		bounceOnSurface,
    		emissiveColor
    	],
    	[
    		lifeTimeVar,
    		positionVar,
    		moveVelocityVar,
    		rotationVelocityVar,
    		sizeVar,
    		colorVar,
    		randomDirectionPeriodVar,
    		randomDirectionIntensityVar,
    		angleVar,
    		bounceOnSurfaceVar
    	],
    	interval
    ```

    ]

    [↑ Back to spoiler's top](#bikisp69c200039491c)

### Examples

Example 1:
:   ["AmmoLightSmokeParticles"] <call> BIS_fnc_getCloudletParams;

### Additional Information

See also:
:   [Arma 3: Particle Effects](Arma_3__Particle_Effects "Arma 3: Particle Effects") [setParticleParams](setParticleParams "setParticleParams") [setParticleRandom](setParticleRandom "setParticleRandom") [setDropInterval](setDropInterval "setDropInterval") [drop](drop "drop")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_getCloudletParams&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_getCloudletParams&oldid=349529>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Systems](offline_stub "Category:Function Group: Systems")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")