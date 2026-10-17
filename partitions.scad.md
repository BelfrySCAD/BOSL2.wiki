# LibFile: partitions.scad

Cut objects with planes or jigsaw-style patterned cuts.  Construct a cutting mask, or pattern cut paths built from
pattern elements including jigsaw, dovetail, and hammerhead.

To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>

## File Contents

1. [Section: Cutting Objects at Planes or with Jigsaw-style Cuts](#section-cutting-objects-at-planes-or-with-jigsaw-style-cuts)
    - [`half_of()`](#functionmodule-half_of) – Cuts an object at an arbitrary plane, keeping the half on one side, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`left_half()`](#functionmodule-left_half) – Cuts an object at the YZ plane, keeping the left half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`right_half()`](#functionmodule-right_half) – Cuts an object at the YZ plane, keeping the right half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`front_half()`](#functionmodule-front_half) – Cuts an object at the XZ plane, keeping the front half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`back_half()`](#functionmodule-back_half) – Cuts an object at the XZ plane, keeping the back half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`bottom_half()`](#functionmodule-bottom_half) – Cuts an object at the XY plane, keeping the bottom half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`top_half()`](#functionmodule-top_half) – Cuts an object at the XY plane, keeping the top half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`half_mask()`](#module-half_mask) – Mask that when subtracted, cuts the object at the XY plane, removing the bottom half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

2. [Section: Partition Paths](#section-partition-paths)
    - [`partition_path()`](#functionmodule-partition_path) – Compute a jigsaw style cut path from a descriptor list <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

3. [Section: Legacy Partitioning](#section-legacy-partitioning)
    - [`partition_mask()`](#module-partition_mask) – Creates a mask to remove half an object with the remaining half suitable for reassembly. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`partition_cut_mask()`](#module-partition_cut_mask) – Creates a mask to cut an object into two subparts that can be reassembled. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`partition()`](#module-partition) – Cuts an object in two with matched joining edges, then separates the parts. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>


## Section: Cutting Objects at Planes or with Jigsaw-style Cuts


### Function/Module: half\_of()

**Synopsis:** Cuts an object at an arbitrary plane, keeping the half on one side, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- half_of([v], [cp], [s], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- half_of([v], [cp], [s], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- half_of([v], [cp], [s], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = half_of(p, [v], [cp], [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = half_of(p, [v], [cp], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at a plane or patterned interface. By default, keeps the side
pointed to by `v`. The function accepts a 2D polygon/region or a VNF and returns a region or
VNF, respectively. When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`; the function infers dimensionality from its input.

The basic cut plane will be normal to the vector `v`.  A scalar `cp` places its origin that distance
along the unit normal; a point `cp` sets the complete origin, including placement along the
interface. A four-vector `v=[A,B,C,D]` instead specifies the plane A*x+B*y+C*z=D and cannot be
combined with `cp`. Plane specifications are not supported by the function on 2D data.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height. Choose it large enough to cover the object;
a value larger than twice the object extent is a useful starting point.
A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function does not require or make use of a mask size.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`.  Giving
`flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `cp`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal.  If you need help
understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`v`                  | Cut normal or plane specification. Default: UP
`cp`                 | Cut-frame origin as a point or normal distance. Default: origin
`s`                  | Finite mask size. Module only. Default: 100

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | (module) Perform a 2D operation. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side

**Example 1:** 

<img align="left" alt="half\_of() Example 1" src="images/partitions/half_of.png" width="320" height="240">

    include <BOSL2/std.scad>
    half_of(DOWN+BACK,cp=[0,-10,0]) cylinder(h=40,r1=10,r2=0);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="half\_of() Example 2" src="images/partitions/half_of_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    half_of(LEFT,s=200,flip=true) sphere(d=50);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="half\_of() Example 3" src="images/partitions/half_of_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([100,60]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains.

<img align="left" alt="half\_of() Example 4" src="images/partitions/half_of_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([100,60]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends, with no margin

<img align="left" alt="half\_of() Example 5" src="images/partitions/half_of_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([100,60]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="half\_of() Example 6" src="images/partitions/half_of_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([100,60]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="half\_of() Example 7" src="images/partitions/half_of_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([100,60]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="half\_of() Example 8" src="images/partitions/half_of_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([100,60]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="half\_of() Example 9" src="images/partitions/half_of_9.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,pattern="jigsaw",pattern_size=[20,8],cut_width=95,
            flip="both",offset=-0.15,s=200)
        cuboid([100,60,20]);

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.  Splitting the flat section in half and putting it on both sides of the square keeps the pattern balanced.

<img align="left" alt="half\_of() Example 10" src="images/partitions/half_of_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,pattern=["flat 5","square 20x20 pinch:70","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=2,s=200)
        cuboid([100,60,20]);

**Example 11:** Place a centered pattern on a positive-octant object using `cp`.

<img align="left" alt="half\_of() Example 11" src="images/partitions/half_of_11.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,cp=[60,30,10],pattern="dovetail",pattern_size=[20,8],
            cut_width=100,flip="both",s=300)
        cube([120,60,20]);

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="half\_of() Example 12" src="images/partitions/half_of_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=half_of(rect([80,40]),BACK,pattern="triangle 20x8",repeat=3,
                  flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="half\_of() Example 13" src="images/partitions/half_of_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    half_of(BACK,pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([120,70]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="half\_of() Example 14" src="images/partitions/half_of_14.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "orange" : "lightblue") cuboid([80,50,15]);

**Example 15:** Using `cut_angle` to rotate the cutting mask

<img align="left" alt="half\_of() Example 15" src="images/partitions/half_of_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    half_of(BACK,pattern="jigsaw 3x 60x12",cut_angle=45,s=300)
        cuboid([140,60,40]);

<br clear="all" /><br/>

**Example 16:** Use `show_frameref` to see the cut frame.  The result is ghosted, Y (green) is the normal pointing into the retained side, and X (red) is the direction the cut path runs.

<img align="left" alt="half\_of() Example 16" src="images/partitions/half_of_16.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_of(BACK,pattern="jigsaw 20x8",repeat=3,show_frameref=true,s=200)
        cuboid([80,50,15]);

---

### Function/Module: left\_half()

**Synopsis:** Cuts an object at the YZ plane, keeping the left half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [half\_of()](#functionmodule-half_of), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- left_half([s], [x], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- left_half([s], [x], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- left_half([s], [x], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = left_half(p, [x], [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = left_half(p, [x], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at the YZ plane at X=`x`, or at a patterned interface lying in that plane,
keeping the left (-X) side by default.  This is a wrapper for [`half_of()`](#functionmodule-half_of) with `v=LEFT`.
The function accepts a 2D polygon/region or a
VNF and returns a region or VNF, respectively.  When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`; the function infers dimensionality from its input.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height.  The mask is centered on the frame origin `[x,0,0]`: it spans Y and Z from -s/2 to s/2 (only Y if `planar=true`) and reaches `s` from the plane into the retained side, toward -X (toward +X when `flip=true`).  An object that lies far from Y=0 or Z=0 therefore needs a larger `s`.
Choose `s` large enough to cover the object; a value larger than twice the object extent is a useful
starting point.  A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function calculates its own mask coverage from the 2D input.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`, which keeps the right (+X) side of the SAME interface.
Flipping does not rotate or reflect the pattern or move the cut: pattern Y=0 stays on the cut plane and
positive pattern Y still points LEFT (-X).  Giving `flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface, so the left piece moves toward -X and the right piece toward +X.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side;
the function returns `[normal_side,opposite_side]`.  Without `flip="both"`, `$idx` is not set and the function returns a single region or VNF.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `x`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal. Here that rotation is about the line through `[x,0,0]` parallel to X; `cut_angle=90` makes the seam run along Z and extrudes it along Y.
If you need help understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`s`                  | Finite mask size. Module only. Default: 100
`x`                  | X coordinate of the cut plane. The pattern is centered at Y=0 on that plane. Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | (module) Perform a 2D operation. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side when `flip="both"`.

**Example 1:** 

<img align="left" alt="left\_half() Example 1" src="images/partitions/left_half.png" width="320" height="240">

    include <BOSL2/std.scad>
    left_half() sphere(r=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="left\_half() Example 2" src="images/partitions/left_half_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    left_half(x=5,flip=true) sphere(r=20);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="left\_half() Example 3" src="images/partitions/left_half_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([60,100]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains

<img align="left" alt="left\_half() Example 4" src="images/partitions/left_half_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([60,100]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends

<img align="left" alt="left\_half() Example 5" src="images/partitions/left_half_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([60,100]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="left\_half() Example 6" src="images/partitions/left_half_6.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([60,100]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="left\_half() Example 7" src="images/partitions/left_half_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([60,100]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="left\_half() Example 8" src="images/partitions/left_half_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([60,100]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="left\_half() Example 9" src="images/partitions/left_half_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    left_half(pattern="jigsaw",pattern_size=[20,8],cut_width=95,
        flip="both",offset=-0.15,s=200)
        cuboid([60,100,20]);

<br clear="all" /><br/>

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.

<img align="left" alt="left\_half() Example 10" src="images/partitions/left_half_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(pattern=["flat 5","square 20x20 pinch:70","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=2,s=200)
        cuboid([60,100,20]);

**Example 11:** Place the cut through the middle of an object that is not centered on the origin by giving `x`.

<img align="left" alt="left\_half() Example 11" src="images/partitions/left_half_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    left_half(x=30,pattern="dovetail",pattern_size=[20,8],
        cut_width=95,flip="both",s=300)
        translate([0,-50,0]) cube([60,100,20]);

<br clear="all" /><br/>

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="left\_half() Example 12" src="images/partitions/left_half_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=left_half(rect([40,80]),pattern="triangle 20x8",repeat=3,
              flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="left\_half() Example 13" src="images/partitions/left_half_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    left_half(pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([70,120]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="left\_half() Example 14" src="images/partitions/left_half_14.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    left_half(pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "orange" : "lightblue") cuboid([50,80,15]);

**Example 15:** Using `cut_angle` to rotate the cutting mask about the cut normal.

<img align="left" alt="left\_half() Example 15" src="images/partitions/left_half_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    left_half(pattern="jigsaw 3x 60x12",cut_angle=45,s=300)
        cuboid([60,140,40]);

<br clear="all" /><br/>

---

### Function/Module: right\_half()

**Synopsis:** Cuts an object at the YZ plane, keeping the right half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- right_half([s], [x], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- right_half([s], [x], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- right_half([s], [x], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = right_half(p, [x], [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = right_half(p, [x], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at the YZ plane at X=`x`, or at a patterned interface lying in that plane,
keeping the right (+X) side by default.  This is a directional wrapper for [`half_of()`](#functionmodule-half_of) with
normal RIGHT (+X) and cut-frame origin `[x,0,0]`.  The function accepts a 2D polygon/region or a
VNF and returns a region or VNF, respectively.  When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`; the function infers dimensionality from its input.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height.  The mask is centered on the frame origin `[x,0,0]`: it spans Y and Z from -s/2 to s/2 (only Y if `planar=true`) and reaches `s` from the plane into the retained side, toward +X (toward -X when `flip=true`).  An object that lies far from Y=0 or Z=0 therefore needs a larger `s`.
Choose `s` large enough to cover the object; a value larger than twice the object extent is a useful
starting point.  A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function calculates its own mask coverage from the 2D input.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`, which keeps the left (-X) side of the SAME interface.
Flipping does not rotate or reflect the pattern or move the cut: pattern Y=0 stays on the cut plane and
positive pattern Y still points RIGHT (+X).  Giving `flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface, so the right piece moves toward +X and the left piece toward -X.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side;
the function returns `[normal_side,opposite_side]`.  Without `flip="both"`, `$idx` is not set and the function returns a single region or VNF.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `x`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal. Here that rotation is about the line through `[x,0,0]` parallel to X; `cut_angle=90` makes the seam run along Z and extrudes it along Y.
If you need help understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`s`                  | Finite mask size. Module only. Default: 100
`x`                  | X coordinate of the cut plane. The pattern is centered at Y=0 on that plane. Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | (module) Perform a 2D operation. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side when `flip="both"`.

**Example 1:** 

<img align="left" alt="right\_half() Example 1" src="images/partitions/right_half.png" width="320" height="240">

    include <BOSL2/std.scad>
    right_half() sphere(r=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="right\_half() Example 2" src="images/partitions/right_half_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    right_half(x=5,flip=true) sphere(r=20);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="right\_half() Example 3" src="images/partitions/right_half_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([60,100]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains.

<img align="left" alt="right\_half() Example 4" src="images/partitions/right_half_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([60,100]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends

<img align="left" alt="right\_half() Example 5" src="images/partitions/right_half_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([60,100]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="right\_half() Example 6" src="images/partitions/right_half_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([60,100]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="right\_half() Example 7" src="images/partitions/right_half_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([60,100]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="right\_half() Example 8" src="images/partitions/right_half_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([60,100]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="right\_half() Example 9" src="images/partitions/right_half_9.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(pattern="dovetail",pattern_size=[20,8],cut_width=95,
        flip="both",offset=-0.15,s=200)
        cuboid([60,100,20]);

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.

<img align="left" alt="right\_half() Example 10" src="images/partitions/right_half_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    right_half(pattern=["flat 5","triangle 20x15","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=3,s=200)
        cuboid([60,100,20]);

**Example 11:** Place the cut through the middle of an object that is not centered on the origin by giving `x`.

<img align="left" alt="right\_half() Example 11" src="images/partitions/right_half_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    right_half(x=30,pattern="jigsaw",pattern_size=[20,8],
        cut_width=95,flip="both",s=300)
        translate([0,-50,0]) cube([60,100,20]);

<br clear="all" /><br/>

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="right\_half() Example 12" src="images/partitions/right_half_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=right_half(rect([40,80]),pattern="triangle 20x8",repeat=3,
              flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="right\_half() Example 13" src="images/partitions/right_half_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    right_half(pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([70,120]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="right\_half() Example 14" src="images/partitions/right_half_14.png" width="320" height="240">

    include <BOSL2/std.scad>
    right_half(pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "lightgreen" : "gold") cuboid([50,80,15]);

<br clear="all" /><br/>

**Example 15:** Using `cut_angle` to rotate the cutting mask about the cut normal.

<img align="left" alt="right\_half() Example 15" src="images/partitions/right_half_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    right_half(pattern="jigsaw 3x 60x12",cut_angle=30,s=300)
        cuboid([60,140,40]);

<br clear="all" /><br/>

---

### Function/Module: front\_half()

**Synopsis:** Cuts an object at the XZ plane, keeping the front half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- front_half([s], [y], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- front_half([s], [y], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- front_half([s], [y], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = front_half(p, [y], [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = front_half(p, [y], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at the XZ plane at Y=`y`, or at a patterned interface lying in that plane,
keeping the front (-Y) side by default.  This is a directional wrapper for [`half_of()`](#functionmodule-half_of) with
normal FWD (-Y) and cut-frame origin `[0,y,0]`.  The function accepts a 2D polygon/region or a
VNF and returns a region or VNF, respectively.  When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`; the function infers dimensionality from its input.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height.  The mask is centered on the frame origin `[0,y,0]`: it spans X and Z from -s/2 to s/2 (only X if `planar=true`) and reaches `s` from the plane into the retained side, toward -Y (toward +Y when `flip=true`).  An object that lies far from X=0 or Z=0 therefore needs a larger `s`.
Choose `s` large enough to cover the object; a value larger than twice the object extent is a useful
starting point.  A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function calculates its own mask coverage from the 2D input.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`, which keeps the back (+Y) side of the SAME interface.
Flipping does not rotate or reflect the pattern or move the cut: pattern Y=0 stays on the cut plane and
positive pattern Y still points FWD (-Y).  Giving `flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface, so the front piece moves toward -Y and the back piece toward +Y.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side;
the function returns `[normal_side,opposite_side]`.  Without `flip="both"`, `$idx` is not set and the function returns a single region or VNF.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `y`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal. Here that rotation is about the line through `[0,y,0]` parallel to Y; `cut_angle=90` makes the seam run along Z and extrudes it along X.
If you need help understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`s`                  | Finite mask size. Module only. Default: 100
`y`                  | Y coordinate of the cut plane. The pattern is centered at X=0 on that plane. Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | (module) Perform a 2D operation. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side when `flip="both"`.

**Example 1:** 

<img align="left" alt="front\_half() Example 1" src="images/partitions/front_half.png" width="320" height="240">

    include <BOSL2/std.scad>
    front_half() sphere(r=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="front\_half() Example 2" src="images/partitions/front_half_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    front_half(y=5,flip=true) sphere(r=20);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="front\_half() Example 3" src="images/partitions/front_half_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([100,60]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains.

<img align="left" alt="front\_half() Example 4" src="images/partitions/front_half_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([100,60]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends

<img align="left" alt="front\_half() Example 5" src="images/partitions/front_half_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([100,60]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="front\_half() Example 6" src="images/partitions/front_half_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([100,60]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="front\_half() Example 7" src="images/partitions/front_half_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([100,60]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="front\_half() Example 8" src="images/partitions/front_half_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([100,60]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="front\_half() Example 9" src="images/partitions/front_half_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    front_half(pattern="jigsaw",pattern_size=[20,8],cut_width=95,
        flip="both",offset=-0.15,s=200)
        cuboid([100,60,20]);

<br clear="all" /><br/>

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.

<img align="left" alt="front\_half() Example 10" src="images/partitions/front_half_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(pattern=["flat 5","square 20x20 pinch:60","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=4,s=200)
        cuboid([100,60,20]);

**Example 11:** Place the cut through the middle of an object that is not centered on the origin by giving `y`.

<img align="left" alt="front\_half() Example 11" src="images/partitions/front_half_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    front_half(y=30,pattern="dovetail",pattern_size=[20,8],
        cut_width=95,flip="both",s=300)
        translate([-50,0,0]) cube([100,60,20]);

<br clear="all" /><br/>

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="front\_half() Example 12" src="images/partitions/front_half_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=front_half(rect([80,40]),pattern="triangle 20x8",repeat=3,
              flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="front\_half() Example 13" src="images/partitions/front_half_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    front_half(pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([120,70]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="front\_half() Example 14" src="images/partitions/front_half_14.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    front_half(pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "salmon" : "lightblue") cuboid([80,50,15]);

**Example 15:** Using `cut_angle` to rotate the cutting mask about the cut normal.

<img align="left" alt="front\_half() Example 15" src="images/partitions/front_half_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    front_half(pattern="jigsaw 3x 60x12",cut_angle=45,s=300)
        cuboid([140,60,40]);

<br clear="all" /><br/>

---

### Function/Module: back\_half()

**Synopsis:** Cuts an object at the XZ plane, keeping the back half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- back_half([s], [y], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- back_half([s], [y], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- back_half([s], [y], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = back_half(p, [y], [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = back_half(p, [y], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at the XZ plane at Y=`y`, or at a patterned interface lying in that plane,
keeping the back (+Y) side by default.  This is a directional wrapper for [`half_of()`](#functionmodule-half_of) with
normal BACK (+Y) and cut-frame origin `[0,y,0]`.  The function accepts a 2D polygon/region or a
VNF and returns a region or VNF, respectively.  When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`; the function infers dimensionality from its input.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height.  The mask is centered on the frame origin `[0,y,0]`: it spans X and Z from -s/2 to s/2 (only X if `planar=true`) and reaches `s` from the plane into the retained side, toward +Y (toward -Y when `flip=true`).  An object that lies far from X=0 or Z=0 therefore needs a larger `s`.
Choose `s` large enough to cover the object; a value larger than twice the object extent is a useful
starting point.  A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function calculates its own mask coverage from the 2D input.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`, which keeps the front (-Y) side of the SAME interface.
Flipping does not rotate or reflect the pattern or move the cut: pattern Y=0 stays on the cut plane and
positive pattern Y still points BACK (+Y).  Giving `flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface, so the back piece moves toward +Y and the front piece toward -Y.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side;
the function returns `[normal_side,opposite_side]`.  Without `flip="both"`, `$idx` is not set and the function returns a single region or VNF.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `y`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal. Here that rotation is about the line through `[0,y,0]` parallel to Y; `cut_angle=90` makes the seam run along Z and extrudes it along X.
If you need help understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`s`                  | Finite mask size. Module only. Default: 100
`y`                  | Y coordinate of the cut plane. The pattern is centered at X=0 on that plane. Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | (module) Perform a 2D operation. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side when `flip="both"`.

**Example 1:** 

<img align="left" alt="back\_half() Example 1" src="images/partitions/back_half.png" width="320" height="240">

    include <BOSL2/std.scad>
    back_half() sphere(r=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="back\_half() Example 2" src="images/partitions/back_half_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    back_half(y=5,flip=true) sphere(r=20);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="back\_half() Example 3" src="images/partitions/back_half_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([100,60]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains.

<img align="left" alt="back\_half() Example 4" src="images/partitions/back_half_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([100,60]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends

<img align="left" alt="back\_half() Example 5" src="images/partitions/back_half_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([100,60]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="back\_half() Example 6" src="images/partitions/back_half_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([100,60]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="back\_half() Example 7" src="images/partitions/back_half_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([100,60]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="back\_half() Example 8" src="images/partitions/back_half_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([100,60]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="back\_half() Example 9" src="images/partitions/back_half_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    back_half(pattern="triangle",pattern_size=[20,8],cut_width=95,
        flip="both",offset=-0.15,s=200)
        cuboid([100,60,20]);

<br clear="all" /><br/>

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.

<img align="left" alt="back\_half() Example 10" src="images/partitions/back_half_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(pattern=["flat 5","semicircle 20x10","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=2,s=200)
        cuboid([100,60,20]);

**Example 11:** Place the cut through the middle of an object that is not centered on the origin by giving `y`.

<img align="left" alt="back\_half() Example 11" src="images/partitions/back_half_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    back_half(y=30,pattern="dovetail",pattern_size=[20,8],
        cut_width=95,flip="both",s=300)
        translate([-50,0,0]) cube([100,60,20]);

<br clear="all" /><br/>

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="back\_half() Example 12" src="images/partitions/back_half_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=back_half(rect([80,40]),pattern="triangle 20x8",repeat=3,
              flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="back\_half() Example 13" src="images/partitions/back_half_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    back_half(pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([120,70]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="back\_half() Example 14" src="images/partitions/back_half_14.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    back_half(pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "orange" : "lightblue") cuboid([80,50,15]);

**Example 15:** Using `cut_angle` to rotate the cutting mask about the cut normal.

<img align="left" alt="back\_half() Example 15" src="images/partitions/back_half_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    back_half(pattern="jigsaw 3x 60x12",cut_angle=60,s=300)
        cuboid([140,60,40]);

<br clear="all" /><br/>

---

### Function/Module: bottom\_half()

**Synopsis:** Cuts an object at the XY plane, keeping the bottom half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- bottom_half([s], [z], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- bottom_half([s], [z], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- bottom_half([s], [z], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = bottom_half(p, [z], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = bottom_half(p, [z], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at the XY plane at Z=`z`, or at a patterned interface lying in that plane,
keeping the bottom (-Z; the front, -Y, side if `planar=true`) side by default.  This is a directional wrapper for [`half_of()`](#functionmodule-half_of) with
normal DOWN (-Z) and cut-frame origin `[0,0,z]`.  The function accepts a 2D polygon/region or a
VNF and returns a region or VNF, respectively.  When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`.  The function on 2D data also requires `planar=true`;
in 2D, `z` is a Y coordinate, as described below.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height.  The mask is centered on the frame origin `[0,0,z]`: in 3D it spans X and Y from -s/2 to s/2 and reaches `s` from the plane into the retained side, toward -Z (toward +Z when `flip=true`).  With `planar=true` it spans only X and reaches `s` from the line `Y=z`.  An object that lies far from X=0 or Y=0 therefore needs a larger `s`.
Choose `s` large enough to cover the object; a value larger than twice the object extent is a useful
starting point.  A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function calculates its own mask coverage from the 2D input.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`, which keeps the top (+Z) side of the SAME interface.
Flipping does not rotate or reflect the pattern or move the cut: pattern Y=0 stays on the cut plane and
positive pattern Y still points DOWN (-Z).  Giving `flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface, so the bottom piece moves down (-Z) and the top piece up (+Z).  With `planar=true`, the front piece moves toward -Y and the back piece toward +Y.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side;
the function returns `[normal_side,opposite_side]`.  Without `flip="both"`, `$idx` is not set and the function returns a single region or VNF.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `z`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal. Here that rotation is about the vertical line through `[0,0,z]`; `cut_angle=90` makes the seam run along Y and extrudes it along X.
If you need help understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`s`                  | Finite mask size. Module only. Default: 100
`z`                  | Z coordinate of the cut plane, centered at X=0; with `planar=true` it is the Y coordinate of the cut line. Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | Perform a 2D operation, treating `z` as a Y coordinate as [`front_half()`](#functionmodule-front_half) does.  Required for the function on 2D data. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side when `flip="both"`.

**Example 1:** 

<img align="left" alt="bottom\_half() Example 1" src="images/partitions/bottom_half.png" width="320" height="240">

    include <BOSL2/std.scad>
    bottom_half() sphere(r=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="bottom\_half() Example 2" src="images/partitions/bottom_half_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    bottom_half(z=5,flip=true) sphere(r=20);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="bottom\_half() Example 3" src="images/partitions/bottom_half_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([100,60]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains.

<img align="left" alt="bottom\_half() Example 4" src="images/partitions/bottom_half_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([100,60]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends

<img align="left" alt="bottom\_half() Example 5" src="images/partitions/bottom_half_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([100,60]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="bottom\_half() Example 6" src="images/partitions/bottom_half_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([100,60]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="bottom\_half() Example 7" src="images/partitions/bottom_half_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([100,60]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="bottom\_half() Example 8" src="images/partitions/bottom_half_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([100,60]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="bottom\_half() Example 9" src="images/partitions/bottom_half_9.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(pattern="dovetail",pattern_size=[20,8],cut_width=95,
        flip="both",offset=-0.15,s=200)
        cuboid([100,60,40]);

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.

<img align="left" alt="bottom\_half() Example 10" src="images/partitions/bottom_half_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    bottom_half(pattern=["flat 5","square 20x20 pinch:70","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=3,s=200)
        cuboid([100,60,40]);

**Example 11:** Place the cut through the middle of an object that is not centered on the origin by giving `z`.

<img align="left" alt="bottom\_half() Example 11" src="images/partitions/bottom_half_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    bottom_half(z=20,pattern="jigsaw",pattern_size=[20,8],
        cut_width=95,flip="both",s=300)
        translate([-50,-30,0]) cube([100,60,40]);

<br clear="all" /><br/>

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="bottom\_half() Example 12" src="images/partitions/bottom_half_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=bottom_half(rect([80,40]),planar=true,pattern="triangle 20x8",repeat=3,
              flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="bottom\_half() Example 13" src="images/partitions/bottom_half_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    bottom_half(pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([120,70]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="bottom\_half() Example 14" src="images/partitions/bottom_half_14.png" width="320" height="240">

    include <BOSL2/std.scad>
    bottom_half(pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "lightgreen" : "gold") cuboid([80,50,30]);

<br clear="all" /><br/>

**Example 15:** Using `cut_angle` to rotate the cutting mask about the cut normal.

<img align="left" alt="bottom\_half() Example 15" src="images/partitions/bottom_half_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    bottom_half(pattern="jigsaw 3x 60x12",cut_angle=30,s=300)
        cuboid([140,60,40]);

<br clear="all" /><br/>

---

### Function/Module: top\_half()

**Synopsis:** Cuts an object at the XY plane, keeping the top half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking)

**See Also:** [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [half\_mask()](#module-half_mask), [partition\_path()](#functionmodule-partition_path)

**Usage:** Flat 3D cut

- top_half([s], [z], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Patterned 3D cut

- top_half([s], [z], pattern=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [cut_angle=], [flip=], [spread=], [offset=], [show_frameref=], [convexity=]) CHILDREN;

**Usage:** 2D module

- top_half([s], [z], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]) CHILDREN;

**Usage:** Function on a 2D polygon or region

- result = top_half(p, [z], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [spread=], [offset=]);

**Usage:** Function on a VNF (flat cuts only)

- result = top_half(p, [z], [flip=], [spread=], [offset=]);

**Description:** 

Cuts the children at the XY plane at Z=`z`, or at a patterned interface lying in that plane,
keeping the top (+Z; the back, +Y, side if `planar=true`) side by default.  This is a directional wrapper for [`half_of()`](#functionmodule-half_of) with
normal UP (+Z) and cut-frame origin `[0,0,z]`.  The function accepts a 2D polygon/region or a
VNF and returns a region or VNF, respectively.  When you give a VNF you cannot give a pattern.
The module performs a 2D operation if you give `planar=true`.  The function on 2D data also requires `planar=true`;
in 2D, `z` is a Y coordinate, as described below.

The mask is finite: `s` controls its along-cut coverage, retained-side depth and, in 3D,
extrusion height.  The mask is centered on the frame origin `[0,0,z]`: in 3D it spans X and Y from -s/2 to s/2 and reaches `s` from the plane into the retained side, toward +Z (toward -Z when `flip=true`).  With `planar=true` it spans only X and reaches `s` from the line `Y=z`.  An object that lies far from X=0 or Y=0 therefore needs a larger `s`.
Choose `s` large enough to cover the object; a value larger than twice the object extent is a useful
starting point.  A mask that is too small clips unintended parts, while a very large mask can confuse preview.
The function calculates its own mask coverage from the 2D input.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

In order to produce the mating part give `flip=true`, which keeps the bottom (-Z) side of the SAME interface.
Flipping does not rotate or reflect the pattern or move the cut: pattern Y=0 stays on the cut plane and
positive pattern Y still points UP (+Z).  Giving `flip="both"` produces both sides from
the same cut pattern. At zero offset and zero spread they reconstruct the original object
(within mask coverage).  The module does not preserve separately addressable solids in that case.
With `flip="both"` the `spread` parameter gives the space between the two halves: both are moved by half the spread
away from the cut surface, so the top piece moves up (+Z) and the bottom piece down (-Z).  With `planar=true`, the back piece moves toward +Y and the front piece toward -Y.  The spread defaults to `H+2*max(offset,0)+max(1,0.1*H)`, where `H`
is the actual Y span of the cut pattern.  The module sets `$idx` to 0 for the normal side and 1 for the opposite side;
the function returns `[normal_side,opposite_side]`.  Without `flip="both"`, `$idx` is not set and the function returns a single region or VNF.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.

The Y=0 point of the pattern lies on the cut plane at `z`.  Positive Y points along the cut normal.
The `cut_angle` parameter rotates the cutting surface around that cut normal. Here that rotation is about the vertical line through `[0,0,z]`; `cut_angle=90` makes the seam run along Y and extrudes it along X.
If you need help understanding the orientation of your cut, enable `show_frameref` which displays a coordinate frame
where Y (green) is the normal pointing into the retained side and X (red) shows the cut path direction.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`p`                  | Polygon, region, or VNF to cut. Function only.
`s`                  | Finite mask size. Module only. Default: 100
`z`                  | Z coordinate of the cut plane, centered at X=0; with `planar=true` it is the Y coordinate of the cut line. Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | Perform a 2D operation, treating `z` as a Y coordinate as [`back_half()`](#functionmodule-back_half) does.  Required for the function on 2D data. Default: false
`pattern`            | Descriptor or list of descriptors suitable for [`partition_path()`](#functionmodule-partition_path). Default: flat cut
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`cut_angle`          | Rotation about the normal. 3D module only. Default: 0
`flip`               | If false keep the normal side; if true keep the opposite side; if "both" keep both sides with optional spread.  Default: false
`spread`             | Separation between the two halves when `flip="both"`.  Default: see above
`offset`             | Expansion of each retained side; negative shrinks to provide fit clearance. Default: 0
`show_frameref`      | Ghost the results and show the cut frame. 3D module only. Default: false
`convexity`          | Preview convexity. Module only. Default: 10

**Side Effects:** 

- `$idx` is set to 0 on the normal side and 1 on the opposite side when `flip="both"`.

**Example 1:** 

<img align="left" alt="top\_half() Example 1" src="images/partitions/top_half.png" width="320" height="240">

    include <BOSL2/std.scad>
    top_half() sphere(r=20);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="top\_half() Example 2" src="images/partitions/top_half_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    top_half(z=5,flip=true) sphere(r=20);

<br clear="all" /><br/>

**Example 3:** Patterned 2D cut with automatic odd repetition.

<img align="left" alt="top\_half() Example 3" src="images/partitions/top_half_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200)
        rect([100,60]);

**Example 4:** Patterned 2D cut with unconstrained repetition allows one more to fit.  A margin on the sides remains.

<img align="left" alt="top\_half() Example 4" src="images/partitions/top_half_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(planar=true,pattern="jigsaw",pattern_size=[20,8],cut_width=95,s=200,repeat="any")
        rect([100,60]);

**Example 5:** Specifying 7 repeats in this case creates a thin edge at the ends

<img align="left" alt="top\_half() Example 5" src="images/partitions/top_half_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(planar=true,pattern="jigsaw",pattern_size=[15,8],s=200,repeat=7)
        rect([100,60]);

**Example 6:** You can avoid the thin edge and fit 7 repeats in by specifying the repeats within the pattern and giving a pattern size smaller than your object to leave a margin

<img align="left" alt="top\_half() Example 6" src="images/partitions/top_half_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(planar=true,pattern="jigsaw 7x",pattern_size=[90,8],s=200)
        rect([100,60]);

**Example 7:** A scalar `pattern_size` scales X and Y together, so the shapes get shorter as well as narrower from their original 25x25 size, preserving the aspect ratio.

<img align="left" alt="top\_half() Example 7" src="images/partitions/top_half_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(planar=true,pattern="jigsaw",pattern_size=15,cut_width=95,s=200)
        rect([100,60]);

**Example 8:** `pattern_width` with the same width shrinks only X, so the shapes keep their original height of 25 and their aspect ratio changes.

<img align="left" alt="top\_half() Example 8" src="images/partitions/top_half_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(planar=true,pattern="jigsaw",pattern_width=15,cut_width=95,s=200)
        rect([100,60]);

**Example 9:** Two mating parts, offset for clearance and automatically spread.

<img align="left" alt="top\_half() Example 9" src="images/partitions/top_half_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    top_half(pattern="jigsaw",pattern_size=[20,8],cut_width=95,
        flip="both",offset=-0.15,s=200)
        cuboid([100,60,40]);

<br clear="all" /><br/>

**Example 10:** Here a compound pattern is replicated in full to fill the space and we use an explicit `spread` to set the gap between the two halves.

<img align="left" alt="top\_half() Example 10" src="images/partitions/top_half_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(pattern=["flat 5","triangle 20x15","flat 5"],pattern_size=[20,8],cut_width=95,
            flip="both",spread=2,s=200)
        cuboid([100,60,40]);

**Example 11:** Place the cut through the middle of an object that is not centered on the origin by giving `z`.

<img align="left" alt="top\_half() Example 11" src="images/partitions/top_half_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    top_half(z=20,pattern="dovetail",pattern_size=[20,8],
        cut_width=95,flip="both",s=300)
        translate([-50,-30,0]) cube([100,60,40]);

<br clear="all" /><br/>

**Example 12:** Use the function to get two regions in their original positions

<img align="left" alt="top\_half() Example 12" src="images/partitions/top_half_12.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    parts=top_half(rect([80,40]),planar=true,pattern="triangle 20x8",repeat=3,
              flip="both",spread=0,offset=-0.5);
    region(parts[0]);
    region(parts[1]);

**Example 13:** Create a cut path that follows a curve.  The length parameter controls how much of the curve is used before the horizontal flat ends appear

<img align="left" alt="top\_half() Example 13" src="images/partitions/top_half_13.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cut=partition_path("jigsaw 17x7 5x", length=110,
                       path=arc(n=100,cp=[0,100],r=100, angle=[-120, -60]));
    top_half(pattern=cut,flip="both",s=250,spread=0,offset=-0.5,planar=true) rect([120,70]);

**Example 14:** Identify the two child evaluations.

<img align="left" alt="top\_half() Example 14" src="images/partitions/top_half_14.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    top_half(pattern="jigsaw 20x8",repeat=3,flip="both",s=200)
        color($idx==0 ? "orange" : "lightblue") cuboid([80,50,30]);

**Example 15:** Using `cut_angle` to rotate the cutting mask about the cut normal.

<img align="left" alt="top\_half() Example 15" src="images/partitions/top_half_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    top_half(pattern="jigsaw 3x 60x12",cut_angle=45,s=300)
        cuboid([140,60,40]);

<br clear="all" /><br/>

---

### Module: half\_mask()

**Synopsis:** Mask that when subtracted, cuts the object at the XY plane, removing the bottom half, optionally with a jigsaw-style cut. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking), [Attachments](Topics#attachments)

**See Also:** [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [partition\_path()](#functionmodule-partition_path)

**Usage:** 3D mask

- half_mask([size], [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [offset=], [anchor=], [spin=], [orient=], [convexity=]) [ATTACHMENTS];

**Usage:** 2D mask

- half_mask([size], planar=true, [pattern=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [flip=], [offset=], [anchor=], [spin=]) [ATTACHMENTS];

**Description:** 

Creates an attachable difference mask. Subtract it to retain the side above the
XY cut plane. The mask itself occupies the side below the patterned interface, and is extruded
along Y.  If you use [`orient()`](attachments.scad#module-orient) to position the mask along a horizontal parent anchor direction then the slice direction will be vertical;
if you position it along a vertical direction the slice direction will be front to back (along Y).  If you use `orient=` you may need
to apply spin to get the desired position.  The mask CENTER will be the center of the cut plane, so normal use would
be to center the mask on a parent object.  The `size` parameter defines a centered region that defines the extent of the mask, so it
should be larger than your object; you can give a scalar to produce a cube whose sides are equal.  The actual mask object will occupy
approximately half the volume.

The `pattern` parameter is a pattern descriptor or list of descriptors as accepted by
[`partition_path()`](#functionmodule-partition_path).  The basic descriptor strings are
`"sawtooth"`, `"square"`, `"triangle"`, `"halfsine"`,
`"semicircle"`, `"sinewave"`, `"comb"`, `"finger"`, `"dovetail"`,
`"hammerhead"`, and `"jigsaw"`.  These can be combined with each other or
with modifiers to change their size and shape or build up more complex
compound patterns.  A simple example is "jigsaw 6x" creates six copies of
the jigsaw pattern.  See [`partition_path()`](#functionmodule-partition_path) for details on the pattern specification.

Pattern width means the X separation between the first and last points, not its bounding box.
When patterns are joined they are connected end to end from their first and last points;
no space is added for overhangs.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.
You will generally want your entire cut to be a little bit shorter than your object so that
the cut geometry doesn't produce detached pieces near the boundary.  By setting one of these
parameters you can stretch or shrink a pattern so it fits on your object.

The other way to expand a pattern to fit your object is by repetition.  You can repeat
a single unit as described above by adding a multiplier to its string.  If you give
`cut_width` then your entire (possibly compound) pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

The `offset` parameter provides fitting clearance: A negative value shrinks the retained side
away from the cut plane; a positive value expands the shape, making the fit tighter.
The offset is calculated using a rounded 2D offset() call.
In order to produce a mask for the mating part give `flip=true`.  Giving
`flip="both"` produces a mask that removes the border between two cut parts assuming that offset<0.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | Scalar, 3D [X,Y,Z] coverage, or planar [X,Y] coverage. Default: 100

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`planar`             | Create a 2D difference mask keeping Y+ by default. Default: false
`pattern`            | String, descriptor list, or open 2D pattern. Default: undef (flat cut)
`pattern_size`       | Target endpoint width, or [endpoint width, Y span]. Default: unchanged
`pattern_width`      | Target endpoint width without Y scaling; exclusive with pattern_size.
`repeat`             | Exact count, or "odd", "even", "any" with cut_width. Default: 1, or "odd" with cut_width
`cut_width`          | Available endpoint span for automatic repetition. Default: undef
`flip`               | Keep the normal side, opposite side, or both: false, true, "both". Default: false
`offset`             | Expansion of the retained side; negative provides clearance. Default: 0
`anchor`             | Anchor on the centered nominal size box/rectangle. Default: CENTER
`spin`               | Rotation about local Z before orientation. Default: 0
`orient`             | Orient local Z+ toward this direction. Ignored in 2D. Default: UP
`convexity`          | Preview convexity. Default: 10

**Example 1:** In its native orientation, the basic mask keeps the part where Z&gt;0 and removes the part where Z&lt;0.

<img align="left" alt="half\_mask() Example 1" src="images/partitions/half_mask.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    half_mask([100,70,60],pattern="jigsaw 16x6",cut_width=75,$fn=32);

**Example 2:** Apply the above mask to keep the upper half of a cuboid

<img align="left" alt="half\_mask() Example 2" src="images/partitions/half_mask_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    diff()
    cuboid([80,50,40])
        half_mask([100,70,60],pattern="jigsaw 16x6",cut_width=75,$fn=32);

**Example 3:** The mask is centered relative to the parent regardless of the parent location

<img align="left" alt="half\_mask() Example 3" src="images/partitions/half_mask_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    diff()
    cube([80,50,40])
      orient(RIGHT)
        half_mask(100,pattern="dovetail 14x6",cut_width=45);

<br clear="all" /><br/>

**Example 4:** If you use `orient=` instead of [`orient()`](attachments.scad#module-orient) then the mask appears with a different spin.

<img align="left" alt="half\_mask() Example 4" src="images/partitions/half_mask_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    diff()
    cube([80,50,40])
        half_mask(100,pattern="dovetail 14x6",cut_width=45,orient=RIGHT);

**Example 5:** Adjusting the spin

<img align="left" alt="half\_mask() Example 5" src="images/partitions/half_mask_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    diff()
    cube([80,50,40])
        half_mask(100,pattern="dovetail 14x6",cut_width=45,orient=LEFT,spin=35);

**Example 6:** Orienting the mask diagonally

<img align="left" alt="half\_mask() Example 6" src="images/partitions/half_mask_6.png" width="320" height="240">

    include <BOSL2/std.scad>
    diff()
    cube([80,50,40])
      orient(LEFT+BACK)
        half_mask(100,pattern="dovetail 14x6",cut_width=45);

<br clear="all" /><br/>

**Example 7:** An angle mask on a cylinder

<img align="left" alt="half\_mask() Example 7" src="images/partitions/half_mask_7.png" width="320" height="240">

    include <BOSL2/std.scad>
    diff()
    cyl(h=50,d=80,anchor=BOT,$fn=64)
       orient(BACK+DOWN)
          half_mask(100,pattern="triangle 16x6",cut_width=70);

<br clear="all" /><br/>

**Example 8:** Constructing both parts using `flip`.

<img align="left" alt="half\_mask() Example 8" src="images/partitions/half_mask_8.png" width="320" height="240">

    include <BOSL2/std.scad>
    ycopies(n=2, spacing=30)
    diff()
      cuboid([80,50,40])
        orient(BACK)
          half_mask(100,pattern="dovetail 20x8",cut_width=75,
                    flip=$idx==0,offset=-0.15);

<br clear="all" /><br/>

**Example 9:** Using `flip="both"` with `offset` to remove only a clearance band, leaving both pieces in their original positions.

<img align="left" alt="half\_mask() Example 9" src="images/partitions/half_mask_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    diff()
      cuboid([40,50,30])
         orient(RIGHT)
           half_mask(60,pattern="jigsaw 12x4",cut_width=45,
                     flip="both",offset=-0.5,$fn=32);

<br clear="all" /><br/>

**Example 10:** Masking in 2D

<img align="left" alt="half\_mask() Example 10" src="images/partitions/half_mask_10.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    diff()
      rect([80,50])
         half_mask(100,planar=true,pattern="sinewave 20x6",cut_width=75,
                   offset=-0.15,$fn=32);

---

## Section: Partition Paths


### Function/Module: partition\_path()

**Synopsis:** Compute a jigsaw style cut path from a descriptor list <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking), [Paths](Topics#paths)

**See Also:** [stroke()](drawing.scad#module-stroke), [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [half\_mask()](#module-half_mask)

**Usage:** Function returning an open seam or a closed polygon boundary

- p = partition_path(pattern, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [length=|l=], [path=], [y=], [seglen=], [segwidth=]);

**Usage:** Module producing an open 2D stroke

- partition_path(pattern, [width=], [pattern_size=|pattern_width=], [repeat=], [cut_width=], [length=|l=], [path=], [seglen=], [segwidth=]);

**Usage:** Module producing a filled 2D polygon

- partition_path(pattern, y=, [pattern_size=|pattern_width=], [repeat=], [cut_width=], [length=|l=], [path=], [seglen=], [segwidth=]);

**Description:** 

Constructs a cutting path for partitioning an object. The function returns a point list. The
module produces a stroke or, if `y` is given, a polygon.
This module does not accept children.

**Describing one pattern**
The `pattern` parameter may be a single descriptor or a list of descriptors.
Each descriptor describes a pattern section, and all of the sections combine to
form the full pattern path returned by `partition_path()`.  The output path
is centered in X except in the special case when `pattern=path` noted below.

Most descriptors are strings.  The two exceptions are
* A numeric descriptor makes a flat section of that positive length at Y=0.
* A 2D-path descriptor is inserted directly into the path, shifted in X to align it with neighboring elements.  If you give
  a path alone with `pattern=p` then the path is not shifted, but left in its native position.  If you give `pattern=[p]`
  then it is centered.

Width of a pattern is X distance between the first and last points, NOT the bounding-box width.
Sections join end-to-start in X without being translated in Y; unequal endpoint heights are connected
by straight segments.  Intermediate points may backtrack or overhang.
Use explicit flat sections when you need extra spacing.

The string descriptors are formed from a shape name followed by a sequence of optional modifiers.
Pattern shapes appear by default with a size of `seglen` x `segwidth`, which defaults to 25 x 25.
The pattern shape names are:
- `"flat"`: A flat section.
- `"sawtooth"`: A sawtooth halfwave, with the peak to the left.
- `"square"`: A square halfwave.
- `"triangle"`: A triangular halfwave, with the peak in the center.
- `"halfsine"`: Half of a sine-wave.
- `"semicircle"`: The top half of a circle.
- `"sinewave"`: A full sine wave.
- `"comb"`: A modified square halfwave, with walls at a 2° angle.
- `"finger"`: A modified square halfwave with walls at a 20° angle.
- `"dovetail"`: A modified square halfwave with walls dovetailed out by 9°.
- `"hammerhead"`: A shape useful for making T-slots.
- `"jigsaw"`: The classic interlocking jigsaw puzzle tab shape.

The modifier suffixes are:
- `"<SHAPE> 3x"`: make 3 copies of the preceding shape
- `"<SHAPE> 20x30"`: Resize the preceding result to width 20 and Y span 30.
- `"<SHAPE> xflip"`: Reflect the shape in X.
- `"<SHAPE> yflip"`: flip the shape in Y across Y=0.
- `"<SHAPE> addflip"`: Concatenate "<SHAPE>" and "<SHAPE> xflip yflip", scaling each copy by 1/2 in both dimensions.
- `"<SHAPE> wave"`: Same as "<SHAPE> addflip".
- `"<SHAPE> skew:15"`: Skews the shape by 15 degrees.
- `"<SHAPE> pinch:33"` or `"<SHAPE> pinch:33%"`: Pinches the top of the shape to 33% the width of the bottom.  Valid range is 0–200.  At 0 the top collapses to a point; at 100 the shape is unchanged; at 200 the top flares to double the width.
- `"<SHAPE> pinch:20deg"`: Pinches the top of the shape by angling each wall inward by 20°.  Negative angles flare the walls outward.  Errors if the angle would cause the walls to cross.
- `"flat 40"`: A flat section of explicit length 40 (equivalent to placing the scalar `40` in a descriptor list).
Modifiers are processed left to right in order.

**Global sizing and repetition**
Global sizing operations act on the complete pattern after it is assembled.
A scalar `pattern_size` scales X and Y uniformly so the pattern is the specified width; `pattern_size=[w,h]` scales
X and Y independently to the specified size.  If you set `pattern_width` then the pattern is stretched in X to the specified
width, while Y values remain unchanged and do not scale.  The `pattern_size` and `pattern_width` options are
mutually exclusive and operate before repetition. Scaling in X is
about the middle point between the endpoints; scaling in Y is about Y=0.

If you give `cut_width` then your entire pattern is repeated as many times
as possible in the specified width.  You can use `repeat="odd"`, `"even"`
to require that the number of copies be odd or even, which controls how the copies
will center on your shape: in the odd case one copy will be centered and in the even case
the two copies will meet at the center.  As usual, the size of the pattern is determined
by its endpoint span, not its bounding box.  If you set `repeat="any"` then either case
is permitted.  You can also give `repeat=n` to produce exactly `n` copies, in which
case you cannot give `cut_width`.

**End extensions, mapping, and closure**
The `length` (`l`) parameter supplies a minimum total endpoint span AFTER repetition. It extends each
end by the same amount horizontally at its own Y height.

The `path` parameter specifies a path for the pattern to follow instead of a simple straight line path.
The X coordinate of the pattern maps along your path and Y is the normal distance left of the path.
The pattern's Y=0 line follows the path.  The mapping bends the pattern point by point rather than placing
rigid copies.  If the path is too long for the pattern only its center is used; if the path is too short
it is extrapolated linearly from its end segments.

Sizing, `cut_width`, and `length` apply BEFORE mapping, and do not measure the final output's
X extent or patterned arc length. The unpatterned end sections follow the route and need not
remain straight.  Sharp bends or large excursions can distort or self-intersect.

Finally, `y` closes the path that Y coordinate. It must lie strictly outside
the final pattern's Y extent. The function returns the closed boundary (without a repeated final
vertex); the module fills it with polygon().
Explicit `repeat=0` or `pattern=[]` returns an empty path and no module geometry unless
`length` is supplied. In that case, create a Y=0 line of that span.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`pattern`            | Descriptor or list of descriptors

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`pattern_size`       | If a scalar then uniformly scale the pattern to specified width; if [width, height] then scale the pattern to that size.
`pattern_width`      | stretch the pattern width to specified dimension while leaving Y unchanged.
`repeat`             | If `cut_width` is given then "odd", "even" or "any" to require an odd number, even number or any number of repeats respectively.   If `cut_width` is not given, then the exact number of pattern copies to generate.  Default: "odd" with `cut_width`, 1 without
`cut_width`          | Available width for automatic repetition. Default: undef
`length`             / `l`                  | Minimum output path width after repetition. Default: undef (no extension)
`path`               | The pattern follows this path instead of a straight line. Default: straight line
`y`                  | Final polygon closure coordinate. Default: do not close
`width`              | (module) Stroke thickness.  Default: 1
`seglen`             | Default width of named sections. Default: 25
`segwidth`           | Default transverse dimension of named sections. Default: 25

**Example 1:** Standard section shapes.

<img align="left" alt="partition\_path() Example 1" src="images/partitions/partition_path.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["flat"]), width=3);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="partition\_path() Example 2" src="images/partitions/partition_path_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["sawtooth"]), width=3);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="partition\_path() Example 3" src="images/partitions/partition_path_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["square"]), width=3);

<br clear="all" /><br/>

**Example 4:** 

<img align="left" alt="partition\_path() Example 4" src="images/partitions/partition_path_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["triangle"]), width=3);

<br clear="all" /><br/>

**Example 5:** 

<img align="left" alt="partition\_path() Example 5" src="images/partitions/partition_path_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["halfsine"], $fn=24), width=3);

<br clear="all" /><br/>

**Example 6:** 

<img align="left" alt="partition\_path() Example 6" src="images/partitions/partition_path_6.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["semicircle"], $fn=24), width=3);

<br clear="all" /><br/>

**Example 7:** 

<img align="left" alt="partition\_path() Example 7" src="images/partitions/partition_path_7.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["comb"]), width=3);

<br clear="all" /><br/>

**Example 8:** 

<img align="left" alt="partition\_path() Example 8" src="images/partitions/partition_path_8.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["finger"]), width=3);

<br clear="all" /><br/>

**Example 9:** 

<img align="left" alt="partition\_path() Example 9" src="images/partitions/partition_path_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["dovetail"]), width=3);

<br clear="all" /><br/>

**Example 10:** 

<img align="left" alt="partition\_path() Example 10" src="images/partitions/partition_path_10.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["hammerhead"]), width=3);

<br clear="all" /><br/>

**Example 11:** 

<img align="left" alt="partition\_path() Example 11" src="images/partitions/partition_path_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["jigsaw"], $fn=24), width=3);

<br clear="all" /><br/>

**Example 12:** Sizing a shape with a `WxH` modifier.

<img align="left" alt="partition\_path() Example 12" src="images/partitions/partition_path_12.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["jigsaw 40x20"], $fn=36), width=3);

<br clear="all" /><br/>

**Example 13:** Flipping a shape front-to-back with `yflip`.

<img align="left" alt="partition\_path() Example 13" src="images/partitions/partition_path_13.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["hammerhead yflip"]), width=3);

<br clear="all" /><br/>

**Example 14:** Reversing a shape left-to-right with `xflip`.

<img align="left" alt="partition\_path() Example 14" src="images/partitions/partition_path_14.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["sawtooth xflip"]), width=3);

<br clear="all" /><br/>

**Example 15:** Building a full wave with `addflip`.

<img align="left" alt="partition\_path() Example 15" src="images/partitions/partition_path_15.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["sawtooth addflip"]), width=3);

<br clear="all" /><br/>

**Example 16:** Repeating a shape with `Nx`.

<img align="left" alt="partition\_path() Example 16" src="images/partitions/partition_path_16.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["sawtooth 5x"]), width=3);

<br clear="all" /><br/>

**Example 17:** Combining multiple modifiers.

<img align="left" alt="partition\_path() Example 17" src="images/partitions/partition_path_17.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    stroke(partition_path(["halfsine addflip yflip 40x30 3x"]), width=3);

**Example 18:** A numeric entry is a flat section of that length.

<img align="left" alt="partition\_path() Example 18" src="images/partitions/partition_path_18.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path([30]), width=3);

<br clear="all" /><br/>

**Example 19:** `"flat N"` is equivalent and more readable in mixed lists.

<img align="left" alt="partition\_path() Example 19" src="images/partitions/partition_path_19.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["flat 30"]), width=3);

<br clear="all" /><br/>

**Example 20:** Skewing a shape.

<img align="left" alt="partition\_path() Example 20" src="images/partitions/partition_path_20.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["square skew:15"]), width=3);

<br clear="all" /><br/>

**Example 21:** Pinching a shape by percentage.

<img align="left" alt="partition\_path() Example 21" src="images/partitions/partition_path_21.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["square pinch:30"]), width=3);

<br clear="all" /><br/>

**Example 22:** Pinching a shape by wall angle — positive angles narrow the top.

<img align="left" alt="partition\_path() Example 22" src="images/partitions/partition_path_22.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["square pinch:20deg"]), width=3);

<br clear="all" /><br/>

**Example 23:** Negative `deg` angles flare the top wider.

<img align="left" alt="partition\_path() Example 23" src="images/partitions/partition_path_23.png" width="320" height="240">

    include <BOSL2/std.scad>
    stroke(partition_path(["square pinch:-9deg"]), width=3);

<br clear="all" /><br/>

**Example 24:** You can pass a 2D path directly as a segment; it is used as-is (no scaling).

<img align="left" alt="partition\_path() Example 24" src="images/partitions/partition_path_24.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    cust_path = scale([40,30], p=yscale(2, p=arc(n=15, r=0.5, cp=[0.5,0], start=180, angle=-180)));
    stroke(partition_path([cust_path]), width=3);

**Example 25:** The module returns a stroke which you can extrude into a mask for dividing parts

<img align="left" alt="partition\_path() Example 25" src="images/partitions/partition_path_25.png" width="320" height="240">

    include <BOSL2/std.scad>
    linear_extrude(height=100)
       partition_path([
               20,
               "jigsaw",
               5,
               "jigsaw yflip",
               20,
               "hammerhead 30x20",
               20,
               "jigsaw yflip",
               5,
               "jigsaw", 20,
           ],
           width=3,
           $fn=24
       );

<br clear="all" /><br/>

**Example 26:** Use `repeat=` to repeat a the entire pattern.

<img align="left" alt="partition\_path() Example 26" src="images/partitions/partition_path_26.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_path(
        ["jigsaw", "jigsaw yflip"],
         repeat=3,
        $fn=24,
        width=3);

<br clear="all" /><br/>

**Example 27:** To make a mask that you can intersect with or difference from a part, you can close the path with the `y` option, offset by a clearance, and then extrude the shape

<img align="left" alt="partition\_path() Example 27" src="images/partitions/partition_path_27.png" width="320" height="240">

    include <BOSL2/std.scad>
    $slop = 0.2;
    linear_extrude(height=100)
      offset(r=-$slop)
      partition_path(
          [
           "flat 40",
           "dovetail 40x25",
           "flat 10",
           "jigsaw yflip",
           "flat 40",
           "hammerhead 30x20",
           "flat 40",
           "jigsaw yflip",
           "flat 10",
           "jigsaw",
           "flat 40"
            ],
          y=150,
          $fn=24
        );

<br clear="all" /><br/>

**Example 28:** You can use list comprehensions in constructing partition path descriptions.

<img align="left" alt="partition\_path() Example 28" src="images/partitions/partition_path_28.png" width="480" height="360">

    include <BOSL2/std.scad>
    partition_path([
            50,
            "jigsaw",
            30,
            for (i=[1:4])
              each ["sawtooth", "triangle"],
            30,
            "jigsaw yflip",
            50,
        ],
        y=150,
        $fn=24
    );

<br clear="all" /><br/>

**Example 29:** Resize the whole pattern and repeat the largest odd number that fit in `cut_width`.

<img align="left" alt="partition\_path() Example 29" src="images/partitions/partition_path_29.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_path(["jigsaw","dovetail"],pattern_size=[30,8],cut_width=95,length=120,width=1.5,$fn=24);

**Example 30:** Assemble a composite unit and repeat it twice.

<img align="left" alt="partition\_path() Example 30" src="images/partitions/partition_path_30.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_path(["jigsaw 15x6",5,"dovetail 15x6 yflip"],repeat=2,width=1.5,$fn=24);

**Example 31:** When you give a path the pattern is centered on it and uses only the part it needs

<img align="left" alt="partition\_path() Example 31" src="images/partitions/partition_path_31.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_path("dovetail 12x8",repeat=15,
                   path=circle(d=100, $fn=200),width=1,$fn=24);

<br clear="all" /><br/>

**Example 32:** If the path is too short it's end segments are extended as required to either fit all the requested repeats or to reach the specified length.  In this example both the repeats and extended length appear on the extrapolated straight ends.

<img align="left" alt="partition\_path() Example 32" src="images/partitions/partition_path_32.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_path("dovetail 12x8",repeat=18, length=280,
                   path=arc(d=100, angle=[105, 255],n=64),width=1);

**Example 33:** In this example, `pattern_width` is set to the exact length of a path whose first and last points are the same

<img align="left" alt="partition\_path() Example 33" src="images/partitions/partition_path_33.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_path("jigsaw 12x8 25x",pattern_width=PI*100,
                   path=list_wrap(circle(d=100, $fn=200),$fn=24));

<br clear="all" /><br/>

**Example 34:** Add space asymmetrically to shift the pattern away from the center

<img align="left" alt="partition\_path() Example 34" src="images/partitions/partition_path_34.png" width="320" height="240">

    include <BOSL2/std.scad>
    middle=partition_path("jigsaw 20x8",repeat=3);
    partition_path([20,middle,5],width=1.5);

<br clear="all" /><br/>

---

## Section: Legacy Partitioning

These legacy partitioning functions will eventually go away.  Use
[`half_mask()`](#module-half_mask), [`back_half()`](#functionmodule-back_half) and [`partition_path()`](#functionmodule-partition_path) instead.

### Module: partition\_mask()

**Synopsis:** Creates a mask to remove half an object with the remaining half suitable for reassembly. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking), [Paths](Topics#paths)

**See Also:** [partition\_cut\_mask()](#module-partition_cut_mask), [partition()](#module-partition), [dovetail()](joiners.scad#module-dovetail), [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [partition\_path()](#functionmodule-partition_path)

**Usage:** 

- partition_mask(l, w, h, [cutsize], [cutpath], [gap], [inverse], [$slop=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

This module is deprecated and will be removed in the future.  Use [`half_mask()`](#module-half_mask) instead.
Creates a mask that you can use to difference or intersect with an object to remove half of it,
leaving behind a side designed to allow assembly of the sub-parts.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | The length of the cut axis.
`w`                  | The width of the part to be masked, back from the cut plane.
`h`                  | The height of the part to be masked.
`cutsize`            | The width of the cut pattern to be used.
`cutpath`            | The cutpath to use.  Standard named paths are "flat", "sawtooth", "sinewave", "comb", "finger", "dovetail", "hammerhead", and "jigsaw".  Alternatively, you can give a cutpath as a 2D path, where X is between 0 and 1, and Y is between -0.5 and 0.5.
`gap`                | Empty gaps between cutpath iterations.  Default: 0
`cutpath_centered`   | Ensures the cutpath is always centered.  Default: true
`inverse`            | If true, create a cutpath that is meant to mate to a non-inverted cutpath.
`convexity`          | Max number of times a line could intersect a wall of the surface being formed. Module only.  Default: 10
`spin`               | Rotate this many degrees around the Z axis.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top towards.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`$slop`              | The amount to shrink the mask by, to correct for printer-specific fitting.

**Example 1:** 

<img align="left" alt="partition\_mask() Example 1" src="images/partitions/partition_mask.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=50, gap=0, cutpath="jigsaw", $fn=12);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="partition\_mask() Example 2" src="images/partitions/partition_mask_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=50, gap=10, cutpath="jigsaw", $fn=12);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="partition\_mask() Example 3" src="images/partitions/partition_mask_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_mask(w=50, gap=10, cutpath="jigsaw", inverse=true, $fn=12);

**Example 4:** 

<img align="left" alt="partition\_mask() Example 4" src="images/partitions/partition_mask_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_mask(w=50, gap=10, cutsize=4, cutpath="jigsaw", $fn=12);

**Example 5:** 

<img align="left" alt="partition\_mask() Example 5" src="images/partitions/partition_mask_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_mask(w=50, gap=10, cutsize=4, cutpath="jigsaw", cutpath_centered=false, $fn=12);

**Example 6:** 

<img align="left" alt="partition\_mask() Example 6" src="images/partitions/partition_mask_6.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_mask(w=50, gap=10, cutsize=[4,20], cutpath="jigsaw", $fn=12);

**Example 7:** 

<img align="left" alt="partition\_mask() Example 7" src="images/partitions/partition_mask_7.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="sawtooth");

<br clear="all" /><br/>

**Example 8:** 

<img align="left" alt="partition\_mask() Example 8" src="images/partitions/partition_mask_8.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="sinewave", $fn=12);

<br clear="all" /><br/>

**Example 9:** 

<img align="left" alt="partition\_mask() Example 9" src="images/partitions/partition_mask_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="comb");

<br clear="all" /><br/>

**Example 10:** 

<img align="left" alt="partition\_mask() Example 10" src="images/partitions/partition_mask_10.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="finger");

<br clear="all" /><br/>

**Example 11:** 

<img align="left" alt="partition\_mask() Example 11" src="images/partitions/partition_mask_11.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="dovetail");

<br clear="all" /><br/>

**Example 12:** 

<img align="left" alt="partition\_mask() Example 12" src="images/partitions/partition_mask_12.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="hammerhead");

<br clear="all" /><br/>

**Example 13:** 

<img align="left" alt="partition\_mask() Example 13" src="images/partitions/partition_mask_13.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_mask(w=20, cutpath="jigsaw", $fn=12);

<br clear="all" /><br/>

---

### Module: partition\_cut\_mask()

**Synopsis:** Creates a mask to cut an object into two subparts that can be reassembled. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking), [Paths](Topics#paths)

**See Also:** [partition\_mask()](#module-partition_mask), [partition()](#module-partition), [dovetail()](joiners.scad#module-dovetail), [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [partition\_path()](#functionmodule-partition_path)

**Usage:** 

- partition_cut_mask(l, [cutsize], [cutpath], [gap], [inverse], [$slop=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

This function is deprecated and will be removed in the future.  Use [`partition_path()`](#functionmodule-partition_path) instead.
Creates a mask that you can use to difference with an object to cut it into two sub-parts that can be assembled.
The `$slop` value is important to get the proper fit and should probably be smaller than 0.2.  The examples below
use larger values to make the mask easier to see.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | The length of the cut axis.
`h`                  | The height of the part to be masked.
`cutsize`            | The width of the cut pattern to be used.  Default: 10
`cutpath`            | The cutpath to use.  Standard named paths are "flat", "sawtooth", "sinewave", "comb", "finger", "dovetail", "hammerhead", and "jigsaw".  Alternatively, you can give a cutpath as a 2D path, where X is between 0 and 1, and Y is between -0.5 and 0.5.  Default: "jigsaw"
`gap`                | Empty gaps between cutpath iterations.  Default: 0
`cutpath_centered`   | Ensures the cutpath is always centered.  Default: true
`spin`               | Rotate this many degrees around the Z axis.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top towards.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`convexity`          | Max number of times a line could intersect a wall of the surface being formed. Module only.  Default: 10
`$slop`              | The width of the cut mask, to correct for printer-specific fitting.

**Example 1:** 

<img align="left" alt="partition\_cut\_mask() Example 1" src="images/partitions/partition_cut_mask.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_cut_mask(gap=0, cutpath="dovetail");

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="partition\_cut\_mask() Example 2" src="images/partitions/partition_cut_mask_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_cut_mask(gap=10, cutpath="dovetail");

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="partition\_cut\_mask() Example 3" src="images/partitions/partition_cut_mask_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    partition_cut_mask(gap=10, cutsize=15, cutpath="dovetail");

<br clear="all" /><br/>

**Example 4:** 

<img align="left" alt="partition\_cut\_mask() Example 4" src="images/partitions/partition_cut_mask_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(gap=10, cutsize=[15,15], cutpath="dovetail");

**Example 5:** 

<img align="left" alt="partition\_cut\_mask() Example 5" src="images/partitions/partition_cut_mask_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(gap=10, cutsize=[15,15], cutpath="dovetail", cutpath_centered=false);

**Example 6:** 

<img align="left" alt="partition\_cut\_mask() Example 6" src="images/partitions/partition_cut_mask_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="sawtooth",$slop=0.5);

**Example 7:** 

<img align="left" alt="partition\_cut\_mask() Example 7" src="images/partitions/partition_cut_mask_7.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="sinewave",$slop=0.5,$fn=12);

**Example 8:** 

<img align="left" alt="partition\_cut\_mask() Example 8" src="images/partitions/partition_cut_mask_8.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="comb",$slop=0.5);

**Example 9:** 

<img align="left" alt="partition\_cut\_mask() Example 9" src="images/partitions/partition_cut_mask_9.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="finger",$slop=0.5);

**Example 10:** 

<img align="left" alt="partition\_cut\_mask() Example 10" src="images/partitions/partition_cut_mask_10.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="dovetail",$slop=1);

**Example 11:** 

<img align="left" alt="partition\_cut\_mask() Example 11" src="images/partitions/partition_cut_mask_11.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="hammerhead",$slop=1);

**Example 12:** 

<img align="left" alt="partition\_cut\_mask() Example 12" src="images/partitions/partition_cut_mask_12.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition_cut_mask(cutpath="jigsaw",h=10,$slop=0.5,$fn=12);

---

### Module: partition()

**Synopsis:** Cuts an object in two with matched joining edges, then separates the parts. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Partitions](Topics#partitions), [Masking](Topics#masking), [Paths](Topics#paths)

**See Also:** [partition\_cut\_mask()](#module-partition_cut_mask), [partition\_mask()](#module-partition_mask), [dovetail()](joiners.scad#module-dovetail), [half\_of()](#functionmodule-half_of), [left\_half()](#functionmodule-left_half), [right\_half()](#functionmodule-right_half), [front\_half()](#functionmodule-front_half), [back\_half()](#functionmodule-back_half), [bottom\_half()](#functionmodule-bottom_half), [top\_half()](#functionmodule-top_half), [partition\_path()](#functionmodule-partition_path)

**Usage:** 

- partition(size, [spread], [cutsize], [cutpath], [gap], [spin], [$slop=]) CHILDREN;

**Description:** 

This module is deprecated and will be removed in the future.  Use [`back_half()`](#functionmodule-back_half) instead.
Partitions an object into two parts, spread apart a small distance, with matched joining edges.
If you only need one side of the partition you can use `$idx` in the children.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | The [X,Y,Z] size of the object to partition.
`spread`             | The distance to spread the two parts by. Default: 10

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`cutsize`            | The width of the cut pattern to be used.  Default: 10
`cutpath`            | The cutpath to use.  Standard named paths are "flat", "sawtooth", "sinewave", "comb", "finger", "dovetail", "hammerhead", and "jigsaw".  Alternatively, you can give a cutpath as a 2D path, where X is between 0 and 1, and Y is between -0.5 and 0.5.  Default: "jigsaw"
`gap`                | Empty gaps between cutpath iterations.  Default: 0
`cutpath_centered`   | Ensures the cutpath is always centered.  Default: true
`spin`               | Rotate this many degrees around the Z axis.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`convexity`          | Max number of times a line could intersect a wall of the surface being formed. Module only.  Default: 10
`$slop`              | Extra gap to leave to correct for printer-specific fitting.

**Side Effects:** 

- `$idx` is set to 0 on the back part and 1 on the front part.

**Example 1:** 

<img align="left" alt="partition() Example 1" src="images/partitions/partition.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=12, cutpath="dovetail") cylinder(h=50, d=80, center=false);

**Example 2:** 

<img align="left" alt="partition() Example 2" src="images/partitions/partition_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=12, gap=10, cutpath="dovetail") cylinder(h=50, d=80, center=false);

**Example 3:** 

<img align="left" alt="partition() Example 3" src="images/partitions/partition_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=12, gap=10, cutpath="dovetail", cutpath_centered=false) cylinder(h=50, d=80, center=false);

**Example 4:** 

<img align="left" alt="partition() Example 4" src="images/partitions/partition_4.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=20, gap=10, cutsize=15, cutpath="dovetail") cylinder(h=50, d=80, center=false);

**Example 5:** 

<img align="left" alt="partition() Example 5" src="images/partitions/partition_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=25, gap=10, cutsize=[20,20], cutpath="dovetail") cylinder(h=50, d=80, center=false);

**Example 6:** 

<img align="left" alt="partition() Example 6" src="images/partitions/partition_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(cutpath="sawtooth") cylinder(h=50, d=80, center=false);

**Example 7:** 

<img align="left" alt="partition() Example 7" src="images/partitions/partition_7.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(cutpath="sinewave") cylinder(h=50, d=80, center=false);

**Example 8:** 

<img align="left" alt="partition() Example 8" src="images/partitions/partition_8.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(cutpath="comb") cylinder(h=50, d=80, center=false);

**Example 9:** 

<img align="left" alt="partition() Example 9" src="images/partitions/partition_9.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(cutpath="finger") cylinder(h=50, d=80, center=false);

**Example 10:** 

<img align="left" alt="partition() Example 10" src="images/partitions/partition_10.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=12, cutpath="dovetail") cylinder(h=50, d=80, center=false);

**Example 11:** 

<img align="left" alt="partition() Example 11" src="images/partitions/partition_11.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(spread=12, cutpath="hammerhead") cylinder(h=50, d=80, center=false);

**Example 12:** 

<img align="left" alt="partition() Example 12" src="images/partitions/partition_12.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(cutpath="jigsaw", $fn=12) cylinder(h=50, d=80, center=false);

**Example 13:** Using `$idx` to display only the back piece of the partition

<img align="left" alt="partition() Example 13" src="images/partitions/partition_13.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    partition(cutpath="jigsaw", $fn=12)
      if ($idx==0) cylinder(h=50, d=80, center=false);

---

