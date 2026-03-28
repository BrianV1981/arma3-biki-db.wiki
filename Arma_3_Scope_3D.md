From Bohemia Interactive Community

(Redirected from [Arma 3 Scope 3D](index "Arma 3 Scope 3D"))  

Categories: [Arma 3: Weapon & Magazine Configuration](offline_stub "Category:Arma 3: Weapon & Magazine Configuration")[Stubs](offline_stub "Category:Stubs")

*This article is a [Stub](offline_stub "Category:Stubs"). You can help BI Community Wiki by [expanding it](https://community.bistudio.com/wiki?title=Arma_3:_Scope_3D&action=edit).*

This page will show you how to make a 3D scope, step by step.

## The black tunnel

[![arma3 scope3d 01.jpg](/wikidata/images/thumb/8/8f/arma3_scope3d_01.jpg/700px-arma3_scope3d_01.jpg)](offline_stub)

Cut a black tunnel through the LOD *ViewPilot*, so it is see-through from aiming point of view. (*Take advantage of one-sided polygons*)

If the shape is unsuitable, don't be afraid to deform it - it will be visible only from 1st person, so it might not look so apparent.

## Alpha planes

Add inside alpha planes, as described on the picture:

[![arma3 scope3d 02.jpg](/wikidata/images/thumb/2/2e/arma3_scope3d_02.jpg/350px-arma3_scope3d_02.jpg)](offline_stub)

* Front scope shadow
* Scope reticle
* Rear scope shadow
* Fake lens (Optional, eyepiece glass, decorative only)
* Holosight reticle
* Holosight glass (Optional, decorative only)

## Sort alpha

* Select the alpha element that is supposed to be furthest from the eye, then pick Faces - Move top,
* Select the next alpha element and repeat,
* Do this for all alphas until you have all in proper succession, from top to bottom *(above image)*: holosight glass, fake lens, rear shadow, holo reticle, scope reticle, front shadow.

## Assign respective textures and materials to alpha planes

Look on example package for specifics and more detailed materials and textures setup.

The parallax effect of the holosight and the scope elements is activated inside .RVMAT (material). When you assign such material to a model, it will start working automatically.

* For regular parallax effect, the .rvmat must include an entry *uvSource="texCollimator";*
* For inverted parallax effect, the .rvmat must include an entry *uvSource="texCollimatorInv";*

## Troubleshooting

If an error saying "collimator is probably not planar" is shown by the game, it means the active planes must be moved closer together in X axis and make their unwraps similar texel and size.

If you see light blue inside of the scope, alpha are incorrectly sorted, double check the step "Sort alpha".

If you see white inside scope, it means that at least a texture is missing.

There can be an issue in the game where your entire attachement will turn blue at certain ranges or view angles. This may have to do with a lack of resolution LOD, but this is not entirely certain. Make sure that you have up to 6 or 7 resolution LOD, as this seemed to have fixed it. This can also happen to other attachements (e.g. Bipods)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Scope_3D&oldid=255746>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Weapon & Magazine Configuration](offline_stub "Category:Arma 3: Weapon & Magazine Configuration")
* [Stubs](offline_stub "Category:Stubs")