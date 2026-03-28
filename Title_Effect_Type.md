From Bohemia Interactive Community

Category: [Reference Lists](offline_stub "Category:Reference Lists")

A Title Effect Type is a [String](String "String") parameter that is required by a few scripting commands.
The commands are used to display custom GUI elements on the front end or the back end.

Six [commands](offline_stub "Category:Scripting Commands") use this parameter:

:   | cut* commands | title* commands |
    | --- | --- |
    | * [cutObj](cutObj "cutObj") * [cutRsc](cutRsc "cutRsc") * [cutText](cutText "cutText") | * [titleObj](titleObj "titleObj") * [titleRsc](titleRsc "titleRsc") * [titleText](titleText "titleText") |

:   ⓘ

    The main difference between these commands is that title* commands can only have a single effect on a single title layer, whereas the cut* ones allow to have multiple effects on multiple cut layers.  
    If a layer is not specified, the cut effects will be defaulted to layer 0.

The **Title Effect** simply tells the game engine how to display the object, resource, or text that is passed to the command.
If plain text is given, it is always white with a black shadow and horizontally centered.
The different effects are described below - the effects may vary if a black or white 'curtain' is currently visible or not:

:   | Colour | Type | Description |
    | --- | --- | --- |
    | N/A | "PLAIN" | Displays the text, object, or resource given. Plain text is vertically centered. |
    | N/A | "PLAIN NOFADE" | Displays the text, object, or resource given. Plain text is vertically centered. Has no fade in and fade out. |
    | N/A | "PLAIN DOWN" | Displays the text, object, or resource given. Plain text is vertically aligned to 25% from the bottom of the screen. |
    |  | "WHITE OUT" | Causes the screen to turn completely white, and displays the optional text, object, or resource given. All other GUI is hidden behind this white 'curtain'. This can easily blind the player so it should be used with caution. Make sure that a fade-in time is set when calling the command. |
    |  | "WHITE IN" | Withdraws a white 'curtain' revealing the GUI. |
    |  | "BLACK" | Same as "BLACK OUT". |
    |  | "BLACK FADED" | Causes the screen to turn completely black without fading in, and displays the optional text, object, or resource given. All other GUI is hidden behind this black 'curtain'. If a 'speed' is not given, the 'curtain' and the displayed element disappears **instantly** after 5-10 seconds. Otherwise it will stay black with the element still visible. |
    |  | "BLACK OUT" | Causes the screen to turn completely black, and displays the optional text, object, or resource given. All other GUI is hidden behind this black 'curtain'. |
    |  | "BLACK IN" | Reveals the GUI after a black 'curtain' is withdrawn along with the optional text, object, or resource that was given. |

Retrieved from "<https://community.bistudio.com/wiki?title=Title_Effect_Type&oldid=341304>"

[Category](offline_stub "Special:Categories"):

* [Reference Lists](offline_stub "Category:Reference Lists")