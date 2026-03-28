From Bohemia Interactive Community

(Redirected from [Arma 3 Suppression](index "Arma 3 Suppression"))  

Categories: [AI](offline_stub "Category:AI")[Arma 3](offline_stub "Category:Arma 3")

* AI which is under fire becomes suppressed and its aim deteriorates. The speed of AI's recovery from the suppression is based on AI's Courage skill. AI with final skill close to 1.0 recovers almost immediately (doesn't suffer much suppression). Conversely just few shots around a 0.2 skilled AI should disturb its aiming for a longer period (up to ~12s).
* When planning a path, the AI will try to avoid beaten zones and areas that are visibly within enemy's fire sectors
* When suppressed, the AI will try to use smoke grenades to hide their position

There is an Event Handler for suppression events: [Arma 3: Event Handlers - Suppressed](Arma_3__Event_Handlers#Suppressed "Arma 3: Event Handlers").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") Hand grenades can be used for suppression.
When thrown grenade is detected near an enemy unit, the unit may shout a warning and attempt a defensive action. The EH will also trigger for this unit.

The 2 new config parameters for suppression for hand grenades are:

* suppressionRadiusGrenadeClose (default: 5, use -1 to disable)
* dangerRadiusGrenadeClose (default: 3, use -1 to disable)

Hand grenades should have 'explosive' > 0 for them to be considered dangerous.

## See Also

* [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire")
* [doSuppressiveFire](doSuppressiveFire "doSuppressiveFire")
* [getSuppression](getSuppression "getSuppression")
* [setSuppression](setSuppression "setSuppression")
* [suppressFor](suppressFor "suppressFor")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Suppression&oldid=377989>"

[Categories](offline_stub "Special:Categories"):

* [AI](offline_stub "Category:AI")
* [Arma 3](offline_stub "Category:Arma 3")