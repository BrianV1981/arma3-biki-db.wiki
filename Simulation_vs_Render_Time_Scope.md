From Bohemia Interactive Community

Categories: [Scripting Topics](offline_stub "Category:Scripting Topics")[Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

## Definitions

### Simulation Time Scope

**Simulation Time Scope** is working with the **calculated** position of objects.

* It is updated on a lower frequency than the **rendered** position in order to save performance. [*[citation needed](offline_stub "Template:cn")*]
* Refresh frequency is lowered the further the object is from the camera. [*[citation needed](offline_stub "Template:cn")*]

### Render Time Scope

**Render Time Scope** is working with the **visual** position of objects, which is rendered (*estimated*) separately from the calculated one.

* It is updated on a very high frequency (presumably on each frame). [*[citation needed](offline_stub "Template:cn")*]
* The object's position is interpolated depending on its speed and movement direction.
* Due to interpolation, the position might not be accurate but it is updated frequently, resulting in a smooth motion.
* Usually, [render time scope scripting commands](offline_stub "Category:Command Group: Render Time Scope") should be used when something is visible to the player, such as UI or on-model precision.

[![Render Visual Time Scope.gif](/wikidata/images/3/3b/Render_Visual_Time_Scope.gif)](offline_stub)

## Simulation vs Render

For performance concerns, **Simulation** and **Render** cycles are separated **since Arma 2: Operation Arrowhead v1.60**.
This means that any object has now "two" positions: the computed one (simulation), and the visual one (render).

* For visual (e.g HUD-related) operations, use the [render time scope scripting commands](offline_stub "Category:Command Group: Render Time Scope") (e.g [getPosATLVisual](getPosATLVisual "getPosATLVisual"))
* "Normal" commands (e.g [getPosATL](getPosATL "getPosATL")) are to be used if the position is not updated frequently and the effect is not visible to players.

See a showcase video

[Video Showcase](https://www.youtube.com/watch?v=6xUw0K292sw)

## Before Simulation and Render Separation

From Operation Flashpoint to Arma 2: Operation Arrowhead v1.59, the **simulation** first updated the world's state (units position) *then* the visual **rendering** was done.  
Sequencing these operations worked fine only in non-intensive scenarios; as soon as the CPU reached its limits, the simulation frequency was lowered in order to maintain acceptable FPS, resulting in units visually "jumping".

## See Also

* [Experimental betas - Interpolating the future](https://www.bohemia.net/blog/experimental-betas-interpolating-the-future) blog article
* [Sniperwolf572 forum post](https://forums.bohemia.net/forums/topic/151099-scripting-discussion-dev-branch/?page=21&tab=comments#comment-2720342) explanation
* [Grumpy Old Man](https://forums.bohemia.net/profile/832107-grumpy-old-man/)'s [Video Showcase](https://www.youtube.com/watch?v=6xUw0K292sw)

Retrieved from "<https://community.bistudio.com/wiki?title=Simulation_vs_Render_Time_Scope&oldid=341449>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")
* [Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")