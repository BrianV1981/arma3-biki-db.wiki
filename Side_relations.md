From Bohemia Interactive Community

(Redirected from [Side relations](index "Side relations"))  

Category: [Scripting Topics](offline_stub "Category:Scripting Topics")

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

This page deals with all **Arma 3** sides, which has more than previous games. See the [Side](Side "Side") page to see previous titles' available sides.

Also:

* [west](west "west") = [blufor](blufor "blufor")
* [east](east "east") = [opfor](opfor "opfor")
* [resistance](resistance "resistance") = [independent](independent "independent")

## Sides Relations

ⓘ

Extraction script can be found on the [Biki Export Scripts](Biki_Export_Scripts#Side_Relations "Biki Export Scripts") page.

### Sides Friendship

Helper function: [BIS_fnc_sideIsFriendly](BIS_fnc_sideIsFriendly "BIS fnc sideIsFriendly")

| ↓ is friendly to → | [east](east "east") | [west](west "west") | [resistance](resistance "resistance") | [civilian](civilian "civilian") | [sideAmbientLife](sideAmbientLife "sideAmbientLife") | [sideUnknown](sideUnknown "sideUnknown") | [sideEnemy](sideEnemy "sideEnemy") | [sideFriendly](sideFriendly "sideFriendly") | [sideEmpty](sideEmpty "sideEmpty") | [sideLogic](sideLogic "sideLogic") |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [east](east "east") | Checked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [west](west "west") | Unchecked | Checked | Checked | Checked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [resistance](resistance "resistance") | Unchecked | Checked | Checked | Checked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [civilian](civilian "civilian") | Unchecked | Checked | Checked | Checked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [sideAmbientLife](sideAmbientLife "sideAmbientLife") | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [sideUnknown](sideUnknown "sideUnknown") | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [sideEnemy](sideEnemy "sideEnemy") | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [sideFriendly](sideFriendly "sideFriendly") | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [sideEmpty](sideEmpty "sideEmpty") | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |
| [sideLogic](sideLogic "sideLogic") | Checked | Checked | Checked | Checked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked |

### Sides Enmity

Helper function: [BIS_fnc_sideIsEnemy](BIS_fnc_sideIsEnemy "BIS fnc sideIsEnemy")

| ↓ is enemy to → | [east](east "east") | [west](west "west") | [resistance](resistance "resistance") | [civilian](civilian "civilian") | [sideAmbientLife](sideAmbientLife "sideAmbientLife") | [sideUnknown](sideUnknown "sideUnknown") | [sideEnemy](sideEnemy "sideEnemy") | [sideFriendly](sideFriendly "sideFriendly") | [sideEmpty](sideEmpty "sideEmpty") | [sideLogic](sideLogic "sideLogic") |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [east](east "east") | Unchecked | Checked | Checked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [west](west "west") | Checked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [resistance](resistance "resistance") | Checked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [civilian](civilian "civilian") | Checked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [sideAmbientLife](sideAmbientLife "sideAmbientLife") | Checked | Checked | Checked | Checked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [sideUnknown](sideUnknown "sideUnknown") | Checked | Checked | Checked | Checked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [sideEnemy](sideEnemy "sideEnemy") | Checked | Checked | Checked | Checked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [sideFriendly](sideFriendly "sideFriendly") | Checked | Checked | Checked | Checked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [sideEmpty](sideEmpty "sideEmpty") | Checked | Checked | Checked | Checked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |
| [sideLogic](sideLogic "sideLogic") | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Unchecked | Checked | Unchecked | Unchecked | Unchecked |

## Change Relations

* You can set which sides [resistance](resistance "resistance") is friendly/enemy to in the mission editor (click on the Intel box).
* Everyone is friendly toward [civilians](civilian "civilian"). Civilians AI have a total impunity and can kill any enemy without retaliation (same as [captive](captive "captive") units).
* You can use the [setFriend](setFriend "setFriend") command to set relations between any sides (even [east](east "east") and [west](west "west")).

// will make east friendly to west and vice versa
<east> <setFriend> [<west>, 1];
<west> <setFriend> [<east>, 1];

### One Way Hostility

Using the [setCaptive](setCaptive "setCaptive") command allows you to stop enemy units to fire on the target unit.

_soldier <setCaptive> <true>; // _soldier can shoot at enemy but enemy will not return fire

You can re-activate hostility by canceling captive status.

_soldier <setCaptive> <false>; // _soldier will be shot at again by enemy units

### Two Way Hostility With Civilians

To make a civilian a potential target to other sides, you can either:

* make the civilian a renegade by using the [addRating](addRating "addRating") command. This will make him a [renegade](sideEnemy "sideEnemy"), meaning an enemy to everyone including other civilians.

_civilian <addRating> -10000; // this will cause sides to shoot civilian, but not civilian to shoot back - for that, use setFriend

ⓘ

The [renegade](sideEnemy "sideEnemy") rating threshold is *below* -2000 (e.g -2001, -5000 etc).

* make the civilian [join](join "join") an enemy group, e.g [east](east "east"):

  <private> _eastGroup [=](a___b) <createGroup> <east>;
  [_civilian] <joinSilent> _eastGroup;

### Set in the Editor

1. Group your civilians with an [east](east "east") leader
2. Delete the [east](east "east") leader on mission load:
   * Put <deleteVehicle> [this](Magic_Variables#this_2) in the officer's initialisation field.
   * Alternatively, set the **[probability of presence](Eden_Editor__System#Attributes "Eden Editor: System")** slider of the officer to **zero**.
3. On mission start, the [east](east "east") leader will not be here but the [civilians](civilian "civilian") will be on the [east](east "east") side.

Retrieved from "<https://community.bistudio.com/wiki?title=Side_Relations&oldid=341425>"

[Category](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")