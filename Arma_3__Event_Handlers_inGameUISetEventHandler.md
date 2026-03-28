From Bohemia Interactive Community

Category: [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

In Game UI Event Handlers trigger when user scrolls or activates in game action menu. Additionally a [Boolean](Boolean "Boolean") or [Nothing](Nothing "Nothing") is expected to be returned by the assigned code. If the assigned EH code returns [true](true "true"), default engine action is overridden. For all other available EHs see the [main page](Arma_3__Event_Handlers "Arma 3: Event Handlers").

⚠

Arguments were introduced with [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50").

## Related Commands

* [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler")

## Examples

<inGameUISetEventHandler> ["Action", "hint 'Lights, Camera, Action!'"]; // add EH
<inGameUISetEventHandler> ["Action", ""]; // remove EH

## Events

| Class | Description | Arguments - since [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50") |
| --- | --- | --- |
| PrevAction | Triggers on mouse wheel scroll up. | <params> ["_target", "_caller", "_index", "_name", "_text", "_priority", "_showWindow", "_hideOnUse", "_shortcut", "_visibility", "_eventName"];     * [Object](Object "Object") - target object to which action is attached * [Object](Object "Object") - caller object, basically [player](player "player") * [Number](Number "Number") - index of the action in action menu (0 - top most) * [String](String "String") - engine based action name ("User" for user added actions) * [String](String "String") - [localized](localize "localize") action plain text as seen by the caller * [Number](Number "Number") - action *priority* value * [Boolean](Boolean "Boolean") - action *showWindow* value * [Boolean](Boolean "Boolean") - action *hideOnUse* value * [String](String "String") - action *shortcut* name or "" * [Boolean](Boolean "Boolean") - action menu visibility (on first scroll or action press the menu is still invisible, so no action is performed, only menu is shown) * [String](String "String") - EH event name |
| Action | Triggers on action key press. |
| NextAction | Triggers on mouse wheel scroll down. |

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Event_Handlers/inGameUISetEventHandler&oldid=329058>"

[Category](offline_stub "Special:Categories"):

* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")