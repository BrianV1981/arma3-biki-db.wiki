From Bohemia Interactive Community

(Redirected from [Vector](index "Vector"))  

Category: [Arrays](offline_stub "Category:Arrays")

ⓘ *See also [Vector2D](Vector2D "Vector2D").*

---

**Format:**

[x, y, z] where x, y and z are [Numbers](Number "Number")

**Description:**

Represents a 3-dimensional vector in space.

A **[normalised](vectorNormalized "vectorNormalized")** vector means that each value is within range -1..+1.

The return array can be processed-converted into degrees as follows:

_vDir [=](a___b) <player> <weaponDirection> <primaryWeapon> <player>;
_aDir [=](a___b) _vDir [#](a_hash_b) 0 <atan2> _vDir [#](a_hash_b) 1;

Retrieved from "<https://community.bistudio.com/wiki?title=Vector3D&oldid=377906>"

[Category](offline_stub "Special:Categories"):

* [Arrays](offline_stub "Category:Arrays")