# LibFile: ball\_bearings.scad

Models for standard ball bearing cartridges.

To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>

## File Contents

1. [Section: Ball Bearing Models](#section-ball-bearing-models)
    - [`ball_bearing()`](#module-ball_bearing) – Creates a standardized ball bearing assembly. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

2. [Section: Ball Bearing Info](#section-ball-bearing-info)
    - [`ball_bearing_info()`](#function-ball_bearing_info) – Returns size info for a standardized ball bearing assembly.


## Section: Ball Bearing Models


### Module: ball\_bearing()

**Synopsis:** Creates a standardized ball bearing assembly. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Parts](Topics#parts), [Bearings](Topics#bearings)

**See Also:** [linear\_bearing()](linear_bearings.scad#module-linear_bearing), [lmXuu\_bearing()](linear_bearings.scad#module-lmxuu_bearing), [lmXuu\_housing()](linear_bearings.scad#module-lmxuu_housing)

**Usage:** 

- ball_bearing(trade_size, [id=], [od=], [width=], [shield=], [flange=], [fd=], [fw=], [rounding=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates a model of a ball bearing assembly.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`trade_size`         | String name of a standard ball bearing trade size.  ie: "608", "6902ZZ", or "R8"
`id`                 | Inner diameter of ball bearing assembly.
`od`                 | Outer diameter of ball bearing assembly.
`width`              | Width of ball bearing assembly.
`shield`             | If true, the ball bearing assembly has a shield.
`flange`             | If true, the ball bearing assembly has a flange.
`fd`                 | Diameter of the flange (required if `flange=true`).
`fw`                 | Width of the flange (required if `flange=true`).
`rounding`           | Edge rounding radius, if any. The outermost top and bottom edges are rounded by this amount. The edges of the inner hole are also rounded. If you set `trade_size` and you want edges rounded, you must set `rounding` yourself. This parameter has no default value because the rounding depends on manufacturer and bearing size.
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top towards, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Example 1:** 

<img align="left" alt="ball\_bearing() Example 1" src="images/ball_bearings/ball_bearing.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing("608", $fn=72);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="ball\_bearing() Example 2" src="images/ball_bearings/ball_bearing_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing("608ZZ", $fn=72);

<br clear="all" /><br/>

**Example 3:** 

<img align="left" alt="ball\_bearing() Example 3" src="images/ball_bearings/ball_bearing_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing("R8", $fn=72);

<br clear="all" /><br/>

**Example 4:** 

<img align="left" alt="ball\_bearing() Example 4" src="images/ball_bearings/ball_bearing_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing(id=12,od=32,width=10,shield=false, $fn=72);

<br clear="all" /><br/>

**Example 5:** 

<img align="left" alt="ball\_bearing() Example 5" src="images/ball_bearings/ball_bearing_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing("MF105ZZ", $fn=72);

<br clear="all" /><br/>

**Example 6:** 

<img align="left" alt="ball\_bearing() Example 6" src="images/ball_bearings/ball_bearing_6.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing("F688ZZ", $fn=72);

<br clear="all" /><br/>

**Example 7:** With flange, shield, and rounded edges.

<img align="left" alt="ball\_bearing() Example 7" src="images/ball_bearings/ball_bearing_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/ball_bearings.scad>
    ball_bearing(id=12,od=24,width=6,shield=true, flange=true, fd=26.5, fw=1.5, rounding=0.6, $fn=72);

---

## Section: Ball Bearing Info


### Function: ball\_bearing\_info()

**Synopsis:** Returns size info for a standardized ball bearing assembly.

**Topics:** [Parts](Topics#parts), [Bearings](Topics#bearings)

**See Also:** [ball\_bearing()](#module-ball_bearing), [linear\_bearing()](linear_bearings.scad#module-linear_bearing), [lmXuu\_info()](linear_bearings.scad#function-lmxuu_info)

**Usage:** 

- info = ball_bearing_info(trade_size);

**Description:** 

Get dimensional info for a standard metric ball bearing cartridge.
Returns `[SHAFT_DIAM, OUTER_DIAM, WIDTH, SHIELDED, FLANGED, FLANGE_DIAM, FLANGE_WIDTH]` for the cylindrical cartridge.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | Inner diameter of lmXuu bearing, in mm.

---

