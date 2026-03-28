From Bohemia Interactive Community

< [GranQ](offline_stub "User:GranQ")(Redirected from [granQ's sandbox](index "granQ's sandbox"))  

Category: [Sandbox](offline_stub "Category:Sandbox")

Weapon Animation/Adding bipod functionality

## Introduction

This guide is for adding bipod to a weapon which doesn't inherit it from another prefab.

It assumes you already have the weapon setup, animated in all other aspects and solely focus on the bipod.

There is three things we need to do:

* Setup the deployment points in the prefab
* Setup the hands position in the prefab
* Adjust the animations

## Deployment points

Start with adding two new deployment points under SCR_WeaponAttachmentsStorageComponent. Click the + twice.

The first point will be our rotation point with the bipods folded and the second point will be used to define the points with the aimpoint down.

[![](/wikidata/images/thumb/5/50/bipod_tutorial_deploymentpoints.jpg/300px-bipod_tutorial_deploymentpoints.jpg)](offline_stub)

Add new Deployment points under the SCR_WeaponAttachmentsStorageComponent

Next we start adjusting the values, the first one will have a system identifier as 0, this will be bipod up.

Notice on the second that we have system identifier as 2, this is bipod down. For this one, also add two stabilization points.

[![](/wikidata/images/thumb/a/a3/bipod_tutorial2.jpg/300px-bipod_tutorial2.jpg)](offline_stub)

Notice the system identifier and the stabilization points

[![](/wikidata/images/thumb/6/67/bipod_tutorial3.jpg/300px-bipod_tutorial3.jpg)](offline_stub)

Move the stablisation points so they are aligned with the bipod, also make sure they are attached to the bone.

## Hands

[![](/wikidata/images/thumb/f/f2/bipod_tutorial4.jpg/300px-bipod_tutorial4.jpg)](offline_stub)

Change the position of the hands if needed, as far as I know you can't change fingers etc.

Retrieved from "<https://community.bistudio.com/wiki?title=User:GranQ/Sandbox&oldid=347844>"

[Category](offline_stub "Special:Categories"):

* [Sandbox](offline_stub "Category:Sandbox")