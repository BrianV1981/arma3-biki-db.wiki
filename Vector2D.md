From Bohemia Interactive Community

Category: [Arrays](offline_stub "Category:Arrays")

ⓘ *See also [Vector3D](Vector3D "Vector3D").*

---

**Format:**

[x, y] where x and y are [Numbers](Number "Number")

**Description:**

Represents a 2-dimensional vector in space.

A **[normalised](vectorNormalized "vectorNormalized")** vector means that each value is within range -1..+1.

The return array can be processed-converted into degrees as follows:

_vDir [=](a___b) <getMarkerPos> "myMarker";
_aDir [=](a___b) _vDir [#](a_hash_b) 0 <atan2> _vDir [#](a_hash_b) 1;

Retrieved from "<https://community.bistudio.com/wiki?title=Vector2D&oldid=377905>"

[Category](offline_stub "Special:Categories"):

* [Arrays](offline_stub "Category:Arrays")