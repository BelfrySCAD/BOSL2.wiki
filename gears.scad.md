# LibFile: gears.scad

Spur Gears, Bevel Gears, Racks, Cylindrical and Globoid Worm Gears.
Inspired by code by Leemon Baird, 2011, Leemon@Leemon.com

To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>

## File Contents

1. [Section: Parameter order and migration](#section-parameter-order-and-migration)

2. [Section: Legacy Gear Parameters and Migration](#section-legacy-gear-parameters-and-migration)

3. [Section: Quick Introduction to Gears](#section-quick-introduction-to-gears)
    1. [Subsection: Involute Spur Gears](#subsection-involute-spur-gears)
    2. [Subsection: Corrected Gears and Profile Shifting](#subsection-corrected-gears-and-profile-shifting)
    3. [Subsection: Helical Gears](#subsection-helical-gears)
    4. [Subsection: Herringbone Gears](#subsection-herringbone-gears)
    5. [Subsection: Ring Gears (Internal Gears)](#subsection-ring-gears-internal-gears)
    6. [Subsection: Worm Drive](#subsection-worm-drive)
    7. [Subsection: Bevel Gears](#subsection-bevel-gears)
    8. [Subsection: Crown Gears (Face Gears)](#subsection-crown-gears-face-gears)
    

4. [Section: Backlash (Fitting Real Gears Together)](#section-backlash-fitting-real-gears-together)

5. [Section: Gears](#section-gears)
    - [`spur_gear()`](#functionmodule-spur_gear) – Creates a spur gear, helical gear, or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`spur_gear2d()`](#functionmodule-spur_gear2d) – Creates a 2D spur gear or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`ring_gear()`](#module-ring_gear) – Creates a 3D ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`ring_gear2d()`](#module-ring_gear2d) – Creates a 2D ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`rack()`](#functionmodule-rack) – Creates a straight or helical gear rack. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`rack2d()`](#functionmodule-rack2d) – Creates a 2D gear rack. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup>
    - [`crown_gear()`](#functionmodule-crown_gear) – Creates a crown gear that can mesh with a spur gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`bevel_gear()`](#functionmodule-bevel_gear) – Creates a straight, zerol, or spiral bevel gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`worm()`](#module-worm) – Creates a cylindrical worm for an enveloping worm wheel. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`worm_gear()`](#functionmodule-worm_gear) – Generates an enveloping wheel for a cylindrical worm, with blunt tooth tips. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`globoid_worm()`](#functionmodule-globoid_worm) – Creates an hourglass worm for a double-enveloping gear pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) – Creates an enveloping wheel for a double-enveloping gear pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

6. [Section: Gear Assemblies](#section-gear-assemblies)
    - [`planetary_gears()`](#function-planetary_gears) – Calculate teeth counts and angles for planetary gear assembly with specified ratio.

7. [Section: Computing Gear Dimensions](#section-computing-gear-dimensions)
    - [`circular_pitch()`](#function-circular_pitch) – Returns tooth density expressed as "circular pitch".
    - [`diametral_pitch()`](#function-diametral_pitch) – Returns tooth density expressed as "diametral pitch".
    - [`module_value()`](#function-module_value) – Returns tooth density expressed as "module"
    - [`pitch_radius()`](#function-pitch_radius) – Returns the pitch radius for a gear.
    - [`outer_radius()`](#function-outer_radius) – Returns the outer radius for a gear.
    - [`root_radius()`](#function-root_radius) – Returns the radius of the roots of the teeth
    - [`bevel_pitch_angle()`](#function-bevel_pitch_angle) – Returns the pitch cone angle for a bevel gear.
    - [`worm_root_radius()`](#function-worm_root_radius) – Returns the radius below a cylindrical worm's thread roots.
    - [`globoid_worm_root_radius()`](#function-globoid_worm_root_radius) – Returns the radius below a globoid worm's threads at an axial position.
    - [`worm_dist()`](#function-worm_dist) – Center spacing between a cylindrical worm and its worm gear.
    - [`globoid_worm_dist()`](#function-globoid_worm_dist) – Center spacing between a globoid worm and its worm gear.
    - [`gear_dist()`](#function-gear_dist) – Returns the distance between two gear centers for spur gears or parallel axis helical gears.
    - [`gear_dist_skew()`](#function-gear_dist_skew) – Returns the distance between two helical gear centers with skew axes.
    - [`gear_skew_angle()`](#function-gear_skew_angle) – Returns corrected skew angle between two profile shifted helical gears.
    - [`get_profile_shift()`](#function-get_profile_shift) – Returns total profile shift needed to achieve a desired spacing between two gears
    - [`auto_profile_shift()`](#function-auto_profile_shift) – Returns the recommended profile shift for a gear.
    - [`gear_shorten()`](#function-gear_shorten) – Returns the tip shortening parameter for profile shifted parallel axis gears.
    - [`gear_shorten_skew()`](#function-gear_shorten_skew) – Returns the tip shortening parameter for profile shifted skew axis helical gears.


## Section: Parameter order and migration


## Section: Legacy Gear Parameters and Migration

Legacy invocation of many gear modules and functions has the form
`spur_gear(circ_pitch, teeth, thickness, ...)`
The gears parameter order is migrating to a unified calling convention
where the size **must** be given as a named parameter:
`mod=`, `circ_pitch=`, or `diam_pitch=`.  You can still give the size first,
so an invocation with 3 positional parameters becomes `spur_gear(circ_pitch=10, 47, 15)`.
Gear parameters can be inherited from parent gears.  If you want to use inheritance, use all named arguments:
`spur_gear(teeth=20, thickness=10)`. Fully named call will always work correctly.
An old style call such as `spur_gear(5,20,10)` still means circ_pitch 5, 20 teeth and
thickness 10, and emits a deprecation message.  The legacy default gear size, which is no longer supported, was
`circ_pitch=5`.  The legacy support is temporary and will be removed in July 2027 with the
final migration.

## Section: Quick Introduction to Gears

This section gives a quick overview of gears with a focus on the information you need
to know to understand the gear parameters and create some gears.  The topic of gears is very complex and highly technical and
this section provides the minimal information needed for gear making.  If you want more information about the
details of gears, consult the references below, which are the ones that we consulted when writing the library code.
- Tec Science
    * [Involute Gears](https://www.tec-science.com/mechanical-power-transmission/involute-gear/geometry-of-involute-gears/)
    * [Gear engagement](https://www.tec-science.com/mechanical-power-transmission/involute-gear/meshing-line-action-contact-pitch-circle-law/)
    * [Gears meshing with racks](https://www.tec-science.com/mechanical-power-transmission/involute-gear/rack-meshing/)
    * [Gear undercutting](https://www.tec-science.com/mechanical-power-transmission/involute-gear/undercut/)
    * [Profile shifting](https://www.tec-science.com/mechanical-power-transmission/involute-gear/profile-shift/)
    * [Detailed gear calculations](https://www.tec-science.com/mechanical-power-transmission/involute-gear/calculation-of-involute-gears/)
    * [Worm drive](https://www.tec-science.com/mechanical-power-transmission/gear-types/worms-and-worm-gears/)
    * [Bevel gears](https://www.tec-science.com/mechanical-power-transmission/gear-types/bevel-gears/)
- SDPSI (A long document covering a variety of gear types and gear calculations)
    * [Elements of Gear Technology](https://www.sdp-si.com/resources/elements-of-metric-gear-technology/index.php)
- Drivetrain Hub (A collection of "notebooks" on some gear topics)
    * [Gear Geometry, Strength, Tooling and Mechanics](https://drivetrainhub.com/notebooks/#toc)
- Crown Face Gears
    * [Crown Gearboxes](https://mag.ebmpapst.com/en/industries/drives/crown-gearboxes-efficiency-energy-savings-decentralized-drive-technology_14834/)
    * [Crown gear pressure angle](https://mag.ebmpapst.com/en/industries/drives/the-formula-for-the-pressure-angle_14624/)
    * [Face Gears: Geometry and Strength](https://www.geartechnology.com/ext/resources/issues/0107x/kissling.pdf)

## Subsection: Involute Spur Gears


**Figure 3.1.1:** Involute Spur Gear

<img align="left" alt="Involute Spur Gears Figure 3.1.1" src="images/gears/figure_3_1_1.png" width="480" height="360">

<br clear="all" />


The term "involute" refers to the shape of the teeth:  the curves of the teeth are involutes of circles,
which are curves that optimize gear performance.

**Figure 3.1.2:** The three marked circles are key references on gear teeth.  The pitch circle, which is roughly in the middle of the teeth, is the reference used to define the pitch of teeth on the gear.  The pressure angle is the angle the tooth makes with the pitch circle.  In this example, the pressure angle is 20 degrees as shown by the red lines.

<img align="left" alt="Involute Spur Gears Figure 3.1.2" src="images/gears/figure_3_1_2.png" width="480" height="360">

<br clear="all" />


The size of the teeth can be specified as the *circular pitch*, which is the tooth width, or more precisely,
the distance along the pitch circle from the start of one tooth to the start of the text tooth.
The circular pitch can be computed as
`PI*d/teeth` where `d` is the diameter of the pitch circle and `teeth` is the number of teeth on the gear.
This simply divides up the pitch circle into the specified number of teeth.  However, the customary
way to specify metric gears is using the module, ratio of the diameter of the gear to the number of teeth: `m=d/teeth`.
The module is hence the circular pitch divided by a factor of π.  A third way, and the most common for Imperial gears,
is to give the size using the diametral pitch,
which is the number of teeth that fit on a gear with a diameter of one inch, or π times the number of teeth per inch.
Note that for the module or circular pitch, larger values make larger teeth,
but for the diametral pitch, the opposite is true.  Throughout this library, module and circular pitch
are specified basic OpenSCAD units, so if you work in millimeters and want to give circular pitch in inches, be
sure to multiply by `INCH`.  The diametral pitch is given based on inches under the assumption that OpenSCAD units are millimeters.

You cannot directly specify the size of a gear.  The diameter of a gear depends on its tooth count
and tooth size.  If you want a gear with a particular diameter you can get close by seeting the module to `d/teeth`,
but that specifies the pitch circle, so the gear teeth will have a somewhat larger radius.  You should **not**
apply scale() to gears.  Always change their size by adjusting the tooth size parameters.

Basic gears as shown above will mesh when their pitch circles are tangent.
The critical requirements for two gears to mesh are that
- The teeth are the same size
- The pressure angles are identical

Increasing pressure angle makes the tooth stronger, increases power transmission, and can reduce tooth interference for
gears with a small number of teeth, but it also increases gear wear and meshing noise.  Higher pressure angles also
increase the force that tries to push the gears apart, and hence the load on the gear axles.  The current standard pressure
angle is 20 degrees.  It replaces an old 14.5 degree standard.

**Figure 3.1.3:** Teeth of the same size with different pressure angles.  The industry standard is 20°.

<img align="left" alt="Involute Spur Gears Figure 3.1.3" src="images/gears/figure_3_1_3.png" width="480" height="360">

<br clear="all" />


In order for the gear teeth to fit together, and to allow space for lubricant, the valleys of the teeth
are made deeper by the `clearance` distance.  This defaults to `module/4`.

**Figure 3.1.4:** The clearance is extra space at the tooth valley that separates the tooth tip (in green) from the tooth valley below it.

<img align="left" alt="Involute Spur Gears Figure 3.1.4" src="images/gears/figure_3_1_4.png" width="480" height="360">

<br clear="all" />


If the clearance is too large it can lead to a self-intersecting gear profile.  When this occurs, you
will see a message indicating that the profile was clipped, and what the required clearance is to
avoid the clipping.  This can be a starting point for adjusting the clipping.  Typical gear pressure angles,
as noted above, are 14.5, 20, or sometimes 25 degrees, but in some cases, larger pressure angles
may be useful.  These large pressure angles can give rise to self-intersecting gear geometry even
with a zero clearance.  To get a valid model, such gears need a **negative** clearance value.

**Figure 3.1.5:** This gear has a 55 degree pressure angle. If you don't specify clearance, the message tells you it clipped at -2.2.  Here we have used -2.3 to avoid a sharp corner in the valleys between teeth.

<img align="left" alt="Involute Spur Gears Figure 3.1.5" src="images/gears/figure_3_1_5.png" width="320" height="240">

<br clear="all" />


Another clearance requirement can present a serious problem when the number of teeth is low.  As the gear rotates, the
teeth may interfere with each other.  This may require undercutting the gear teeth to create space, which weakens the teeth.
Is is best to avoid gears with very small numbers of teeth when possible.

**Figure 3.1.6:** The green gear with only five teeth has a severe undercut, which weakens its teeth.  This undercut is necessary to avoid interference with the teeth from the other gear during rotation.  Note that the yellow rack tooth is deep into the undercut space.

<img align="left" alt="Involute Spur Gears Figure 3.1.6" src="images/gears/figure_3_1_6.png" width="480" height="360">

<br clear="all" />

## Subsection: Corrected Gears and Profile Shifting

A solution to the problem of undercutting is to use profile shifting.  Profile shifting uses a different portion of the
involute curve to form the gear teeth, and this adjustment to the tooth form can eliminate undercutting, while
still allowing the gear to mesh with unmodified gears.  Profile shifting
changes the diameter at which the gear meshes so it no longer meshes at the pitch circle.
A profile shift of `x`
will increase the mesh distance by approximately `x*m` where `m` is the gear module.  The exact adjustment,
which you compute with [`gear_dist()`](#function-gear_dist), is a complex calculation that depends on the profile shifts of both meshing gears.  This means that profile shifting
can also be used to fine tune the spacing between gears.  When the gear has many teeth a negative profile shift may
be able to bring the gears slightly closer together, while still avoiding undercutting.
Profile shifting also changes the effective pressure angle of the gear engagement.

**Figure 3.2.1:** The green gear is a 7 tooth gear without profile shifting.  Its teeth are narrow and weak at their base.  In yellow is the same gear, profile shifted.  It has much stronger teeth.  The profile shifted gear also has a larger root circle radius and longer teeth.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 3.2.1" src="images/gears/figure_3_2_1.png" width="480" height="360">

<br clear="all" />


The minimum number of teeth to avoid undercutting is 17 for a pressure angle of 20, but it is 32 for a pressure
angle of 14.5 degrees.  It can be computed as `2/(sin(alpha))^2` where `alpha` is the pressure angle.
By default, the gear modules produce corrected gears.  You can override this by specifying the profile shift
yourself.  A small undercut may be acceptable, for example: a rule of thumb indicates that gears as small as 14
teeth are OK with a 20 degree pressure angle, because the undercut is too small to weaken the teeth significantly.

**Figure 3.2.2:** Basic five tooth gear form on the left.  Corrected gear with profile shifting on the right.  The profile shifted teeth lack the weak undercut section.  The axis of the corrected gear is shifted away from the mating rack.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 3.2.2" src="images/gears/figure_3_2_2.png" width="480" height="360">

<br clear="all" />


Profile shifting brings with it another complication: in order to maintain the specified clearance, the tips of the
gear teeth need to be shortened.  The shortening factor depends on characteristics of both gears, so it cannot
be automatically incorporated.  (Consider the situation where one gear mates with multiple other gears.)  With modest
profile shifts, you can probably ignore this adjustment, but with more extreme profile shifts, it may be important.
You can compute the shortening parameter using [`gear_shorten()`](#function-gear_shorten).  The actual shortening distance is obtained
by scaling the shortening factor by the gear's module.

**Figure 3.2.3:** With large profile shifts the teeth need to be shortened or they don't have clearance in the valleys of the teeth in the meshing gear.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 3.2.3" src="images/gears/figure_3_2_3.png" width="640" height="480">

<br clear="all" />

**Figure 3.2.4:** Applying the correct shortening factor restores the clearance to its set value.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 3.2.4" src="images/gears/figure_3_2_4.png" width="640" height="480">

<br clear="all" />

## Subsection: Helical Gears

Helicals gears are a modification of spur gears.  They can replace spur gears in any application.  The teeth are cut
following a slanted, helical path.  The angled teeth engage more gradually than spur gear teeth, so they run more smoothly
and quietly.  A disadvantage of helical gears is that they have thrust along the axis of the gear that must be
accomodated.  Helical gears also have more sliding friction between the meshing teeth compared to spur gears.

**Figure 3.3.1:** A Helical Gear

<img align="left" alt="Helical Gears Figure 3.3.1" src="images/gears/figure_3_3_1.png" width="480" height="360">

<br clear="all" />


Helical gears have the same compatibility requirements as spur gears, with the additional requirement that
the helical angles must be opposite each other, so a gear with a helical angle of 35 must mesh with one
that has an angle of −35.  The industry convention refers to these as left-handed and right handed.  In
this library, positive helical angles produce a left handed gear and negative angles produce a right handed gear.

**Figure 3.3.2:** Left and right handed helical gears at 35 degrees.

<img align="left" alt="Helical Gears Figure 3.3.2" src="images/gears/figure_3_3_2.png" width="480" height="360">

<br clear="all" />


The pitch circle of a helical gear is larger compared to a spur gear
by the cosine of the helical angle, so you cannot simply drop helical gears in to replace spur gears without
making other adjustments.  This dependence does allow you to make
make much bigger spacing adjustments than are possible with profile shifting—without changing the tooth count.
The [`gear_dist()`](#function-gear_dist) function will also compute the appropriate gear spacing for helical gears.
The effective pressure angle of helical gears is larger than the nominal pressure angle.  This can make it possible
to avoid undercutting without having to use profile shifting, so smaller tooth count gears can be more effective
using the helical form.

**Figure 3.3.3:** Meshing compatible (coplanar) helical gears

<img align="left" alt="Helical Gears Figure 3.3.3" src="images/gears/figure_3_3_3.png" width="480" height="360">

<br clear="all" />


Helical gears can mesh in a second manner that is different from spur gears: they can rotate on skew, or crossed axes.  These are also
sometimes called "screw gears".  The general requirement for two non-profile-shifted helical gears to mesh is that the angle
between the gears' axes must equal the sum of the helical angles of the two gears, thus for parallel axes, the helical
angles must sum to zero.  If helical gears are profile shifted, then in addition to adjusting the distance between the
gears, a small adjustment in the angle is needed, so profile shifted gears won't mesh exactly at the sum of their angles.
The calculation for gear spacing is different for skew axis gears than for parallel gears, so you do this using [`gear_dist_skew()`](#function-gear_dist_skew),
and if you use profile shifting, then you can compute the angle using [`gear_skew_angle()`](#function-gear_skew_angle).

**Figure 3.3.4:** Two helical gears meshing with axes at a 45 degree angle

<img align="left" alt="Helical Gears Figure 3.3.4" src="images/gears/figure_3_3_4.png" width="480" height="360">

<br clear="all" />

## Subsection: Herringbone Gears

The herringbone gear is made from two stacked helical gears with opposite angles.  This design addresses the problem
of axial forces that afflict helical gears by having one section that slopes to the
right and another that slopes to the left.  Herringbone gears also have the advantage of being self-aligning.

**Figure 3.4.1:** A herringbone gear

<img align="left" alt="Herringbone Gears Figure 3.4.1" src="images/gears/figure_3_4_1.png" width="480" height="360">

<br clear="all" />

## Subsection: Ring Gears (Internal Gears)

A ring gear (or internal gear) is a gear where the teeth are on the inside of a circle.  Such gears must be mated
to a regular (external) gear, which rotates around the inside.

**Figure 3.5.1:** A interior or ring gear (yellow) with a mating spur gear (blue)

<img align="left" alt="Ring Gears (Internal Gears) Figure 3.5.1" src="images/gears/figure_3_5_1.png" width="480" height="360">

<br clear="all" />


Ring gears are subject to all the usual mesh requirements: the teeth must be the same size, the pressure angles must
match and they must have opposite helical angles.  The [`gear_dist()`](#function-gear_dist) function can give the center separation of
a ring gear and its mating spur gear.  Ring gears have additional complications that tend to arise when the number of
teeth is small or the teeth counts of the ring gear and spur gear are too close together.  The mating spur gear must
have few enough teeth so that the teeth don't interfere on the other side of the ring.  Very small spur gears can interfere
on the tips of the ring gear's teeth.

**Figure 3.5.2:** The red regions show interference between the two gears: the 18 tooth spur gear does not fit inside the 20 tooth ring gear.

<img align="left" alt="Ring Gears (Internal Gears) Figure 3.5.2" src="images/gears/figure_3_5_2.png" width="480" height="360">

<br clear="all" />

**Figure 3.5.3:** Interference at teeth tips, shown in red, with a 5 tooth and 19 tooth gear.

<img align="left" alt="Ring Gears (Internal Gears) Figure 3.5.3" src="images/gears/figure_3_5_3.png" width="640" height="480">

<br clear="all" />


The tooth tip interference can often be controlled using profile shifting of the ring gear, but another requirement is
that the profile shift of the ring gear must be at least as big as the profile shift of the mated spur gear.  In order
to ensure that this condition holds, you may need to use [`auto_profile_shift()`](#function-auto_profile_shift) to find the profile shift that is
automatically applied to the spur gear you want to use.

**Figure 3.5.4:** Ring gear without profile shifting doesn't have room for the fat profile shifted teeth of the 5-tooth spur gear, with overlaps shown in red.

<img align="left" alt="Ring Gears (Internal Gears) Figure 3.5.4" src="images/gears/figure_3_5_4.png" width="480" height="360">

<br clear="all" />

**Figure 3.5.5:** When the ring gear is profile shifted to match the spur gear, then the gears mesh without interference.

<img align="left" alt="Ring Gears (Internal Gears) Figure 3.5.5" src="images/gears/figure_3_5_5.png" width="480" height="360">

<br clear="all" />

**Figure 3.5.6:** A helical ring gear (yellow) mating with the compatible spur gear (blue)

<img align="left" alt="Ring Gears (Internal Gears) Figure 3.5.6" src="images/gears/figure_3_5_6.png" width="480" height="360">

<br clear="all" />

## Subsection: Worm Drive

A worm drive is a gear system for connecting perpendicular offset shafts.  They offer higher load capacity compared to
crossed helical gears.  The assembly is driven by the "worm", which is a gear that resembles a screw.
Like a screw, it can have one, or several starts.  These starts correspond to teeth on a helical gear;
in fact, the worm can be regarded as a type of helical gear at a very extreme angle, where the teeth wrap
around the gear.  The worm mates with the "worm gear" which is also called the "worm wheel".  The worm gear
superficially resembles a helical gear at a very slight angle, but it has a very different tooth form.

In a double-enveloping pair, [`globoid_worm()`](#functionmodule-globoid_worm) has an hourglass shape that wraps
around [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear), while the wheel also wraps around the worm.
More tooth contact can distribute the load over a larger area. These complex
shapes are harder to machine, but 3D printing makes them more accessible for
prototypes. Printed performance still depends on material, finish, accuracy,
lubrication, and alignment; greater efficiency is not guaranteed by the shape.
The cylindrical and globoid parts are not interchangeable.

Both parts are constructed with their axes along Z. With `gear_spin=0`, the
wheel has a tooth centered on +Y and the worm has a valley facing -Y at its
middle plane. Leave the wheel at the origin and put the worm at `back(a)` with
`orient=RIGHT`. Use [`worm_dist()`](#function-worm_dist) for `a` in a cylindrical pair or
[`globoid_worm_dist()`](#function-globoid_worm_dist) for a globoid pair. No initial tooth-phase rotation is needed.

**Figure 3.6.1:** Worm drive assembly, with worm on the left and worm gear (worm wheel) on the right.  When the worm turns, its screwing action drives the worm gear.

<img align="left" alt="Worm Drive Figure 3.6.1" src="images/gears/figure_3_6_1.png" width="480" height="360">

<br clear="all" />


A close look at the worm gear reveals that it differs significantly from a helical or spur gear.
This gear is an "enveloping" gear, which is designed to follow the curved profile of the worm,
resulting in much better contact between the teeth of the worm and the teeth of the worm gear.
The worm shown above is a cylindrical worm, which is the most common type.
It is possible to design the worm with an hourglass shape so it follows the curved shape of its mated gear, resulting
in an enveloping worm.  This configuration, where both gears envelope each other is called double enveloping
or "globoid".  This type of worm gear drive makes better contact between the gears
but is less often used due to manufacturing complexity and consequent expense.

**Figure 3.6.2:** The enveloping (globoid) worm appears on the left in green.  Its sides curve so several teeth can mate with the worm gear, and it requires a complex tooth form.  A cylindrical worm appears on the right in blue.  Note its straight sides.

<img align="left" alt="Worm Drive Figure 3.6.2" src="images/gears/figure_3_6_2.png" width="640" height="480">

<br clear="all" />


As usual, a proper mesh requires that the pressure angles match
and the teeth of the worm and worm gear are the same size.
Additionally the worm gear must be constructed to match the
diameter of the worm and the number of starts on the worm.  The
number of starts on the worm changes the angle at of the teeth on
the worm, and hence requires a change to the angle of teeth on
the worm gear.

For globoid pairs the worm gear must know the length of the worm
in order to ensure that the teeth don't interfere anywhere along its length, and
the worm needs to know the diameter of the worm gear, which it computes from the tooth count.
Because the gear pairs are designed together, you cannot use a globoid worm with a regular worm
gear, even though the two worm gears look similar.

## Subsection: Bevel Gears

Bevel gearing is another way of dealing with intersecting gear shafts.  For bevel gears, the teeth centers lie on
the surface of an imaginary cone, which is the "pitch cone" of the bevel gear.  Two bevel gears can mesh when their pitch cone
apexes coincide and the cones touch along their length.  The teeth of bevel gears shrink as they get closer to the center of the gear.
Tooth dimensions and pitch diameter (the base of the pitch cone) are referenced to the outer end of the teeth.
The pitch radius, computed the same was as for other gears, gives the radius of the pitch cone's base.
Bevel gears can be made with straight teeth, analogous to spur gears, and with the
same disadvantage of sudden full contact that is noisy.  Spiral teeth are analogous to helical
teeth on cylindrical gears: the teeth engage gradually and smoothly, transmitting motion more smoothly
and quietly.  Also like helical gears, they have the disadvantage of introducing axial forces, and
usually they can only operate in one rotation direction.
A third type of tooth is the zerol tooth, which has curved teeth like the spiral teeth,
but with a zero angle.  These share advantages of straight teeth and spiral teeth: they are quiet like
straight teeth but they lack the axial thrust of spiral gears, and they can operate in both directions.
They are also reportedly stronger than either spiral or bevel gears.

**Figure 3.7.1:** Straight tooth bevel gear with 45 degree angled teeth.  To get a gear like this you must specify a spiral angle of zero and a cutter radius of zero.  This gear would mate with a copy of itself and would change direction of rotation without changing the rotation rate.

<img align="left" alt="Bevel Gears Figure 3.7.1" src="images/gears/figure_3_7_1.png" width="480" height="360">

<br clear="all" />

**Figure 3.7.2:** Straight tooth bevel gear with 45 degree angled teeth.  A gear like this has a positive spiral angle, which determines how sloped the teeth are and a positive cutter radius, which determines how curved the teeth are.

<img align="left" alt="Bevel Gears Figure 3.7.2" src="images/gears/figure_3_7_2.png" width="480" height="360">

<br clear="all" />

**Figure 3.7.3:** Zerol tooth bevel gear with 45 degree angled teeth.  A gear like this has a spiral angle of zero, but a positive cutter radius, which determines how curved the teeth are.

<img align="left" alt="Bevel Gears Figure 3.7.3" src="images/gears/figure_3_7_3.png" width="480" height="360">

<br clear="all" />


Bevel gears have demanding requirements for successful mating of two gears.  Of course the tooth size
and pressure angle must match.  But beyond that, their pitch cones have to meet at their points.
This means that if you specify the tooth counts
of two gears and the desired shaft angle, then that information completely determines the pitch cones, and hence
the geometry of the gear.  You cannot simply mate two arbitary gears that have the same tooth size
and pressure angle like you can with helical gears: the gears must be designed in pairs to work together.

It is most common to design bevel gears so operate with their shafts at 90 degree angles, but
this is not required, and you can design pairs of bevel gears for any desired shaft angle.
Note, however, that some shaft angles may result in extreme bevel gear configurations.

**Figure 3.7.4:** Two zerol bevel gears mated with shafts at 90 degrees.

<img align="left" alt="Bevel Gears Figure 3.7.4" src="images/gears/figure_3_7_4.png" width="480" height="360">

<br clear="all" />

**Figure 3.7.5:** Two zerol bevel gears mated with shafts at a 115.38 deg angle.  This is a planar bevel gear.  The axes intersect on the pitch base of the yellow gear.  If the blue gear is tipped slightly more its shaft will intersect the shaft of the yellow gear underneath that gear's pitch base, indicating an impossible angle for a normal bevel gear at this pair of teeth counts.

<img align="left" alt="Bevel Gears Figure 3.7.5" src="images/gears/figure_3_7_5.png" width="480" height="360">

<br clear="all" />


In the above figure you can see a flat bevel gear.  Such a bevel gear is called a planar bevel gear or
sometimes also a crown gear.  The latter term may be confusing because it also refers to a similar looking
but very different type of gear that is described below.  A planar bevel gear can only mate with another
compatible bevel gear.  It has a degenerate cone with its apex on the gear itself, so the mating pinion gear cannot
mate at a 90 degree angle because if it did, its cone could not meet the center of the planar bevel gear.
If you request a larger shaft angle, the teeth of the bevel gear will tilt inward, producing an internal bevel gear.
Gears with this design are rarely used.  The mate of an interior gear is always an exterior gear.

**Figure 3.7.6:** Internal bevel gear (yellow) mated to an external bevel gear (blue) to achieve a 135 degree shaft angle.

<img align="left" alt="Bevel Gears Figure 3.7.6" src="images/gears/figure_3_7_6.png" width="480" height="360">

<br clear="all" />

## Subsection: Crown Gears (Face Gears)

Crown gears, sometimes called Face Crown Gears or just Face Gears, are gears with teeth pointing straight up so
the gear resembles a crown.  This type of gear is not the same as a bevel gear with vertical teeth, which would mate
to another bevel gear.  A crown gear mates to a spur gear at a ninety degree angle.  A feature of the crown gear assembly
is that the spur gear can shift along its axis without affecting the mesh.

**Figure 3.8.1:** A Crown or Face gear with its mating spur gear in blue.

<img align="left" alt="Crown Gears (Face Gears) Figure 3.8.1" src="images/gears/figure_3_8_1.png" width="480" height="360">

<br clear="all" />


When constructing a crown gear you need to make it with the same given pressure and and tooth size as
the spur gear you wish to mate to it.  However, the teeth of a crown gear have pressure angle that varies
along the width of the tooth.  The vertical separation of the spur gear from the crown gear is given
by [`gear_dist()`](#function-gear_dist) where you treat the crown gear as a rack.  The inner radius of the teeth on the
crown gear is the pitch radius determined by the gear's tooth size and number of teeth.  The face width
of a crown gear is limited by geometry, so if you make it too large you will get an error.

The geometry of these crown gears is tricky and not well documented by sources we have found.
If you know something about crown gears that could improve the implementation, please open an issue
on github.

## Section: Backlash (Fitting Real Gears Together)

You may have noticed that the example gears shown fit together perfectly, making contact on both sides of
the teeth.  Real gears need space between the teeth to prevent the gears from jamming, to provide space
for lubricant, and to provide allowance for fabrication error.  This space is called backlash.  Excessive backlash
is undesirable, especially if the drive reverses frequently.

Backlash can be introduced in two ways.  One is to make the teeth narrower, so the gaps between the teeth are
larger than the teeth.  Alternatively, you can move the gears farther apart than their ideal spacing.
Backlash can be measured in several different ways.  The gear modules in this library accept a backlash
parameter which specifies backlash as a circular distance at the pitch circle.  The modules narrow
the teeth by the amount specified, which means the spaces between the teeth grow larger.  Of course, if you apply
backlash to both gears then the total backlash in the system is the combined amount from both gears.
Usually it is best to apply backlash symmetrically to both gears, but if one gear is very small it may
be better to place the backlash entirely on the larger gear to avoid weakening the teeth of the small gear.

**Figure 4.1:** Backlash narrows the teeth by the specified length along the pitch circle.  Below the ideal gear appears in the lighter color and the darker color shows the same gear with a very large backlash, which appears with half of the backlash on either side of the tooth.

<img align="left" alt="Backlash (Fitting Real Gears Together) Figure 4.1" src="images/gears/figure_4_1.png" width="640" height="480">

<br clear="all" />

**Figure 4.2:** Here two gears appear together with a more reasonable backlash applied to both gears. Again the lighter color shows the ideal gears and the darker shade shows the gear with backlash.  In this example, backlash is present on both of the meshing gears, so the total backlash of the system is the combined backlash from both gears.

<img align="left" alt="Backlash (Fitting Real Gears Together) Figure 4.2" src="images/gears/figure_4_2.png" width="480" height="360">

<br clear="all" />

**Figure 4.3:** Here the same gears as in the previous figure appear with backlash applied using the `backlash` parameter to [`gear_dist()`](#function-gear\_dist) to shift them apart.  The original ideal gears are in the lighter shade and the darker colored gears have been separated to create the backlash.

<img align="left" alt="Backlash (Fitting Real Gears Together) Figure 4.3" src="images/gears/figure_4_3.png" width="480" height="360">

<br clear="all" />

## Section: Gears


### Function/Module: spur\_gear()

**Synopsis:** Creates a spur gear, helical gear, or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Function

- vnf = spur_gear(mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [helical=], [herringbone=], [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [shaft_diam=], [hide=], [gear_spin=], [clearance=], [slices=], [internal=], [$gear_steps=], [atype=], [anchor=], [spin=], [orient=], [interior=]);

**Usage:** As a Module

- spur_gear(mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [helical=], [herringbone=], [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [shaft_diam=], [hide=], [gear_spin=], [clearance=], [slices=], [internal=], [$gear_steps=], [atype=], [anchor=], [spin=], [orient=], [interior=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Creates a involute spur gear, helical gear, herringbone gear, or a mask for an internal ring gear.
For more information about gears, see [A Quick Introduction to Gears](gears.scad#section-a-quick-introduction-to-gears).
Give the number of teeth.
Spur gears have straight teeth and
mesh together on parallel shafts without creating any axial thrust.  The teeth engage suddenly across their
entire width, creating stress and noise.  Helical gears have angled teeth and engage more gradually, so they
run more smoothly and quietly, however they do produce thrust along the gear axis.  This can be
circumvented using herringbone or double helical gears, which have no axial thrust and also self-align.
Helical gears can mesh along shafts that are not parallel, where the angle between the shafts is
the sum of the helical angles of the two gears.

The module creates the gear in the XY plane, centered on the origin, with one tooth centered on the positive Y axis.
In order for two gears to mesh they must have the same tooth size and `pressure_angle`, and
generally the helical angles should be of opposite sign.
The pressure angle inherits from the parent, with fallback 20 degrees.  Another common value is 14.5 degrees.
Ideally the teeth count of two meshing gears will be relatively prime because this ensures that
every tooth on one gear will meet every tooth on the other, creating even wear.

The "pitch circle" of the gear is a reference circle where the circular pitch is defined that
is used to construct the gear.  It runs approximately through the centers of the teeth.
Two basic gears will mesh when their pitch circles are tangent.  Anchoring for these gears is
done on the pitch circle by default, so basic gears can be meshed using anchoring.
However, when a gear has a small number of teeth, the basic gear form will result in undercutting,
which weakens the teeth.  To avoid this, profile shifting is automatically applied and in this
case, the distance between the gears is a complicated calculation and must be determined using [`gear_dist()`](#function-gear_dist).
If you wish to override this correction, you can use `profile_shift=0`, or set it to a specific
value like 0.5.  Another complication with profile shifted gears is that the tips may be too long,
which can eat into the clearance space.  To address this problem you can use the `shorten` parameter,
which you can compute using [`gear_shorten()`](#function-gear_shorten).

Helical gears can mesh with skew or crossed axes, a configuration sometimes called "screw gears".
Without profile shifting, that angle is the  sum of the helical angles.
With profile shifting it is slightly different and is given by [`gear_skew_angle()`](#function-gear_skew_angle).
These gears still mesh on the pitch circle when they are not profile shifted, but the correction to
gear separation for a proper mesh of profile shifted gears is different for skew gears and is
computed using [`gear_dist_skew()`](#function-gear_dist_skew).

To create space for gears to mesh in practice you will need to set a positive value for backlash, or
use the `backlash` argument to [`gear_dist()`](#function-gear_dist).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the entire perimeter
`thickness`          | Axial thickness. Default: inherited from the parent gear if available, 10 otherwise.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`helical`            | Teeth spiral around the gear at this angle, positive for left handed, negative for right handed. Inherits when omitted or undef; fallback: 0.
`herringbone`        | If true, and helical is set, creates a herringbone gear.  Default: False
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`profile_shift`      | Profile shift factor x.  Default: "auto"
`shorten`            | Shorten gear tips by the module times this value.  Needed for large profile shifted gears.  Default: 0
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: 0
`shaft_diam`         | Diameter of the central hole. Default: 0 (no hole).
`hide`               | Number of teeth to omit for a partial gear. Default: 0.
`gear_spin`          | Rotate the tooth geometry about the gear center before anchoring; attached children are not rotated.  Default: 0
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: mod/4
`slices`             | Number of axial extrusion intervals. Calculated from twist and curve resolution when omitted or undef.
`internal`           | If true, create an internal-tooth mask. Default: false.
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`atype`              | Set to "root", "tip" or "pitch" to determine anchoring circle.  Default: "pitch"
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`interior`           | Deprecated alias for internal.

**Side Effects:** 

- If internal is true then the default tag is "remove"

**Anchor Types:** 

Anchor Type | What it is
----------- | ----------
root | anchor on the root circle
pitch | anchor on the pitch circle (default)
tip | anchor on the tip circle

**Example 1:** Spur Gear

<img align="left" alt="spur\_gear() Example 1" src="images/gears/spur_gear.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear(circ_pitch=5, teeth=20, thickness=8, shaft_diam=5);

<br clear="all" /><br/>

**Example 2:** Metric Gear

<img align="left" alt="spur\_gear() Example 2" src="images/gears/spur_gear_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear(mod=2, teeth=20, thickness=8, shaft_diam=5);

<br clear="all" /><br/>

**Example 3:** Helical Gear

<img align="left" alt="spur\_gear() Example 3" src="images/gears/spur_gear_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear(
        circ_pitch=5, teeth=20, thickness=10,
        shaft_diam=5, helical=-30, slices=12,
        $fa=1, $fs=1
    );

<br clear="all" /><br/>

**Example 4:** Herringbone Gear

<img align="left" alt="spur\_gear() Example 4" src="images/gears/spur_gear_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear(
        circ_pitch=5, teeth=20, thickness=10, shaft_diam=5,
        helical=30, herringbone=true, slices=5
    );

<br clear="all" /><br/>

**Example 5:** Effects of Profile Shifting.

<img align="left" alt="spur\_gear() Example 5" src="images/gears/spur_gear_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth=7; thick=10; shaft=5; strokewidth=0.2;
    pr = pitch_radius(circ_pitch=circ_pitch, teeth=teeth);
    left(10) {
        profile_shift = 0;
        d = gear_dist(circ_pitch=circ_pitch,teeth1=teeth,teeth2=0,profile_shift1=profile_shift);
        back(d) spur_gear(circ_pitch=circ_pitch, teeth=teeth, thickness=thick, shaft_diam=shaft, profile_shift=profile_shift);
        rack(circ_pitch=circ_pitch, teeth=3, thickness=thick, orient=BACK);
        color("black") up(thick/2) linear_extrude(height=0.1) {
            back(d) dashed_stroke(circle(r=pr), width=strokewidth, closed=true);
            dashed_stroke([[-7.5,0],[7.5,0]], width=strokewidth);
        }
    }
    right(10) {
        profile_shift = 0.59;
        d = gear_dist(circ_pitch=circ_pitch,teeth1=teeth,teeth2=0,profile_shift1=profile_shift);
        back(d) spur_gear(circ_pitch=circ_pitch, teeth=teeth, thickness=thick, shaft_diam=shaft, profile_shift=profile_shift);
        rack(circ_pitch=circ_pitch, teeth=3, thickness=thick, orient=BACK);
        color("black") up(thick/2) linear_extrude(height=0.1) {
            back(d)
                dashed_stroke(circle(r=pr), width=strokewidth, closed=true);
            dashed_stroke([[-7.5,0],[7.5,0]], width=strokewidth);
        }
    }

**Example 6:** Assembly of Gears

<img align="left" alt="spur\_gear() Example 6" src="images/gears/spur_gear_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=12;
    n1 = 11; //red gear number of teeth
    n2 = 20; //green gear
    n3 = 6;  //blue gear
    n4 = 16; //orange gear
    n5 = 9;  //gray rack
    circ_pitch = 9; //all meshing gears need the same `circ_pitch` (and the same `pressure_angle`)
    thickness    = 6;
    hole         = 3;
    rack_base    = 12;
    d12 = gear_dist(circ_pitch=circ_pitch,teeth1=n1,teeth2=n2);
    d13 = gear_dist(circ_pitch=circ_pitch,teeth1=n1,teeth2=n3);
    d14 = gear_dist(circ_pitch=circ_pitch,teeth1=n1,teeth2=n4);
    d1r = gear_dist(circ_pitch=circ_pitch,teeth1=n1,teeth2=0);
    a1 =  $t * 360 / n1;
    a2 = -$t * 360 / n2 + 180/n2;
    a3 = -$t * 360 / n3 - 3*90/n3;
    a4 = -$t * 360 / n4 - 3.5*180/n4;
    color("#f77")              zrot(a1) spur_gear(circ_pitch=circ_pitch,teeth=n1,thickness=thickness,shaft_diam=hole);
    color("#7f7") back(d12)  zrot(a2) spur_gear(circ_pitch=circ_pitch,teeth=n2,thickness=thickness,shaft_diam=hole);
    color("#77f") right(d13) zrot(a3) spur_gear(circ_pitch=circ_pitch,teeth=n3,thickness=thickness,shaft_diam=hole);
    color("#fc7") left(d14)  zrot(a4) spur_gear(circ_pitch=circ_pitch,teeth=n4,thickness=thickness,shaft_diam=hole,hide=n4-3);
    color("#ccc") fwd(d1r) right(circ_pitch*$t)
        rack(circ_pitch=circ_pitch,teeth=n5,thickness=thickness,width=rack_base,anchor=CENTER,orient=BACK);

**Example 7:** Helical gears meshing with non-parallel shafts

<img align="left" alt="spur\_gear() Example 7" src="images/gears/spur_gear_7.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ang1 = 30;
    ang2 = 10;
    circ_pitch = 5;
    n = 20;
    dist = gear_dist_skew(
       circ_pitch=circ_pitch,
       teeth1=n, teeth2=n,
       helical1=ang1, helical2=ang2);
    left(dist/2) spur_gear(
           circ_pitch=circ_pitch, teeth=n, thickness=10,
           shaft_diam=5, helical=ang1, slices=12,
           gear_spin=-90
       );
    right(dist/2)
    xrot(ang1+ang2)
    spur_gear(
           circ_pitch=circ_pitch, teeth=n, thickness=10,
           shaft_diam=5, helical=ang2, slices=12,
           gear_spin=90-180/n
       );

<br clear="all" /><br/>

**Example 8:** Planetary Gear Assembly

<img align="left" alt="spur\_gear() Example 8" src="images/gears/spur_gear_8.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=128;
    rteeth=56; pteeth=16; cteeth=24;
    circ_pitch=5; thick=10; pa=20;
    gd = gear_dist(circ_pitch=circ_pitch, teeth1=cteeth, teeth2=pteeth);
    ring_gear(
        circ_pitch=circ_pitch,
        teeth=rteeth,
        thickness=thick,
        pressure_angle=pa);
    for (a=[0:3]) {
        zrot($t*90+a*90) back(gd) {
            color("green")
            spur_gear(
                circ_pitch=circ_pitch,
                teeth=pteeth,
                thickness=thick,
                shaft_diam=5,
                pressure_angle=pa,
                spin=-$t*90*rteeth/pteeth);
        }
    }
    color("orange")
    zrot($t*90*rteeth/cteeth+$t*90+180/cteeth)
    spur_gear(
        circ_pitch=circ_pitch,
        teeth=cteeth,
        thickness=thick,
        shaft_diam=5,
        pressure_angle=pa);

---

### Function/Module: spur\_gear2d()

**Synopsis:** Creates a 2D spur gear or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [spur\_gear()](#functionmodule-spur_gear), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Function

- value = spur_gear2d(mod=|circ_pitch=|diam_pitch=, teeth, [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [helical=], [hide=], [gear_spin=], [clearance=], [internal=], [$gear_steps=], [shaft_diam=], [atype=], [anchor=], [spin=], [interior=]);

**Usage:** As a Module

- spur_gear2d(mod=|circ_pitch=|diam_pitch=, teeth, [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [helical=], [hide=], [gear_spin=], [clearance=], [internal=], [$gear_steps=], [shaft_diam=], [atype=], [anchor=], [spin=], [interior=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Creates a 2D involute spur gear, or a mask for an internal ring gear.
For more information about gears, see [A Quick Introduction to Gears](gears.scad#section-a-quick-introduction-to-gears).
Give the number of teeth.

The module creates the gear in centered on the origin, with one tooth centered on the positive Y axis.
In order for two gears to mesh they must have the same tooth size and `pressure_angle`
The pressure angle inherits from the parent, with fallback 20 degrees.  Another common value is 14.5 degrees.
Ideally the teeth count of two meshing gears will be relatively prime because this ensures that
every tooth on one gear will meet every tooth on the other, creating even wear.

The "pitch circle" of the gear is a reference circle where the circular pitch is defined that
is used to construct the gear.  It runs approximately through the centers of the teeth.
Two basic gears will mesh when their pitch circles are tangent.  Anchoring for these gears is
done on the pitch circle by default, so basic gears can be meshed using anchoring.
However, when a gear has a small number of teeth, the basic gear form will result in undercutting,
which weakens the teeth.  To avoid this, profile shifting is automatically applied and in this
case, the distance between the gears is a complicated calculation and must be determined using [`gear_dist()`](#function-gear_dist).
If you wish to override this correction, you can use `profile_shift=0`, or set it to a specific
value like 0.5.  Another complication with profile shifted gears is that the tips may be too long,
which can eat into the clearance space.  To address this problem you can use the `shorten` parameter,
which you can compute using [`gear_shorten()`](#function-gear_shorten).

To create space for gears to mesh in practice you will need to set a positive value for backlash, or
use the `backlash` argument to [`gear_dist()`](#function-gear_dist).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the spur gear.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`profile_shift`      | Profile shift factor x.  Default: "auto"
`shorten`            | Shorten gear tips by the module times this value.  Needed for large profile shifted gears.  Default: 0
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: 0
`helical`            | Adjust teeth form (stretch out the teeth) to give the cross section of a gear with this helical angle. Inherits when omitted or undef; fallback: 0.
`hide`               | Number of teeth to omit for a partial gear. Default: 0.
`gear_spin`          | Rotate the tooth geometry about the gear center before anchoring; attached children are not rotated.  Default: 0
`clearance`          | Gap between top of a tooth on one gear and bottom of valley on a meshing gear.  Default: mod/4
`internal`           | If true, create an internal-tooth mask. Default: false.
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`shaft_diam`         | Diameter of the central hole. Default: 0 (no hole).
`atype`              | Set to "root", "tip" or "pitch" to determine anchoring circle.  Default: "pitch"
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`interior`           | Deprecated alias for internal.

**Side Effects:** 

- If internal is true then the default tag is "remove"

**Anchor Types:** 

Anchor Type | What it is
----------- | ----------
root | anchor on the root circle
pitch | anchor on the pitch circle (default)
tip | anchor on the tip circle

**Example 1:** Typical Gear Shape

<img align="left" alt="spur\_gear2d() Example 1" src="images/gears/spur_gear2d.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear2d(circ_pitch=5, teeth=20, shaft_diam=5);

<br clear="all" /><br/>

**Example 2:** By Metric Module

<img align="left" alt="spur\_gear2d() Example 2" src="images/gears/spur_gear2d_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear2d(mod=2, teeth=20, shaft_diam=5);

<br clear="all" /><br/>

**Example 3:** By Imperial Gear Pitch

<img align="left" alt="spur\_gear2d() Example 3" src="images/gears/spur_gear2d_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear2d(diam_pitch=10, teeth=20, shaft_diam=5);

<br clear="all" /><br/>

**Example 4:** Lower Pressure Angle

<img align="left" alt="spur\_gear2d() Example 4" src="images/gears/spur_gear2d_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear2d(circ_pitch=5, teeth=20, pressure_angle=14);

<br clear="all" /><br/>

**Example 5:** Partial Gear

<img align="left" alt="spur\_gear2d() Example 5" src="images/gears/spur_gear2d_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spur_gear2d(circ_pitch=5, teeth=20, hide=15, pressure_angle=20);

**Example 6:** Effects of Profile Shifting.

<img align="left" alt="spur\_gear2d() Example 6" src="images/gears/spur_gear2d_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth=7; shaft=5; strokewidth=0.2;
    module the_gear(profile_shift=0) {
        $fn=72;
        pr = pitch_radius(circ_pitch=circ_pitch,teeth=teeth);
        mr = gear_dist(circ_pitch=circ_pitch,teeth1=teeth,profile_shift1=profile_shift,teeth2=0);
        back(mr) {
            spur_gear2d(circ_pitch=circ_pitch, teeth=teeth, shaft_diam=shaft, profile_shift=profile_shift);
            up(0.1) color("black")
                dashed_stroke(circle(r=pr), width=strokewidth, closed=true);
        }
    }
    module the_rack() {
        $fn=72;
        rack2d(circ_pitch=circ_pitch, teeth=3);
        up(0.1) color("black")
            dashed_stroke([[-7.5,0],[7.5,0]], width=strokewidth);
    }
    left(10) { the_gear(0); the_rack(); }
    right(10) { the_gear(0.59); the_rack(); }

**Example 7:** Planetary Gear Assembly

<img align="left" alt="spur\_gear2d() Example 7" src="images/gears/spur_gear2d_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rteeth=56; pteeth=16; cteeth=24;
    circ_pitch=5; pa=20;
    gd = gear_dist(circ_pitch=circ_pitch, teeth1=cteeth,teeth2=pteeth);
    ring_gear2d(
        circ_pitch=circ_pitch,
        teeth=rteeth,
        pressure_angle=pa);
    for (a=[0:3]) {
        zrot(a*90) back(gd) {
            color("green")
            spur_gear2d(
                circ_pitch=circ_pitch,
                teeth=pteeth,
                pressure_angle=pa);
        }
    }
    color("orange")
      zrot(180/cteeth)
        spur_gear2d(
            circ_pitch=circ_pitch,
            teeth=cteeth,
            pressure_angle=pa);

**Example 8:** Called as a Function

<img align="left" alt="spur\_gear2d() Example 8" src="images/gears/spur_gear2d_8.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rgn = spur_gear2d(circ_pitch=8, teeth=16, shaft_diam=5);
    region(rgn);

<br clear="all" /><br/>

---

### Module: ring\_gear()

**Synopsis:** Creates a 3D ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [ring\_gear2d()](#module-ring_gear2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Module

- ring_gear(mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [backing], [$gear_steps=], [od=], [or=], [width=], [pressure_angle=], [helical=], [herringbone=], [profile_shift=], [clearance=], [backlash=], [anchor=], [spin=], [orient=], [atype=], [gear_spin=], [slices=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Creates a 3D involute ring gear.
Meshing gears must have the same tooth size, pressure angle and helical angle as usual.
Additionally, you must have more teeth on an internal gear than its mating external gear, and
the profile shift on the ring gear must be at least as big as the profile shift on the mating gear.
You may need to use [`auto_profile_shift()`](#function-auto_profile_shift) to find this value if your mating gear has a small number of teeth.
The gear spacing is given by [`gear_dist()`](#function-gear_dist).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the spur gear.
`thickness`          | Axial thickness. Default: inherited from the parent gear if available, 10 otherwise.
`backing`            | The width of the ring gear backing.  Default: height of teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`od`                 | outer diameter of the ring
`or`                 | outer radius of the ring
`width`              | width of the ring, measuring from tips of teeth to outside of ring.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`helical`            | The angle of the rack teeth away from perpendicular to the gear axis of rotation.  Stretches out the tooth shapes.  Used to match helical spur gear pinions. Inherits when omitted or undef; fallback: 0.
`herringbone`        | Make a herringbone gear when true and helical is nonzero. Default: false.
`profile_shift`      | Profile shift factor x for tooth profile.  Default: 0
`clearance`          | Tooth-root clearance. Default: module/4.
`backlash`           | Tooth-thinning backlash at the pitch circle. Default: 0.
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`atype`              | Anchoring radius: "pitch" or "outside". Default: "pitch"
`gear_spin`          | Rotate tooth geometry about the gear center before anchoring; does not rotate attached children. Default: 0
`slices`             | Axial slices used by the extrusion; calculated from twist when omitted or undef.

**Example 1:** 

<img align="left" alt="ring\_gear() Example 1" src="images/gears/ring_gear.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ring_gear(circ_pitch=5, teeth=48, thickness=10);

<br clear="all" /><br/>

**Example 2:** Adjusting Backing

<img align="left" alt="ring\_gear() Example 2" src="images/gears/ring_gear_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ring_gear(circ_pitch=5, teeth=48, thickness=10, backing=30);

<br clear="all" /><br/>

**Example 3:** Adjusting Pressure Angle

<img align="left" alt="ring\_gear() Example 3" src="images/gears/ring_gear_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ring_gear(circ_pitch=5, teeth=48, thickness=10, pressure_angle=28);

**Example 4:** Tooth Profile Shifting

<img align="left" alt="ring\_gear() Example 4" src="images/gears/ring_gear_4.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ring_gear(circ_pitch=5, teeth=48, thickness=10, profile_shift=0.5);

**Example 5:** Helical Ring Gear

<img align="left" alt="ring\_gear() Example 5" src="images/gears/ring_gear_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ring_gear(circ_pitch=5, teeth=48, thickness=15, helical=30);

**Example 6:** Herringbone Ring Gear

<img align="left" alt="ring\_gear() Example 6" src="images/gears/ring_gear_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ring_gear(circ_pitch=5, teeth=48, thickness=30, helical=30, herringbone=true);

---

### Module: ring\_gear2d()

**Synopsis:** Creates a 2D ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Module

- ring_gear2d(mod=|circ_pitch=|diam_pitch=, teeth, [backing], [$gear_steps=], [od=], [or=], [width=], [helical=], [pressure_angle=], [profile_shift=], [clearance=], [backlash=], [anchor=], [spin=], [atype=], [gear_spin=], [shorten=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Creates a 2D involute ring gear.
Meshing gears must have the same tooth size, pressure angle and helical angle as usual.
Additionally, you must have more teeth on an internal gear than its mating external gear, and
the profile shift on the ring gear must be at least as big as the profile shift on the mating gear.
You may need to use [`auto_profile_shift()`](#function-auto_profile_shift) to find this value if your mating gear has a small number of teeth.
The gear spacing is given by [`gear_dist()`](#function-gear_dist).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the spur gear.
`backing`            | The width of the ring gear backing.  Default: height of teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`od`                 | outer diameter of the ring
`or`                 | outer radius of the ring
`width`              | width of the ring, measuring from tips of teeth to outside of ring.
`helical`            | The angle of the rack teeth away from perpendicular to the gear axis of rotation.  Stretches out the tooth shapes.  Used to match helical spur gear pinions. Inherits when omitted or undef; fallback: 0.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`profile_shift`      | Profile shift factor x for tooth profile.  Default: 0
`clearance`          | Tooth-root clearance. Default: module/4.
`backlash`           | Tooth-thinning backlash at the pitch circle. Default: 0.
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`atype`              | Anchoring radius: "pitch" or "outside". Default: "pitch"
`gear_spin`          | Rotate tooth geometry about the gear center before anchoring; does not rotate attached children. Default: 0
`shorten`            | Shorten tips by this factor times the module. Default: 0

**Anchor Types:** 

Anchor Type | What it is
----------- | ----------
pitch | anchor on the pitch circle (default)
outside | outside edge of the gear

**Example 1:** Meshing a ring gear with a spur gear

<img align="left" alt="ring\_gear2d() Example 1" src="images/gears/ring_gear2d.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=50; teeth2=18;
    dist = gear_dist(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2, internal1=true);
    ring_gear2d(circ_pitch=circ_pitch, teeth=teeth1);
    color("lightblue")back(dist)
      spur_gear2d(circ_pitch=circ_pitch, teeth=teeth2);

**Example 2:** Meshing a ring gear with an auto-profile-shifted spur gear:

<img align="left" alt="ring\_gear2d() Example 2" src="images/gears/ring_gear2d_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth1=7;    teeth2=15;
    ps1=undef;     // Allow auto profile shifting for first gear
    ps2=auto_profile_shift(teeth=teeth1);
    mod=3;
    d = gear_dist(mod=mod, teeth1=teeth1, teeth2=teeth2, profile_shift1=ps1, profile_shift2=ps2, internal2=true);
    ring_gear2d(mod=mod, teeth=teeth2,profile_shift=ps2);
    color("lightblue") fwd(d)
       spur_gear2d(mod=mod, teeth=teeth1, profile_shift=ps1);

---

### Function/Module: rack()

**Synopsis:** Creates a straight or helical gear rack. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Module

- rack(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [backing], [bottom=], [width=], [helical=], [herringbone=], [profile_shift=], [pressure_angle=], [backlash=], [clearance=], [anchor=], [spin=], [orient=], [gear_travel=]) [ATTACHMENTS];

**Usage:** As a Function

- vnf = rack(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [backing], [bottom=], [width=], [helical=], [herringbone=], [profile_shift=], [pressure_angle=], [backlash=], [clearance=], [anchor=], [spin=], [orient=], [gear_travel=]);

**Description:** 

Specify tooth size using `pitch`, `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

This is used to create a 3D rack, which is a linear bar with teeth that a gear can roll along.
A rack can mesh with any gear that has the same `circ_pitch` and `pressure_angle`.  A helical rack meshes with a gear with the opposite
helical angle.
When called as a function, returns a 3D [VNF](vnf.scad) for the rack.
When called as a module, creates a 3D rack shape.

By default the rack has a backing whose height is equal to the height of the teeth.  You can specify a different backing size
or you can specify the total width of the rack (from the bottom of the rack to tooth tips) or the
bottom point of the rack, which is the distance from the pitch line to the bottom of the rack.

The rack appears oriented with
its teeth pointed UP, so to mesh with gears in the XY plane, use `orient=BACK` or `orient=FWD` and apply any desired rotation.
The pitch line of the rack is aligned with the x axis, the TOP anchors are at the tips of the teeth and the BOTTOM anchors at
the bottom of the backing.  Note that for helical racks the corner anchors still point at 45° angles.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth along the rack. Required.
`thickness`          | Axial thickness. Default: inherited from the parent gear if available, 10 otherwise.
`backing`            | Distance from bottom of rack to the roots of the rack's teeth.  (Alternative to bottom or width.)  Default: height of rack teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`pitch`              | Normal tooth pitch, perpendicular to the tooth lines. Exact synonym for circ_pitch.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`bottom`             | Distance from rack's pitch line (the x-axis) to the bottom of the rack.  (Alternative to backing or width)
`width`              | Distance from base of rack to tips of teeth (alternative to bottom and backing).
`helical`            | The angle of the rack teeth away from perpendicular to the rack length.  Used to match helical spur gear pinions. Inherits when omitted or undef; fallback: 0.
`herringbone`        | Make a herringbone rack when true and helical is nonzero. Default: false.
`profile_shift`      | Profile shift factor x.  Default: 0
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: 0
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`gear_travel`        | Translate the rack along its length without moving its anchors or children. Default: 0

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"root" | At the base of the teeth, at the center of rack.
"root-left" | At the base of the teeth, at the left end of the rack.
"root-right" | At the base of the teeth, at the right end of the rack.
"root-back" | At the base of the teeth, at the back of the rack.
"root-front" | At the base of the teeth, at the front of the rack.

**Example 1:** 

<img align="left" alt="rack() Example 1" src="images/gears/rack.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rack(pitch=5, 10, 5);

<br clear="all" /><br/>

**Example 2:** Rack for Helical Gear

<img align="left" alt="rack() Example 2" src="images/gears/rack_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rack(circ_pitch=5, teeth=10, thickness=5, backing=5, helical=30);

**Example 3:** Metric Rack, oriented BACK to align with a gear in default orientation.  With profile shifting set to zero the gears mesh at their pitch circles.

<img align="left" alt="rack() Example 3" src="images/gears/rack_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rack(mod=2, teeth=10, thickness=5, bottom=5, pressure_angle=14.5,orient=BACK);
    color("red") spur_gear(mod=2, teeth=18, thickness=5, pressure_angle=14.5,anchor=FRONT,profile_shift=0);

**Example 4:** Orienting the rack to the right using {zrot()}.  In this case the gear has automatic profile shifting so we must use [`gear_dist()`](#function-gear\_dist) to correctly position the gear.

<img align="left" alt="rack() Example 4" src="images/gears/rack_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    zrot(-90)rack(mod=2, teeth=6, thickness=5, bottom=5, pressure_angle=14.5,orient=BACK);
    color("red")
     right(gear_dist(mod=2,teeth1=0,teeth2=12,pressure_angle=14.5))
       spur_gear(mod=2, teeth=12, thickness=5, pressure_angle=14.5);

**Example 5:** Rack and Pinion with helical teeth

<img align="left" alt="rack() Example 5" src="images/gears/rack_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth1 = 16; teeth2 = 16;
    pitch = 5; thick = 5; helical = 30;
    pr = pitch_radius(circ_pitch=pitch, teeth=teeth2, helical=helical);
    pos = 3*(1-2*abs($t-1/2))-1.5;
    right(pr*2*PI/teeth2*pos)
        rack(circ_pitch=pitch, teeth=teeth1, thickness=thick, helical=helical);
    up(pr)
        spur_gear(
            circ_pitch=pitch, teeth=teeth2,
            thickness = thick,
            helical = -helical,
            shaft_diam = 5,
            orient = BACK,
            gear_spin = 180-pos*360/teeth2);

**Example 6:** Skew axis helical gear and rack engagement.

<img align="left" alt="rack() Example 6" src="images/gears/rack_6.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=5; teeth=8; helical1=17.5; helical2=22.5;
    d = gear_dist_skew(mod=mod, teeth1=teeth, teeth2=0, helical1=helical1,helical2=helical2);
    rack(mod=mod, teeth=5, thickness=30, helical=helical2, orient=FWD);
    color("lightblue")
      yrot(-helical1-helical2) fwd(d)
      spur_gear(mod=mod, teeth=teeth, helical=helical1, gear_spin=180/teeth, thickness=30);

---

### Function/Module: rack2d()

**Synopsis:** Creates a 2D gear rack. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Function

- path = rack2d(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [backing], [bottom=], [width=], [helical=], [pressure_angle=], [profile_shift=], [backlash=], [clearance=], [gear_travel=], [rounding=], [anchor=], [spin=]);

**Usage:** As a Module

- rack2d(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [backing], [bottom=], [width=], [helical=], [pressure_angle=], [profile_shift=], [backlash=], [clearance=], [gear_travel=], [rounding=], [anchor=], [spin=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `pitch`, `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Create a 2D rack, a linear bar with teeth that a gear can roll along.
A rack can mesh with any spur gear or helical gear that has the same `circ_pitch` and `pressure_angle`.
When called as a function, returns a 2D path for the outline of the rack.
When called as a module, creates a 2D rack shape.

By default the rack has a backing whose height is equal to the height of the teeth.  You can specify a different backing size
or you can specify the total width of the rack (from the bottom of the rack to tooth tips) or the
bottom point of the rack, which is the distance from the pitch line to the bottom of the rack.

The rack appears with its pitch line on top of the x axis.  The BACK anchor refers to the tips of the teeth and the FRONT
anchor refers to the front of the backing.  You can use named anchors to access the roots of the teeth.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth along the rack
`backing`            | Distance from bottom of rack to the roots of the rack's teeth.  (Alternative to bottom or width.)  Default: height of rack teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`pitch`              | Normal tooth pitch, perpendicular to the tooth lines. Exact synonym for circ_pitch.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`bottom`             | Distance from rack's pitch line (the x-axis) to the bottom of the rack.  (Alternative to backing or width)
`width`              | Distance from base of rack to tips of teeth (alternative to bottom and backing).
`helical`            | The angle of the rack teeth away from perpendicular to the rack length.  Stretches out the tooth shapes.  Used to match helical spur gear pinions. Inherits when omitted or undef; fallback: 0.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`profile_shift`      | Profile shift factor x for tooth shape.  Default: 0
`backlash`           | Tooth-thinning backlash along the rack pitch line. Default: 0.
`clearance`          | Tooth-root clearance. Default: module/4.
`gear_travel`        | The distance the rack should be moved by linearly.  Default: 0
`rounding`           | If true, rack tips and valleys are slightly rounded.  Default: true
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"root" | At the height of the teeth, at the center of rack.
"root-left" | At the height of the teeth, at the left end of the rack.
"root-right" | At the height of the teeth, at the right end of the rack.

**Example 1:** 

<img align="left" alt="rack2d() Example 1" src="images/gears/rack2d.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rack2d(pitch=5, 10);

<br clear="all" /><br/>

**Example 2:** Called as a Function

<img align="left" alt="rack2d() Example 2" src="images/gears/rack2d_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    path = rack2d(circ_pitch=8, teeth=8, pressure_angle=25);
    polygon(path);

<br clear="all" /><br/>

---

### Function/Module: crown\_gear()

**Synopsis:** Creates a crown gear that can mesh with a spur gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_pitch\_angle()](#function-bevel_pitch_angle), [bevel\_gear()](#functionmodule-bevel_gear)

**Usage:** As a Function

- vnf = crown_gear(mod=|circ_pitch=|diam_pitch=, teeth, [backing], [face_width], [bottom=], [thickness=], [pressure_angle=], [clearance=], [backlash=], [profile_shift=], [slices=], [anchor=], [spin=], [orient=], [gear_spin=]);

**Usage:** As a Module

- crown_gear(mod=|circ_pitch=|diam_pitch=, teeth, [backing], [face_width], [bottom=], [thickness=], [pressure_angle=], [clearance=], [backlash=], [profile_shift=], [slices=], [anchor=], [spin=], [orient=], [gear_spin=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Creates a crown gear.  The module `crown_gear()` gives a crown gear, with reasonable defaults
for all the parameters.  Normally, you should just choose the first 4 parameters, and let the
rest be default values.

The module `crown_gear()` gives a crown gear in the XY plane, centered on the origin, with one tooth
centered on the positive Y axis.  The crown gear will have the pitch circle of the teeth at Z=0 by default.
The inner radius of the crown teeth can be calculated with the `pitch_radius()` function, and the outer
radius of the teeth is `face_width=` more than that.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the entire perimeter. Required.
`backing`            | Distance from the bottom to the tooth roots; alternative to bottom or thickness. If none is given, the backing equals the full tooth height.
`face_width`         | Width of the toothed surface, from inside radius to outside.  Default: 10

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`bottom`             | Distance from crown's pitch plane (Z=0) to the bottom of the crown gear.  (Alternative to backing or thickness)
`thickness`          | Distance from base of crown gear to tips of teeth (alternative to bottom and backing).
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: 0
`profile_shift`      | Profile shift factor x. Default: 0
`slices`             | Number of radial samples across the toothed face. Must be an integer >= 2. Default: 10
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`gear_spin`          | Rotate tooth geometry about the gear center before anchoring; does not rotate children. Default: 0

**Example 1:** 

<img align="left" alt="crown\_gear() Example 1" src="images/gears/crown_gear.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    crown_gear(mod=1, teeth=40, backing=3, face_width=5, pressure_angle=20);

**Example 2:** 

<img align="left" alt="crown\_gear() Example 2" src="images/gears/crown_gear_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=1; cteeth=40; pteeth=17; backing=3; PA=20; face=5;
    cpr = pitch_radius(mod=mod, teeth=cteeth);
    ppr = pitch_radius(mod=mod, teeth=pteeth);
    crown_gear(mod=mod, teeth=cteeth, backing=backing,
        face_width=face, pressure_angle=PA);
    back(cpr+face/2)
      up(ppr)
        spur_gear(mod=mod, teeth=pteeth,
            pressure_angle=PA, thickness=face,
            orient=BACK, gear_spin=180/pteeth,
            profile_shift=0);

<br clear="all" /><br/>

---

### Function/Module: bevel\_gear()

**Synopsis:** Creates a straight, zerol, or spiral bevel gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_pitch\_angle()](#function-bevel_pitch_angle)

**Usage:** As a Function

- vnf = bevel_gear([mod=|circ_pitch=|diam_pitch=], teeth, mate_teeth, [shaft_angle], [backing=], [bottom=], [thickness=], [cone_backing=], [face_width=], [pressure_angle=], [clearance=], [backlash=], [spiral=], [cutter_radius=], [slices=], [gear_spin=], [anchor=], [spin=], [orient=], [left_handed=|right_handed=]);

**Usage:** As a Module

- bevel_gear([mod=|circ_pitch=|diam_pitch=], teeth, mate_teeth, [shaft_angle], [backing=], [bottom=], [thickness=], [cone_backing=], [face_width=], [shaft_diam=], [pressure_angle=], [clearance=], [backlash=], [spiral=], [cutter_radius=], [slices=], [gear_spin=], [anchor=], [spin=], [orient=], [left_handed=|right_handed=]) [ATTACHMENTS];

**Description:** 

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you do not give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Creates a spiral, zerol, or straight bevel gear.  In straight bevel gear sets, when each tooth
engages it inpacts the corresponding tooth.  The abrupt tooth engagement causes impact stress
which makes them more prone to breakage.  Spiral bevel gears have teeth formed along spirals so
they engage more gradually, resulting in a less abrupt transfer of force, so they are quieter
in operation and less likely to break.

Bevel gears must be created in mated pairs to work together at a chosen shaft angle.  You therefore
must specify both the number of teeth on the gear and the number of teeth on its mating gear.
Additional requirements for bevel gears to mesh are that they share the same
tooth size and the same pressure angle and they must be of opposite handedness.
The pressure angle controls how much the teeth bulge at their
sides and is almost always 20 degrees for standard bevel gears.  The ratio of `teeth` for two meshing gears
gives how many times one will make a full
revolution when the the other makes one full revolution.  If the two numbers are coprime (i.e.
are not both divisible by the same number greater than 1), then every tooth on one gear will meet
every tooth on the other, for more even wear.  So relatively prime numbers of teeth are good.

The gear appears centered on the origin, with one tooth
centered on the positive Y axis.  The base of the pitch cone (the "pitchbase") will lie in the XY plane.  This is
the natural position: in order to mesh the mating gear must be positioned so their pitch bases are tangent.
The apexes of the pitch cones must coincide.

By default backing will be added to ensure
that the center of the gear (where there are no teeth) is at least half the face width in thickness.
You can change this using the `backing`, `thickness` or `bottom` parameters.  The backing appears with
a conical shape, extended the sloped edges of the teeth.  You can set `cone_backing=false` if your application
requires cylindrical backing.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the gear
`mate_teeth`         | Number of teeth on the gear that will mate to this gear
`shaft_angle`        | Angle between the shafts of the two gears.  Default: 90

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`backing`            | Distance from bottom of bevel gear to bottom corner of teeth (alternative to bottom or thickness). When none is specified, add enough backing to make the center at least half the face width thick, or use zero if already thick enough.
`bottom`             | Distance from bevel gear's pitch base to the bottom of the bevel gear.  (Alternative to backing or thickness)
`thickness`          | Thickness of bevel gear at the center, where there are no teeth.  (Alternative to backing or bottom).
`cone_backing`       | If true backing extends conical shape of the gear; otherwise backing is an attached cylinder.  Default: true
`face_width`         | Width of teeth. Inherits parent gear thickness when omitted or undef; fallback: the smaller of one third the cone distance and 10*module.
`shaft_diam`         | Diameter of the hole in the center, or zero for no hole.  (Module only.)  Default: 0
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: 0
`spiral`             | The base angle for spiral teeth.  If zero the teeth will be zerol or straight.  Default: 35
`cutter_radius`      | Radius of the spiral arc. Zero selects the straight-tooth approximation. Default: 2*face_width/cos(spiral).
`right_handed`       | Select right-hand teeth when true. Inverse alias of left_handed; specify only one. With neither specified, the default is left-handed.
`slices`             | Number of vertical layers to divide gear into.  Useful for refining gears with `spiral`.  Default: 5
`gear_spin`          | Rotate the tooth geometry about the gear center before anchoring; attached children are not rotated.  Default: 0
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: "pitchbase"
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`left_handed`        | Select left-hand teeth when true and right-hand teeth when false. Inverse alias of right_handed; specify only one. With neither specified, the historical left-handed default is retained.

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"pitchbase" | With the base of the pitch cone in the XY plane, centered at the origin.  This is the natural height for the gear, and the default anchor.
"apex" | At the pitch cone apex for the bevel gear.
"flattop" | At the top of the flat top of the bevel gear.

**Example 1:** Bevel Gear with zerol teeth

<img align="left" alt="bevel\_gear() Example 1" src="images/gears/bevel_gear.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    bevel_gear(
        circ_pitch=5, teeth=36, mate_teeth=36,
        shaft_diam=5, spiral=0
    );

<br clear="all" /><br/>

**Example 2:** Spiral Beveled Gear and Pinion.  Conical backing added to the yellow gear to prevents it from being thin.

<img align="left" alt="bevel\_gear() Example 2" src="images/gears/bevel_gear_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    t1 = 16; t2 = 28;
    color("lightblue")bevel_gear(
        circ_pitch=5, teeth=t1, mate_teeth=t2,
        slices=12, anchor="apex", orient=FWD
    );
    bevel_gear(
        circ_pitch=5, teeth=t2, mate_teeth=t1, right_handed=true,
        slices=12, anchor="apex", backing=3, spin=180/t2
    );

<br clear="all" /><br/>

**Example 3:** Manual Spacing of Pinion and Gear.  Here conical backing has been turned off.

<img align="left" alt="bevel\_gear() Example 3" src="images/gears/bevel_gear_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    t1 = 14; t2 = 28; circ_pitch=5;
    color("lightblue")back(pitch_radius(circ_pitch=circ_pitch, teeth=t2)) {
      yrot($t*360/t1)
      bevel_gear(
        circ_pitch=circ_pitch, teeth=t1, mate_teeth=t2, shaft_diam=5,
        slices=12, orient=FWD
      );
    }
    down(pitch_radius(circ_pitch=circ_pitch, teeth=t1)) {
      zrot($t*360/t2)
      bevel_gear(
        circ_pitch=circ_pitch, teeth=t2, mate_teeth=t1, right_handed=true,
        shaft_diam=5, slices=12, backing=3, spin=180/t2, cone_backing=false
      );
    }

**Example 4:** Placing bevel gears onto a frame using the `bottom=` parameter to get the correct position, and with holes cut in the frame for the shafts.

<img align="left" alt="bevel\_gear() Example 4" src="images/gears/bevel_gear_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    t1=17; t2=29; mod=2; bot=4; wall=2; shaft=5;
    r1 = pitch_radius(mod=mod, teeth=t1);
    r2 = pitch_radius(mod=mod, teeth=t2);
    difference(){
      move([0,bot,-bot]){
         cuboid([60,40,wall], anchor=TOP+BACK);
         down(wall)cuboid([60,wall,70], anchor=BOT+FWD);
      }
      up(r2) ycyl(d=shaft, l=100);
      fwd(r1) zcyl(d=shaft, l=100);
    }
    fwd(r1) color("lightblue")
      bevel_gear(mod=mod, teeth=t1,mate_teeth=t2, bottom=bot, shaft_diam=shaft, slices=12);
    up(r2) color("orange")
      bevel_gear(mod=mod, teeth=t2,mate_teeth=t1, bottom=bot, right_handed=true, orient=FWD, shaft_diam=shaft, slices=12);

**Example 5:** Bevel gears at a non right angle, positioned by aligning the pitch cone apexes.

<img align="left" alt="bevel\_gear() Example 5" src="images/gears/bevel_gear_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ang=65;
    bevel_gear(mod=3,teeth=35,mate_teeth=15,shaft_angle=ang,spiral=0,backing=5,anchor="apex")
      cyl(h=48,d=3,$fn=16,anchor=BOT);
    color("lightblue")
    xrot(ang)
      bevel_gear(mod=3,teeth=15,mate_teeth=35,shaft_angle=ang,spiral=0,right_handed=true,anchor="apex")
        cyl(h=65,d=3,$fn=16,anchor=BOT);

**Example 6:** Non-right angled bevel gear pair positioned in a frame, with holes cut in the frame for the shafts.  When rotating a gear to its appropriate angle, you must rotate around an axis tangent to the gear's pitch base, **not** the gear center.  This is accomplished by shifting the gear by its pitch radius before applying the rotation.

<img align="left" alt="bevel\_gear() Example 6" src="images/gears/bevel_gear_6.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    angle = 60;
    t1=17; t2=29; mod=2; bot=4; wall=2; shaft=5;
    r1 = pitch_radius(mod=mod, teeth=t1);
    r2 = pitch_radius(mod=mod, teeth=t2);
    difference(){
      move(bot*[0, 1/tan(90-angle/2),-1])
        rot(90)xrot(90)
        linear_extrude(height=60,center=true,convexity=5)
        offset_stroke([[-40,0],[0,0], polar_to_xy(60,angle)], width=[-wall,0]);
      move(r2*[0,cos(angle),sin(angle)])
        xrot(angle)zcyl(d=shaft, l=50);
      fwd(r1)
        zcyl(d=shaft, l=50);
    }
    fwd(r1) color("lightblue")
      bevel_gear(mod=mod, teeth=t1,mate_teeth=t2, bottom=bot, shaft_angle=angle, shaft_diam=shaft, slices=12);
    xrot(angle) back(r2) color("orange")
      bevel_gear(mod=mod, teeth=t2,mate_teeth=t1, bottom=bot, shaft_angle=angle, shaft_diam=shaft, right_handed=true, slices=12);

**Example 7:** At this extreme 135 degree angle the yellow gear has internal teeth.  This is a rare configuration.

<img align="left" alt="bevel\_gear() Example 7" src="images/gears/bevel_gear_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ang=135;
    bevel_gear(mod=3,teeth=35,mate_teeth=15,shaft_angle=ang);
    color("lightblue")
      back(pitch_radius(mod=3,teeth=35)+pitch_radius(mod=3,teeth=15))
      xrot(ang,cp=[0,-pitch_radius(mod=3,teeth=15),0])
          bevel_gear(mod=3,teeth=15,mate_teeth=35,shaft_angle=ang,right_handed=true);

---

### Module: worm()

**Synopsis:** Creates a cylindrical worm for an enveloping worm wheel. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [rack()](#functionmodule-rack), [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_pitch\_angle()](#function-bevel_pitch_angle), [bevel\_gear()](#functionmodule-bevel_gear), [worm\_root\_radius()](#function-worm_root_radius)

**Usage:** As a Module

- worm(mod=|circ_pitch=|diam_pitch=, [d], [l], [starts=|worm_starts=], [left_handed=], [pressure_angle=], [backlash=], [clearance=], [anchor=], [spin=], [orient=], [gear_spin=], [length=], [h=], [height=], [worm_length=], [worm_diam=], [lead_in=]) [ATTACHMENTS];

**Description:** 

Creates a cylindrical worm, a screw-shaped gear that meshes with [`worm_gear()`](#functionmodule-worm_gear)
on perpendicular, offset shafts. The mating wheel wraps partway around the worm.
For an hourglass worm and a double-enveloping pair, use [`globoid_worm()`](#functionmodule-globoid_worm) and
[`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) instead; the two families are not interchangeable.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.
At large `pressure_angle`, adjacent thread flanks can meet before the nominal
root depth, leaving a V-shaped valley instead of a flat root land. This is
allowed; [`worm_root_radius()`](#function-worm_root_radius) returns the resulting root radius. The
nominal `clearance` depth may not be reached. The full-height thread must
still have a nonzero crest; the error reports the limit when it does not.

The worm and wheel must have matching tooth size, start count, `pressure_angle`,
and `left_handed`. On this worm, `d` and `worm_diam` are aliases, as are `starts`
and `worm_starts`. Specify only one spelling of each quantity. The worm's length
is independent of the wheel's `thickness`.

The worm is centered on the origin with its axis along Z. With `gear_spin=0`, a
thread valley faces the front (-Y) at the XY middle plane. Leave the wheel at the
origin and place the worm with `back(a)` and `orient=RIGHT`, where `a` is returned
by [`worm_dist()`](#function-worm_dist). Both parts then mesh with `gear_spin=0`; no initial phase
correction is needed. Use matching `profile_shift` and `pressure_angle` in the
wheel and distance calculation.

Positive `backlash` provides extra space between the meshing teeth. Alternatively,
[`worm_dist()`](#function-worm_dist) can provide backlash by increasing the spacing; do not use both
methods for the same requested play. Increasing `$fn` improves the worm's surface
smoothness but takes longer to generate. Some small overlap may remain in coarse
meshes with zero backlash, so inspect the assembled pair before printing.

`lead_in` makes each thread lower and narrower toward the root near both
ends, avoiding the thin partial threads left by a flat cut. It is measured
around the outside of the worm, not along its axis. A single rounded taper
shape is used. The default lead-in is one full tooth depth. A small bare-core
region at the ends is normal. Zero retains flat-cut ends. A longer lead-in removes more working contact, so
keep the worm long enough for the wheel. The overall length, spacing, and
zero-phase convention are unchanged. The core's end edges are not rounded.
This is an attachable module; there is no function/VNF form.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  | The pitch diameter of the worm.  Default: 15
`l`                  | Full axial worm length. Alias of length, h, height, and worm_length; specify only one. Default: 100.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_diam`          | Alias of d. Specify only one diameter spelling.
`worm_starts`        | Alias of starts. Specify only one start-count spelling.
`lead_in`            | Length of the rounded thread taper at each end, measured around the outside of the worm. Zero leaves flat-cut ends. Default: 2*module+clearance (one full tooth depth)
`starts`             | The number of lead starts.  Default: 1
`left_handed`        | If true, select the left-handed form. Default: false (right-handed).
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: 0
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`gear_spin`          | Rotate the worm thread about its axis before anchoring; does not rotate children. Default: 0
`length`             | Alias of l; named only.
`h`                  | Alias of l; named only.
`height`             | Alias of l; named only.
`worm_length`        | Alias of l, useful when sharing a working-length variable with a worm wheel; named only.

**Example 1:** 

<img align="left" alt="worm() Example 1" src="images/gears/worm.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(circ_pitch=8, d=30, l=50, $fn=72);

<br clear="all" /><br/>

**Example 2:** Multiple Starts.

<img align="left" alt="worm() Example 2" src="images/gears/worm_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(circ_pitch=8, d=30, l=50, starts=3, $fn=72);

<br clear="all" /><br/>

**Example 3:** Left Handed

<img align="left" alt="worm() Example 3" src="images/gears/worm_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(circ_pitch=8, d=30, l=50, starts=3, left_handed=true, $fn=72);

**Example 4:** High-pressure-angle worm with V-shaped root valleys.

<img align="left" alt="worm() Example 4" src="images/gears/worm_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2,d=24,l=35,starts=1,pressure_angle=35,$fn=96);

<br clear="all" /><br/>

**Example 5:** Rounded thread ends, without a bevel.

<img align="left" alt="worm() Example 5" src="images/gears/worm_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2, d=24, l=35, starts=5, lead_in=6, $fn=96);

<br clear="all" /><br/>

---

### Function/Module: worm\_gear()

**Synopsis:** Generates an enveloping wheel for a cylindrical worm, with blunt tooth tips. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_dist()](#function-worm_dist)

**Usage:** As a Function

- vnf = worm_gear(mod=|circ_pitch=|diam_pitch=, teeth, worm_diam, [thickness], [worm_starts=], [crowning=], [left_handed=], [pressure_angle=], [backlash=], [clearance=], [profile_shift=], [slices=], [gear_spin=], [min_tip=], [face_chamfer=], [anchor=], [spin=], [orient=]);

**Usage:** As a Module

- worm_gear(mod=|circ_pitch=|diam_pitch=, teeth, worm_diam, [thickness], [worm_starts=], [crowning=], [left_handed=], [pressure_angle=], [backlash=], [clearance=], [profile_shift=], [slices=], [shaft_diam=], [gear_spin=], [min_tip=], [face_chamfer=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates an enveloping worm wheel that meshes with the cylindrical [`worm()`](#module-worm).
The wheel's teeth curve across its width to wrap partway around the worm. Use
[`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) with [`globoid_worm()`](#functionmodule-globoid_worm) for a double-enveloping pair instead.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.
Match the worm's pitch diameter, start count, tooth size, `pressure_angle`, and
`left_handed`. Specify the wheel's axial size with `thickness`. Its default,
`worm_diam/2`, is a starting value, not a recommended maximum or a strength rating.
Very small worms may require an explicitly narrower wheel; the error reports the limit.

The wheel is centered on the origin with its axis along Z and one tooth centered
on +Y. Place the worm with `back(a)` and `orient=RIGHT`, using [`worm_dist()`](#function-worm_dist) for
`a`. Both parts mesh with `gear_spin=0`. Give the distance helper the same
`profile_shift` and `pressure_angle` as the wheel; the default automatic profile
shift can change the center spacing.

`min_tip` prevents thin, fragile, knife-like tooth tips. The wheel shortens teeth
where needed to leave at least this width across their tips while preserving
`thickness`. It can therefore have shorter teeth near its faces than in the middle.
A very small positive `min_tip` permits sharp tips, as shown below; use this only
to inspect the tooth form, not as a printing recommendation. `min_tip` does not
round corners or specify the load the gear can carry.

`face_chamfer` trims the outer rim at both axial faces with a simple bevel. Its
value is the equal setback along the face and the outside profile, viewed in a
section through the wheel axis. It does not bevel every edge of the tooth outline.
`crowning` adds relief to each flank, increasing quadratically from zero at the
middle to the specified pitch-circle relief at each face.

Use `backlash` here to thin the wheel teeth, or in [`worm_dist()`](#function-worm_dist) to increase the
center spacing, but do not apply both for the same requested play. Increase
`slices` and `$gear_steps` for smoother teeth and a closer mesh approximation;
finer meshes take longer to generate. The function returns a VNF; the module
creates an attachable solid and can add a `shaft_diam` hole.
At large `pressure_angle`, the extended cutter reaches a point before the
requested root-clearance depth. The wheel uses that shallower root instead
of an inverted cutter tip. Its actual clearance can then be smaller than
`clearance`. This does not change the center spacing or the working flanks.


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of wheel teeth; integer greater than 7.
`worm_diam`          | Worm pitch diameter.
`thickness`          | Full axial wheel thickness. Default: worm_diam/2.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_starts`        | Number of worm starts. Default: 1
`crowning`           | Extra relief per flank, measured as wheel pitch-circle arc length; quadratic from zero at the middle to this value at each axial face. Default: 0.1
`left_handed`        | If true, select the left-handed form. Default: false (right-handed).
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`backlash`           | Tooth thinning measured along the wheel pitch circle; the generating distance is unchanged. Default: 0
`clearance`          | Extra clearance below the mating worm tooth tips. Default: module/4
`profile_shift`      | Wheel profile-shift coefficient. Default: "auto"
`slices`             | Width intervals, rounded up to an even number. Default: 10
`shaft_diam`         | Axial shaft hole; module only. Default: 0
`gear_spin`          | Tooth phase in degrees. Default: 0
`mod`                | Normal module.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`min_tip`            | Minimum width across a tooth tip in model length units; must be positive. Default: 0.4*module
`face_chamfer`       | Equal setback length in a radial-axial section of the already shortened rim; makes conical trims at both faces. Preserves thickness. Default: 0
`anchor`             | Attachment anchor. Default: CENTER
`spin`               | Rotation after anchoring. Default: 0
`orient`             | Direction of the wheel axis. Default: UP

**Example 1:** Explicit thickness and minimum tip width.

<img align="left" alt="worm\_gear() Example 1" src="images/gears/worm_gear.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_gear(mod=3, 75, 44, 24, worm_starts=4,
              min_tip=1.2, profile_shift=0, crowning=0, slices=24);

**Example 2:** Bevels at the two axial faces.

<img align="left" alt="worm\_gear() Example 2" src="images/gears/worm_gear_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_gear(mod=3, 75, 44, 30, worm_starts=4,
              face_chamfer=0.6, crowning=0, slices=32);

<br clear="all" /><br/>

**Example 3:** A wide wheel with normal blunt tips (left) and nearly pointed tips (right). The tiny min\_tip is for inspecting the shape, not for printing.

<img align="left" alt="worm\_gear() Example 3" src="images/gears/worm_gear_3.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    for (i=[0:1]) right(270*i)
        worm_gear(mod=3, 75, 44, 30, worm_starts=4,
                  crowning=0, min_tip=i==0?1.2:0.01, slices=24);

---

### Function/Module: globoid\_worm()

**Synopsis:** Creates an hourglass worm for a double-enveloping gear pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [globoid\_worm\_dist()](#function-globoid_worm_dist), [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [worm\_dist()](#function-worm_dist), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius)

**Usage:** Function

- vnf = globoid_worm([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [starts=|worm_starts=], worm_length=|l=|length=|h=|height=, [pressure_angle=], [clearance=], [mesh_tol=], [rounding=], [min_tip=], [left_handed=], [gear_spin=], [anchor=], [spin=], [orient=], [d=], [lead_in=]);

**Usage:** Module

- globoid_worm([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [starts=|worm_starts=], worm_length=|l=|length=|h=|height=, [pressure_angle=], [clearance=], [mesh_tol=], [rounding=], [min_tip=], [left_handed=], [gear_spin=], [shaft_diam=], [anchor=], [spin=], [orient=], [d=], [lead_in=]) [ATTACHMENTS];

**Description:** 

Creates an enveloping, hourglass-shaped worm that meshes with
[`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) to form a double-enveloping, or globoid, gear pair.
The worm wraps around the wheel, and the wheel wraps around the worm. This can
spread the load over more tooth contact than a cylindrical worm drive, allowing
greater load capacity in a compact pair. It does not guarantee higher efficiency;
material, surface finish, lubrication, and accurate alignment also matter.

These shapes are more demanding to machine than cylindrical worm gearing,
which has limited their adoption. 3D printing makes the geometry easier to
fabricate for prototypes and experimentation, but does not by itself guarantee
the load capacity, wear resistance, or efficiency of a manufactured metal pair.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.
`teeth` is the mating wheel's tooth count. `worm_diam` is the pitch diameter at
the narrowest part of the worm, in its middle plane, not the outside diameter
over its tooth tips. `d` is an alias of `worm_diam`; `starts` and `worm_starts`
are aliases. Specify only one spelling of each quantity.

Supply `worm_length` explicitly, or use `l`, `length`, `h`, or `height`. This is
the full working thread length, not a shaft extension. The worm and wheel must
have the same `worm_length`, tooth size, `teeth`, `worm_diam`, start count,
`pressure_angle`, `clearance`, and `left_handed`. Changing the working length
requires updating the wheel too. This worm does not mate with [`worm_gear()`](#functionmodule-worm_gear).

The worm is centered on the origin with its axis along Z. At `gear_spin=0`, a
thread valley faces the front (-Y) at the XY middle plane. Leave the wheel at the
origin and place the worm with `back(a)` and `orient=RIGHT`, where `a` comes from
[`globoid_worm_dist()`](#function-globoid_worm_dist). Both parts mesh with `gear_spin=0`. For animation in
this arrangement, the wheel's `gear_spin` is
`(left_handed ? -1 : 1)*starts/teeth` times the worm's `gear_spin`.

Smaller `mesh_tol` makes smoother surfaces at greater generation cost. The worm
and wheel may use different values. It is an approximate mesh-quality control,
not a manufacturing tolerance or a guarantee of no overlap. `$fn` controls the
shaft hole, not the working tooth surfaces. Set backlash on the matching wheel.

`min_tip` sets the minimum retained width across the full-height tooth tips, after rounding. An error
is reported if the nominal tooth shape cannot keep that width. It does not
round the ordinary corners at the thread ends.

Optional `rounding` eases the crest shoulders and root corners without changing
the main working flanks. It is a maximum setback in each cross-section, not a
constant 3D fillet radius. Root easing is limited to half the available clearance
region and is disabled when `clearance=0`. Large settings are limited by local
tooth dimensions; a worm whose rounded crest cannot retain `min_tip` reports an error.
The two parts may use different rounding settings. This operation is not a
general edge roundover and does not round the axial end faces or shaft holes.

Each thread ends as a complete, blunt section before the flat axial face.
With `lead_in=0`, it stops abruptly in a plane perpendicular to that face,
rather than leaving a thin partial turn. Ordinary corners remain unrounded.
A positive `lead_in` gradually lowers and visibly narrows the thread near
both ends, easing the entry corners without changing its full-height interior.
The crest narrows smoothly toward half its full-height width as it disappears
into the root. This target refers to the original crest, not the wider root.
The default is one nominal tooth depth, `2*module+clearance`.
`lead_in` is measured around the worm near its ends, not along its axis.
The curved core continues to the requested end planes, so a small exposed
core region is normal. Thread ends remove some potential end contact but do
not change the overall length, spacing, or central phase. Use the SAME
nominal `worm_length` on the wheel, which needs no `lead_in` setting.
The function returns a VNF; the module creates an attachable solid and can
add a `shaft_diam` hole. Shaft extensions are separate modeling operations.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the mating wheel. Required; integer >= 12.
`worm_diam`          | Worm pitch diameter at the throat. Required.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`d`                  | Alias of worm_diam. Specify only one diameter spelling.
`worm_starts`        | Alias of starts. Specify only one start-count spelling.
`mod`                | Normal module; mutually exclusive with the other size measures.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`lead_in`            | Length of the rounded thread transition at each end, measured around the worm. Zero gives an abrupt blunt cutoff. Default: 2*module+clearance
`starts`             | Number of starts. Default: 1
`worm_length`        | Required full working thread length; l, length, h, and height are aliases. Supply the same length to the mating wheel. Shaft extensions are separate.
`pressure_angle`     | Normal pressure angle in degrees. Default: inherited from the parent gear if available, 20 otherwise.
`clearance`          | Radial tooth-root allowance. Default: module/4
`rounding`           | Maximum corner setback in a meridian or wheel section. Eases crests and fills roots only within the available clearance. Not a constant 3D fillet radius. Default: 0
`mesh_tol`           | Approximate surface-detail tolerance in model units. Smaller values give finer meshes. Default: module/100
`min_tip`            | Minimum width across the tooth tips; see Description. Default: 0.4*module
`left_handed`        | If true, select the left-handed form. Default: false (right-handed).
`gear_spin`          | Rotation about the worm axis before anchoring; does not rotate children. Default: 0
`shaft_diam`         | Through bore. Module only. Default: 0
`anchor`             | BOSL2 cylinder anchor using the maximum worm radius and full length. Default: CENTER
`spin`               | Rotation after anchoring. Default: 0
`orient`             | Direction of the worm axis. Default: UP
`l`                  | Named alias of worm_length. Specify only one length spelling.
`length`             | Named alias of worm_length. Specify only one length spelling.
`h`                  | Named alias of worm_length. Specify only one length spelling.
`height`             | Named alias of worm_length. Specify only one length spelling.

**Example 1:** A single-start worm with abrupt, full-width thread ends.

<img align="left" alt="globoid\_worm() Example 1" src="images/gears/globoid_worm.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,55,24,starts=1,worm_length=35,lead_in=0);

<br clear="all" /><br/>

**Example 2:** An hourglass worm.

<img align="left" alt="globoid\_worm() Example 2" src="images/gears/globoid_worm_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(circ_pitch=8, teeth=45, d=30, worm_length=40);

<br clear="all" /><br/>

**Example 3:** Multiple starts.

<img align="left" alt="globoid\_worm() Example 3" src="images/gears/globoid_worm_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(circ_pitch=8, teeth=33, worm_diam=30,
                 worm_starts=3, worm_length=25);

<br clear="all" /><br/>

**Example 4:** Left-handed worm.

<img align="left" alt="globoid\_worm() Example 4" src="images/gears/globoid_worm_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(circ_pitch=8, teeth=33, d=30,
                 starts=3, worm_length=25, left_handed=true);

<br clear="all" /><br/>

**Example 5:** A longer rounded lead-in on a five-start worm.

<img align="left" alt="globoid\_worm() Example 5" src="images/gears/globoid_worm_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,55,24,starts=5,worm_length=35,lead_in=6);

<br clear="all" /><br/>

**Example 6:** Abrupt ends on the left and the default rounded lead-in on the right.

<img align="left" alt="globoid\_worm() Example 6" src="images/gears/globoid_worm_6.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    for (i=[0:1]) right(40*i)
        globoid_worm(mod=2,55,24,starts=1,worm_length=35,lead_in=i==0?0:undef);

**Example 7:** Stronger entry taper with optional crest and root easing.

<img align="left" alt="globoid\_worm() Example 7" src="images/gears/globoid_worm_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2, 55, 24, starts=5, worm_length=35, lead_in=6, rounding=0.2);

**Example 8:** Called as a function.

<img align="left" alt="globoid\_worm() Example 8" src="images/gears/globoid_worm_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    vnf = globoid_worm(circ_pitch=8, teeth=37, d=35, starts=2,
                       worm_length=30, left_handed=true, pressure_angle=20);
    vnf_polyhedron(vnf);

---

### Function/Module: globoid\_worm\_gear()

**Synopsis:** Creates an enveloping wheel for a double-enveloping gear pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_dist()](#function-globoid_worm_dist), [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [worm\_dist()](#function-worm_dist)

**Usage:** Function

- vnf = globoid_worm_gear([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [thickness], [worm_starts=], worm_length=, [pressure_angle=], [clearance=], [backlash=], [min_tip=], [mesh_tol=], [rounding=], [search_steps=], [left_handed=], [gear_spin=], [anchor=], [spin=], [orient=]);

**Usage:** Module

- globoid_worm_gear([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [thickness], [worm_starts=], worm_length=, [pressure_angle=], [clearance=], [backlash=], [min_tip=], [mesh_tol=], [rounding=], [search_steps=], [left_handed=], [gear_spin=], [shaft_diam=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates an enveloping wheel that meshes with [`globoid_worm()`](#functionmodule-globoid_worm) to form a
double-enveloping, or globoid, gear pair. The wheel wraps partway around the
hourglass-shaped worm while the worm wraps around the wheel. Use [`worm_gear()`](#functionmodule-worm_gear)
with [`worm()`](#module-worm) for a cylindrical worm drive instead; the parts are not interchangeable.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.
Match the worm's tooth size, `teeth`, `worm_diam`, start count, `pressure_angle`,
`clearance`, and `left_handed`. `worm_diam` is the worm's throat pitch diameter
at its middle. Give `worm_length` explicitly and use the same working length
on both parts. A wheel made for a shorter worm may interfere with the ends
of a longer one. Optional `lead_in` on the worm does not change that nominal length.
The wheel needs no lead-in setting.

`thickness` is the wheel's full axial thickness. The default, `worm_diam/2`, is a
convenient starting point, not a maximum useful width or a strength recommendation.
The wheel does not inherit its thickness. A wider wheel can make the enveloping
shape more pronounced, but may need shorter tips or different tooth proportions.

`min_tip` keeps the tooth tips blunt rather than thin and knife-like. Where needed,
the teeth are shortened to leave this minimum width across their tips; the requested
`thickness` is preserved. The resulting outer edge can be flatter than the unshortened
throat shape. Reducing `min_tip` permits sharper tips, as the wide-wheel example
below shows. Near-zero values are useful for inspecting the geometry, not as a
printing recommendation. This parameter does not round corners or rate tooth strength.

Optional `rounding` eases the crest shoulders and root corners in each wheel
section. It is a maximum setback, not a constant 3D fillet radius. Crest easing
removes material; the final remaining crest is still checked against `min_tip`,
so a rounded wheel may need shorter teeth. Root easing adds material only within
half the available tip-clearance band, outside the nominal mating worm. It is
disabled when `clearance=0`. The worm and wheel need not use matching rounding.
Axial-face edges and the shaft hole are not rounded.

The wheel is centered on the origin with its axis along Z and one tooth centered
on +Y. Place the worm with `back(a)` and `orient=RIGHT`, using [`globoid_worm_dist()`](#function-globoid_worm_dist)
for `a`. Both parts mesh with `gear_spin=0`; no initial phase correction is needed.
For animation, use `(left_handed ? -1 : 1)*worm_starts/teeth` times the worm's
`gear_spin` for the wheel's `gear_spin`.

Set `backlash` on the wheel to make room between the teeth. Use the nominal center
spacing from [`globoid_worm_dist()`](#function-globoid_worm_dist); this pair does not use distance-based backlash
or the involute gears' automatic `profile_shift`. Smaller `mesh_tol` gives finer
surfaces and can reduce small mesh overlaps, at greater generation cost. Different
values may be used for the two parts. It is a mesh-quality control, not a guaranteed
maximum interference or a manufacturing tolerance. `$fn` affects the shaft hole.

The function returns a VNF. The module creates an attachable solid and can add
a `shaft_diam` hole. See [`globoid_worm()`](#functionmodule-globoid_worm) for the benefits and practical limitations
of double-enveloping gearing.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of wheel teeth. Required; integer >= 12.
`worm_diam`          | Matching worm throat pitch diameter. Required.
`thickness`          | Full axial wheel thickness. Default: worm_diam/2

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; mutually exclusive with circ_pitch and diam_pitch.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_starts`        | Number of starts. Default: 1
`worm_length`        | Full working length of the mating worm; required. Must equal the length given to globoid_worm().
`pressure_angle`     | Normal pressure angle in degrees. Default: inherited from the parent gear if available, 20 otherwise.
`clearance`          | Root clearance shared with the mating worm. Default: module/4
`backlash`           | Total wheel pitch-circle tooth-space widening, NOT an axis-distance correction. Default: 0
`min_tip`            | Minimum width across the tooth tips; see Description. Default: 0.4*module
`rounding`           | Maximum corner setback in a meridian or wheel section. Eases crests and fills roots only within the available clearance. Not a constant 3D fillet radius. Default: 0
`mesh_tol`           | Approximate surface-detail tolerance in model units. Smaller values give finer meshes. Default: module/100
`search_steps`       | Accuracy of the tooth-shape calculation; normally leave at the default. Default: 16
`left_handed`        | If true, select the left-handed form. Default: false (right-handed).
`gear_spin`          | Tooth phase about the wheel axis. Default: 0; tooth centered on +Y at z=0.
`shaft_diam`         | Through bore. Module only. Default: 0
`anchor`             | BOSL2 cylinder anchor using pitch radius and full thickness. Default: CENTER
`spin`               | Rotation after anchoring. Default: 0
`orient`             | Wheel axis direction. Default: UP

**Example 1:** A double-enveloping pair at zero phase. The longer worm and wide wheel make both enveloping shapes visible.

<img align="left" alt="globoid\_worm\_gear() Example 1" src="images/gears/globoid_worm_gear.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=35;
    a=globoid_worm_dist(mod=m, teeth=N, worm_diam=d, worm_starts=s);
    color("lightblue") globoid_worm_gear(mod=m, N, d, 16,
        worm_starts=s, worm_length=L, backlash=0.1);
    color("gold") back(a) globoid_worm(mod=m, N, d,
        worm_starts=s, worm_length=L, orient=RIGHT);

**Example 2:** A wheel with eased crest and root corners; the remaining tips stay blunt.

<img align="left" alt="globoid\_worm\_gear() Example 2" src="images/gears/globoid_worm_gear_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm_gear(mod=2, 55, 24, 16, worm_starts=5, worm_length=35, rounding=0.2);

**Example 3:** A globoid wheel made as a VNF.

<img align="left" alt="globoid\_worm\_gear() Example 3" src="images/gears/globoid_worm_gear_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    vnf = globoid_worm_gear(mod=2, 55, 24, 16, worm_starts=5, worm_length=35);
    vnf_polyhedron(vnf);

**Example 4:** The wide wheel on the right has min\_tip near zero, allowing sharp, pointed tips. The left wheel uses the normal 0.8 tip width. Do not use the tiny minimum merely to make a printed part look more enveloping.

<img align="left" alt="globoid\_worm\_gear() Example 4" src="images/gears/globoid_worm_gear_4.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    for (i=[0:1]) right(150*i)
        globoid_worm_gear(mod=2, 55, 24, 18, worm_starts=5,
                          worm_length=35, min_tip=i==0?0.8:0.02);

---

## Section: Gear Assemblies


### Function: planetary\_gears()

**Synopsis:** Calculate teeth counts and angles for planetary gear assembly with specified ratio.

**Usage:** As a Function

- value = planetary_gears(mod=|circ_pitch=|diam_pitch=, n, max_teeth, [ring_carrier=], [carrier_ring=], [sun_carrier=], [carrier_sun=], [ring_sun=], [sun_ring=], [helical=], [gear_spin=]);

**Description:** 

Calculates a planetary gear assembly that approximates a desired transmission ratio.  A planetary gear assembly can be regarded as having three
elements: the outer ring gear, the central sun gear, and a carrier that holds several planet gears, which fit between the sun and ring.
The transmission ratio of a planetary gear assembly depends on which element is fixed and which ones are considered the input and output shafts.
The fixed element can be the ring gear, the sun gear, or the carrier, and then you specify the desired ratio between the other two.
You must also specify a maximum number of teeth on the ring gear.  The function calculates the best approximation to your desired
transmission ratio under that constraint: a large enough increase in the allowed number of teeth will yield a more accurate approximation.  The planet gears
appear uniformly spaced around the sun gear, but this uniformity is often only approximate.  Exact uniformity occurs when teeth_sun+teeth_ring
is a multiple of the number of planet gears.

You specify the desired ratio using one of six parameters that identify which ratio you want to specify, and which is the driven element.
Each different ratio is limited to certain bounds.  For the case of the fixed carrier system, the sun and ring rotate in opposite directions.
This is sometimes indicated by a negative transmission ratio.  For these cases you can give a positive or negative value.

The return is a list of entries that describe the elements of the planetary assembly.  The list entries are:
- ["sun", teeth, profile_shift, spin]
- ["ring", teeth, profile_shift, spin]
- ["planets", teeth, profile_shift, spins, positions, angles]
- ["ratio", realized_ratio]

The sun and ring gear are assumed to be placed at the origin.  The planet gears are placed at the list of positions.  The gears all
have a spin in degrees.  The planets list also includes the angular position of each planet in the `angles` list.
One of the planets always appears on the X+ axis when `gear_spin` is zero.  The final list entry gives the realized ratio of
the assembly, so you can determine how closely it approaches your desired ratio.  This will always be a positive value.

The sun gear appears by default with a tooth pointing on the Y+ axis with no spin, so if gear_spin is not used then the sun gear spin will
always be zero.  If you set `gear_spin` then the drive gear for the ratio you specified will be rotated by the specified angle and all
of the other gears will be rotated appropriately.

The computation of planetary gear assembles is about determining the teeth counts on the sun, ring and planet gears,
and the angular positions of the planet gears.
The tooth size or helical angle are needed only for determining proper profile shifting and for determining the
gear positions for the profiled shifted gears.  To control the size of the assembly, do a planetary calculation
with a module of 1 and then scale the module to produce the required gear dimensions.  Remember, you should never
use `scale()` on gears; change their size by scaling the module or one of the other tooth size parameters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`n`                  | Number of planetary gears
`max_teeth`          | maximum number of teeth allowed on the ring gear

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear, pitch diameter divided by tooth count.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`ring_carrier`       | set ring/carrier transmission ratio to this value in a ring driven system, must be between 1 and 2
`carrier_ring`       | set carrier/ring transmission ratio to this value in a carrier driven system, must be between 1/2 and 1
`sun_carrier`        | set sun/carrier transmission ratio to this value in a sun driven system, must be larger than 2
`carrier_sun`        | set carrier/sun transmission ratio to this value in a carrier driven system, must be smaller than 1/2
`ring_sun`           | set ring/sun transmission ratio to this value in a ring driven system, must have absolute value smaller than 1
`sun_ring`           | set sun/ring transmission ratio to this value in a sun driven system, must have absolute value larger than 1
`helical`            | create gears with specified helical angle.  Default: 0
`gear_spin`          | rotate the driven gear by this number of degrees.  Default:0

**Example 1:** In this example we request a ring/carrier ratio of 1.341 and the system produced has a ratio of 4/3.  The sun is fixed, the input is carried by the ring, and the carrier, shown as the blue triangle, is the output, rotating approximately in accordance with the requested ratio.

<img align="left" alt="planetary\_gears() Example 1" src="images/gears/planetary_gears.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=1;
    gear_data = planetary_gears(mod=mod, n=3, max_teeth=28, ring_carrier=1.341, gear_spin=4/3*360/3*$t);
    ring_gear2d(mod=mod, teeth=gear_data[1][1], profile_shift=gear_data[1][2], gear_spin=gear_data[1][3],backing=2);
    stroke(gear_data[2][4],closed=true,color="blue",width=2);
      spur_gear2d(mod=mod, teeth=gear_data[0][1], profile_shift=gear_data[0][2], gear_spin=gear_data[0][3]);  //sun
    color("red")move_copies(gear_data[2][4])
      spur_gear2d(mod=mod, teeth=gear_data[2][1], profile_shift=gear_data[2][2], gear_spin=gear_data[2][3][$idx]);

**Example 2:** In this example we request a sun/carrier ratio of 3.6 and get exactly that ratio.  The carrier shown as the blue pentagon moves very slowly as the central sun turns.  The ring is fixed.

<img align="left" alt="planetary\_gears() Example 2" src="images/gears/planetary_gears_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=1;
    gear_data = planetary_gears(mod=mod, n=5, max_teeth=70, sun_carrier=3.6, gear_spin=3.6*360/5*$t);
    ring_gear2d(mod=mod, teeth=gear_data[1][1], profile_shift=gear_data[1][2], gear_spin=gear_data[1][3],backing=2);
    stroke(gear_data[2][4],closed=true,color="blue");
    color("gold")
      spur_gear2d(mod=mod, teeth=gear_data[0][1], profile_shift=gear_data[0][2], gear_spin=gear_data[0][3]);  //sun
    color("red")move_copies(gear_data[2][4])
        spur_gear2d(mod=mod, teeth=gear_data[2][1], profile_shift=gear_data[2][2], gear_spin=gear_data[2][3][$idx]);

**Example 3:** Here we request a sun/ring ratio of 3 and it is exactly achieved.  The carrier, shown in blue, is fixed.  This example is shown with helical gears.  It is important to remember to flip the sign of the helical angle for the planet gears.

<img align="left" alt="planetary\_gears() Example 3" src="images/gears/planetary_gears_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=81;
    mod=1;
    helical=25;
    gear_data = planetary_gears(mod=mod, n=4, max_teeth=82, sun_ring=3, helical=helical,gear_spin=360/27*$t);
    ring_gear(mod=mod, teeth=gear_data[1][1], profile_shift=gear_data[1][2], helical=helical, gear_spin=gear_data[1][3],backing=4,thickness=7);
    color("blue"){
        move_copies(gear_data[2][4]) cyl(h=12,d=4);
        down(9)linear_extrude(height=3)scale(1.2)polygon(gear_data[2][4]);
    }
    spur_gear(mod=mod, teeth=gear_data[0][1], profile_shift=gear_data[0][2], helical=helical, gear_spin=gear_data[0][3]);  //sun
    color("red")move_copies(gear_data[2][4])
        spur_gear(mod=mod, teeth=gear_data[2][1], profile_shift=gear_data[2][2], helical=-helical, gear_spin=gear_data[2][3][$idx]);

---

## Section: Computing Gear Dimensions

These functions let the user find the derived dimensions of the gear.
A gear fits within a circle of radius outer_radius, and two gears should have
their centers separated by the sum of their pitch_radius.

### Function: circular\_pitch()

**Synopsis:** Returns tooth density expressed as "circular pitch".

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [diametral\_pitch()](#function-diametral_pitch), [module\_value()](#function-module_value)

**Usage:** As a Function

- value = circular_pitch(mod=|circ_pitch=|diam_pitch=);

**Description:** 

Get tooth size expressed as "circular pitch", or the distance between teeth centers around the pitch circle.
For example, an 11 tooth gear with a pitch circumference of 110 mm has a circular pitch of 110 mm /11, or 10 mm / tooth.
Note that this calculation is does not depend on units for circ_pitch or mod, but the `diam_pitch` argument is based
on inches and returns its value in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.

**Example 1:** 

<img align="left" alt="circular\_pitch() Example 1" src="images/gears/circular_pitch.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=144;
    teeth=20;
    circ_pitch = circular_pitch(diam_pitch=8);
    pr = pitch_radius(circ_pitch=circ_pitch, teeth=teeth);
    stroke(spur_gear2d(circ_pitch=circ_pitch, teeth=teeth), width=0.1);
    color("cyan")
        dashed_stroke(circle(r=pr), width=0.1);
    color("black") {
        stroke(
            arc(r=pr, start=90+90/teeth, angle=-360/teeth),
            width=0.2, endcaps="arrow");
        back(pr+1) right(3)
           zrot(30) text("Circular Pitch", size=1);
    }

**Example 2:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch1 = circular_pitch(circ_pitch=5);
    circ_pitch2 = circular_pitch(diam_pitch=12);
    circ_pitch3 = circular_pitch(mod=2);

<br clear="all" /><br/>

---

### Function: diametral\_pitch()

**Synopsis:** Returns tooth density expressed as "diametral pitch".

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [circular\_pitch()](#function-circular_pitch), [module\_value()](#function-module_value)

**Usage:** As a Function

- value = diametral_pitch(mod=|circ_pitch=|diam_pitch=);

**Description:** 

Returns tooth density expressed as "diametral pitch", the number of teeth per inch of pitch diameter.
For example, if you have a gear with 30 teeth, with a 1.5 inch pitch diameter, then you have a
diametral pitch of 20 teeth/inch.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    diam_pitch1 = diametral_pitch(mod=2);
    diam_pitch2 = diametral_pitch(circ_pitch=8);
    diam_pitch3 = diametral_pitch(diam_pitch=16);

<br clear="all" /><br/>

---

### Function: module\_value()

**Synopsis:** Returns tooth density expressed as "module"

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [diametral\_pitch()](#function-diametral_pitch), [circular\_pitch()](#function-circular_pitch)

**Usage:** As a Function

- value = module_value(mod=|circ_pitch=|diam_pitch=);

**Description:** 

Get tooth size expressed as "module".  The module is the pitch
diameter of the gear divided by the number of teeth on the gear.  For example, a gear with a pitch
diameter of 40 mm, with 20 teeth on it will have a modulus of 2 mm.  For circ_pitch and mod this
calculation does not depend on untis.  If you give diametral pitch, which is based on inputs, then
the module is returned in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod1 = module_value(circ_pitch=8);
    mod2 = module_value(mod=2);
    mod3 = module_value(diam_pitch=16);

<br clear="all" /><br/>

---

### Function: pitch\_radius()

**Synopsis:** Returns the pitch radius for a gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [diametral\_pitch()](#function-diametral_pitch), [circular\_pitch()](#function-circular_pitch), [module\_value()](#function-module_value), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = pitch_radius(mod=|circ_pitch=|diam_pitch=, teeth, [helical]);

**Description:** 

Calculates the pitch radius for the gear.  Two mated gears will have their centers spaced apart
by the sum of the two gear's pitch radii.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | The number of teeth on the gear.
`helical`            | The helical angle (from vertical) of the teeth on the gear.  Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    pr = pitch_radius(circ_pitch=5, teeth=11);
    pr = pitch_radius(circ_pitch=5, teeth=11, helical=30);
    pr = pitch_radius(diam_pitch=10, teeth=11);
    pr = pitch_radius(mod=2, teeth=20);
    pr = pitch_radius(mod=2, teeth=20, helical=30);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="pitch\_radius() Example 2" src="images/gears/pitch_radius_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=144;
    teeth=17; circ_pitch = 5;
    pr = pitch_radius(circ_pitch=circ_pitch, teeth=teeth);
    stroke(spur_gear2d(circ_pitch=circ_pitch, teeth=teeth), width=0.2);
    color("blue") dashed_stroke(circle(r=pr), width=0.2);
    color("black") {
        stroke([[0,0],polar_to_xy(pr,45)],
            endcaps="arrow", width=0.3);
        fwd(1)
            text("Pitch Radius", size=1.5,
                halign="center", valign="top");
    }

---

### Function: outer\_radius()

**Synopsis:** Returns the outer radius for a gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [diametral\_pitch()](#function-diametral_pitch), [circular\_pitch()](#function-circular_pitch), [module\_value()](#function-module_value), [pitch\_radius()](#function-pitch_radius)

**Usage:** As a Function

- value = outer_radius(mod=|circ_pitch=|diam_pitch=, teeth, [clearance=], [profile_shift=], [pressure_angle=], [helical=], [shorten=], [internal=]);

**Description:** 

Calculates the standard outer radius for the gear. The gear fits entirely within a cylinder of this radius.  The gear
will fit exactly in the cylinder except in two cases:
   1.  It has been strongly profile shifted, in which case it will be undersized due to tip clipping.
   2.  The pressure angle is very high, in which case the tips meet in points before the standard radius, also resulting in undersized teeth

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | The number of teeth on the gear.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`clearance`          | If given, sets the clearance between meshing teeth.  Default: module/4
`profile_shift`      | Profile shift factor x.  Default: "auto"
`pressure_angle`     | Pressure angle.  Default: 20
`helical`            | The helical angle (from vertical) of the teeth on the gear.  Default: 0
`shorten`            | Shortening factor, needed to maintain clearance with profile shifting.  Default: 0
`internal`           | Measure an internal gear when true. Default: false.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    or = outer_radius(circ_pitch=5, teeth=20);
    or = outer_radius(circ_pitch=5, teeth=20, helical=30);
    or = outer_radius(diam_pitch=10, teeth=17);
    or = outer_radius(mod=2, teeth=16);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="outer\_radius() Example 2" src="images/gears/outer_radius_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=144;
    teeth=17; circ_pitch = 5;
    or = outer_radius(circ_pitch=circ_pitch, teeth=teeth);
    stroke(spur_gear2d(circ_pitch=circ_pitch, teeth=teeth), width=0.2);
    color("blue") dashed_stroke(circle(r=or), width=0.2);
    color("black") {
        stroke([[0,0],polar_to_xy(or,45)],
            endcaps="arrow", width=0.3);
        fwd(1)
            text("Outer Radius", size=1.5,
                halign="center", valign="top");
    }

---

### Function: root\_radius()

**Synopsis:** Returns the radius of the roots of the teeth

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [diametral\_pitch()](#function-diametral_pitch), [circular\_pitch()](#function-circular_pitch), [module\_value()](#function-module_value), [pitch\_radius()](#function-pitch_radius), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = root_radius(mod=|circ_pitch=|diam_pitch=, teeth, [helical], [profile_shift=], [pressure_angle=], [clearance=], [backlash=], [internal=]);

**Description:** 

Calculates the actual radius of the roots of the teeth.  The root radius is usually given as a straight forward calcluation, but
when large pressure-angle teeth are clipped, it is more difficult to determine this radius.  This function calculates the actual
root radius so that you can, for example, place a partial tooth gear onto a matching circle.   The `backlash` parameter may seem
unnecessary, but when large pressure angle teeth are clipped, the value of backlash changes the clipping radius.  For regular
gear teeth, `backlash` has no effect on the radius.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | The number of teeth on the gear.
`helical`            | The helical angle (from vertical) of the teeth on the gear.  Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`profile_shift`      | Profile shift factor x.  Default: "auto"
`pressure_angle`     | Pressure angle.  Default: 20
`clearance`          | If given, sets the clearance between meshing teeth.  Default: module/4
`backlash`           | Tooth-thinning backlash of the gear whose root is measured; use the same value as in the gear constructor. Default: 0
`internal`           | Measure an internal gear when true. Default: false.

**Example 1:** A partial gear with its circle added to complete it.

<img align="left" alt="root\_radius() Example 1" src="images/gears/root_radius.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth=5;
    mod=5;
    rr = root_radius(mod=mod, teeth=teeth);
    spur_gear2d(mod=mod, teeth=teeth, hide=floor(teeth/2));
    circle(r=rr, $fn=64);

<br clear="all" /><br/>

---

### Function: bevel\_pitch\_angle()

**Synopsis:** Returns the pitch cone angle for a bevel gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [bevel\_gear()](#functionmodule-bevel_gear), [pitch\_radius()](#function-pitch_radius), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = bevel_pitch_angle(teeth, mate_teeth, [drive_angle]);

**Description:** 

Returns the correct pitch cone angle for a bevel gear with a given number of teeth, that is
matched to another bevel gear with a (possibly different) number of teeth.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth that this gear has.
`mate_teeth`         | Number of teeth that the matching gear has.
`drive_angle`        | Angle between the drive shafts of each gear.  Default: 90º.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ang = bevel_pitch_angle(teeth=18, mate_teeth=30);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="bevel\_pitch\_angle() Example 2" src="images/gears/bevel_pitch_angle_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    t1 = 13; t2 = 19; pitch=5;
    pang = bevel_pitch_angle(teeth=t1, mate_teeth=t2, drive_angle=90);
    color("black") {
        zrot_copies([0,pang])
            stroke([[0,0,0], [0,-20,0]],width=0.2);
        stroke(arc(r=3, angle=[270,270+pang]),width=0.2);
    }
    #bevel_gear(
        circ_pitch=5, teeth=t1, mate_teeth=t2,
        spiral=0, cutter_radius=1000,
        slices=12, anchor="apex", orient=BACK
    );

---

### Function: worm\_root\_radius()

**Synopsis:** Returns the radius below a cylindrical worm's thread roots.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius), [worm\_dist()](#function-worm_dist), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear)

**Usage:** 

- r = worm_root_radius([mod=|circ_pitch=|diam_pitch=], d, [clearance=], [worm_diam=], [pressure_angle=], [backlash=], [starts=|worm_starts=]);

**Description:** 

Returns the actual radius below the full-height threads of [`worm()`](#module-worm). It is
constant along a cylindrical worm. Use the same pitch diameter, tooth size,
`clearance`, `pressure_angle`, `backlash`, and start count as the worm.
`worm_diam` is an alias of `d`; `worm_starts` is an alias of `starts`.
At high pressure angles, adjacent flanks can meet above the nominal root
depth. The result accounts for that shallower, V-shaped valley.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

To add a shaft, use a cylinder with a radius slightly smaller than this
value and overlap it with the worm. The difference leaves room for faceting
and manufacturing tolerances. This is a geometric root radius, not a shaft
strength recommendation or the largest shaft that could clear a mating wheel.
`lead_in` and handedness do not change this full-height root radius.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  | Worm pitch diameter. Required unless worm_diam is supplied.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`clearance`          | Radial clearance below the threads. Default: module/4
`worm_diam`          | Alias of d. Specify only one diameter spelling.
`pressure_angle`     | Normal pressure angle in degrees. Default: inherited from the parent gear if available, 20 otherwise.
`backlash`           | Axial tooth thinning, as supplied to worm(). Default: 0
`starts`             | Number of worm starts. Default: 1
`worm_starts`        | Alias of starts. Specify only one start-count spelling.

**Example 1:** An almost root-sized shaft through a cylindrical worm.

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; d=24; L=35; c=m/4;
    shaft_r=worm_root_radius(mod=m,d=d,clearance=c)-0.1;
    union() {
        worm(mod=m,d=d,l=L,starts=5,clearance=c,lead_in=6);
        cyl(r=shaft_r,l=L+30,$fn=96);
    }

<br clear="all" /><br/>

---

### Function: globoid\_worm\_root\_radius()

**Synopsis:** Returns the radius below a globoid worm's threads at an axial position.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [worm\_root\_radius()](#function-worm_root_radius), [globoid\_worm\_dist()](#function-globoid_worm_dist), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear)

**Usage:** 

- r = globoid_worm_root_radius([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [z=], [worm_starts=|starts=], [clearance=], [d=], [worm_length=|l=|length=|h=|height=]);

**Description:** 

Returns the nominal root radius of [`globoid_worm()`](#functionmodule-globoid_worm) at local axial
coordinate `z`, measured from the worm's middle plane. The radius is
smallest at `z=0` and increases toward either end of the hourglass.
Use the same `teeth`, `worm_diam`, start count, tooth size, and `clearance`
as the worm. `d` and `starts` are aliases of `worm_diam` and `worm_starts`.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

Give `worm_length` (or `l`, `length`, `h`, or `height`) to query the radius
at either end face. To query a different section, supply `z` explicitly;
`z=0` gives the minimum radius for a through-shaft or bore. With neither
a length nor `z`, the result is the minimum radius, as before.

For an end-only shaft overlapping into the worm, use `z=worm_length/2-overlap`
and subtract a small radial margin. Do not extend the larger end shaft through
the narrow throat. When a length is supplied, `z` must be within that length.

This is a geometric root radius, not a guaranteed maximum shaft size or a
strength recommendation. Leave a margin for faceting and manufacturing.
`lead_in` and handedness do not change the nominal root surface.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the mating wheel.
`worm_diam`          | Worm throat pitch diameter. Required unless d is supplied.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`z`                  | Local axial position measured from the worm's center. Default: half the supplied worm_length, or 0 when no length is supplied.
`worm_length`        | Working worm length; selects an end-face query when z is omitted. Optional if z is given or the minimum radius is wanted.
`l`                  | Alias of worm_length. Specify only one length spelling.
`length`             | Alias of worm_length. Specify only one length spelling.
`h`                  | Alias of worm_length. Specify only one length spelling.
`height`             | Alias of worm_length. Specify only one length spelling.
`worm_starts`        | Number of starts on the worm. Default: 1
`starts`             | Alias of worm_starts. Specify only one start-count spelling.
`clearance`          | Radial clearance below the threads. Default: module/4
`d`                  | Alias of worm_diam. Specify only one diameter spelling.

**Example 1:** Large end shafts, with a small overlap and radial margin.

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=35; c=m/4;
    overlap=0.2; extension=20;
    shaft_r=globoid_worm_root_radius(mod=m,N,d,worm_starts=s,
                                    clearance=c,worm_length=L,z=L/2-overlap)-0.1;
    union() {
        globoid_worm(mod=m,N,d,starts=s,worm_length=L,clearance=c,lead_in=6);
        for(side=[-1,1])
            up(side*(L/2+(extension-overlap)/2))
                cyl(r=shaft_r,l=extension+overlap,$fn=96);
    }

<br clear="all" /><br/>

---

### Function: worm\_dist()

**Synopsis:** Center spacing between a cylindrical worm and its worm gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear)

**Usage:** As a Function

- value = worm_dist([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [worm_starts=|starts=], [profile_shift=], [pressure_angle=], [backlash=], [d=]);

**Description:** 

Returns the center spacing between a cylindrical [`worm()`](#module-worm) and its mating
[`worm_gear()`](#functionmodule-worm_gear). Use the same tooth size, `teeth`, `worm_diam`, `worm_starts`,
`pressure_angle`, and `profile_shift` as the wheel. The default automatic
profile shift must agree with the wheel's setting.

`d` and `starts` are aliases of `worm_diam` and `worm_starts`; specify only
one spelling of each. Named calls using the older spellings remain supported.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.
Positive `backlash` creates play by moving the axes farther apart. Use this or
tooth thinning, not both for the same requested play. For a double-enveloping
pair, use [`globoid_worm_dist()`](#function-globoid_worm_dist) instead.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of wheel teeth.
`worm_diam`          | Worm pitch diameter.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_starts`        | Number of worm starts. Default: 1
`starts`             | Alias of worm_starts. Specify only one start-count spelling.
`d`                  | Alias of worm_diam. Specify only one diameter spelling.
`profile_shift`      | Wheel profile-shift coefficient. Default: "auto"
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted or undef; fallback: 20.
`mod`                | Normal module.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`backlash`           | Increase spacing for total nominal wheel backlash 2*backlash. Default: 0

---

### Function: globoid\_worm\_dist()

**Synopsis:** Center spacing between a globoid worm and its worm gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [worm\_dist()](#function-worm_dist), [worm\_gear()](#functionmodule-worm_gear)

**Usage:** 

- value = globoid_worm_dist([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam, [worm_starts=|starts=], [d=]);

**Description:** 

Returns the center spacing between [`globoid_worm()`](#functionmodule-globoid_worm) and [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear).
Use the same tooth size, `teeth`, `worm_diam`, and `worm_starts` as the wheel.
The spacing is independent of `worm_length` and `pressure_angle`. Backlash is
set on the wheel, not by increasing this distance. For a cylindrical pair,
use [`worm_dist()`](#function-worm_dist) instead.

`d` and `starts` are aliases of `worm_diam` and `worm_starts`; specify only
one spelling of each. Named calls using the older spellings remain supported.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of wheel teeth.
`worm_diam`          | Worm throat pitch diameter.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module.
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_starts`        | Number of starts. Default: 1
`starts`             | Alias of worm_starts. Specify only one start-count spelling.
`d`                  | Alias of worm_diam. Specify only one diameter spelling.

---

### Function: gear\_dist()

**Synopsis:** Returns the distance between two gear centers for spur gears or parallel axis helical gears.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [pitch\_radius()](#function-pitch_radius), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = gear_dist(mod=|circ_pitch=|diam_pitch=, teeth1, teeth2, [helical], [profile_shift1], [profile_shift2], [internal1=], [internal2=], [pressure_angle=], [backlash=]);

**Description:** 

Calculate the distance between the centers of two spur gears gears or helical gears with parallel axes,
taking into account profile shifting and helical angle.  You can give the helical angle as either positive or negative.
If you set one of the tooth counts to zero than that gear will be treated as a rack and the distance returned is the
distance between the rack's pitch line and the gear's center.  If you set internal1 or internal2 to true then the
specified gear is a ring gear;  the returned distance is still the distance between the centers of the gears.
For a regular gear and ring gear to be compatible the ring gear must have more teeth and at least as much profile shift
as the regular gear.

The backlash parameter computes the distance offset that produces a total backlash of `2*backlash` in the
two gear mesh system.  This is equivalent to giving the same backlash argument to both gears.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth1`             | Total number of teeth in the first gear.  If given 0, we assume this is a rack or worm.
`teeth2`             | Total number of teeth in the second gear.  If given 0, we assume this is a rack or worm.
`helical`            | The value of the helical angle (from vertical) of the teeth on the two gears (either sign).  Default: 0
`profile_shift1`     | Profile shift factor x for the first gear.  Default: "auto"
`profile_shift2`     | Profile shift factor x for the second gear.  Default: "auto"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`internal1`          | first gear is an internal (ring) gear.  Default: false
`internal2`          | second gear is an internal (ring) gear.  Default: false
`pressure_angle`     | Normal pressure angle in degrees. Default: 20.
`backlash`           | Increase spacing to create total nominal play 2*backlash; do not also thin teeth for the same play. Default: 0.

**Example 1:** Spur gears (with automatic profile shifting on both)

<img align="left" alt="gear\_dist() Example 1" src="images/gears/gear_dist.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=7; teeth2=24;
    d = gear_dist(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2);
    spur_gear2d(circ_pitch=circ_pitch, teeth=teeth1, gear_spin=-90);
    right(d) spur_gear2d(circ_pitch=circ_pitch, teeth=teeth2, gear_spin=90-180/teeth2);

**Example 2:** Helical gears (with auto profile shifting on one of the gears)

<img align="left" alt="gear\_dist() Example 2" src="images/gears/gear_dist_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=7; teeth2=24; helical=37;
    d = gear_dist(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2, helical=helical);
    spur_gear(circ_pitch=circ_pitch, teeth=teeth1, helical=helical, gear_spin=-90,slices=15);
    right(d) spur_gear(circ_pitch=circ_pitch, teeth=teeth2, helical=-helical, gear_spin=-90-180/teeth2,slices=9);

**Example 3:** Disable Auto Profile Shifting on the smaller gear

<img align="left" alt="gear\_dist() Example 3" src="images/gears/gear_dist_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=7; teeth2=24;
    d = gear_dist(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2, profile_shift1=0);
    spur_gear2d(circ_pitch=circ_pitch, teeth=teeth1, profile_shift=0, gear_spin=-90);
    right(d) spur_gear2d(circ_pitch=circ_pitch, teeth=teeth2, gear_spin=90-180/teeth2);

**Example 4:** Manual Profile Shifting

<img align="left" alt="gear\_dist() Example 4" src="images/gears/gear_dist_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=7; teeth2=24; ps1 = 0.5; ps2 = -0.2;
    d = gear_dist(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2, profile_shift1=ps1, profile_shift2=ps2);
    spur_gear2d(circ_pitch=circ_pitch, teeth=teeth1, profile_shift=ps1, gear_spin=-90);
    right(d) spur_gear2d(circ_pitch=circ_pitch, teeth=teeth2, profile_shift=ps2, gear_spin=90-180/teeth2);

**Example 5:** Profile shifted gear and a rack

<img align="left" alt="gear\_dist() Example 5" src="images/gears/gear_dist_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=3; teeth=8;
    d = gear_dist(mod=mod, teeth1=teeth, teeth2=0);
    rack2d(mod=mod, teeth=5, bottom=9);
    back(d) spur_gear2d(mod=mod, teeth=teeth, gear_spin=180/teeth);

**Example 6:** Profile shifted helical gear and rack

<img align="left" alt="gear\_dist() Example 6" src="images/gears/gear_dist_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=3; teeth=8; helical=29;
    d = gear_dist(mod=mod, teeth1=teeth, teeth2=0, helical=helical);
    rack(mod=mod, teeth=5, helical=helical, orient=FWD);
    color("lightblue")
      fwd(d) spur_gear(mod=mod, teeth=teeth, helical=-helical, gear_spin=180/teeth);

---

### Function: gear\_dist\_skew()

**Synopsis:** Returns the distance between two helical gear centers with skew axes.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [gear\_dist()](#function-gear_dist), [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [pitch\_radius()](#function-pitch_radius), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = gear_dist_skew(mod=|circ_pitch=|diam_pitch=, teeth1, teeth2, helical1, helical2, [profile_shift1], [profile_shift2], [pressure_angle=], [backlash=]);

**Description:** 

Calculate the distance between two helical gears that mesh with non-parallel axes, taking into account
profile shift and the helical angles.
For a rack pair (one zero tooth count), backlash is measured at the finite
pinion's pitch circle. The spacing increment is backlash*cos(pinion_helical)/tan(pressure_angle).
The nonzero/nonzero skew-pair backlash adjustment remains a reference approximation.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth1`             | Total number of teeth in the first gear.  If given 0, we assume this is a rack or worm.
`teeth2`             | Total number of teeth in the second gear.  If given 0, we assume this is a rack or worm.
`helical1`           | The helical angle (from vertical) of the teeth on the first gear.
`helical2`           | The helical angle (from vertical) of the teeth on the second gear.
`profile_shift1`     | Profile shift factor x for the first gear.  Default: "auto"
`profile_shift2`     | Profile shift factor x for the second gear.  Default: "auto"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`pressure_angle`     | Normal pressure angle in degrees. Default: 20.
`backlash`           | Increase spacing to create total nominal play 2*backlash; do not also thin teeth for the same play. Default: 0.

**Example 1:** Non-parallel Helical Gears (without any profile shifting)

<img align="left" alt="gear\_dist\_skew() Example 1" src="images/gears/gear_dist_skew.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=15; teeth2=24; ha1=45; ha2=30; thick=10;
    d = gear_dist_skew(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2, helical1=ha1, helical2=ha2);
    left(d/2) spur_gear(circ_pitch=circ_pitch, teeth=teeth1, helical=ha1, thickness=thick, gear_spin=-90);
    right(d/2) xrot(ha1+ha2) spur_gear(circ_pitch=circ_pitch, teeth=teeth2, helical=ha2, thickness=thick, gear_spin=90-180/teeth2);

---

### Function: gear\_skew\_angle()

**Synopsis:** Returns corrected skew angle between two profile shifted helical gears.

**Usage:** As a Function

- value = gear_skew_angle(teeth1, teeth2, helical1, helical2, [profile_shift1], [profile_shift2], [pressure_angle=]);

**Description:** 

Compute the correct skew angle between the axes of two profile shifted helical gears.  When profile shifting is zero, or when one of
the gears is a rack, this angle is simply the sum of the helical angles of the two gears.  But with profile shifted gears, a small
correction to the skew angle is needed for proper meshing.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth1`             | Total number of teeth in the first gear.  If given 0, we assume this is a rack or worm.
`teeth2`             | Total number of teeth in the second gear.  If given 0, we assume this is a rack or worm.
`helical1`           | The helical angle (from vertical) of the teeth on the first gear.
`helical2`           | The helical angle (from vertical) of the teeth on the second gear.
`profile_shift1`     | Profile shift factor x for the first gear.  Default: "auto"
`profile_shift2`     | Profile shift factor x for the second gear.  Default: "auto"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`pressure_angle`     | Normal pressure angle in degrees. Default: 20.

**Example 1:** These gears are auto profile shifted and as a result, do not mesh at the sum of their helical angles, but at 2.5 degrees more.

<img align="left" alt="gear\_skew\_angle() Example 1" src="images/gears/gear_skew_angle.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    circ_pitch=5; teeth1=12; teeth2=7; ha1=25; ha2=30; thick=10;
    d = gear_dist_skew(circ_pitch=circ_pitch, teeth1=teeth1, teeth2=teeth2, helical1=ha1, helical2=ha2);
    ang = gear_skew_angle(teeth1=teeth1, teeth2=teeth2, helical1=ha1, helical2=ha2);  // Returns 57.7
    left(d/2)
      spur_gear(circ_pitch=circ_pitch, teeth=teeth1, helical=ha1, thickness=thick, gear_spin=-90);
    right(d/2) color("lightblue")
      xrot(ang) spur_gear(circ_pitch=circ_pitch, teeth=teeth2, helical=ha2, thickness=thick, gear_spin=90-180/teeth2);

---

### Function: get\_profile\_shift()

**Synopsis:** Returns total profile shift needed to achieve a desired spacing between two gears

**Usage:** As a Function

- value = get_profile_shift(mod=|circ_pitch=|diam_pitch=, desired, teeth1, teeth2, [helical], [internal1=], [internal2=], [pressure_angle=]);

**Description:** 

Compute the total profile shift, split between two gears, needed to place those gears with a specified separation.
If the requested separation is too small, returns NaN.  The profile shift returned may also be impractically
large or small and does not necessarily lead to a valid gear configuration.  You will need to split the profile shift
between the two gears.  Note that for helical gears, much more adjustment is available by modifying the helical angle.

For a ring gear you can specify internal teeth.  The computed profile shift must equal the **difference** of the ring gear
profile shift and its mated spur gear profile shift.  You can only increase the spacing using profile shifting, because
decreasing spacing would require that the profile shift of the ring gear is smaller than that of the spur gear, and
that is not a valid configuration.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`desired`            | desired gear center separation
`teeth1`             | number of teeth on first gear
`teeth2`             | number of teeth on second gear
`helical`            | The helical angle (from vertical) of the teeth on the gear.  Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`circ_pitch`         | Normal circular pitch; specify only one tooth-size measure.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`internal1`          | first gear is a ring gear with internal teeth.  Default: false
`internal2`          | second gear is a ring gear with internal teeth.  Default: false
`pressure_angle`     | normal pressure angle of gear teeth.  Default: 20

**Example 1:** For a pair of module 4 gears with 19, and 37 teeth, the separation without profile shifting is 112.  Suppose we want it instead to be 115.  A positive profile shift, split evenly between the gears, achieves the goal, as shown by the red rectangle, with width 115.

<img align="left" alt="get\_profile\_shift() Example 1" src="images/gears/get_profile_shift.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth1=37;
    teeth2=19;
    mod=4;
    desired=115;
    pshift = get_profile_shift(desired=desired,teeth1=teeth1,teeth2=teeth2,mod=mod);  // Returns 0.82
    ps1 = pshift/2;
    ps2 = pshift/2;
    shorten=gear_shorten(teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);       // Returns 0.07
    d = gear_dist(mod=mod, teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);
    spur_gear2d(mod=mod,teeth=teeth1,profile_shift=ps1,shorten=shorten,gear_spin=-90,shaft_diam=5);
    right(d)
      spur_gear2d(mod=mod,teeth=teeth2,profile_shift=ps2,shorten=shorten,gear_spin=-90,shaft_diam=5);
    stroke([rect([desired,40], anchor=LEFT)],color="red");

**Example 2:** For the same pair of module 4 gears with 19, and 37 teeth, suppose we want a closer spacing of 110 instead of 112.  A negative profile shift does the job, as shown by the red rectangle with width 110.  More of the negative shift is assigned to the large gear, to avoid undercutting the smaller gear.

<img align="left" alt="get\_profile\_shift() Example 2" src="images/gears/get_profile_shift_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth1=37;
    teeth2=19;
    mod=4;
    desired=110;
    pshift = get_profile_shift(desired=desired,teeth1=teeth1,teeth2=teeth2,mod=mod);  // Returns -0.46
    ps1 = 0.8*pshift;
    ps2 = 0.2*pshift;
    shorten=gear_shorten(teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);  // Returns 0.04
    d = gear_dist(mod=mod, teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);
    spur_gear2d(mod=mod,teeth=teeth1,profile_shift=ps1,shorten=shorten,gear_spin=-90,shaft_diam=5);
    right(d)
      spur_gear2d(mod=mod,teeth=teeth2,profile_shift=ps2,shorten=shorten,gear_spin=-90,shaft_diam=5);
    stroke([rect([desired,40], anchor=LEFT)],color="red");

**Example 3:** The natural center distance between these gears is 32.  Using profile shifting we increase this to 34. With a ring gear and spur gear the **difference** in profile shifts must equal the computed value.  The only way to divide the profile shift is hence to place negative shift onto the spur gear, which is only acceptable for large tooth count spur gears.  It is not possible to use profile shifting to decrease the distance, because that would requires the ring gear profile shift to be less than the spur gear profile shift.

<img align="left" alt="get\_profile\_shift() Example 3" src="images/gears/get_profile_shift_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth_ring = 57;
    teeth_spur = 25;
    mod = 2;
    desired = 34;
    ps = get_profile_shift(desired=desired, teeth1=teeth_ring, internal1=true,  // Returns 1.2
                                    teeth2=teeth_spur, mod=mod);
    ps_spur = -0.4;       // The biggest negative profile shift that looks reasonable
    ps_ring = ps+ps_spur; // Must have ps_ring - ps_spur = ps
    d = gear_dist(mod=mod, teeth1=teeth_ring, internal1=true, profile_shift1=ps_ring,
                           teeth2=teeth_spur, profile_shift2=ps_spur);
    ring_gear2d(mod=mod, teeth=teeth_ring, profile_shift=ps_ring)
    back(d)
      spur_gear2d(mod=mod, teeth=teeth_spur, profile_shift=ps_spur, shaft_diam=3);
    stroke([[0,0],[0,desired]], endcaps="arrow2", color="red");

---

### Function: auto\_profile\_shift()

**Synopsis:** Returns the recommended profile shift for a gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [pitch\_radius()](#function-pitch_radius), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = auto_profile_shift(teeth, [pressure_angle], [helical], [min_teeth=], [get_min=], [profile_shift=]);

**Description:** 

Calculates the recommended profile shift to avoid gear tooth undercutting.  You can set `min_teeth` to a
value to allow small undercutting, and only activate the profile shift for more extreme cases.  Is is common
practice to make gears with 15-17 teeth with undercutting with the standard 20 deg pressure angle.

The `get_min` argument returns the minimum profile shift needed to avoid undercutting for the specified
number of teeth.  This will be a negative value for gears with a large number of teeth; such gears can
be given a negative profile shift without undercutting.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth in the gear.
`pressure_angle`     | Normal pressure angle in degrees. Default: 20.
`helical`            | Helix angle in degrees. Default: 0.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`min_teeth`          | Minimum tooth count with acceptable undercut. Default: calculated from pressure_angle and helical.
`get_min`            | Return the minimum shift needed to avoid undercutting, including negative values for large gears. Default: false.
`profile_shift`      | Return a supplied numerical value unchanged; otherwise calculate the recommended shift. Default: "auto".

---

### Function: gear\_shorten()

**Synopsis:** Returns the tip shortening parameter for profile shifted parallel axis gears.

**Usage:** As a Function

- value = gear_shorten(teeth1, teeth2, [helical], [profile_shift1], [profile_shift2], [pressure_angle=]);

**Description:** 

Compute the gear tip shortening factor for gears that have profile shifts.  This factor depends on both
gears in a pair and when applied, will results in teeth that meet the specified clearance distance.
Generally if you don't apply it the teeth clearance will be decreased due to the profile shifting.
Because it operates pairwise, if a gear mates with more than one other gear, you may have to decide
which shortening factor to use.  The shortening factor is independent of the size of the teeth.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth1`             | number of teeth on first gear
`teeth2`             | number of teeth on second gear
`helical`            | The helical angle (from vertical) of the teeth on the gear.  Default: 0
`profile_shift1`     | Profile shift factor x for the first gear.  Default: "auto"
`profile_shift2`     | Profile shift factor x for the second gear.  Default: "auto"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`pressure_angle`     | normal pressure angle of gear teeth.  Default: 20

**Example 1:** Big profile shift eliminates the clearance between the teeth

<img align="left" alt="gear\_shorten() Example 1" src="images/gears/gear_shorten.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth1=25;
    teeth2=19;
    mod=4;
    ps1 = 0.75;
    ps2 = 0.75;
    d = gear_dist(mod=mod, teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);
    color("lightblue")
      spur_gear2d(mod=mod,teeth=teeth1,profile_shift=ps1,gear_spin=-90);
    right(d)
      spur_gear2d(mod=mod,teeth=teeth2,profile_shift=ps2,gear_spin=-90);

**Example 2:** Applying the correct shortening factor restores the clearance to its normal value.

<img align="left" alt="gear\_shorten() Example 2" src="images/gears/gear_shorten_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    teeth1=25;
    teeth2=19;
    mod=4;
    ps1 = 0.75;
    ps2 = 0.75;
    d = gear_dist(mod=mod, teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);
    shorten=gear_shorten(teeth1=teeth1,teeth2=teeth2,helical=0,profile_shift1=ps1,profile_shift2=ps2);
    color("lightblue")
      spur_gear2d(mod=mod,teeth=teeth1,profile_shift=ps1,shorten=shorten,gear_spin=-90);
    right(d)
      spur_gear2d(mod=mod,teeth=teeth2,profile_shift=ps2,shorten=shorten,gear_spin=-90);

---

### Function: gear\_shorten\_skew()

**Synopsis:** Returns the tip shortening parameter for profile shifted skew axis helical gears.

**Usage:** As a Function

- value = gear_shorten_skew(teeth1, teeth2, helical1, helical2, [profile_shift1], [profile_shift2], [pressure_angle=]);

**Description:** 

Compute the gear tip shortening factor for skew axis helical gears that have profile shifts.  This factor depends on both
gears in a pair and when applied, will results in teeth that meet the specified clearance distance.
Generally if you don't apply it the teeth clearance will be decreased due to the profile shifting.
Because it operates pairwise, if a gear mates with more than one other gear, you may have to decide
which shortening factor to use. The factor is independent of tooth size and is zero for a rack pair.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth1`             | Total number of teeth in the first gear.  If given 0, we assume this is a rack or worm.
`teeth2`             | Total number of teeth in the second gear.  If given 0, we assume this is a rack or worm.
`helical1`           | The helical angle (from vertical) of the teeth on the first gear.
`helical2`           | The helical angle (from vertical) of the teeth on the second gear.
`profile_shift1`     | Profile shift factor x for the first gear.  Default: "auto"
`profile_shift2`     | Profile shift factor x for the second gear.  Default: "auto"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`pressure_angle`     | Normal pressure angle in degrees. Default: 20.

---

