From Bohemia Interactive Community

(Redirected from [Arma 3 CBRN](index "Arma 3 CBRN"))  

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Introduced with Arma 3 version 1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")

There are no engine nor scripted features to simulate Chemical Biological Radiological Nuclear (CBRN) threats, contamination, or decontamination in [Arma 3](offline_stub "Category:Arma 3").
However, the [Arma 3 Contact](Arma_3_Contact "Arma 3 Contact") expansion has added a range of gear and props to utilize in custom content as desired. This page documents a few scripted methods to set them up.

## Hoses and Filters

There are several pieces of CBRN gear (especially Facewear and Backpacks) that require scripting to visually combine correctly.
These samples only set the initial state; they will not deal with inventory changes during gameplay.
At the moment there is no vanilla module to handle this automatically. However, there's quick function to set the hoses and filters to an unit.

[unit] <call> <BIN_fnc_CBRNHoseInit>;

### Combination Unit Respirator

// visibility of the common hose segment
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [1, "a3\supplies_f_enoch\bags\data\b_cur_01_co.paa"]; // show hose segment
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [1, ""]; // hide hose segment
// visibility of a hose segment intended for the NATO APR (recommended combination)
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [2, "a3\supplies_f_enoch\bags\data\b_cur_01_co.paa"]; // show
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [2, ""]; // hide
[this](Magic_Variables#this_2) <linkItem> "G_AirPurifyingRespirator_01_nofilter_F"; // replacing a NATO APR with filter for a version without filter
// visibility of a hose segment intended for the Regulator Facepiece
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [3, "a3\supplies_f_enoch\bags\data\b_cur_01_co.paa"]; // show
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [3, ""]; // hide
// showing an insignia on the CUR
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [4, "\A3\ui_f\data\logos\bi_white_ca.paa"]; // replace the texture by any insignia texture path

### Self-Contained Breathing Apparatus

// visibility of a hose segment intended for the Regulator Facepiece (recommended combination)
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [2, "a3\supplies_f_enoch\bags\data\b_scba_01_co.paa"]; // show hose segment
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [2, ""]; // hide hose segment
// visibility of a hose segment intended for the NATO APR
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [1, "a3\supplies_f_enoch\bags\data\b_scba_01_co.paa"]; // show
(<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [1, ""]; // hide

### Common Combinations

| Item(s) | Preview | Classes | Sample Code |
| --- | --- | --- | --- |
| * Combination Unit Respirator * APR [NATO] | * [CUR with NATO APR attached](offline_stub "CUR with NATO APR attached")  CUR with NATO APR attached | ``` B_CombinationUnitRespirator_01_F G_AirPurifyingRespirator_01_F ``` | (<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [1, "a3\supplies_f_enoch\bags\data\b_cur_01_co.paa"]; (<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [2, "a3\supplies_f_enoch\bags\data\b_cur_01_co.paa"]; [this](Magic_Variables#this_2) <linkItem> "G_AirPurifyingRespirator_01_nofilter_F"; |
| * Self-Contained Breathing Apparatus * Regulator Facepiece | * [SCBA with Regulator Facepiece attached](offline_stub "SCBA with Regulator Facepiece attached")  SCBA with Regulator Facepiece attached | ``` B_SCBA_01_F G_RegulatorMask_F ``` | (<backpackContainer> [this](Magic_Variables#this_2)) <setObjectTexture> [2, "a3\supplies_f_enoch\bags\data\b_scba_01_co.paa"]; |

Other combinations are possible, but not all of them would be ideal in the real world:

* CUR + Regulator Facepiece should work (though only the SCBA part contained within, not the PAPR).
* SCBA + NATO APR should work, but is not intended.
* NATO / CSAT APRs can of course be worn without any Backpack (filters attached).
* The Regular Facepiece should not be worn without Backpack.
* The CSAT APR does not need and was not designed to connect to the SCBA / CUR (As CSAT Combat Fatigue has already built-in "air-conditioning" units, and wearing both of Fatigue and APR is canonically CBRN-protected [Source](https://forums.bohemia.net/forums/topic/223445-contact-expansion-asset-feedback/?tab=comments#comment-3358042)).

## Facewear Overlays

There are simply 2D IGUI overlays available for the various relevant Facewear items. You can show these by script:

"YourLayerName" <cutRsc> ["RscCBRN_APR", "PLAIN", -1, <false>]; // overlay on
"YourLayerName" <cutText> ["", "PLAIN"]; // overlay off

| Item(s) | Preview | Class(es) | Overlay Class |
| --- | --- | --- | --- |
| * APR [NATO] | * [APR [NATO]](offline_stub "APR [NATO]")  APR [NATO] | ``` G_AirPurifyingRespirator_01_F G_AirPurifyingRespirator_01_nofilter_F (protected scope) ``` | ``` "RscCBRN_APR" ``` |
| * APR (Black) [CSAT] * APR (Olive) [CSAT] * APR (Sand) [CSAT] | * [APR (Black) [CSAT]](offline_stub "APR (Black) [CSAT]")  APR (Black) [CSAT] * [APR (Olive) [CSAT]](offline_stub "APR (Olive) [CSAT]")  APR (Olive) [CSAT] * [APR (Sand) [CSAT]](offline_stub "APR (Sand) [CSAT]")  APR (Sand) [CSAT] | ``` G_AirPurifyingRespirator_02_black_F G_AirPurifyingRespirator_02_olive_F G_AirPurifyingRespirator_02_sand_F ``` | ``` "RscCBRN_APR_02" ``` |
| * Regulator Facepiece | * [Regulator Facepiece](offline_stub "Regulator Facepiece")  Regulator Facepiece | ``` G_RegulatorMask_F ``` | ``` "RscCBRN_Regulator" ``` |
| ``` Blindfold (Black) Blindfold (White) ``` | * [Blindfold (Black)](offline_stub "Blindfold (Black)")  Blindfold (Black) * [Blindfold (White)](offline_stub "Blindfold (White)")  Blindfold (White) | ``` G_Blindfold_01_black_F G_Blindfold_01_white_F ``` | ``` "RscBlindfold" ``` |

## Chemical Detector

While ultimately not used in the Contact campaign, there is a Chemical Detector variant (uncovered - ChemicalDetector_01_watch_F) that can occupy the watch inventory slot, and use scripted hooks to display a threat value and time.
When in the player's watch slot, the "Show watch" key (`O` by default) can be used to show or toggle it on-screen.

* [![Chemical Detector](/wikidata/images/thumb/5/5b/Contact_Chemical_Detector.jpg/120px-Contact_Chemical_Detector.jpg)](offline_stub "Chemical Detector")

  Chemical Detector
* [![Chemical Detector IGUI](/wikidata/images/thumb/1/15/Contact_Chemical_Detector_IGUI.jpg/120px-Contact_Chemical_Detector_IGUI.jpg)](offline_stub "Chemical Detector IGUI")

  Chemical Detector IGUI

"YourLayerName" <cutRsc> ["RscWeaponChemicalDetector", "PLAIN", 1, <false>]; // IGUI display on
"YourLayerName" <cutText> ["", "PLAIN"]; // IGUI display off
// fetching useful UI controls
<private> _ui [=](a___b) <uiNamespace> <getVariable> "RscWeaponChemicalDetector";
<private> _obj [=](a___b) _ui <displayCtrl> 101;
_obj <ctrlAnimateModel> ["Threat_Level_Source", 0.5, <true>]; // display a threat level (value between 0.00 and 9.99)
_obj <ctrlShow> <false>; // hide the detector when desired

## Decon Showers

The regular and large Decon Showers have 3DEN attributes to control their initial state:

* *Turn on sprinklers*: starting the VFX / SFX from the scenario start
* *Disable user action*: removing the player ability to toggle the sprinklers during gameplay

Alternatively there are the following scripts:

[[this](Magic_Variables#this_2), 1.5, 9] <spawn> <BIN_fnc_deconShowerAnim>; // start the regular Decon Shower (use these values)
[[this](Magic_Variables#this_2), 5.4, 4, 2, <true>] <spawn> <BIN_fnc_deconShowerAnimLarge>; // start the large Decon Shower (use these values)
[[this](Magic_Variables#this_2)] <call> <BIN_fnc_deconShowerAnimStop>; // stop either type of Decon Shower
[this](Magic_Variables#this_2) <setVariable> ["BIN_deconshower_disableAction", <true>]; // disables the user actions on either type of Decon Shower
<private> _state [=](a___b) _deconShower <animationSourcePhase> "valve_source"; // detecting whether either type of Decon Shower is on / off (1 / 0)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_CBRN&oldid=369523>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Introduced with Arma 3 version 1.94](offline_stub "Category:Introduced with Arma 3 version 1.94")