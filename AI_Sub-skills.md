From Bohemia Interactive Community

(Redirected from [AI Sub-skills](index "AI Sub-skills"))  

Category: [AI](Category_AI "Category:AI")

ⓘ

Some information on this page were not confirmed by Bohemia Interactive!

[![](/wikidata/images/thumb/a/a5/AI_skill_and_level.png/300px-AI_skill_and_level.png)](File_AI_skill_and_level.png)

AI skill/level/final skill

## AI Skill

The AI is characterized by a set of [sub-skills](#Sub-Skills).
The [final AI skill](skillFinal "skillFinal") is unfluenced by [several factors](#Changing_AI_Skill).
Additionally each sub-skill is then interpolated with the values set in CfgAISkill.

## Changing AI Skill

### Players

[![](/wikidata/images/thumb/e/e8/A3_AISkill_Options.jpg/300px-A3_AISkill_Options.jpg)](File_A3_AISkill_Options.jpg)

Difficulty Menu

* As player one can only influence AI skill by changing the global skill settings **Skill** and **Precision**. One has also the option to choose one of the default **AI Levels**.
  + Skill: Influences multiple sub-skills related to the AIs "intelligence". If the value is set too low, the AI will be dumb.
  + Precision: Influences sub-skills related to AIs precision. If the value is set too high, the AI will have a super human precision. Lower values result mostly in interesting fire fights.

ⓘ

Changing the AI difficulty settings during a scenario will have no effect until the scenario is restarted.

### Scenario Designers

[![](/wikidata/images/thumb/f/f9/A3_AISkill_EdenEditor.jpg/300px-A3_AISkill_EdenEditor.jpg)](File_A3_AISkill_EdenEditor.jpg)

Skill setting in [Eden Editor](Category_Eden_Editor "Category:Eden Editor")

* A scenario designer has four ways to influence the AI skill:
  + By changing the skill slider in [Eden Editor](Eden_Editor__Object#Attributes "Eden Editor: Object") for each individual unit.
  + By using functions like [BIS_fnc_EXP_camp_setSkill](BIS_fnc_EXP_camp_setSkill "BIS fnc EXP camp setSkill") or [BIS_fnc_EXP_camp_dynamicAISkill](BIS_fnc_EXP_camp_dynamicAISkill "BIS fnc EXP camp dynamicAISkill") to set the skill of multiple AI entities at once.
  + By using commands like [setSkill](setSkill "setSkill").
  + By using the **Set Skill** module which allows to change the skill of AI entities for example when a trigger was activated.

### Modders

* A modder can influence the AI skill by overwriting [CfgAISkill](#CfgAISkill).

### Server Admins

* Server admins can change the AI skill by changing the **aiLevelPreset** config parameter found in server config. See [Arma 3 Server Profile](server.armaprofile#Arma_3 "server.armaprofile") for more information.

## Sub-Skills

Sub-skills are a set of parameters ultimately defining the individual AI unit performance in the game.

| Sub-Skill | Effect | Influence |
| --- | --- | --- |
| aimingAccuracy | * Affects how well the AI can lead a target * Affects how accurately the AI estimate range and calculates bullet drop * Affects how well the AI compensates for weapon dispersion * Affects how much the AI will know to compensate for recoil * Affects how certain the AI must be about its aim on target before opening fire | * Higher value means the AI can lead a target better * Higher value means the Ai can estimate range and calculate bullet drop more precicely * Higher value means the AI can compensate weapon dispersion better * Higher value means the AI can control the recoil better * Higher value means the AI needs to now less to open up fire |
| aimingSpeed | * Affects how quickly the AI can rotate and stabilize its aim | * Higher value means the AI can rotate and stabilize its aim faster |
| commanding | * Affects how quickly recognized targets are shared with the group | * Higher value means the AI can report targets faster |
| courage | * Affects unit's subordinates' morale | * Higher value means the AI has got more courage |
| endurance | * *Disabled in Arma 3* | * *Disabled* |
| general | * Raw "Skill", value is distributed to sub-skills unless defined otherwise. Affects the AI's decision making. | * ? |
| reloadSpeed | * Affects the delay between switching or reloading a weapon | * Higher value means the AI can switch or reload weapons faster |
| spotDistance | * Affects the AI ability to spot targets within it is visual or audible range * Affects the accuracy of the information | * Higher value means the AI is better at spotting targets * Higher value means the AI will collect information about targets more precisely |
| spotTime | * Affects how quick the AI react to death, damage or observing an enemy | * Higher value means the AI will react faster to death, damage or enemies |
| aimingShake | * Affects how steadily the AI can hold a weapon | * Higher value means the AI will be more precise |

## CfgAISkill

CfgAISkill is a set of arrays, related to [Sub-Skills](#Sub-Skills), defining the interpolation curve of each of the sub-skill.
They can be changed by a mod for example.

### Example

[![](/wikidata/images/thumb/b/b0/CfgAISkill.jpg/300px-CfgAISkill.jpg)](File_CfgAISkill.jpg)

Interpolation with vanilla A3 CfgAISkill

In { w, x, y, z } value from (w,y) gets interpolated into (x,z)

* `spotDistance[] = { 0, 0.2, 1, 0.4 };`
  + Value in a range **0-1** will change into value in a range 0.2-0.4.
* _unit <setSkill> ["spotDistance", 0.5];
  + Results in _unit <skill> "spotDistance" returning *0.3*

ⓘ

More than 2 pairs of defining values can be used (minimum is 2 pairs).
The values are used to interpolate on run-time, so even after setting sub-skill by script command it will be interpolated and bound by this array.

### Arma 3 Defaults

#### Table

| Sub-Skill | minInputSkillLimit (w) | resultingSubSkillLowerBoundary (x) | maxInputSkillLimit (y) | resultingSubSkillLowerBoundary (z) |
| --- | --- | --- | --- | --- |
| aimingAccuracy | 0 | 0 | 1 | 1 |
| aimingShake | 0 | 0 | 1 | 1 |
| aimingSpeed | 0 | 0.5 | 1 | 1 |
| commanding | 0 | 0 | 1 | 1 |
| courage | 0 | 0 | 1 | 1 |
| endurance | 0 | 0 | 1 | 1 |
| general | 0 | 0 | 1 | 1 |
| reloadSpeed | 0 | 0 | 1 | 1 |
| spotDistance | 0 | 0 | 1 | 1 |
| spotTime | 0 | 0 | 1 | 1 |

#### Config

Show text

```
aimingAccuracy[] = { 0, 0, 1, 1 };
aimingShake[] = { 0, 0, 1, 1 };
aimingSpeed[] = { 0, 0.5, 1, 1 };
commanding[] = { 0, 0, 1, 1 };
courage[] = { 0, 0, 1, 1 };
endurance[] = { 0, 0, 1, 1 }; // disabled in Arma 3
general[] = { 0, 0, 1, 1 };
reloadSpeed[] = { 0, 0, 1, 1 };
spotDistance[] = { 0, 0, 1, 1 };
spotTime[] = { 0, 0, 1, 1 };
```

## Related Commands

* [skill](skill "skill")
* [setSkill](setSkill "setSkill")
* [skillFinal](skillFinal "skillFinal")
* [allowFleeing](allowFleeing "allowFleeing")

## External Links

* [BIS Forums AI Skill](https://forums.bohemia.net/forums/topic/219929-the-mystical-skillfinal-formula-reverse-engineering-it/)
* [AI Facts & Myths Compilation List](https://forums.bohemia.net/forums/topic/223493-ai-facts-myths-compilation-list/)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_AI_Skill&oldid=364214>"

[Category](Special_Categories "Special:Categories"):

* [AI](Category_AI "Category:AI")