# LibFile: gears.scad

Provides involute spur gears, ring gears, crown face gears, and racks, with the option to
create helical and herringbone forms.  Provides octoid bevel gears and enveloping and
globoid (double enveloping) worm drives; the globoid worm can be constructed with asymmetric
teeth for easier printing.

The [`attach_gear()`](#module-attach_gear) module lets you assemble and then automatically drive
a meshing gear chain without having to manually fiddle with gear spacing or teeth alignment for
the proper mesh.

Originally inspired by code by Leemon Baird, 2011, Leemon@Leemon.com.

To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>

## File Contents

1. [Section: Legacy Gear Parameters and Migration](#section-legacy-gear-parameters-and-migration)

2. [Section: Quick Introduction to Gears](#section-quick-introduction-to-gears)
    1. [Subsection: Involute Spur Gears](#subsection-involute-spur-gears)
    2. [Subsection: Corrected Gears and Profile Shifting](#subsection-corrected-gears-and-profile-shifting)
    3. [Subsection: Helical Gears](#subsection-helical-gears)
    4. [Subsection: Herringbone Gears](#subsection-herringbone-gears)
    5. [Subsection: Ring Gears (Internal Gears)](#subsection-ring-gears-internal-gears)
    6. [Subsection: Worm Drive](#subsection-worm-drive)
    7. [Subsection: Bevel Gears](#subsection-bevel-gears)
    8. [Subsection: Crown Gears (Face Gears)](#subsection-crown-gears-face-gears)
    9. [Subsection: Worm Face Drive](#subsection-worm-face-drive)
    

3. [Section: Backlash (Fitting Real Gears Together)](#section-backlash-fitting-real-gears-together)

4. [Section: Gears](#section-gears)
    - [`spur_gear()`](#functionmodule-spur_gear) – Creates a spur gear, helical gear, or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`spur_gear2d()`](#functionmodule-spur_gear2d) – Creates a 2D spur gear or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a Region.">[<abbr>Region</abbr>]</sup>
    - [`ring_gear()`](#module-ring_gear) – Creates a 3D ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`ring_gear2d()`](#module-ring_gear2d) – Creates a 2D ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`rack()`](#functionmodule-rack) – Creates a straight or helical gear rack. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`rack2d()`](#functionmodule-rack2d) – Creates a 2D gear rack. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a Path.">[<abbr>Path</abbr>]</sup>
    - [`crown_gear()`](#functionmodule-crown_gear) – Creates a crown gear that can mesh with a spur gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`bevel_gear()`](#functionmodule-bevel_gear) – Creates a straight, zerol, or spiral bevel gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`worm()`](#module-worm) – Creates a cylindrical worm that will mate with a worm gear or worm face gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`worm_gear()`](#functionmodule-worm_gear) – Generates an enveloping worm gear for a cylindrical worm <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`worm_face_gear()`](#functionmodule-worm_face_gear) – Creates a face gear that meshes with a cylindrical worm with a shaft offset. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`globoid_worm()`](#functionmodule-globoid_worm) – Creates an enveloping hourglass-shaped worm for a double-enveloping worm drive pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>
    - [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) – Creates an enveloping worm gear for a double-enveloping worm drive pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

5. [Section: Gear Assemblies](#section-gear-assemblies)
    - [`planetary_gears()`](#function-planetary_gears) – Calculate teeth counts and angles for planetary gear assembly with specified transmission ratio.
    - [`stepped_planetary()`](#function-stepped_planetary) – Calculate the tooth counts and angles for a stepped planet gear assembly with a specified transmission ratio.
    - [`wolfrom_planetary()`](#function-wolfrom_planetary) – Calculates a two-ring Wolfrom gear assembly

6. [Section: Gear Attachment](#section-gear-attachment)
    - [`attach_gear()`](#module-attach_gear) – Positions a gear as a child of another gear with proper tooth mesh
    - [`gear_spin()`](#module-gear_spin) – Drives a rotary gear chain by an angle.
    - [`gear_travel()`](#module-gear_travel) – Drives a rack driven gear chain by a linear displacement.
    - [`gear_carrier_frame()`](#module-gear_carrier_frame) – Establishes a rotating support for a parallel-axis gear branch.
    - [`gear_exit_carrier()`](#module-gear_exit_carrier) – Takes a central output from a carrier branch into a fixed-axis gear train.
    - [`gear_shaft()`](#module-gear_shaft) – Establishes a separate coaxial shaft with a specified motion.
    - [`gear_motion()`](#function-gear_motion) – Captures a shaft's motion for another shaft or a carrier.

7. [Section: Computing Gear Dimensions](#section-computing-gear-dimensions)
    - [`circular_pitch()`](#function-circular_pitch) – Returns tooth size expressed as "circular pitch".
    - [`diametral_pitch()`](#function-diametral_pitch) – Returns tooth size expressed as "diametral pitch".
    - [`module_value()`](#function-module_value) – Returns tooth density expressed as "module"
    - [`pitch_radius()`](#function-pitch_radius) – Returns the pitch radius for a gear.
    - [`outer_radius()`](#function-outer_radius) – Returns the outer radius for a gear.
    - [`root_radius()`](#function-root_radius) – Returns the radius of the roots of the teeth
    - [`bevel_pitch_angle()`](#function-bevel_pitch_angle) – Returns the pitch cone angle for a bevel gear.
    - [`gear_dist()`](#function-gear_dist) – Returns the distance between two gear centers for spur gears or parallel axis helical gears.
    - [`gear_dist_skew()`](#function-gear_dist_skew) – Returns the distance between two helical gear centers with skew axes.
    - [`gear_skew_angle()`](#function-gear_skew_angle) – Returns corrected skew angle between two profile shifted helical gears.
    - [`get_profile_shift()`](#function-get_profile_shift) – Returns total profile shift needed to achieve a desired spacing between two gears
    - [`auto_profile_shift()`](#function-auto_profile_shift) – Returns the recommended profile shift for a gear.
    - [`gear_shorten()`](#function-gear_shorten) – Returns the tip shortening parameter for profile shifted parallel axis gears.
    - [`gear_shorten_skew()`](#function-gear_shorten_skew) – Returns the tip shortening parameter for profile shifted skew axis helical gears.
    - [`worm_dist()`](#function-worm_dist) – Returns the center spacing between a cylindrical worm and its worm gear.
    - [`globoid_worm_dist()`](#function-globoid_worm_dist) – Returns the center spacing between a globoid worm and its worm gear.
    - [`worm_outer_radius()`](#function-worm_outer_radius) – Returns the nominal outside radius of a cylindrical worm.
    - [`worm_root_radius()`](#function-worm_root_radius) – Returns the root radius of a cylindrical worm.
    - [`globoid_worm_max_length()`](#function-globoid_worm_max_length) – Returns the maximum supported globoid worm length.
    - [`globoid_worm_root_radius()`](#function-globoid_worm_root_radius) – Returns the root radius of a globoid worm at an axial position.
    - [`globoid_worm_outer_radius()`](#function-globoid_worm_outer_radius) – Returns the nominal outer radius of a globoid worm at an axial position.
    - [`globoid_worm_radius_bound()`](#function-globoid_worm_radius_bound) – Returns a taper-aware upper bound on the outside radius of a globoid worm.
    - [`worm_gear_radius_bound()`](#function-worm_gear_radius_bound) – Returns an upper bound on the outside radius of a cylindrical worm gear.
    - [`globoid_worm_gear_radius_bound()`](#function-globoid_worm_gear_radius_bound) – Returns an upper bound on the outside radius of a globoid worm gear.
    - [`globoid_worm_pressure_angle_limit()`](#function-globoid_worm_pressure_angle_limit) – Returns the permitted pressure-angle limit with the other flank fixed.
    - [`worm_face_dist()`](#function-worm_face_dist) – Returns the vertical distance between a worm face gear and a worm.
    - [`worm_face_gear_info()`](#function-worm_face_gear_info) – Resolves the dimensions and manual placement of a worm face drive.
    - [`worm_face_gear_radius_bound()`](#function-worm_face_gear_radius_bound) – Returns the outside radius of a worm face gear.
    - [`worm_face_gear_worm_pos()`](#function-worm_face_gear_worm_pos) – Returns the worm center for manual worm-face placement.
    - [`worm_face_gear_worm_spin()`](#function-worm_face_gear_worm_spin) – Returns the worm tooth phase for manual worm-face placement.
    - [`$backlash`](#constant-backlash) – Sets the default tooth-thinning allowance for gear constructors.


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

The legacy crown gear was inaccurate and didn't have a proper mesh.  An accurate model requires that the crown gear be sized to the mating spur gear.
If you must adapt an existing model that places two different spur gears into a crown gear, try using the larger tooth count for `mate_teeth`.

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
    * [NASA Handbook on Face Gear Drives](https://ntrs.nasa.gov/citations/20000027536)

## Subsection: Involute Spur Gears


**Figure 2.1.1:** Involute Spur Gear

<img align="left" alt="Involute Spur Gears Figure 2.1.1" src="images/gears/figure_2_1_1.png" width="480" height="360">

<br clear="all" />


The term "involute" refers to the shape of the teeth:  the curves of the teeth are involutes of circles,
which are curves that optimize gear performance.

**Figure 2.1.2:** The three marked circles are key references on gear teeth.  The pitch circle, which is roughly in the middle of the teeth, is the reference used to define the pitch of teeth on the gear.  The pressure angle is the angle the tooth makes with the pitch circle.  In this example, the pressure angle is 20° as shown by the red lines.

<img align="left" alt="Involute Spur Gears Figure 2.1.2" src="images/gears/figure_2_1_2.png" width="480" height="360">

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
and tooth size.  If you want a gear with a particular diameter you can get close by setting the module to `d/teeth`,
but that specifies the pitch circle, so the gear teeth will have a somewhat larger radius.  You should **not**
apply scale() to gears.  Always change their size by adjusting the tooth size parameters.

Basic gears as shown above will mesh when their pitch circles are tangent.
The critical requirements for two gears to mesh are that
- The teeth are the same size
- The pressure angles are identical

Increasing pressure angle makes the tooth stronger, increases power transmission, and can reduce tooth interference for
gears with a small number of teeth, but it also increases gear wear and meshing noise.  Higher pressure angles also
increase the force that tries to push the gears apart, and hence the load on the gear axles.  The current standard pressure
angle is 20°.  It replaces an old 14.5° standard.

**Figure 2.1.3:** Teeth of the same size with different pressure angles.  The industry standard is 20°.

<img align="left" alt="Involute Spur Gears Figure 2.1.3" src="images/gears/figure_2_1_3.png" width="480" height="360">

<br clear="all" />


In order for the gear teeth to fit together, and to allow space for lubricant, the valleys of the teeth
are made deeper by the `clearance` distance.  This defaults to `module/4`.

**Figure 2.1.4:** The clearance is extra space at the tooth valley that separates the tooth tip (in green) from the tooth valley below it.

<img align="left" alt="Involute Spur Gears Figure 2.1.4" src="images/gears/figure_2_1_4.png" width="480" height="360">

<br clear="all" />


If the clearance is too large it can lead to a self-intersecting gear profile.  When this occurs, you
will see a message indicating that the profile was clipped, and what the required clearance is to
avoid the clipping.  This can be a starting point for adjusting the clipping.  Typical gear pressure angles,
as noted above, are 14.5°, 20°, or sometimes 25°, but in some cases, larger pressure angles
may be useful.  These large pressure angles can give rise to self-intersecting gear geometry even
with a zero clearance.  To get a valid model, such gears need a **negative** clearance value.

**Figure 2.1.5:** This gear has a 55° pressure angle. If you don't specify clearance, the message tells you it clipped at -2.2.  Here we have used -2.3 to avoid a sharp corner in the valleys between teeth.

<img align="left" alt="Involute Spur Gears Figure 2.1.5" src="images/gears/figure_2_1_5.png" width="320" height="240">

<br clear="all" />


Another clearance requirement can present a serious problem when the number of teeth is low.  As the gear rotates, the
teeth may interfere with each other.  This may require undercutting the gear teeth to create space, which weakens the teeth.
Is is best to avoid gears with very small numbers of teeth when possible.

**Figure 2.1.6:** The green gear with only five teeth has a severe undercut, which weakens its teeth.  This undercut is necessary to avoid interference with the teeth from the other gear during rotation.  Note that the yellow rack tooth is deep into the undercut space.

<img align="left" alt="Involute Spur Gears Figure 2.1.6" src="images/gears/figure_2_1_6.png" width="480" height="360">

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

**Figure 2.2.1:** The green gear is a 7 tooth gear without profile shifting.  Its teeth are narrow and weak at their base.  In yellow is the same gear, profile shifted.  It has much stronger teeth.  The profile shifted gear also has a larger root circle radius and longer teeth.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 2.2.1" src="images/gears/figure_2_2_1.png" width="480" height="360">

<br clear="all" />


The minimum number of teeth to avoid undercutting is 17 for a pressure angle of 20°, but it is 32 for a pressure
angle of 14.5°.  It can be computed as `2/(sin(alpha))^2` where `alpha` is the pressure angle.
By default, the gear modules produce corrected gears.  You can override this by specifying the profile shift
yourself.  A small undercut may be acceptable, for example: a rule of thumb indicates that gears as small as 14
teeth are OK with a 20° pressure angle, because the undercut is too small to weaken the teeth significantly.

**Figure 2.2.2:** Basic five tooth gear form on the left.  Corrected gear with profile shifting on the right.  The profile shifted teeth lack the weak undercut section.  The axis of the corrected gear is shifted away from the mating rack.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 2.2.2" src="images/gears/figure_2_2_2.png" width="480" height="360">

<br clear="all" />


Profile shifting brings with it another complication: in order to maintain the specified clearance, the tips of the
gear teeth need to be shortened.  The shortening factor depends on characteristics of both gears, so it cannot
be automatically incorporated.  (Consider the situation where one gear mates with multiple other gears.)  With modest
profile shifts, you can probably ignore this adjustment, but with more extreme profile shifts, it may be important.
You can compute the shortening parameter using [`gear_shorten()`](#function-gear_shorten).  The actual shortening distance is obtained
by scaling the shortening factor by the gear's module.

**Figure 2.2.3:** With large profile shifts the teeth need to be shortened or they don't have clearance in the valleys of the teeth in the meshing gear.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 2.2.3" src="images/gears/figure_2_2_3.png" width="640" height="480">

<br clear="all" />

**Figure 2.2.4:** Applying the correct shortening factor restores the clearance to its set value.

<img align="left" alt="Corrected Gears and Profile Shifting Figure 2.2.4" src="images/gears/figure_2_2_4.png" width="640" height="480">

<br clear="all" />

## Subsection: Helical Gears

Helical gears are a modification of spur gears.  They can replace spur gears in any application.  The teeth are cut
following a slanted, helical path.  The angled teeth engage more gradually than spur gear teeth, so they run more smoothly
and quietly.  A disadvantage of helical gears is that they have thrust along the axis of the gear that must be
accommodated.  Helical gears also have more sliding friction between the meshing teeth compared to spur gears.

**Figure 2.3.1:** A Helical Gear

<img align="left" alt="Helical Gears Figure 2.3.1" src="images/gears/figure_2_3_1.png" width="480" height="360">

<br clear="all" />


Helical gears have the same compatibility requirements as spur gears, with the additional requirement that
the helical angles must be opposite each other, so a gear with a helical angle of 35 must mesh with one
that has an angle of −35.  The industry convention refers to these as left-handed and right handed.  In
this library, positive helical angles produce a left handed gear and negative angles produce a right handed gear.

**Figure 2.3.2:** Left and right handed helical gears at 35°.

<img align="left" alt="Helical Gears Figure 2.3.2" src="images/gears/figure_2_3_2.png" width="480" height="360">

<br clear="all" />


The pitch circle of a helical gear is larger compared to a spur gear
by the cosine of the helical angle, so you cannot simply drop helical gears in to replace spur gears without
making other adjustments.  This dependence does allow you to make
make much bigger spacing adjustments than are possible with profile shifting—without changing the tooth count.
The [`gear_dist()`](#function-gear_dist) function will also compute the appropriate gear spacing for helical gears.
The effective pressure angle of helical gears is larger than the nominal pressure angle.  This can make it possible
to avoid undercutting without having to use profile shifting, so smaller tooth count gears can be more effective
using the helical form.

**Figure 2.3.3:** Meshing compatible (coplanar) helical gears

<img align="left" alt="Helical Gears Figure 2.3.3" src="images/gears/figure_2_3_3.png" width="480" height="360">

<br clear="all" />


Helical gears can mesh in a second manner that is different from spur gears: they can rotate on skew, or crossed axes.  These are also
sometimes called "screw gears".  The general requirement for two non-profile-shifted helical gears to mesh is that the angle
between the gears' axes must equal the sum of the helical angles of the two gears, thus for parallel axes, the helical
angles must sum to zero.  If helical gears are profile shifted, then in addition to adjusting the distance between the
gears, a small adjustment in the angle is needed, so profile shifted gears won't mesh exactly at the sum of their angles.
The calculation for gear spacing is different for skew axis gears than for parallel gears, so you do this using [`gear_dist_skew()`](#function-gear_dist_skew),
and if you use profile shifting, then you can compute the angle using [`gear_skew_angle()`](#function-gear_skew_angle).

**Figure 2.3.4:** Two helical gears meshing with axes at a 45 degree angle

<img align="left" alt="Helical Gears Figure 2.3.4" src="images/gears/figure_2_3_4.png" width="480" height="360">

<br clear="all" />

## Subsection: Herringbone Gears

The herringbone gear is made from two stacked helical gears with opposite angles.  This design addresses the problem
of axial forces that afflict helical gears by having one section that slopes to the
right and another that slopes to the left.  Herringbone gears also have the advantage of being self-aligning.

**Figure 2.4.1:** A herringbone gear

<img align="left" alt="Herringbone Gears Figure 2.4.1" src="images/gears/figure_2_4_1.png" width="480" height="360">

<br clear="all" />

## Subsection: Ring Gears (Internal Gears)

A ring gear (or internal gear) is a gear where the teeth are on the inside of a circle.  Such gears must be mated
to a regular (external) gear, which rotates around the inside.

**Figure 2.5.1:** A interior or ring gear (yellow) with a mating spur gear (blue)

<img align="left" alt="Ring Gears (Internal Gears) Figure 2.5.1" src="images/gears/figure_2_5_1.png" width="480" height="360">

<br clear="all" />


Ring gears are subject to all the usual mesh requirements: the teeth must be the same size, the pressure angles must
match and they must have opposite helical angles.  The [`gear_dist()`](#function-gear_dist) function can give the center separation of
a ring gear and its mating spur gear.  Ring gears have additional complications that tend to arise when the number of
teeth is small or the teeth counts of the ring gear and spur gear are too close together.  The mating spur gear must
have few enough teeth so that the teeth don't interfere on the other side of the ring.  Very small spur gears can interfere
on the tips of the ring gear's teeth.

**Figure 2.5.2:** The red regions show interference between the two gears: the 18 tooth spur gear does not fit inside the 20 tooth ring gear.

<img align="left" alt="Ring Gears (Internal Gears) Figure 2.5.2" src="images/gears/figure_2_5_2.png" width="480" height="360">

<br clear="all" />

**Figure 2.5.3:** Interference at teeth tips, shown in red, with a 5 tooth and 19 tooth gear.

<img align="left" alt="Ring Gears (Internal Gears) Figure 2.5.3" src="images/gears/figure_2_5_3.png" width="640" height="480">

<br clear="all" />


The tooth tip interference can often be controlled using profile shifting of the ring gear, but another requirement is
that the profile shift of the ring gear must be at least as big as the profile shift of the mated spur gear.  In order
to ensure that this condition holds, you may need to use [`auto_profile_shift()`](#function-auto_profile_shift) to find the profile shift that is
automatically applied to the spur gear you want to use.

**Figure 2.5.4:** Ring gear without profile shifting doesn't have room for the fat profile shifted teeth of the 5-tooth spur gear, with overlaps shown in red.

<img align="left" alt="Ring Gears (Internal Gears) Figure 2.5.4" src="images/gears/figure_2_5_4.png" width="480" height="360">

<br clear="all" />

**Figure 2.5.5:** When the ring gear is profile shifted to match the spur gear, then the gears mesh without interference.

<img align="left" alt="Ring Gears (Internal Gears) Figure 2.5.5" src="images/gears/figure_2_5_5.png" width="480" height="360">

<br clear="all" />

**Figure 2.5.6:** A helical ring gear (yellow) mating with the compatible spur gear (blue)

<img align="left" alt="Ring Gears (Internal Gears) Figure 2.5.6" src="images/gears/figure_2_5_6.png" width="480" height="360">

<br clear="all" />

## Subsection: Worm Drive

A worm drive is a gear system for connecting perpendicular offset shafts.  They offer higher load capacity compared to
crossed helical gears.  The assembly is driven by the "worm", which is a gear that resembles a screw.
Like a screw, it can have one or more starts.  These starts correspond to teeth on a helical gear;
in fact, the worm can be regarded as a type of helical gear at a very extreme angle, where the teeth wrap
around the gear.  The worm mates with the "worm gear" which is also called the "worm wheel".  The worm gear
superficially resembles a helical gear at a very slight angle, but it has a different tooth form.

**Figure 2.6.1:** Worm drive assembly, with worm on the left and worm gear (worm wheel) on the right.  When the worm turns, its screwing action drives the worm gear.

<img align="left" alt="Worm Drive Figure 2.6.1" src="images/gears/figure_2_6_1.png" width="480" height="360">

<br clear="all" />


A close look at the worm gear reveals that it differs significantly from a helical or spur gear.
This gear is an "enveloping" gear, which is designed to follow the curved profile of the worm,
resulting in much better contact between the teeth of the worm and the teeth of the worm gear.
The worm shown above is a cylindrical worm, which is the most common type.
It is possible to design the worm with an hourglass shape so it follows the curved shape of its mated gear, resulting
in an enveloping worm.  This configuration, where both gears envelope each other is called double enveloping
or "globoid".  This type of worm gear drive makes better contact between the gears
but is less often used due to manufacturing complexity and consequent expense.

**Figure 2.6.2:** The cylindrical worm appears on the left in blue; it has straight sides.  The globoid (enveloping) worm appears on the right in green.  Its sides curve around its worm gear so that several teeth can mate with the worm gear, which requires a more complex tooth form.

<img align="left" alt="Worm Drive Figure 2.6.2" src="images/gears/figure_2_6_2.png" width="640" height="480">

<br clear="all" />


The worm and its worm gear must be designed together.
As usual, a proper mesh requires that the pressure angles match
and the teeth on the mating gears are the same size.
Additionally the worm gear must be constructed to match the
diameter of the worm and the number of starts on the worm.  The
number of starts on the worm changes the angle at of the teeth on
the worm, and hence requires a change to the angle of teeth on
the worm gear.
One worm revolution advances the worm gear by a tooth count equal to the worm's start count.
The reduction ratio is therefore `teeth/starts`: the worm gear rotates `starts/teeth` times the number of revolutions made by the worm.

For globoid pairs the worm gear design takes into account the length of the worm
in order to ensure that the teeth don't interfere anywhere along its length, and
the worm design obviously requires the diameter of the worm gear, which it computes from the tooth count.
You cannot use a globoid worm with a regular worm gear, even though the two worm gears look similar.

To achieve proper mesh, as usual you must separate the gears by the correct distance.
The [`worm_dist()`](#function-worm_dist) and [`globoid_worm_dist()`](#function-globoid_worm_dist) functions give the correct center spacing for the worm from its mating worm gear.

Worm drives are often "self-locking", which means that torque transmission can occur only from the worm to the worm gear,
so they must be driven by the worm.  Self-locking results from the small lead angle of the worm threads, which produces
high frictional forces at contact.  A multi-start worm has a higher lead angle and as a result is less likely
to be self-locking, so a multi-start worm can be chosen to avoid self-locking.
Since self-locking is associated with friction, self-locking drives have lower efficiency,
usually less than 50%.  Worm drive efficiency can exceed 90% if self-locking is not required.  One consideration
with self-locking systems is that if the worm gear moves a large mass and the drive is suddenly shut off, the
worm gear is still trying to move due to inertia, which can create large loads that fracture the worm.
In such cases, the worm cannot be stopped abruptly but must be allowed to rotate a little further (called "over travel")
after switching off the drive.

Globoid worms have overhangs that may make them difficult to print.  The library supports asymmetric pressure
angle globoid worm drives, which can create a gear well suited to driving in one direction and with reduced overhang.

**Figure 2.6.3:** Asymmetric tooth globoid worms with their mating worm gears

<img align="left" alt="Worm Drive Figure 2.6.3" src="images/gears/figure_2_6_3.png" width="640" height="480">

<br clear="all" />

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

**Figure 2.7.1:** Straight tooth bevel gear with 45° angled teeth.  To get a gear like this you must specify a spiral angle of zero and a cutter radius of zero.  This gear would mate with a copy of itself and would change direction of rotation without changing the rotation rate.

<img align="left" alt="Bevel Gears Figure 2.7.1" src="images/gears/figure_2_7_1.png" width="480" height="360">

<br clear="all" />

**Figure 2.7.2:** Straight tooth bevel gear with 45° angled teeth.  A gear like this has a positive spiral angle, which determines how sloped the teeth are and a positive cutter radius, which determines how curved the teeth are.

<img align="left" alt="Bevel Gears Figure 2.7.2" src="images/gears/figure_2_7_2.png" width="480" height="360">

<br clear="all" />

**Figure 2.7.3:** Zerol tooth bevel gear with 45° angled teeth.  A gear like this has a spiral angle of zero, but a positive cutter radius, which determines how curved the teeth are.

<img align="left" alt="Bevel Gears Figure 2.7.3" src="images/gears/figure_2_7_3.png" width="480" height="360">

<br clear="all" />


Bevel gears have demanding requirements for successful mating of two gears.  Of course the tooth size
and pressure angle must match.  But beyond that, their pitch cones have to meet at their points.
This means that if you specify the tooth counts
of two gears and the desired shaft angle, then that information completely determines the pitch cones, and hence
the geometry of the gear.  You cannot simply mate two arbitary gears that have the same tooth size
and pressure angle like you can with helical gears: the gears must be designed in pairs to work together.

It is most common to design bevel gears so operate with their shafts at 90° angles, but
this is not required, and you can design pairs of bevel gears for any desired shaft angle.
Note, however, that some shaft angles may result in extreme bevel gear configurations.

**Figure 2.7.4:** Two zerol bevel gears mated with shafts at 90°.

<img align="left" alt="Bevel Gears Figure 2.7.4" src="images/gears/figure_2_7_4.png" width="480" height="360">

<br clear="all" />

**Figure 2.7.5:** Two zerol bevel gears mated with shafts at a 115.38 deg angle.  This is a planar bevel gear.  The axes intersect on the pitch base of the yellow gear.  If the blue gear is tipped slightly more its shaft will intersect the shaft of the yellow gear underneath that gear's pitch base, indicating an impossible angle for a normal bevel gear at this pair of teeth counts.

<img align="left" alt="Bevel Gears Figure 2.7.5" src="images/gears/figure_2_7_5.png" width="480" height="360">

<br clear="all" />


In the above figure you can see a flat bevel gear.  Such a bevel gear is called a planar bevel gear or
sometimes also a crown gear.  The latter term may be confusing because it also refers to a similar looking
but very different type of gear that is described below.  A planar bevel gear can only mate with another
compatible bevel gear.  It has a degenerate cone with its apex on the gear itself, so the mating pinion gear cannot
mate at a 90° angle because if it did, its cone could not meet the center of the planar bevel gear.
If you request a larger shaft angle, the teeth of the bevel gear will tilt inward, producing an internal bevel gear.
Gears with this design are rarely used.  The mate of an interior gear is always an exterior gear.

**Figure 2.7.6:** Internal bevel gear (yellow) mated to an external bevel gear (blue) to achieve a 135° shaft angle.

<img align="left" alt="Bevel Gears Figure 2.7.6" src="images/gears/figure_2_7_6.png" width="480" height="360">

<br clear="all" />

## Subsection: Crown Gears (Face Gears)

Crown gears, sometimes called Face Crown Gears or just Face Gears, are gears with teeth pointing straight up so
the gear resembles a crown.  This type of gear is not the same as a bevel gear with vertical teeth, which would mate
to another bevel gear.  A crown gear mates to a spur gear at a ninety degree angle.  A feature of the crown gear assembly
is that the spur gear can shift along its axis without affecting the mesh.

**Figure 2.8.1:** A Crown or Face gear with its mating spur gear in blue.

<img align="left" alt="Crown Gears (Face Gears) Figure 2.8.1" src="images/gears/figure_2_8_1.png" width="480" height="360">

<br clear="all" />


A crown gear is constructed to mate with a non-helical spur gear with a specified number of teeth.
You specify the pressure angle of the mating spur gear, but the teeth of a crown gear have pressure angle that varies
along the width of the tooth.  The vertical separation of the spur gear from the crown gear is given
by [`gear_dist()`](#function-gear_dist) where you treat the crown gear as a rack.  The inner radius of the teeth on the
crown gear is the pitch radius determined by the gear's tooth size and number of teeth.  The face width
of a crown gear affects tooth height: toward the outer edge, min_tip may require shorter teeth.
A very wide face may add little useful contact area once the outer teeth have been shortened.

## Subsection: Worm Face Drive

A worm face drive combines a cylindrical worm with a worm face gear that looks similar to the crown face gear, except it has spiral teeth.
It meshes with a worm whose shaft is parallel to the face and offset to one side of the face gear axis.
As with a standard worm drive, one worm revolution advances the mated gear by one tooth per worm start,
so the reduction ratio is the face gear's tooth count divided by the worm start count.
Cylindrical worm face drives are often referred to by the trade name Helicon.  The Spiroid is a related
trade named gear form where a tapered worm engages a beveled gear.  [Comparison](https://www.spiroidgearing.com/products/spiroid/spiroid-and-helicon-comparison/).

**Figure 2.9.1:** A cylindrical worm meshes with vertical spiral teeth on the face of an offset wheel.

<img align="left" alt="Worm Face Drive Figure 2.9.1" src="images/gears/figure_2_9_1.png" width="480" height="360">

<br clear="all" />


The worm face drive can provide a more compact package than a regular worm drive.  Several teeth
can participate in the engagement and like worm drive, it can be self-locking or can permit back drive,
depending on the design parameters.
Like other worm drives, the contact involves substantial sliding, so friction, lubrication, material
choice and wear matter.

The shaft offset is the distance between the axis of the worm and the axis of the worm face gear.
If the tooth count and mating worm are fixed then the shaft offset and the worm face gear diameter
together determine the angle of the teeth.  If you choose only one of these values and let the library
select the other you will get an optimized tooth form.  Typically
The face gear diameter will be larger when the shaft offset is smaller, as this requires teeth that are closer to the tangent direction on the gear face.

**Figure 2.9.2:** These worm drives differ only in their shaft offset parameter:

<img align="left" alt="Worm Face Drive Figure 2.9.2" src="images/gears/figure_2_9_2.png" width="480" height="360">

<br clear="all" />


You can slide the worm along its axis without changing its engagement until you run out of worm length.
Its height above the worm face gear is provided by [`worm_face_dist()`](#function-worm_face_dist).  The library supports asymmetric pressure
angles. Helicon gears commonly use a small angle like 10° on the drive side and a large
angle like 35° on the coast side.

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

**Figure 3.1:** Backlash narrows the teeth by the specified length along the pitch circle.  Below the ideal gear appears in the lighter color and the darker color shows the same gear with a very large backlash, which appears with half of the backlash on either side of the tooth.

<img align="left" alt="Backlash (Fitting Real Gears Together) Figure 3.1" src="images/gears/figure_3_1.png" width="640" height="480">

<br clear="all" />

**Figure 3.2:** Here two gears appear together with a more reasonable backlash applied to both gears. Again the lighter color shows the ideal gears and the darker shade shows the gear with backlash.  In this example, backlash is present on both of the meshing gears, so the total backlash of the system is the combined backlash from both gears.

<img align="left" alt="Backlash (Fitting Real Gears Together) Figure 3.2" src="images/gears/figure_3_2.png" width="480" height="360">

<br clear="all" />

**Figure 3.3:** Here the same gears as in the previous figure appear with backlash applied using the `backlash` parameter to [`gear_dist()`](#function-gear\_dist) to shift them apart.  The original ideal gears are in the lighter shade and the darker colored gears have been separated to create the backlash.

<img align="left" alt="Backlash (Fitting Real Gears Together) Figure 3.3" src="images/gears/figure_3_3.png" width="480" height="360">

<br clear="all" />

## Section: Gears


### Function/Module: spur\_gear()

**Synopsis:** Creates a spur gear, helical gear, or internal ring gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Function

- vnf = spur_gear(mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [helical=], [herringbone=], [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [shaft_diam=], [hide=], [gear_spin=], [clearance=], [slices=], [internal=], [$gear_steps=], [atype=], [anchor=], [spin=], [orient=], [interior=]);

**Usage:** As a Module

- spur_gear(mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [helical=], [herringbone=], [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [shaft_diam=], [hide=], [gear_spin=], [clearance=], [slices=], [internal=], [$gear_steps=], [atype=], [anchor=], [spin=], [orient=], [interior=]) [ATTACHMENTS];

**Description:** 

Creates a involute spur gear, helical gear, herringbone gear, or a mask for an internal ring gear.
For more information about gears, see [A Quick Introduction to Gears](gears.scad#section-quick-introduction-to-gears).
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent gear.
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
The pressure angle inherits from the parent when available; otherwise it defaults to 20°. Another common value is 14.5°.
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

You can position gears directly using [`gear_dist()`](#function-gear_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.
When using [`attach_gear()`](#module-attach_gear) for parallel axis gears only TOP, BOTTOM and CENTER anchors are permitted and they
align the corresponding gear faces or midpoints.  Skew pairs and helical herringbone gears only accept the CENTER anchor.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the entire perimeter. Inherits mate_teeth from a crown parent.
`thickness`          | Axial thickness. Default: inherited from the parent gear if available, 10 otherwise.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`helical`            | Teeth spiral around the gear at this angle, positive for left handed, negative for right handed. Inherits to mate with parent when omitted.  Default: 0
`herringbone`        | If true, and helical is set, creates a herringbone gear.  Default: inherited from the parent gear if available, false otherwise.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`profile_shift`      | Profile shift factor x. Inherits mate_profile_shift from a crown parent. Default: "auto"
`shorten`            | Shorten gear tips by the module times this value.  Needed for large profile shifted gears.  Default: 0
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: $backlash
`shaft_diam`         | Diameter of the central hole. Default: 0 (no hole).
`hide`               | Number of teeth to omit for a partial gear. Default: 0.
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys. Inherits mate_clearance from a crown parent. Default: mod/4 otherwise.
`slices`             | Number of axial extrusion intervals. Calculated from twist and curve resolution when omitted or undef.
`internal`           | If true, create an internal-tooth mask. Default: false.
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`atype`              | Set to "root", "tip" or "pitch" to determine anchoring circle.  Default: "pitch"
`anchor`             | For a child of [`attach_gear()`](#module-attach_gear) specify TOP, BOT or CENTER to align gear to parent.  Otherwise translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`interior`           | Deprecated alias for internal.

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- If internal is true then the default tag is "remove"
- Sets internal variables for gear inheritance.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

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
    motion = (1-cos(360*$t))/2;  // Move one tooth pitch out and back.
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
    a1 =  motion * 360 / n1;
    a2 = -motion * 360 / n2 + 180/n2;
    a3 = -motion * 360 / n3 - 3*90/n3;
    a4 = -motion * 360 / n4 - 3.5*180/n4;
    color("#f77")              zrot(a1) spur_gear(circ_pitch=circ_pitch,teeth=n1,thickness=thickness,shaft_diam=hole);
    color("#7f7") back(d12)  zrot(a2) spur_gear(circ_pitch=circ_pitch,teeth=n2,thickness=thickness,shaft_diam=hole);
    color("#77f") right(d13) zrot(a3) spur_gear(circ_pitch=circ_pitch,teeth=n3,thickness=thickness,shaft_diam=hole);
    color("#fc7") left(d14)  zrot(a4) spur_gear(circ_pitch=circ_pitch,teeth=n4,thickness=thickness,shaft_diam=hole,hide=n4-3);
    color("#ccc") fwd(d1r) right(circ_pitch*motion)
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

**Example 8:** Planetary Gear Assembly. Animated planetary gearing examples appear under [`planetary_gears()`](#function-planetary\_gears).

<img align="left" alt="spur\_gear() Example 8" src="images/gears/spur_gear_8.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    carrier_angle=20;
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
        zrot(carrier_angle+a*90) back(gd) {
            color("green")
            spur_gear(
                circ_pitch=circ_pitch,
                teeth=pteeth,
                thickness=thick,
                shaft_diam=5,
                pressure_angle=pa,
                spin=-carrier_angle*rteeth/pteeth);
        }
    }
    color("orange")
    zrot(carrier_angle*rteeth/cteeth+carrier_angle+180/cteeth)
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

**See Also:** [rack()](#functionmodule-rack), [spur\_gear()](#functionmodule-spur_gear), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Function

- value = spur_gear2d(mod=|circ_pitch=|diam_pitch=, teeth, [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [helical=], [hide=], [gear_spin=], [clearance=], [internal=], [$gear_steps=], [shaft_diam=], [atype=], [anchor=], [spin=], [interior=]);

**Usage:** As a Module

- spur_gear2d(mod=|circ_pitch=|diam_pitch=, teeth, [pressure_angle=], [profile_shift=], [shorten=], [backlash=], [helical=], [hide=], [gear_spin=], [clearance=], [internal=], [$gear_steps=], [shaft_diam=], [atype=], [anchor=], [spin=], [interior=]) [ATTACHMENTS];

**Description:** 

Creates a 2D involute spur gear, or a mask for an internal ring gear.
For more information about gears, see [A Quick Introduction to Gears](gears.scad#section-quick-introduction-to-gears).
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent gear.

The module creates the gear in centered on the origin, with one tooth centered on the positive Y axis.
In order for two gears to mesh they must have the same tooth size and `pressure_angle`
The pressure angle inherits from the parent when available; otherwise it defaults to 20°. Another common value is 14.5°.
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

You can position gears directly using [`gear_dist()`](#function-gear_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the spur gear.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`profile_shift`      | Profile shift factor x.  Profile shift is not inherited. Default: "auto"
`shorten`            | Shorten gear tips by the module times this value.  Needed for large profile shifted gears.  Default: 0
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: $backlash
`helical`            | Cross-section of teeth spiraling at this angle, positive for left handed, negative for right handed. Inherits to mate with parent when omitted.  Default: 0
`hide`               | Number of teeth to omit for a partial gear. Default: 0.
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`clearance`          | Gap between top of a tooth on one gear and bottom of valley on a meshing gear.  Default: mod/4
`internal`           | If true, create an internal-tooth mask. Default: false.
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`shaft_diam`         | Diameter of the central hole. Default: 0 (no hole).
`atype`              | Set to "root", "tip" or "pitch" to determine anchoring circle.  Default: "pitch"
`anchor`             | For a child of [`attach_gear()`](#module-attach_gear) must be CENTER.  Otherwise translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`interior`           | Deprecated alias for internal.

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- If internal is true then the default tag is "remove"
- Sets internal variables for gear inheritance.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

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

**Example 7:** Planetary Gear Assembly.  Animated planetary assembles appear under [`planetary_gears()`](#function-planetary\_gears).

<img align="left" alt="spur\_gear2d() Example 7" src="images/gears/spur_gear2d_7.png" width="480" height="360">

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

**See Also:** [rack()](#functionmodule-rack), [ring\_gear2d()](#module-ring_gear2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Module

- ring_gear(mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [backing], [$gear_steps=], [od=], [or=], [width=], [pressure_angle=], [helical=], [herringbone=], [profile_shift=], [clearance=], [backlash=], [anchor=], [spin=], [orient=], [atype=], [gear_spin=], [slices=]) [ATTACHMENTS];

**Description:** 

Creates a 3D involute ring gear.
Meshing gears must have the same tooth size, pressure angle and helical angle as usual.
Additionally, you must have more teeth on an internal gear than its mating external gear, and
the profile shift on the ring gear must be at least as big as the profile shift on the mating gear.
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent gear.
The ring gear's `profile_shift` defaults to zero, even when the mating spur gear may automatically profile shift.
You may need to use [`auto_profile_shift()`](#function-auto_profile_shift) to find the profile shift of a mating spur gear if it has a small number of teeth
and you use the default "auto" profile shift.  The gear spacing is given by [`gear_dist()`](#function-gear_dist).

You can position gears directly using [`gear_dist()`](#function-gear_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.
When using [`attach_gear()`](#module-attach_gear) only TOP, BOTTOM and CENTER anchors are permitted and they
control the alignment of the gear to its parent, aligning to the same anchor on the parent.
So for example, a TOP anchor will line up the two top faces of the parent and child.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the ring gear.
`thickness`          | Axial thickness. Default: inherited from the parent gear if available, 10 otherwise.
`backing`            | The width of the ring gear backing.  Default: height of teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`od`                 | outer diameter of the ring
`or`                 | outer radius of the ring
`width`              | width of the ring, measuring from tips of teeth to outside of ring.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`helical`            | Teeth spiral around the gear at this angle, positive for left handed, negative for right handed. Inherits to mate with parent when omitted.  Default: 0
`herringbone`        | Make a herringbone gear when true and helical is nonzero. Default: inherited from the parent gear if available, false otherwise.
`profile_shift`      | Profile shift factor for tooth profile.  Must be at least as big as profile shift of the mating gear.  Profile shift is not inherited. Default: 0
`clearance`          | Tooth-root clearance. Default: module/4.
`backlash`           | Tooth-thinning backlash at the pitch circle. Default: $backlash.
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`anchor`             | For a child of [`attach_gear()`](#module-attach_gear) specify TOP, BOT or CENTER to align gear to parent.  Otherwise translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`atype`              | Anchoring radius: "pitch" or "outside". Default: "pitch"
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`slices`             | Axial slices used by the extrusion; calculated from twist when omitted or undef.

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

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

**See Also:** [rack()](#functionmodule-rack), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Module

- ring_gear2d(mod=|circ_pitch=|diam_pitch=, teeth, [backing], [$gear_steps=], [od=], [or=], [width=], [helical=], [pressure_angle=], [profile_shift=], [clearance=], [backlash=], [anchor=], [spin=], [atype=], [gear_spin=], [shorten=]) [ATTACHMENTS];

**Description:** 

Creates a 2D involute ring gear.
Meshing gears must have the same tooth size, pressure angle and helical angle as usual.
Additionally, you must have more teeth on an internal gear than its mating external gear, and
the profile shift on the ring gear must be at least as big as the profile shift on the mating gear.
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent gear.

The ring gear's `profile_shift` defaults to zero, even when the mating spur gear may automatically profile shift.
You may need to use [`auto_profile_shift()`](#function-auto_profile_shift) to find the profile shift of a mating spur gear if it has a small number of teeth
and you use the default "auto" profile shift.  The gear spacing is given by [`gear_dist()`](#function-gear_dist).

You can position gears directly using [`gear_dist()`](#function-gear_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth around the ring gear.
`backing`            | The width of the ring gear backing.  Default: height of teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`od`                 | outer diameter of the ring
`or`                 | outer radius of the ring
`width`              | width of the ring, measuring from tips of teeth to outside of ring.
`helical`            | Cross-section of teeth spiraling at this angle, positive for left handed, negative for right handed. Inherits to mate with parent when omitted.  Default: 0
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`profile_shift`      | Profile shift factor for tooth profile.  Must be at least as big as profile shift of the mating gear.  Profile shift is not inherited. Default: 0
`clearance`          | Tooth-root clearance. Default: module/4.
`backlash`           | Tooth-thinning backlash at the pitch circle. Default: $backlash.
`$gear_steps`        | Number of points to sample gear profile.  Default: 16
`anchor`             | For a child of [`attach_gear()`](#module-attach_gear) must be CENTER.  Otherwise translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`atype`              | Anchoring radius: "pitch" or "outside". Default: "pitch"
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`shorten`            | Shorten tips by this factor times the module. Default: 0

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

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

**See Also:** [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Module

- rack(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [backing], [bottom=], [width=], [helical=], [herringbone=], [profile_shift=], [pressure_angle=], [backlash=], [clearance=], [anchor=], [spin=], [orient=], [gear_travel=]) [ATTACHMENTS];

**Usage:** As a Function

- vnf = rack(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [thickness], [backing], [bottom=], [width=], [helical=], [herringbone=], [profile_shift=], [pressure_angle=], [backlash=], [clearance=], [anchor=], [spin=], [orient=], [gear_travel=]);

**Description:** 

This is used to create a 3D rack, which is a linear bar with teeth that a gear can roll along.
A rack meshes with an external spur or helical pinion using the same normal tooth size and pressure angle.
The helical angle of the mating gear must be the negative of the rack's helical angle for the usual planar engagement.
Other angles angles require engagement at a skew angle determined by the sum of the  helical angles of the two gears.
When called as a function, returns a 3D [VNF](vnf.scad) for the rack.
When called as a module, creates a 3D rack shape.

Specify tooth size using `pitch`, `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent spur gear.
For a rack, `pitch=` specifies normal tooth pitch, perpendicular to the tooth lines, and `circ_pitch=` is permitted
as a synonym for consistency and compatibility with other gears.
By default the rack has a backing whose height is equal to the height of the teeth.  You can specify a different backing size
or you can specify the total width of the rack (from the bottom of the rack to tooth tips) or the
bottom point of the rack, which is the distance from the pitch line to the bottom of the rack.

The rack appears oriented with
its teeth pointed UP, so to mesh with gears in the XY plane, use `orient=BACK` or `orient=FWD` and apply any desired rotation.
The pitch line of the rack is aligned with the x axis, the TOP anchors are at the tips of the teeth and the BOTTOM anchors at
the bottom of the backing.  Note that for helical racks the corner anchors still point at 45° angles.

You can position gears directly using [`gear_dist()`](#function-gear_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.
When using [`attach_gear()`](#module-attach_gear) with parallel engagement the FWD, BACK and CENTER anchors align the rack
with the TOP, BOTTOM and CENTER of the parent respectively.  For consistency with other
gears you can also use TOP and BOTTOM instead of FWD and BACK.  For skew engagement only CENTER is permitted.
In either the parallel or skew case you can add LEFT or RIGHT components to your anchor to select which end of the RACK
aligns with the parent gear.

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
`pitch`              / `circ_pitch`         | Tooth pitch perpendicular to the tooth lines.
`bottom`             | Distance from rack's pitch line (the x-axis) to the bottom of the rack.  (Alternative to backing or width)
`width`              | Distance from base of rack to tips of teeth (alternative to bottom and backing).
`helical`            | Angle of the rack teeth away from perpendicular to its length. Inherits to mate with parent when omitted.  Default: 0
`herringbone`        | Make a herringbone rack when true and helical is nonzero. Default: inherited from the parent gear if available, false otherwise.
`profile_shift`      | Profile shift factor x.  Profile shift is not inherited. Default: 0
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: $backlash
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`anchor`             | As a child of [`attach_gear()`](#module-attach_gear) specifies face and end alignment of the rack to the parent.  Otherwise translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`gear_travel`        | Translate the rack along its length without moving its anchors or children.  Use [`gear_travel()`](#module-gear_travel) to drive the rack and its children. Default: 0

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$gear_travel` is set to the displacement in model units of the rack resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_travel_offset` is set to the local `gear_travel` offset in model units.
- `$gear_travel_ratio` is set to signed linear gain: (output travel)/(input rotation) for rotational input, or (output travel)/(input travel) for travel input.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the engagement direction with the parent in the current child frame, which is always UP for 3D racks engaged with a parent.
- `$gear_contact_angle` is set to the corresponding engagement angle, which is always 90° for racks.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_rotation` is set to zero.
- `$gear_angle_offset` is set to zero.
- `$gear_ratio` is set to zero.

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

**See Also:** [rack()](#functionmodule-rack), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Function

- path = rack2d(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [backing], [bottom=], [width=], [helical=], [pressure_angle=], [profile_shift=], [backlash=], [clearance=], [gear_travel=], [rounding=], [anchor=], [spin=]);

**Usage:** As a Module

- rack2d(pitch=|mod=|circ_pitch=|diam_pitch=, teeth, [backing], [bottom=], [width=], [helical=], [pressure_angle=], [profile_shift=], [backlash=], [clearance=], [gear_travel=], [rounding=], [anchor=], [spin=]) [ATTACHMENTS];

**Description:** 

Create a 2D rack, a linear bar with teeth that a gear can roll along.
A rack can mesh with any spur gear or helical gear that has the same `circ_pitch` and `pressure_angle`.
When called as a function, returns a 2D path for the outline of the rack.
When called as a module, creates a 2D rack shape.

Specify tooth size using `pitch`, `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent spur gear.
For a rack, `pitch=` specifies normal tooth pitch, perpendicular to the tooth lines, and `circ_pitch=` is permitted
for consistency and compatibility with other gears.
By default the rack has a backing whose height is equal to the height of the teeth.  You can specify a different backing size
or you can specify the total width of the rack (from the bottom of the rack to tooth tips) or the
bottom point of the rack, which is the distance from the pitch line to the bottom of the rack.

The rack appears with its pitch line on top of the x axis.  The BACK anchor refers to the tips of the teeth and the FRONT
anchor refers to the front of the backing.  You can use named anchors to access the roots of the teeth.

You can position gears directly using [`gear_dist()`](#function-gear_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.
When using [`attach_gear()`](#module-attach_gear) the only anchors permitted are LEFT, CENTER and RIGHT, which
control which end of the rack aligns to the parent gear.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Total number of teeth along the rack
`backing`            | Distance from bottom of rack to the roots of the rack's teeth.  (Alternative to bottom or width.)  Default: height of rack teeth

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`pitch`              / `circ_pitch`         | Tooth pitch perpendicular to the tooth lines.
`bottom`             | Distance from rack's pitch line (the x-axis) to the bottom of the rack.  (Alternative to backing or width)
`width`              | Distance from base of rack to tips of teeth (alternative to bottom and backing).
`helical`            | Angle of the rack teeth away from perpendicular to its length. Inherits to mate with parent when omitted.  Default: 0
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`profile_shift`      | Profile shift factor for tooth shape.  Profile shift is not inherited. Default: 0
`backlash`           | Tooth-thinning backlash along the rack pitch line. Default: $backlash.
`clearance`          | Tooth-root clearance. Default: module/4.
`gear_travel`        | Translate the rack along its length without moving its anchors or children.  Use [`gear_travel()`](#module-gear_travel) to drive the rack and its children. Default: 0
`rounding`           | If true, rack tips and valleys are slightly rounded.  Default: true
`anchor`             | As a child of [`attach_gear()`](#module-attach_gear) use LEFT, RIGHT or CENTER to specify end alignment.  Otherwise translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$gear_travel` is set to the displacement in model units of the rack resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_travel_offset` is set to the local `gear_travel` offset in model units.
- `$gear_travel_ratio` is set to signed linear gain: (output travel)/(input rotation) for rotational input, or (output travel)/(input travel) for travel input.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the engagement direction with the parent in the current child frame, which is always BACK for 2D racks engaged to a parent.
- `$gear_contact_angle` is set to the corresponding engagement angle, which is always 90° for racks.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_rotation` is set to zero.
- `$gear_angle_offset` is set to zero.
- `$gear_ratio` is set to zero.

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

**See Also:** [rack()](#functionmodule-rack), [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_pitch\_angle()](#function-bevel_pitch_angle), [bevel\_gear()](#functionmodule-bevel_gear), [attach\_gear()](#module-attach_gear)

**Usage:** As a Module

- crown_gear(mod=|circ_pitch=|diam_pitch=, teeth, [mate_teeth], [face_width], [backing=], [bottom=], [thickness=], [mate_profile_shift=], [mate_clearance=], [min_tip=], [mesh_tol=], [search_steps=], [pressure_angle=], [clearance=], [backlash=], [profile_shift=], [slices=], [anchor=], [spin=], [orient=], [gear_spin=]) [ATTACHMENTS];

**Usage:** As a Function

- vnf = crown_gear(mod=|circ_pitch=|diam_pitch=, teeth, [mate_teeth], [face_width], [backing=], [bottom=], [thickness=], [mate_profile_shift=], [mate_clearance=], [min_tip=], [mesh_tol=], [search_steps=], [pressure_angle=], [clearance=], [backlash=], [profile_shift=], [slices=], [anchor=], [spin=], [orient=], [gear_spin=]);

**Description:** 

Creates a crown gear, a face gear designed to mate with a (non-helical) spur gear with a specific number of teeth.
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent gear.
Supply `mate_teeth=`, or inherit it from a spur gear parent. The pinion's profile shift and root clearance
must match `mate_profile_shift` and `mate_clearance`. These values inherit from a spur gear parent if you don't specify them.

The `min_tip=` parameter sets the minimum tooth tip width to avoid sharp teeth, and
`mesh_tol=`, which defaults to `mod/100`, controls the mesh quality, with smaller values giving a finer mesh.
The `slices=` parameter sets a minimum number of radial slices, and `$gear_steps`
controls the generating tooth profile.  The `search_steps` parameter controls the number of search steps used for internal
estimation and should usually be left at its default unless you suspect convergence issues. Normally leave `slices` and `$gear_steps` at their defaults and adjust only `mesh_tol` to adjust
the mesh refinement.

The module `crown_gear()` gives a crown gear in the XY plane, centered on the origin, with one tooth
centered on the positive Y axis.  The crown gear will have the pitch circle of the teeth at Z=0 by default.
The inner radius of the crown teeth can be calculated with the `pitch_radius()` function, and the outer
radius of the teeth is `face_width=` more than that.

You can position gears directly using [`gear_dist()`](#function-gear_dist) (treating the crown as a rack), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth.
`mate_teeth`         | Number of teeth on the matching spur gear.  Inherits from parent if available.
`face_width`         | Radial width of the toothed surface. Default: inherited from thickness of spur parent if available, 10 otherwise.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`backing`            | Distance from the bottom to the tooth roots; alternative to bottom or thickness. If none is given, the backing equals the full tooth height.
`bottom`             | Distance from crown's pitch plane (Z=0) to the bottom of the crown gear.  (Alternative to backing or thickness)
`thickness`          | Distance from base of crown gear to tips of teeth (alternative to bottom and backing).
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: $backlash
`profile_shift`      | Profile shift factor x. Profile shift is not inherited. Default: 0
`slices`             | Minimum number of radial sections.  Default: 10.
`mate_profile_shift` | Matching pinion profile shift, or "auto". Default: inherited from a spur parent, otherwise automatic as in spur_gear().
`mate_clearance`     | Matching pinion root clearance. Default: inherited from a spur parent, otherwise module/4.
`min_tip`            | Minimum width of tooth tips.  Default: 0.4*module.
`mesh_tol`           | Mesh tolerance in model units.  Default: module/100
`$gear_steps`        | Resolution of the generating spur gear.  Default: 16
`search_steps`       | Number of search intervals used internally, at least 8. Adjust only when investigating numerical issues.  Default: 16.
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to a gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

**Example 1:** 

<img align="left" alt="crown\_gear() Example 1" src="images/gears/crown_gear.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    crown_gear(mod=1, teeth=40, mate_teeth=17, backing=3, face_width=5, pressure_angle=20);

**Example 2:** 

<img align="left" alt="crown\_gear() Example 2" src="images/gears/crown_gear_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=1; cteeth=40; pteeth=17; backing=3; PA=20; face=5;
    cpr = pitch_radius(mod=mod, teeth=cteeth);
    ppr = pitch_radius(mod=mod, teeth=pteeth);
    crown_gear(mod=mod, teeth=cteeth, mate_teeth=pteeth, mate_profile_shift=0, backing=backing,
              face_width=face, pressure_angle=PA);
    back(cpr+face/2)
      up(ppr)
        spur_gear(mod=mod, teeth=pteeth,
            pressure_angle=PA, thickness=face,
            orient=BACK, gear_spin=180/pteeth,
            profile_shift=0);

---

### Function/Module: bevel\_gear()

**Synopsis:** Creates a straight, zerol, or spiral bevel gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [rack()](#functionmodule-rack), [rack2d()](#functionmodule-rack2d), [spur\_gear()](#functionmodule-spur_gear), [spur\_gear2d()](#functionmodule-spur_gear2d), [bevel\_pitch\_angle()](#function-bevel_pitch_angle), [attach\_gear()](#module-attach_gear)

**Usage:** As a Module

- bevel_gear([mod=|circ_pitch=|diam_pitch=], teeth, mate_teeth, [shaft_angle|drive_angle=], [backing=], [bottom=], [thickness=], [cone_backing=], [face_width=], [shaft_diam=], [pressure_angle=], [clearance=], [profile_shift=], [backlash=], [spiral=], [cutter_radius=], [slices=], [gear_spin=], [anchor=], [spin=], [orient=], [left_handed=|right_handed=]) [ATTACHMENTS];

**Usage:** As a Function

- vnf = bevel_gear([mod=|circ_pitch=|diam_pitch=], teeth, mate_teeth, [shaft_angle|drive_angle=], [backing=], [bottom=], [thickness=], [cone_backing=], [face_width=], [pressure_angle=], [clearance=], [profile_shift=], [backlash=], [spiral=], [cutter_radius=], [slices=], [gear_spin=], [anchor=], [spin=], [orient=], [left_handed=|right_handed=]);

**Description:** 

Creates a spiral, zerol, or straight bevel gear.  In straight bevel gear sets, when each tooth
engages it impacts the corresponding tooth.  The abrupt tooth engagement causes impact stress
which makes them more prone to breakage.  Spiral bevel gears have teeth formed along spirals so
they engage more gradually, resulting in a less abrupt transfer of force, so they are quieter
in operation and less likely to break.

Bevel gears are designed as mated pairs to work together at a chosen shaft angle.  You therefore
must specify both the number of teeth on the gear and the number of teeth on its mating gear.
Additional requirements for bevel gears to mesh are that they share the same
tooth size and the same pressure angle and they must be of opposite handedness.
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it from a parent bevel gear.
The pressure angle controls how much the teeth bulge at their
sides and is almost always 20° for standard bevel gears.  The ratio of `teeth` for two meshing gears
gives how many times one will make a full
revolution when the other makes one full revolution.  If the two numbers are coprime (i.e.
are not both divisible by the same number greater than 1), then every tooth on one gear will meet
every tooth on the other, for more even wear.  So relatively prime numbers of teeth are good.

The gear appears centered on the origin, with one tooth
centered on the Y+ axis.  The base of the pitch cone (the "pitchbase") will lie in the XY plane.
To manually mate two gears you must position them so that their pitch bases are tangent, they are rotated
to the specified shaft angle, and the apexes of the pitch cones coincide.  The "apex" anchor
can make it easier to align two gears.

By default backing will be added to ensure
that the center of the gear (where there are no teeth) is at least half the face width in thickness.
You can change this using the `backing`, `thickness` or `bottom` parameters.  The backing appears with
a conical shape, extended the sloped edges of the teeth.  You can set `cone_backing=false` if your application
requires cylindrical backing.

By default profile shifting applies automatically to reduce the undercut of small gears.
The smaller gear receives a positive shift and its mate the opposite shift, which leave the
mounting geometry unchanged.  If both gears are small then the profile shift is limited
to avoid introducing undercut in the mating gear.
Set `profile_shift=0` to disable automatic shifting, or specify your own shift value
for manual adjustment.  In this case, be sure to give the mating gear the matching negative
shift.

You can position bevel gears directly by aligning their pitch-cone apexes, but it may be easier
to use [`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.
A bevel gear child inherits a mating design: teeth and mate_teeth are interchanged, handedness
is reversed, the profile shift is negated, and shaft angle, face width, spiral, and cutter settings are shared.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on this gear. When omitted, inherits mate_teeth from a bevel parent.
`mate_teeth`         | Design tooth count of the matching gear. When omitted, inherits teeth from a bevel parent.
`shaft_angle`        / `drive_angle`        | Angle between the shafts of the two gears. Default: inherited from a bevel parent if available, 90 otherwise.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`backing`            | Distance from bottom of bevel gear to bottom corner of teeth (alternative to bottom or thickness). When none is specified, add enough backing to make the center at least half the face width thick, or use zero if already thick enough.
`bottom`             | Distance from bevel gear's pitch base to the bottom of the bevel gear.  (Alternative to backing or thickness)
`thickness`          | Thickness of bevel gear at the center, where there are no teeth.  (Alternative to backing or bottom).
`cone_backing`       | If true backing extends conical shape of the gear; otherwise backing is an attached cylinder.  Default: true
`face_width`         | Width of teeth along the cone. Inherits face_width from a bevel parent, otherwise parent thickness when available. Default: the smaller of one third the cone distance and 10*module.
`shaft_diam`         | Diameter of the hole in the center, or zero for no hole.  (Module only.)  Default: 0
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`clearance`          | Clearance gap at the bottom of the inter-tooth valleys.  Default: module/4
`profile_shift`      | Signed profile shift coefficient for this gear, or "auto". An omitted value inherits the negative of a bevel parent's shift. Default: "auto".
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: $backlash
`spiral`             | The base angle for spiral teeth. If zero the teeth will be zerol or straight. Default: inherited from a bevel parent if available, 35 otherwise.
`cutter_radius`      | Radius of the spiral arc. Zero selects the straight-tooth approximation. Default: inherited from a bevel parent if available, 2*face_width/cos(spiral) otherwise.
`right_handed`       | Select right-hand teeth when true, or left handed when false.  Default: reverse the parent's handedness, or left-handed if no parent bevel gear exists.
`left_handed`        | Select left-hand teeth when true and right-hand teeth when false. Default: reverse the parent's handedness, or left-handed if no parent bevel gear exists.
`slices`             | Number of vertical layers to divide gear into.  Useful for refining gears with `spiral`.  Default: 5
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`anchor`             | For a child of [`attach_gear()`](#module-attach_gear) must be set to the default value.  Otherwise, translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: "pitchbase"
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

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

<img align="left" alt="bevel\_gear() Example 3" src="images/gears/bevel_gear_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=56;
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

**Example 7:** At this extreme 135° angle the yellow gear has internal teeth.  This is a rare configuration.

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

**Synopsis:** Creates a cylindrical worm that will mate with a worm gear or worm face gear. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_gear()](#functionmodule-worm_gear), [worm\_dist()](#function-worm_dist), [worm\_root\_radius()](#function-worm_root_radius), [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [attach\_gear()](#module-attach_gear)

**Usage:** 

- worm([mod=|circ_pitch=|diam_pitch=], [d|worm_diam=], [l|length=|h=|height=|worm_length=], [starts=|worm_starts=], [left_handed=], [pressure_angle=], [backlash=], [clearance=], [lead_in=], [anchor=], [spin=], [orient=], [gear_spin=]) [ATTACHMENTS];

**Description:** 

Creates a cylindrical worm, a screw-shaped gear that meshes with [`worm_gear()`](#functionmodule-worm_gear)
on perpendicular, offset shafts.  See [A Quick Introduction to Gears: Worm Drive](gears.scad#subsection-worm-drive).
You must specify tooth size using `mod=`, `circ_pitch=`, or `diam_pitch=` or inherit it from
a parent gear. The worm and its mated worm gear must use the same tooth size, number of starts, worm diameter,
pressure angle and handedness.  You can specify the working diameter with `d=` or `worm_diam=` or you can
specify `worm_root_diam=` which gives the minimum central diameter, ensuring adequate space for a shaft.

The `pressure_angle` can be a scalar valued angle to produce standard
symmetric teeth, but you can also give a pair, `[pa_bot,pa_top]` to produce a worm with asymmetric teeth.
In this case `pa_bot` gives the pressure angle of the tooth bottom (flank facing Z-) and `pa_top` gives the pressure
angle of the top of the tooth (flank facing Z+).  A pair like `[45,5]` gives an asymmetric form
can reduce overhangs for 3D printing, but due to the high pressure angle on the bottom
it is best suited to driving only in one direction.
Give the mating worm gear the SAME ordered pair.  The asymmetric worm assembles
with the same spacing as a standard worm.  Giving a pair like `[20,20]` is equivalent
to giving a scalar value.

The gear appears centered, oriented in the Z direction.  The FRONT point of the gear
(on the Y- axis) is a tooth valley so it can mesh with a tooth on the worm gear.
Use [`worm_dist()`](#function-worm_dist) to determine the proper center-to-center space between the worm and its worm gear.
For such applications as attaching a shaft or creating a hole it is useful to know the root radius
of the gear.  You can calculate this using [`worm_root_radius()`](#function-worm_root_radius).

To create space for gears to mesh in practice you will need to set a positive value for backlash, or
use the `backlash` argument to [`worm_dist()`](#function-worm_dist) (but not both).  Low `$fn` values can create
more interference with small or zero backlash.
The `clearance=` parameter requests extra root depth below the mating worm gear's tooth tips.
At high pressure angles, adjacent thread flanks can meet before the requested depth,
leaving a shallower valley. Increasing clearance cannot deepen that valley once the flanks
meet; reduce the pressure angle or revise the tooth proportions instead.

The `$fn`/`$fa`/`$fs` parameters control the faceting of the gear with a minimum of 36 segments, rounded to
a multiple of `starts`.

The worm has tapered thread ends by default, with `lead_in` equal to one nominal tooth depth: `2*module+clearance`.
You can set `lead_in` to zero to disable the taper, or choose a different length of lead in.

You can position gears directly using [`worm_dist()`](#function-worm_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  / `worm_diam`          | Pitch diameter of the worm. Inherits when available. Default: 15
`l`                  / `length`             / `h`                  / `height`             / `worm_length`        | Length of the worm. Inherits when available. Default: 100

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted. Default: 20.
`starts`             / `worm_starts`        | Number of starts. Inherits when available. Default: 1
`left_handed`        | Select left-handed teeth when true. Inherits from the parent when available. Default: false (right-handed).
`backlash`           | Gap between two meshing teeth.  Default: $backlash
`clearance`          | Nominal extra thread-root depth; can be reduced by converging flanks at high pressure angles. Inherits from a parent [`worm()`](#module-worm) or [`worm_gear()`](#functionmodule-worm_gear) when omitted. Default: module/4
`lead_in`            | Length of the thread taper at the ends, or zero for flat-cut ends.  Default: 2*module+clearance (tooth depth)
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$worm_length` is set to the resolved numerical worm length in model units.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

**Example 1:** 

<img align="left" alt="worm() Example 1" src="images/gears/worm.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2, d=30, l=50, $fn=72);

<br clear="all" /><br/>

**Example 2:** Multiple Starts.

<img align="left" alt="worm() Example 2" src="images/gears/worm_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2, d=30, l=50, starts=5, $fn=72);

<br clear="all" /><br/>

**Example 3:** Left Handed

<img align="left" alt="worm() Example 3" src="images/gears/worm_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2, d=30, l=50, left_handed=true, $fn=72);

<br clear="all" /><br/>

**Example 4:** High-pressure-angle worm

<img align="left" alt="worm() Example 4" src="images/gears/worm_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2, d=24, l=35, pressure_angle=35, $fn=96);

<br clear="all" /><br/>

**Example 5:** With `lead_in=0` the worm has sharp edges at the ends

<img align="left" alt="worm() Example 5" src="images/gears/worm_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm(mod=2, d=30, l=50, lead_in=0, starts=3, $fn=72);

<br clear="all" /><br/>

**Example 6:** Extending the shaft of the worm

<img align="left" alt="worm() Example 6" src="images/gears/worm_6.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64;
    worm(mod=2, d=30, l=50)
    attach(TOP,BOT)
        cyl(r=worm_root_radius(mod=2, d=30), h=25);

<br clear="all" /><br/>

**Example 7:** Worm mated to a worm gear; note the matching parameters

<img align="left" alt="worm() Example 7" src="images/gears/worm_7.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64;
    sep = worm_dist(mod=2, worm_diam=30, teeth=25, worm_starts=3);
    color("lightblue")
      worm_gear(mod=2, teeth=25, worm_diam=30, worm_starts=3);
    back(sep)
      worm(mod=2, l=50, worm_diam=30, worm_starts=3, orient=RIGHT);

---

### Function/Module: worm\_gear()

**Synopsis:** Generates an enveloping worm gear for a cylindrical worm <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_dist()](#function-worm_dist), [worm\_root\_radius()](#function-worm_root_radius), [worm\_outer\_radius()](#function-worm_outer_radius), [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [attach\_gear()](#module-attach_gear), [worm\_gear\_radius\_bound()](#function-worm_gear_radius_bound)

**Usage:** As a Function

- vnf = worm_gear([mod=|circ_pitch=|diam_pitch=], teeth, [thickness], worm_diam=, [worm_starts=], [crowning=], [left_handed=], [pressure_angle=], [backlash=], [clearance=], [profile_shift=], [slices=], [search_steps=], [gear_spin=], [min_tip=], [chamfer=], [anchor=], [spin=], [orient=]);

**Usage:** As a Module

- worm_gear([mod=|circ_pitch=|diam_pitch=], teeth, [thickness], worm_diam=, [worm_starts=], [crowning=], [left_handed=], [pressure_angle=], [backlash=], [clearance=], [profile_shift=], [slices=], [search_steps=], [shaft_diam=], [gear_spin=], [min_tip=], [chamfer=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates an enveloping worm gear (also called a worm wheel) that meshes with the cylindrical [`worm()`](#module-worm)
on perpendicular, offset shafts.  See [A Quick Introduction to Gears: Worm Drive](gears.scad#subsection-worm-drive).
The worm gear's teeth curve across its width to wrap partway around the worm.
You must specify tooth size using `mod=`, `circ_pitch=`, or `diam_pitch=` or inherit it from a parent gear.
The worm_gear and its mated worm must have matching tooth size, starts, worm diameter (or worm root diameter), pressure angle and handedness.

You control the thickness using the `thickness` parameter, which inherits from any parent that provides thickness, and otherwise defaults to `worm_diam/2`.
Very small worms require a smaller thickness and give an error with the default.
Far from the center plane of the gear the teeth naturally come to sharp points.
The `min_tip=` parameter limits these fragile, sharp tips by imposing a minimum width
across the tip of the gear, with a default of `0.4*mod`.  This process shortens the
tips of the teeth near the edge, which will decrease their engagement with the worm.

The worm gear appears with a tooth centered on Y+.
Use [`worm_dist()`](#function-worm_dist) to determine the proper center-to-center space between the worm_gear and its worm.
Profile shifting is supported and defaults to "auto" which applies profile shifts
to small tooth gears to prevent undercut teeth.  You can also use profile shifting
to adjust the space between the gears; if you specify `profile_shift=` be sure
to pass the same value to [`worm_dist()`](#function-worm_dist).

The `crowning=` adds relief to each flank, increasing quadratically from zero at the
middle to the specified pitch-circle relief at each face.  A small amount of
crowning is useful for preventing edge loading, toleration of misalignment, and reduction of
noise and vibration.

The `chamfer=` parameter trims the outer rims with a simple bevel, with
the specified amount of setback along the gear face and the outside.

To create space for gears to mesh in practice you will need to set a positive value for backlash, or
use the `backlash=` argument to [`worm_dist()`](#function-worm_dist) (but not both).
The `clearance` parameter requests extra worm gear-root depth below the worm's tooth tips, independently of
the root depth on the worm itself.
At high pressure angles the achievable root depth can be limited by converging tooth-space
flanks. Increasing clearance then need not deepen the roots. The remaining allowance can
vary across the worm gear, especially with backlash or crowning; it is not a uniform minimum gap.

The mesh sampling of the worm gear is governed by `slices` (axial samples) and `$gear_steps` (radial sampling).
During the calculation the generating motion is divided into `search_steps` intervals to check for limits.
Increasing it may find limits that were missed by a smaller value.  To improve visible faceting increase `slices` and
`$gear_steps` first and only if a contact defect persists, try doubling `search_steps`.

You can position gears directly using [`worm_dist()`](#function-worm_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

The function [`worm_gear_radius_bound()`](#function-worm_gear_radius_bound) returns an upper bound
on the outside radius for sizing surrounding space.  This upper bound ignores
the tooth clipping.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of worm gear teeth; integer greater than 7.
`thickness`          | Full axial thickness. Inherits thickness from any parent that provides it. Default: worm_diam/2.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_diam`          | Mating worm pitch diameter. Inherits when available.
`mod`                | Normal module.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted.  Default: 20.
`worm_starts`        | Number of worm starts. Inherits when available. Default: 1
`profile_shift`      | Worm-gear profile-shift coefficient. Profile shift is not inherited. Default: "auto"
`left_handed`        | Select left-handed teeth when true. Inherits from the parent when available. Default: false (right-handed).
`crowning`           | Extra relief per flank, measured as worm gear pitch-circle arc length; quadratic from zero at the middle to this value at each axial face. Default: 0.1
`backlash`           | Tooth thinning measured along the worm gear pitch circle; the generating distance is unchanged. Default: $backlash
`clearance`          | Nominal extra worm gear-root depth below the worm tips; can be limited at high pressure angles. Inherits from a parent [`worm()`](#module-worm) or [`worm_gear()`](#functionmodule-worm_gear) when omitted. Default: module/4
`slices`             | Number of slices used to construct the gear, rounded up to an even number. Default: 10
`shaft_diam`         | Axial shaft hole; module only. Default: 0
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`min_tip`            | Minimum width across a tooth tip before rounding in model length units; must be positive. Default: 0.4*module
`chamfer`            | Amount to trim outer rims of the teeth. Default: 0
`search_steps`       | Sampling intervals for locating generating-envelope limits, integer at least 8.  Increase only when checking numerical convergence. Default: 24
`anchor`             | Attachment anchor. Default: CENTER
`spin`               | Rotation after anchoring. Default: 0
`orient`             | Direction of the worm gear axis. Default: UP

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$worm_length` is set to the inherited working length of the mating worm, or undef when unspecified.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

**Example 1:** 

<img align="left" alt="worm\_gear() Example 1" src="images/gears/worm_gear.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_gear(mod=2, worm_diam=30, teeth=25);

<br clear="all" /><br/>

**Example 2:** Increasing worm gear detail with `slices` and `$gear_steps`, and adding `chamfer`.

<img align="left" alt="worm\_gear() Example 2" src="images/gears/worm_gear_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $gear_steps=32;
    worm_gear(mod=2, teeth=25, worm_diam=30, slices=30, chamfer=2);

**Example 3:** With `min_tip` set very small you can see sharp points at the edges of the teeth

<img align="left" alt="worm\_gear() Example 3" src="images/gears/worm_gear_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_gear(mod=3, teeth=20, worm_diam=38, thickness=30,
              $fn=64, min_tip=.01);

<br clear="all" /><br/>

**Example 4:** Worm gear for a multi-start worm with a shaft hole

<img align="left" alt="worm\_gear() Example 4" src="images/gears/worm_gear_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_gear(mod=2, worm_diam=30, teeth=25, worm_starts=5,
              $fn=64, shaft_diam=15);

<br clear="all" /><br/>

**Example 5:** Worm mated to a worm gear; note the matching parameters

<img align="left" alt="worm\_gear() Example 5" src="images/gears/worm_gear_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64;
    sep = worm_dist(mod=2, worm_diam=30, teeth=25, worm_starts=3);
    color("lightblue")
      worm_gear(mod=2, teeth=25, worm_diam=30, worm_starts=3);
    back(sep)
      worm(mod=2, l=50, worm_diam=30, worm_starts=3, orient=RIGHT);

---

### Function/Module: worm\_face\_gear()

**Synopsis:** Creates a face gear that meshes with a cylindrical worm with a shaft offset. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [attach\_gear()](#module-attach_gear), [worm\_face\_dist()](#function-worm_face_dist), [worm\_face\_gear\_radius\_bound()](#function-worm_face_gear_radius_bound), [worm\_face\_gear\_worm\_pos()](#function-worm_face_gear_worm_pos), [worm\_face\_gear\_worm\_spin()](#function-worm_face_gear_worm_spin)

**Usage:** As a Function

- vnf = worm_face_gear([mod=|circ_pitch=|diam_pitch=], teeth, [backing], [face_width], worm_diam=, [shaft_offset=], [gear_diam=], [worm_starts=], [pressure_angle=], [left_handed=], [clearance=], [backlash=], [min_tip=], [bottom=|thickness=], [slices=], [search_steps=], [gear_spin=], [anchor=], [spin=], [orient=]);

**Usage:** As a Module

- worm_face_gear([mod=|circ_pitch=|diam_pitch=], teeth, [backing], [face_width], worm_diam=, [shaft_offset=], [gear_diam=], [worm_starts=], [pressure_angle=], [left_handed=], [clearance=], [backlash=], [min_tip=], [bottom=|thickness=], [shaft_diam=], [slices=], [search_steps=], [gear_spin=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates a face gear for the existing cylindrical [`worm()`](#module-worm) on perpendicular, offset shafts.
See [Worm Face Drives](gears.scad#subsection-worm-face-drive) for an overview.
Tooth size, worm diameter, worm starts and handedness must match the worm.

The `face_width=` parameter gives the radial width of toothed portion of the worm face gear, and
`shaft_offset=` specifies the offset between the worm shaft and the worm face gear shaft.
You can combine this with `gear_diam` which specifies the diameter of the gear, but you
may want to allow automatic selection of one parameter because automatic selection
makes a choice based on tooth quality metrics including tooth height, tooth thickness and thread overlap.
If you give only `gear_diam=` then the shaft offset is calculated to optimize the tooth quality.
If you give only `shaft_offset=` then the smallest acceptable diameter is chosen.  If you give
neither parameter then the search returns a compact wheel that also meets the tooth quality criteria.
If you want to manually position a worm you may use [`worm_face_gear_info()`](#function-worm_face_gear_info), which returns
all calculated dimensions and placement information without computing the worm mesh.

The `pressure_angle` can be a scalar valued angle to mate with a standard worm with symmetric teeth,
but you can also give a pair, `[pa_bot,pa_top]` to mate with an asymmetric tooth worm.
In this case `pa_bot` gives the pressure angle of the tooth bottom (flank facing Z-) and `pa_top` gives the pressure
angle of the top of the tooth (flank facing Z+).
Pressure angles match or may need to be reversed depending on how the worm is positioned on the worm face gear.
If you use [`attach_gear()`](#module-attach_gear) then `worm_face_pos=LEFT` requires reversed pressure angles; if you allow the pressure
angle to inherit it will be correctly reversed as needed, but if you supply it explicitly you must manually
reverse it when required.

The gear is constructed with teeth pointing towards Z+ and the reference pitch plane at Z=0.
A tooth is centered on Y+ at the nominal radius.

The `min_tip=` parameter limits these fragile, sharp tooth tips by imposing a minimum width
across the tip of the gear, with a default of `0.4*mod`.  This process shortens the tips and
will decrease their engagement with the worm.
Backlash is tooth thinning measured as circumferential arc length at the center of the tooth band.
The worm's own backlash is independent.
Clearance requests extra root depth below the worm tips.

Automatic attachment using [`attach_gear()`](#module-attach_gear) supports both nesting orders.  See that module for details
on how to control the position of attached worm face gears.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of face-gear teeth; integer at least 3. Required or inherited from a face-gear parent.
`backing`            | Material below the actual root plane. Alternative to bottom or thickness. Default: nominal tooth depth.
`face_width`         | Radial tooth-band width. Inherits from a face gear. Default: three axial worm-thread pitches.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_root_diam`     | Positive nominal minimum worm-core diameter; alternative to worm_diam. Uses tooth size and clearance; does not cut a bore.
`mod`                | Normal module, shared with the worm. Inherits when omitted.
`circ_pitch`         | Normal circular pitch; alternative to mod or diam_pitch.
`diam_pitch`         | Normal diametral pitch; alternative to mod or circ_pitch.
`worm_diam`          | Mating worm pitch diameter. Inherits when available.
`worm_starts`        | Number of worm starts. Inherits when available. Default: 1.
`shaft_offset`       | Nonnegative shortest distance between shaft axes. Inherits from a face gear.  Default: calculated
`gear_diam`          | Actual wheel outside diameter. Inherits from a face gear; otherwise computed. Must exceed twice face_width.
`pressure_angle`     | Normal pressure angle. Inherits when omitted. Default: 20 degrees.
`left_handed`        | Worm handedness. Inherits when available. Default: false.
`clearance`          | Extra requested wheel-root depth below the worm tips. Inherits from a cylindrical worm-family parent. Default: module/4.
`backlash`           | Circumferential tooth thinning at the band center. Default: inherited from a face gear or $backlash.
`min_tip`            | Minimum circumferential tooth-tip chord at each radial section; must be positive. Default: inherited from a face gear or 0.4*module.
`bottom`             | Distance down from the pitch plane to the bottom; alternative to backing or thickness.
`thickness`          | Total axial height from the bottom to the highest generated tip; alternative to backing or bottom.
`shaft_diam`         | Axial bore diameter; smaller than the tooth band's inner diameter. Module only. Default: 0.
`$gear_steps`        | Samples along each tooth flank; integer at least 4. Default: 16.
`slices`             | Number of radial intervals; integer at least 2. Default: 12.
`search_steps`       | Intervals for locating generating-envelope extrema; integer at least 8. Default: 24.
`gear_spin`          | Local tooth phase in degrees. Use gear_spin() to drive an attached chain. Default: 0.
`anchor`             | Named "pitchplane" or "root", or a standard directional anchor. Automatically attached children accept pitchplane, CENTER, BOT and TOP. Default: "pitchplane".
`spin`               | Rotation after anchoring. Default: 0.
`orient`             | Gear-axis direction. Default: UP.

**Side Effects:** 

- Publishes shared gear parameters for construction inheritance and attach_gear() motion propagation.
- $parent_gear_shaft_offset and $parent_gear_face_width contain the resolved face-gear dimensions.
- See attach_gear() for the $gear_rotation, $gear_ratio, $gear_input and frame-history variables.

**Example 1:** A face gear and its inherited cylindrical worm.

<img align="left" alt="worm\_face\_gear() Example 1" src="images/gears/worm_face_gear.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_face_gear(mod=2, teeth=40, worm_diam=20, shaft_offset=35,
                   face_width=18, backing=3, backlash=.15)
        recolor("lightblue")
        attach_gear(90) worm(l=65);

**Example 2:** Asymmetric flanks, inherited by the matching cylindrical worm.

<img align="left" alt="worm\_face\_gear() Example 2" src="images/gears/worm_face_gear_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    worm_face_gear(mod=2, teeth=40, worm_diam=20, worm_starts=2,face_width=18,
                   pressure_angle=[45,5], backing=3, backlash=.2)
        recolor("lightblue")
        attach_gear(90) worm(l=65);

**Example 3:** A worm face drive animation

<img align="left" alt="worm\_face\_gear() Example 3" src="images/gears/worm_face_gear_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=80;
    gear_spin(360*$t)
        color_this("lightblue")
        worm(mod=2, d=20, starts=1, l=60)
            attach_gear(angle=90)
                worm_face_gear(teeth=40, shaft_offset=35, face_width=8,
                               backing=3, backlash=.15);

---

### Function/Module: globoid\_worm()

**Synopsis:** Creates an enveloping hourglass-shaped worm for a double-enveloping worm drive pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [globoid\_worm\_dist()](#function-globoid_worm_dist), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius), [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [attach\_gear()](#module-attach_gear), [globoid\_worm\_max\_length()](#function-globoid_worm_max_length), [globoid\_worm\_outer\_radius()](#function-globoid_worm_outer_radius)

**Usage:** Function

- vnf = globoid_worm([mod=|circ_pitch=|diam_pitch=], d|worm_diam=, l|length=|h=|height=|worm_length=, teeth=|mate_teeth=, [starts=|worm_starts=], [pressure_angle=], [clearance=], [mesh_tol=], [rounding=], [left_handed=], [gear_spin=], [anchor=], [spin=], [orient=], [lead_in=]);

**Usage:** Module

- globoid_worm([mod=|circ_pitch=|diam_pitch=], d|worm_diam=, l|length=|h=|height=|worm_length=, teeth=|mate_teeth=, [starts=|worm_starts=], [pressure_angle=], [clearance=], [mesh_tol=], [rounding=], [left_handed=], [lead_in=], [gear_spin=], [shaft_diam=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates an enveloping, hourglass-shaped worm that meshes with
a matching worm gear produced by [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) to form a double-enveloping, or globoid, gear pair
that mate using perpendicular, offset shafts.
The worm wraps around the worm gear, and the worm gear wraps around the worm. This can
spread the load over more tooth contact than a cylindrical worm drive, allowing
greater load capacity in a compact pair.
See [A Quick Introduction to Gears: Worm Drive](gears.scad#subsection-worm-drive).
You must specify tooth size using `mod=`, `circ_pitch=`, or `diam_pitch=` or inherit it from
a parent gear.  You can specify the working diameter with `d=` or `worm_diam=` or you can
specify `worm_root_diam=` which gives the minimum central diameter, ensuring adequate space for a shaft.
The worm and its mated globoid worm gear
must have matching tooth size, starts, pressure angle, and handedness.
The globoid worm gear uses the worm's working length in its design. Use the same
length on both parts. Giving `length="max"` selects the maximum supported working
length.  You can compute the maximum length with [`globoid_worm_max_length()`](#function-globoid_worm_max_length).  The length is
also available to children as `$worm_length`.

The gear appears centered, oriented in the Z direction.  The FRONT point of the gear
(on the Y- axis) is a tooth valley so it can mesh with a tooth on the worm gear.
Use [`globoid_worm_dist()`](#function-globoid_worm_dist) to determine the proper center-to-center space between the globoid worm and its worm gear.
For such applications as attaching a shaft or creating a hole it is useful to know the root radius
of the gear.  You can calculate this using [`globoid_worm_root_radius()`](#function-globoid_worm_root_radius).
of the gear. You can calculate this using [`globoid_worm_root_radius()`](#function-globoid_worm_root_radius). The
nominal outer radius is given by  [`globoid_worm_outer_radius()`](#function-globoid_worm_outer_radius).

The `pressure_angle` can be a scalar valued angle to produce standard
symmetric teeth, but you can also give a pair, `[pa_bot,pa_top]` to produce a worm with asymmetric teeth.
In this case `pa_bot` gives the pressure angle of the tooth bottom (flank facing Z-) and `pa_top` gives the pressure
angle of the top of the tooth (flank facing Z+).  A pair like `[45,5]` gives an asymmetric form
can reduce overhangs for 3D printing, but due to the high pressure angle on the bottom
it is best suited to driving only in one direction.
Give the mating worm gear the SAME ordered pair.  The asymmetric worm assembles
with the same spacing as a standard worm.  Giving a pair like `[20,20]` is equivalent
to giving a scalar value.

The mesh quality is controlled by `mesh_tol`, which defaults to module/100.  Adjust this
value to control how coarse or fine the mesh is, with smaller values giving a finer mesh.
The `$fn`, `$fs` and `$fa` parameters only control the segments on the shaft hole.

The `clearance=` parameter specifies
the nominal extra root-depth allowance, measured radially at the worm's
throat. Use the same clearance on both members for matched geometry.
High pressure angles or excessive clearance can leave too little tooth-tip or root space.
Follow numerical limits given in the error message.

Optional `rounding` eases the crest shoulders and root corners and specifies
the maximum amount of rounding.  Root rounding fills part of the clearance allowance and is disabled when `clearance=0`.

The threads end with a taper whose default is one nominal tooth depth: `2*module+clearance`.
The `lead_in` value sets the length of the taper, or you can set it to zero to get abrupt thread termination.

You can position gears directly using [`globoid_worm_dist()`](#function-globoid_worm_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  / `worm_diam`          | Worm pitch diameter at the throat. Inherits when available.
`l`                  / `length`             / `h`                  / `height`             / `worm_length`        | Worm length, or "max" for maximum supported length. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; mutually exclusive with the other size measures.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Positive nominal minimum worm-core diameter; alternative to worm_diam. Uses tooth size and clearance; does not cut a bore.
`teeth`              / `mate_teeth`         | Number of teeth on the mating worm gear, at least 12. Inherits when available.
`starts`             / `worm_starts`        | Number of worm starts. Inherits when available. Default: 1
`pressure_angle`     | Normal pressure angle, or [pa_bot, pa_top] pair. Default: inherited from the parent gear if available, 20 otherwise.
`clearance`          | Nominal extra root depth at the throat. Use the same value on the mate. Inherits from a parent [`globoid_worm()`](#functionmodule-globoid_worm) or [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) when omitted. Default: module/4
`rounding`           | Maximum corner ROUNDING. Eases crests and fills roots up to this value within the available clearance. Default: 0
`mesh_tol`           | Approximate surface-detail tolerance. Smaller values give finer meshes. Default: module/100
`left_handed`        | Select left-handed teeth when true. Inherits from the parent when available. Default: false (right-handed).
`shaft_diam`         | Through bore. Module only. Default: 0
`lead_in`            | Length of the thread taper at each end, or zero for an abrupt cutoff.  Default: one tooth depth (`2*module+clearance`)
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`anchor`             | Translate so anchor point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchor.  See [spin](attachments.scad#subsection-spin).  Default: `0`
`orient`             | Vector to rotate top toward, after spin.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$worm_length` is set to the length of the worm.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

**Example 1:** A single-start globoid worm.

<img align="left" alt="globoid\_worm() Example 1" src="images/gears/globoid_worm.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,teeth=55,d=24,worm_length=45);

<br clear="all" /><br/>

**Example 2:** Same worm with 4 starts has steeper threads.

<img align="left" alt="globoid\_worm() Example 2" src="images/gears/globoid_worm_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,teeth=55,d=24,worm_length=45,starts=4);

<br clear="all" /><br/>

**Example 3:** Left-handed worm.

<img align="left" alt="globoid\_worm() Example 3" src="images/gears/globoid_worm_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,teeth=55,d=24,worm_length=45,
                 left_handed=true);

<br clear="all" /><br/>

**Example 4:** Worm with no lead in.

<img align="left" alt="globoid\_worm() Example 4" src="images/gears/globoid_worm_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,teeth=55,d=24,worm_length=45,lead_in=0);

<br clear="all" /><br/>

**Example 5:** Worm with rounding

<img align="left" alt="globoid\_worm() Example 5" src="images/gears/globoid_worm_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,teeth=55,d=24,worm_length=45,rounding=0.2);

<br clear="all" /><br/>

**Example 6:** Worm with shaft extension

<img align="left" alt="globoid\_worm() Example 6" src="images/gears/globoid_worm_6.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rad = globoid_worm_root_radius(mod=2, d=30,
                                   teeth=44, length=50);
    globoid_worm(mod=2, d=30, l=50, teeth=44)
       attach(TOP,BOT)
         cyl(r=rad, h=25);

<br clear="all" /><br/>

**Example 7:** Mating to a globoid worm gear

<img align="left" alt="globoid\_worm() Example 7" src="images/gears/globoid_worm_7.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod = 2;
    diam = 24;
    teeth = 45;
    length = 40;
    sep = globoid_worm_dist(mod=mod, worm_diam=diam, teeth=teeth);
    color("lightblue")
      globoid_worm_gear(mod=2,teeth=teeth,worm_diam=diam,worm_length=length);
    back(sep)
      globoid_worm(mod=2,teeth=teeth,worm_diam=diam,worm_length=length,orient=RIGHT);

**Example 8:** A globoid worm machined from a cylindrical blank will have the threads fade away into the blank.  To get this effect you can intersect the worm with a suitably sized cylinder.  Depending on the worm this process may clip the teeth in the middle of the worm.  We construct the worm oversized to get threads that run off the ends and clip it back to the finished length.  The mating worm gear should use the `worm_length=finished_length`, not the longer pre-trimmed length.

<img align="left" alt="globoid\_worm() Example 8" src="images/gears/globoid_worm_8.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; starts=5; finished_length=60; stock_length=70;
    limit_r=globoid_worm_root_radius(mod=m,teeth=N,d=d,starts=starts,l=finished_length);
    intersection() {
        globoid_worm(mod=m,d,stock_length,mate_teeth=N,starts=starts,
                     lead_in=0,mesh_tol=.06);
        cyl(r=limit_r,l=finished_length,$fn=144);
    }
    zflip_copy()
      up(finished_length/2) cyl(r=limit_r, l=15, $fn=144, anchor=BOT);

**Example 9:** Standard globoid worms may not be printable vertically without support.  Here we construct an asymmetric worm that prints without support, but it is only suited for loading in one direcction.

<img align="left" alt="globoid\_worm() Example 9" src="images/gears/globoid_worm_9.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm(mod=2,24,45,mate_teeth=55,
                 pressure_angle=[45,5]);

<br clear="all" /><br/>

**Example 10:** A maximum-length worm with end shafts chosen to give a desired total length.

<img align="left" alt="globoid\_worm() Example 10" src="images/gears/globoid_worm_10.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    req_len = 145;
    globoid_worm(mod=2,d=24,length="max",mate_teeth=55,starts=5,mesh_tol=.08) {
      for (end=[BOT,TOP])
        attach(end,BOT)
          cyl(r=globoid_worm_root_radius(),
              l=(req_len-$worm_length)/2, $fn=48);
            attach_gear(0)
              globoid_worm_gear(thickness=8,backlash=.15,mesh_tol=.08);
    }

---

### Function/Module: globoid\_worm\_gear()

**Synopsis:** Creates an enveloping worm gear for a double-enveloping worm drive pair. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return a VNF.">[<abbr>VNF</abbr>]</sup>

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_dist()](#function-globoid_worm_dist), [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [worm\_dist()](#function-worm_dist), [attach\_gear()](#module-attach_gear), [globoid\_worm\_max\_length()](#function-globoid_worm_max_length), [globoid\_worm\_gear\_radius\_bound()](#function-globoid_worm_gear_radius_bound)

**Usage:** Function

- vnf = globoid_worm_gear([mod=|circ_pitch=|diam_pitch=], teeth, [thickness], worm_diam=, worm_length=, [worm_starts=], [pressure_angle=], [clearance=], [backlash=], [min_tip=], [mesh_tol=], [rounding=], [chamfer=], [crowning=], [search_steps=], [left_handed=], [gear_spin=], [anchor=], [spin=], [orient=]);

**Usage:** Module

- globoid_worm_gear([mod=|circ_pitch=|diam_pitch=], teeth, [thickness], worm_diam=, worm_length=, [worm_starts=], [pressure_angle=], [clearance=], [backlash=], [min_tip=], [mesh_tol=], [rounding=], [chamfer=], [crowning=], [search_steps=], [left_handed=], [gear_spin=], [shaft_diam=], [anchor=], [spin=], [orient=]) [ATTACHMENTS];

**Description:** 

Creates an enveloping worm gear (also called a worm wheel) that meshes with a globoid worm produced by [`globoid_worm()`](#functionmodule-globoid_worm) to form a
double-enveloping, or globoid, gear pair.
See [A Quick Introduction to Gears: Worm Drive](gears.scad#subsection-worm-drive).
The worm gear wraps partway around the hourglass-shaped worm while the worm wraps around the worm gear.
The worm_gear and its mated worm must have matching tooth size, starts, pressure angle, worm length and handedness.
Since the worm gear wraps around the worm it needs the worm's diameter given either using `worm_diam=` or `worm_root_diam=`.
A worm gear made for a shorter worm may interfere with the ends of a longer one.
Giving `worm_length="max"` selects the maximum supported working length for the
worm. Use the same length and clearance on both parts.  The length of the worm is
available as `$worm_length` inside the gear.

You control the thickness using the `thickness` parameter, which inherits from any parent that provides thickness, and otherwise defaults to `worm_diam/2`.
Very small worms require a smaller thickness and give an error with the default.
Far from the center plane of the gear the teeth naturally come to sharp points.
The `min_tip=` parameter limits these fragile, sharp tips by imposing a minimum width
across the tip of the gear, with a default of `0.4*mod`.  This process shortens the
tips of the teeth near the edge, which will decrease their engagement with the worm.

The `pressure_angle` can be a scalar valued angle to produce standard
symmetric teeth, but you can also give a pair, `[pa_bot,pa_top]` to produce a worm gear that mates to
a worm with asymmetric teeth created with the identical pressure angle pair.
The asymmetric worm gear assembles with the same spacing as a standard worm.  Giving a pair like `[20,20]` is equivalent
to giving a scalar value.

The worm gear appears with a tooth located at Y+, centered if the tooth is symmetric.
Use [`globoid_worm_dist()`](#function-globoid_worm_dist) to determine the proper center-to-center space between the worm_gear and its worm.
Profile shifting is **not** supported.

The worm gear is centered on the origin with its axis along Z and one tooth centered
on Y+. Place the worm with `back(a)` and `orient=RIGHT`, using [`globoid_worm_dist()`](#function-globoid_worm_dist)
for `a`.
For animation, use `(left_handed ? -1 : 1)*worm_starts/teeth` times the worm's
`gear_spin` for the worm gear's `gear_spin`.

The mesh quality is controlled by `mesh_tol`, which defaults to module/100.  Adjust this
value to control how coarse or fine the mesh is, with smaller values giving a finer mesh.
The `$fn`, `$fs` and `$fa` parameters only control the segments on the shaft hole.

Optional `rounding` eases the crest shoulders and root corners and specifies
the maximum amount of rounding.  Root rounding fills part of the clearance allowance and is disabled when `clearance=0`.

The `crowning=` adds relief to each flank, increasing quadratically from zero at the
middle to the specified pitch-circle relief at each face.  A small amount of
crowning is useful for preventing edge loading, toleration of misalignment, and reduction of
noise and vibration.

The `chamfer=` parameter trims the outer rims with a simple bevel, with
the specified amount of setback along the gear face and the outside.

To create space for gears to mesh in practice you will need to set a positive value for backlash,
which creates extra space between the teeth.  Globoid gear pairs must have backlash applied
on the worm gear.  You cannot apply it to the worm, nor create backlash by adjusting the spacing
between the gears.  Lower mesh quality may result in more interference between parts when backlash is zero
or very small.
The `clearance` parameter specifies the nominal extra root-depth allowance for the matched globoid pair.
Give both members the same value.
Profiles with collapsed generating tips or root spaces are rejected; follow the numerical error guidance.

The `mesh_tol=` parameter, which defaults to module/100, controls surface sampling. The computation divides
the generating motion into `search_steps=` intervals
that are used to locate candidate contact limits. Smaller `mesh_tol` smooths
facets, so decrease this to produce a finer mesh.  If interference between mating gears persists,
then try doubling `search_steps`.

You can position gears directly using [`globoid_worm_dist()`](#function-globoid_worm_dist), but it may be easier to use
[`attach_gear()`](#module-attach_gear), which positions the gears and aligns the teeth automatically.

The function [`globoid_worm_gear_radius_bound()`](#function-globoid_worm_gear_radius_bound) returns an inexpensive upper bound
on the outside radius for sizing surrounding space.   This upper bound ignores
the tooth clipping.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of worm gear teeth, at least 12. Inherits mate_teeth from a parent globoid worm, or teeth from a parent worm gear.
`thickness`          | Full axial thickness. Inherits thickness from any parent that provides it. Default: worm_diam/2.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_diam`          | Mating worm throat pitch diameter. Inherits when available; required otherwise.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_length`        | Length of mating worm, or "max" for the maxijmum supported length.  Inherits when available.  Must match length given to [`globoid_worm()`](#functionmodule-globoid_worm)
`worm_starts`        | Number of worm starts. Inherits when available. Default: 1
`pressure_angle`     | Normal pressure angle, or [pa_bot, pa_top] pair. Default: inherited from the parent gear if available, 20 otherwise.
`clearance`          | Nominal extra root allowance for the matched pair. Use the same value on the worm. Inherits from a parent [`globoid_worm()`](#functionmodule-globoid_worm) or [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear) when omitted. Default: module/4
`backlash`           | Gap between two meshing teeth, in the direction along the circumference of the pitch circle.  Default: $backlash
`min_tip`            | Minimum width across the tooth tips before rounding. Default: 0.4*module
`rounding`           | Eases crests and fills roots only within the available clearance up to this maximum. Default: 0
`chamfer`            | Amount to trim outer rims of the teeth. Default: 0
`crowning`           | Extra relief per flank, measured as worm gear pitch-circle arc length; quadratic from zero at the middle to this value at each axial face. Default: 0
`mesh_tol`           | Approximate surface-detail tolerance in model units. Smaller values give finer meshes. Default: module/100
`gear_spin`          | Rotates the gear around its center by the given number of degrees without affecting any children. Use [`gear_spin()`](#module-gear_spin) to drive the gear and its children.  Default: 0
`left_handed`        | Select left-handed teeth when true. Inherits from the parent when available. Default: false (right-handed).
`shaft_diam`         | Through bore. Module only. Default: 0
`search_steps`       | Number of sampling intervals used to locate candidate contact limits in the generating motion; integer at least 8. Increase only when checking numerical convergence.  Default: 16
`anchor`             | BOSL2 cylinder anchor using pitch radius and full thickness. Default: CENTER
`spin`               | Rotation after anchoring. Default: 0
`orient`             | Worm-gear axis direction. Default: UP

**Side Effects:** 

- See [`attach_gear()`](#module-attach_gear) for reference frames, units, and inheritance details.
- Sets internal variables for gear inheritance.
- `$worm_length` is set to the resolved numerical working length of the mating worm in model units.
- `$gear_rotation` is set to the total gear rotation resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set to the angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_ratio` is set to signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_input` is set to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_travel` is set to zero.
- `$gear_travel_offset` is set to zero.
- `$gear_travel_ratio` is set to zero.

**Example 1:** 

<img align="left" alt="globoid\_worm\_gear() Example 1" src="images/gears/globoid_worm_gear.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm_gear(mod=3, teeth=20, worm_diam=30, worm_length=25);

**Example 2:** Multiple start worm

<img align="left" alt="globoid\_worm\_gear() Example 2" src="images/gears/globoid_worm_gear_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm_gear(mod=3, teeth=20, worm_diam=30, worm_length=25,
                      worm_starts=5);

**Example 3:** With rounding

<img align="left" alt="globoid\_worm\_gear() Example 3" src="images/gears/globoid_worm_gear_3.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm_gear(mod=3, teeth=20, worm_diam=30, worm_length=25, rounding=0.2);

**Example 4:** A worm gear near the maximum allowed thickness

<img align="left" alt="globoid\_worm\_gear() Example 4" src="images/gears/globoid_worm_gear_4.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm_gear(mod=3, teeth=20, worm_diam=30, thickness=23.9, worm_length=33);

**Example 5:** Thick worm gear with very small `min_tip` value shows sharp edges on the teeth

<img align="left" alt="globoid\_worm\_gear() Example 5" src="images/gears/globoid_worm_gear_5.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    globoid_worm_gear(mod=3, teeth=20, worm_diam=30, thickness=23.9,
                      worm_length=33, min_tip=0.01);

**Example 6:** Mating to a globoid worm

<img align="left" alt="globoid\_worm\_gear() Example 6" src="images/gears/globoid_worm_gear_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod = 2;
    diam = 24;
    teeth = 45;
    length = 40;
    sep = globoid_worm_dist(mod=mod, worm_diam=diam, teeth=teeth);
      globoid_worm_gear(mod=2,teeth=teeth,worm_diam=diam,worm_length=length);
    back(sep) recolor("lightblue")
      globoid_worm(mod=2,teeth=teeth,worm_diam=diam,worm_length=length,orient=RIGHT);

**Example 7:** Asymmetric worm gear

<img align="left" alt="globoid\_worm\_gear() Example 7" src="images/gears/globoid_worm_gear_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=25; d=24; s=5; L=30; pa=[40,5];
    globoid_worm_gear(mod=m,N,19,worm_diam=d,
        worm_length=L,worm_starts=s,pressure_angle=pa,rounding=.2,backlash=.1);

**Example 8:** An asymmetric double-enveloping pair

<img align="left" alt="globoid\_worm\_gear() Example 8" src="images/gears/globoid_worm_gear_8.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=45; d=24; s=5; L=50; pa=[45,5];
    a=globoid_worm_dist(mod=m,teeth=N,d=d,starts=s);
    color("lightblue") globoid_worm_gear(mod=m,N,16,worm_diam=d,
        worm_length=L,worm_starts=s,pressure_angle=pa,rounding=.2,backlash=.1);
    color("gold") back(a) globoid_worm(mod=m,d,L,mate_teeth=N,
        starts=s,pressure_angle=pa,rounding=.2,orient=RIGHT);

---

## Section: Gear Assemblies


### Function: planetary\_gears()

**Synopsis:** Calculate teeth counts and angles for planetary gear assembly with specified transmission ratio.

**Usage:** As a Function

- value = planetary_gears(mod=|circ_pitch=|diam_pitch=, n, max_teeth, [uniform=], [ring_carrier=], [carrier_ring=], [sun_carrier=], [carrier_sun=], [ring_sun=], [sun_ring=], [helical=], [gear_spin=]);

**Description:** 

Calculates a planetary gear assembly approximating a specified transmission ratio.  A planetary gear assembly has three
elements: the outer ring gear, the central sun gear, and a carrier that holds several planet gears, which fit between the sun and ring.
The transmission ratio of a planetary gear assembly depends on which element is fixed and which ones are considered the input and output shafts.
The fixed element can be the ring gear, the sun gear, or the carrier, and then you specify the desired ratio between the other two.
You must also specify a maximum number of teeth on the ring gear.
The search selects the tooth counts on all of the gears so that no gear has more than `max_teeth`. The search chooses the closest request ratio, favoring the largest
ring when options are tied.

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

The computation of planetary gear assemblies determines the tooth counts on the sun, ring and planet gears,
and the angular positions of the planet gears.
The tooth size or helical angle are needed only for determining proper profile shifting and for determining the
gear positions for the profile-shifted gears. To control the size of the assembly, do a planetary calculation
with a module of 1 and then scale the module to produce the required gear dimensions.  Remember, you should never
use `scale()` on gears; change their size by scaling the module or one of the other tooth size parameters.

The planet gears
appear uniformly spaced around the sun gear, but this uniformity is often only approximate.  Exact uniformity occurs when teeth_sun+teeth_ring
is a multiple of the number of planet gears.  You can require this by specifying `uniform=true`.  When `uniform=false` (the default),
the gear positions are as uniform as possible but need not be exactly uniform.
If no candidate fits, increase `max_teeth`, reduce the number of planets, or relax `uniform`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`n`                  | Number of planetary gears
`max_teeth`          | maximum number of teeth allowed on the ring gear, an integer at least 12.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear.
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`ring_carrier`       | set ring/carrier transmission ratio to this value in a ring driven system, must be between 1 and 2
`carrier_ring`       | set carrier/ring transmission ratio to this value in a carrier driven system, must be between 1/2 and 1
`sun_carrier`        | set sun/carrier transmission ratio to this value in a sun driven system, must be larger than 2
`carrier_sun`        | set carrier/sun transmission ratio to this value in a carrier driven system, must be smaller than 1/2
`ring_sun`           | set ring/sun transmission ratio to this value in a ring driven system, must have absolute value smaller than 1
`sun_ring`           | set sun/ring transmission ratio to this value in a sun driven system, must have absolute value larger than 1
`uniform`            | Require exactly evenly spaced planets. Default: false
`helical`            | Create gears with the specified helical angle. Default: 0
`gear_spin`          | rotate the driven gear by this number of degrees.  Default:0

**Example 1:** In this example we request a ring/carrier ratio of 1.341 and the system produced has a ratio of 4/3.  The sun is fixed, the input is carried by the ring, and the carrier, shown as the blue triangle, is the output, rotating approximately in accordance with the requested ratio.

<img align="left" alt="planetary\_gears() Example 1" src="images/gears/planetary_gears.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=54;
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

### Function: stepped\_planetary()

**Synopsis:** Calculate the tooth counts and angles for a stepped planet gear assembly with a specified transmission ratio.

**Topics:** [Gears](Topics#gears)

**See Also:** [planetary\_gears()](#function-planetary_gears), [spur\_gear()](#functionmodule-spur_gear), [ring\_gear()](#module-ring_gear), [attach\_gear()](#module-attach_gear)

**Usage:** Specify tooth size in layer 1 and calculate size for layer 2

- data = stepped_planetary(n, max_teeth, mod1=|circ_pitch1=|diam_pitch1=, [auto_size_range=], [uniform=], [min_teeth=], [exact=], [max_diam=], [backing=], [ring_carrier=], [carrier_ring=], [sun_carrier=], [carrier_sun=], [sun_ring=], [ring_sun=], [helical=], [helical1=], [helical2=], [gear_spin=]);

**Usage:** Specify tooth size in layer 2 and calculate size for layer 1

- data = stepped_planetary(n, max_teeth, mod2=|circ_pitch2=|diam_pitch2=, [auto_size_range=], [uniform=], [min_teeth=], [exact=], [max_diam=], [backing=], [ring_carrier=], [carrier_ring=], [sun_carrier=], [carrier_sun=], [sun_ring=], [ring_sun=], [helical=], [helical1=], [helical2=], [gear_spin=]);

**Usage:** Fixed uniform tooth size

- data = stepped_planetary(n, max_teeth, mod=|circ_pitch=|diam_pitch=, [uniform=], [min_teeth=], [exact=], [max_diam=], [backing=], [ring_carrier=], [carrier_ring=], [sun_carrier=], [carrier_sun=], [sun_ring=], [ring_sun=], [helical=], [helical1=], [helical2=], [gear_spin=]);

**Usage:** Fixed arbitrary pair of tooth sizes

- data = stepped_planetary(n, max_teeth, mod1=|circ_pitch1=|diam_pitch1=, mod2=|circ_pitch2=|diam_pitch2=, [uniform=], [min_teeth=], [exact=], [max_diam=], [backing=], [ring_carrier=], [carrier_ring=], [sun_carrier=], [carrier_sun=], [sun_ring=], [ring_sun=], [helical=], [helical1=], [helical2=], [gear_spin=]);

**Description:** 

Calculates a stepped planetary gear assembly that exactly or approximately matches a desired transmission ratio.
A stepped planetary gear assembly is like a simple planetary gear assembly but the planets are two stacked gears that rotate together.  The sun gear is in layer 1
and meshes with a planet gear in layer 1; the ring gear is in layer 2 and meshes with a planet gear in layer 2.
Like a simple planetary gear assembly, the transmission ratio depends on which element is fixed and which ones are considered the input and output shafts.
The fixed element can be the ring gear, the sun gear, or the carrier (which holds the planet gears), and then you specify the desired ratio between the other two.

The two layers may have different tooth size and helical angle.  You must specify the helical angles for both
layers or use the default of zero.  If you specify the tooth size using `mod=`, `circ_pitch=` or `diam_pitch=` then that sets one fixed size for
both layers.  You can give separate sizes for the two layers, e.g. `mod1=2`, `mod2=3`.  If you specify the size of only one layer
then the omitted one is calculated during the gear optimization.  The `auto_size_range=` parameter provides a scale factor range controlling how far the
calculated tooth size can be from the one you provided.  This prevents the optimization from selecting very tiny teeth, for example, because it gives a more
accurate ratio.

You specify the desired ratio using one of six parameters that identify which ratio you want to specify, and which is the driven element.
Each different ratio is limited to certain bounds.  For the case of the fixed carrier system, the sun and ring rotate in opposite directions.
This is sometimes indicated by a negative transmission ratio.  For these cases you can give a positive or negative value.
By default you will get the closest possible match under the applied constraints.  If you set `exact=true` then your input is converted to a rational
value using [`rational_approx()`](math.scad#function-rational_approx), and an exact match is calculated, or you get an error if no exact match is found.
When `exact=false` you can provide a ratio interval, which specifies an allowed range of ratios, with endpoints in either order.
For `sun_ring` and `ring_sun`, both endpoints may be positive magnitudes or both negative signed ratios.  Intervals with mixed sign are not permitted.
The returned ratio is always positive.

The return uses the same format as [`planetary_gears()`](#function-planetary_gears), with a list of entries describing the elements of the assembly.  The entries are:
- ["sun", teeth, profile_shift, spin]
- ["ring", teeth, profile_shift, spin]
- ["planets", [teeth1, teeth2], [profile_shift1, profile_shift2], spins, positions, angles]
- ["ratio", realized_ratio]
- ["mod", [mod1, mod2]]

The planets in each layer have their oun tooth count and profile shift, but the spins, positions and angles for the planets apply to both layers.
The ratio constraints are always primary, either finding the exact match, the closest match, or any match in the specified interval.
Various parameters constrain the solution.  All four tooth counts are bounded by `max_teeth=`, which is a required bound.  All of the gears except
the ring are constrained by the lower limit, `min_teeth=`, which defaults to 8.  The ring gear always has at least 12 teeth.
Among equally accurate scalar-ratio designs, or all designs within a requested interval, the smallest enclosing diameter is selected.
If diameters are equal, prefer the fewest ring teeth, then sun teeth, then first-planet teeth, then second-planet teeth.
The enclosing diameter is the maximum of the complete ring diameter, including backing, and the circles enclosing the planets in either layer.
The ring backing uses the same radial thickness and default as [`ring_gear()`](#module-ring_gear). Use the same `backing` when constructing the ring,
or omit it in both calls. The default is calculated for each candidate's ring. Housing, carrier, and other supporting parts are not included.

The planet gears are positioned as evenly as possible around the sun gear, but exact uniformity is not always possible because all of the teeth
must mesh correctly in both layers. You can require exact uniformity by specifying `uniform=true`. When `uniform=false` (the default), the gear positions are
as uniform as possible but need not be exactly uniform. If no candidate fits, increase max_teeth, reduce the number of planets, or relax uniform.

When constructing the gear assembly, use `helical1` on the sun and `-helical1` on planet gear 1.  Use `helical2` on the ring and `-helical2` on planet gear 2.
You can also use `herringbone=true` when constructing helical gears.  If you manually assemble the gear assembly you must apply the specified spins to each
gear.  When `gear_spin=0` the first planet will always appear at angle 0.  It may be easier to assemble your gears using [`attach_gear()`](#module-attach_gear), either starting
at the ring and working inward or starting at the sun and working outward.

You can place the gears manually using the data from the returned data structure.  You can also place them using [`attach_gear()`](#module-attach_gear), possibly
with other supporting gear motion modules.  See the examples below.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`n`                  | Number of identical compound planets, a positive integer.
`max_teeth`          | Maximum tooth count on any gear, an integer from 12 through 4096.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                / `circ_pitch`         / `diam_pitch`         | Shared normal module, normal circular pitch, or diametral pitch fixing both layers equally.  Supply only one, without numbered tooth-size arguments.
`mod1`               / `circ_pitch1`        / `diam_pitch1`        | Normal module, normal circular pitch, or diametral pitch for the sun and first planet gear.  Supply only one.  Calculated when only layer 2's tooth size is given.
`mod2`               / `circ_pitch2`        / `diam_pitch2`        | Normal module, normal circular pitch, or diametral pitch for the ring and second planet gear.  Supply only one.  Calculated when only layer 1's tooth size is given.
`auto_size_range`    | [minimum,maximum] factors for the calcluted tooth size relative to the specified tooth size.  Applies only when one layer is calculated. Default: [0.5,2]
`ring_carrier`       | Ring/carrier ratio with fixed sun; scalar or range, all values greater than 1.
`carrier_ring`       | Carrier/ring ratio with fixed sun; scalar or range, all values strictly between 0 and 1.
`sun_carrier`        | Sun/carrier ratio with fixed ring; scalar ro range, all values greater than 1.
`carrier_sun`        | Carrier/sun ratio with fixed ring; scalar or range, all values strictly between 0 and 1.
`sun_ring`           | Sun/ring ratio with fixed carrier; scalar or range (with either sign)
`ring_sun`           | Ring/sun ratio with fixed carrier; scalar or range (with either sign)
`min_teeth`          | Minimum tooth count on the sun and both planet gears, an integer at least 4 and no greater than max_teeth. Default: 8
`exact`              | If true gear must exactly match given ratio.  Otherwise returns best match
`max_diam`           | Maximum diameter of result.  Default: no limit
`backing`            | Ring backing thickness.  Use the same value in [`ring_gear()`](#module-ring_gear). Default: height of the ring teeth (same default as [`ring_gear()`](#module-ring_gear)
`uniform`            | Require equally spaced planets. Default: false
`helical`            | Helical angle.   Default: 0
`helical1`           | Helical angle for layer 1
`helical2`           | Helical angle for layer 2
`gear_spin`          | Drive the assembly from specificied input by this many degrees.  Default: 0

**Example 1:** Here we request an exact sun/carrier ratio of 6.  Planets rotate using [`zrot()`](transforms.scad#functionmodule-zrot) which means children will rotate with them.

<img align="left" alt="stepped\_planetary() Example 1" src="images/gears/stepped_planetary.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48;  $gear_steps=12;  $backlash=0.1;
    h=4;
    data=stepped_planetary(3,60,mod1=1,min_teeth=12,
             sun_carrier=6,exact=true,uniform=true,gear_spin=120);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    up(1.5*h) color_this("royalblue")
        linear_extrude(height=h/2) stroke(planets[4],width=1,closed=true);
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h,gear_spin=sun[3]);
    up(h) color_this("lightblue")
    ring_gear(mod=mod[1],teeth=ring[1],profile_shift=ring[2],thickness=h,gear_spin=ring[3]);
    for(i=[0:2]) move(planets[4][i]) zrot(planets[3][i])
        color_this("coral")
        spur_gear(mod=mod[0],teeth=planets[1][0],profile_shift=planets[2][0],thickness=h)
            align(TOP) color_this("mediumseagreen")
            spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1]);

**Example 2:** Set the ring/carrier ratio to 1.4.  Even though exact=false we get this exact ratio.  Helical on the planets must be the opposite sign of the mating sun or ring.  This version doesn't use [`zrot()`](transforms.scad#functionmodule-zrot) for the planets but `gearspin=`, which means children of the planets will not rotate with them.

<img align="left" alt="stepped\_planetary() Example 2" src="images/gears/stepped_planetary_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48; $gear_steps=12; $backlash=0.1;
    h=8; helical=20;
    data=stepped_planetary(4,60,mod1=1,min_teeth=12,
         ring_carrier=1.4,exact=false,uniform=true, helical=helical,gear_spin=20);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    up(1.5*h) color_this("royalblue")
        linear_extrude(height=h/2) stroke(planets[4],width=1,closed=true);
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h,gear_spin=sun[3],helical=helical);
    up(h) color_this("lightblue")
    ring_gear(mod=mod[1],teeth=ring[1],profile_shift=ring[2],thickness=h,gear_spin=ring[3],helical=helical);
    move_copies(planets[4])
        color_this("coral")
        spur_gear(mod=mod[0],teeth=planets[1][0],profile_shift=planets[2][0],thickness=h,helical=-helical,gear_spin=planets[3][$idx])
            align(TOP) color_this("mediumseagreen")
            spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1],helical=-helical,gear_spin=planets[3][$idx]);

**Example 3:** Set the sun/ring ratio to an interval and create a herringbone gear set with a fixed carrier.  The sun and ring turn in opposite directions.

<img align="left" alt="stepped\_planetary() Example 3" src="images/gears/stepped_planetary_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48;   $gear_steps=12;   $backlash=0.1;
    h=7; helical=25;
    data=stepped_planetary(3,60,mod1=1,min_teeth=12,
            sun_ring=[1.8,2]*PI,uniform=false, helical=helical,gear_spin=30);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    up(1.5*h) color_this("royalblue")
        linear_extrude(height=h/2) stroke(planets[4],width=1,closed=true);
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h,gear_spin=sun[3],helical=helical,herringbone=true);
    up(h) color_this("lightblue")
    ring_gear(mod=mod[1],teeth=ring[1],profile_shift=ring[2],thickness=h,gear_spin=ring[3],helical=helical,herringbone=true);
    move_copies(planets[4]) zrot(planets[3][$idx])
        color_this("coral")
        spur_gear(mod=mod[0],teeth=planets[1][0],profile_shift=planets[2][0],thickness=h,helical=-helical,herringbone=true)
            align(TOP) color_this("mediumseagreen")
            spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1],helical=-helical,herringbone=true);

**Example 4:** Request a sun/carrier ratio of 6 with exact=false, and only 40 teeth.  We get a ratio of 5 instead of 6.  Increasing `max_teeth` or decreasing `min_teeth` improves this result and also significantly shrinks the design radius.  The sun drives the carrier and we assemble the model sun first using [`attach_gear()`](#module-attach\_gear) so that we can drive the sun from a previous gear.  The carrier stage outputs its motion to the pink gear which turns the purple gear.

<img align="left" alt="stepped\_planetary() Example 4" src="images/gears/stepped_planetary_4.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=60;  $gear_steps=12;  $backlash=0.1;
    h=8;
    data=stepped_planetary(5,40,mod1=1,min_teeth=12,
             sun_carrier=6,uniform=true,exact=false);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    ratio=data[3][1];
    gear_spin($t*360)
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h)
        gear_carrier_frame(ratio){
           // Create planets
           attach_gear(planets[5],phase=planets[3])
             let(planet_ind=$idx)
             color_this("coral")
             spur_gear(teeth=planets[1][0],profile_shift=planets[2][0])
               align(TOP) color_this("mediumseagreen")
               spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1])
                  // create ring
                  if(planet_ind==0) attach_gear(180)
                     color_this("lightblue") ring_gear(teeth=ring[1],profile_shift=ring[2]);
           // Create carrier and output gear
           up(1.5*h) color_this("royalblue")
              linear_extrude(h/4) for(p=planets[4]) stroke([[0,0],p],width=2);
           up(1.5*h) color_this("royalblue") cyl(d=6,h=5,anchor=BOT)
               align(TOP) color_this("pink")
             spur_gear(mod=3/4,teeth=10,anchor=BOT,thickness=4)
             attach_gear(125) color_this("mediumpurple") spur_gear(teeth=19);
        }

**Example 5:** Ring driven system with carrier output needs to be built the same way, but ring first.

<img align="left" alt="stepped\_planetary() Example 5" src="images/gears/stepped_planetary_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=54;  $gear_steps=12;  $backlash=0.1;
    h=6;
    data=stepped_planetary(3,40,mod1=1,min_teeth=6,
       ring_carrier=8/3,uniform=true,exact=true);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    ratio=data[3][1];
    gear_spin($t*120*ratio)
    ring_gear(mod=mod[1], teeth=ring[1], profile_shift=ring[2], thickness=h)
      gear_carrier_frame(ratio){
        // create planets
        attach_gear(planets[5],phase=planets[3])
          let(planet_ind=$idx)
          color_this("coral")
          spur_gear(teeth=planets[1][1],profile_shift=planets[2][1])
            align(TOP) color_this("mediumseagreen")
            spur_gear(mod=mod[0],teeth=planets[1][0],profile_shift=planets[2][0])
               // create sun
               if(planet_ind==0) attach_gear(180)
                  recolor("lightblue") spur_gear(teeth=sun[1],profile_shift=sun[2]);
         // Create carrier
         up(1.5*h) color_this("red")
         linear_extrude(h/4) stroke(planets[4],width=1,closed=true);
      }

**Example 6:** Build a carrier driven system with a sun output using gear attachment.  This requires [`gear_carrier_frame()`](#module-gear\_carrier\_frame).

<img align="left" alt="stepped\_planetary() Example 6" src="images/gears/stepped_planetary_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48;  $gear_steps=12;  $backlash=0.1;
    h=8;
    data=stepped_planetary(3,27,mod1=1,min_teeth=9,
        carrier_sun=1/7,uniform=true,exact=true);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    ratio=data[3][1];
    gear_spin($t*120)
      let(carrier_motion=gear_motion()){
        gear_shaft()
          color_this("lightblue") ring_gear(mod=mod[1],teeth=ring[1],profile_shift=ring[2],thickness=h)
            gear_carrier_frame(motion=carrier_motion)
              attach_gear(planets[5], phase=planets[3])
              let(planet_idx=$idx)
              spur_gear(teeth=planets[1][1], profile_shift=planets[2][1])
                align(TOP)
                    color_this("coral")   spur_gear(mod=mod[0], teeth=planets[1][0], profile_shift=planets[2][0])
               if (planet_idx==0)
               attach_gear(180) color_this("pink")
                 spur_gear(teeth=sun[1], profile_shift=sun[2],thickness=2*h+1,anchor=BOT)
                    gear_exit_carrier()
                    attach_gear(0) color_this("lightgreen")spur_gear(teeth=7,thickness=h,anchor=TOP);
      }

---

### Function: wolfrom\_planetary()

**Synopsis:** Calculates a two-ring Wolfrom gear assembly

**Topics:** [Gears](Topics#gears)

**See Also:** [stepped\_planetary()](#function-stepped_planetary), [spur\_gear()](#functionmodule-spur_gear), [ring\_gear()](#module-ring_gear), [attach\_gear()](#module-attach_gear), [gear\_carrier\_frame()](#module-gear_carrier_frame)

**Usage:** Calculate one layer's tooth size from the other

- data = wolfrom_planetary(n, max_teeth, sun_ring=|ring_sun=|sun_carrier=|carrier_sun=|carrier_ring=|ring_carrier=, mod1=|circ_pitch1=|diam_pitch1=, [auto_size_range=], [min_teeth=], [uniform=], [exact=], [max_diam=], [backing=], [backing1=], [backing2=], [helical=], [helical1=], [helical2=], [gear_spin=]);
- data = wolfrom_planetary(n, max_teeth, sun_ring=|ring_sun=|sun_carrier=|carrier_sun=|carrier_ring=|ring_carrier=, mod2=|circ_pitch2=|diam_pitch2=, [auto_size_range=], [min_teeth=], [uniform=], [exact=], [max_diam=], [backing=], [backing1=], [backing2=], [helical=], [helical1=], [helical2=], [gear_spin=]);

**Usage:** Fix both tooth sizes

- data = wolfrom_planetary(n, max_teeth, sun_ring=|ring_sun=|sun_carrier=|carrier_sun=|carrier_ring=|ring_carrier=, mod=|circ_pitch=|diam_pitch=, [min_teeth=], [uniform=], [exact=], [max_diam=], [backing=], [backing1=], [backing2=], [helical=], [helical1=], [helical2=], [gear_spin=]);
- data = wolfrom_planetary(n, max_teeth, sun_ring=|ring_sun=|sun_carrier=|carrier_sun=|carrier_ring=|ring_carrier=, mod1=|circ_pitch1=|diam_pitch1=, mod2=|circ_pitch2=|diam_pitch2=, [min_teeth=], [uniform=], [exact=], [max_diam=], [backing=], [backing1=], [backing2=], [helical=], [helical1=], [helical2=], [gear_spin=]);

**Description:** 

Calculates tooth counts, tooth sizes, profile shifts, and installation angles for a Wolfrom gear assembly.
The sun meshes with identical compound planets. In layer 1, each planet also meshes with a fixed ring.
In layer 2, the rigidly connected second planet gear meshes with a second ring, which is the output.

Select the signed input/output ratio with sun_ring, ring_sun, sun_carrier, carrier_sun, carrier_ring, or ring_carrier.
All ratios use the first ring as the fixed member. The sign indicates relative rotation direction.
A scalar requests the closest ratio of that sign; a pair of same-sign endpoints specifies an inclusive interval.
Every ratio inside an interval is equally acceptable. With exact=true, a rational ratio is reconstructed using [`rational_approx()`](math.scad#function-rational_approx)
and must be matched exactly.

Supply a positive tooth size. A shared size fixes both layers equally; numbered sizes specify each layer.
Supplying just one layer calculates the other from the common shaft spacing. Sizes cannot be changed independently afterward.
The default profile shifts avoid external undercut, and ring shifts close the three working mesh distances.

Among equally accurate results for a scalar ratio, or all results inside an interval, the smallest enclosing diameter is selected.
Both rings' backing and both planet envelopes are included. Supply the same backing values when constructing the rings.
Equal-diameter ties prefer fewer fixed-ring teeth, then output-ring teeth, sun teeth, first-planet teeth, and second-planet teeth.

Positions are as evenly spaced as tooth alignment permits. Set uniform=true to require exact equal spacing.
When `gear_spin=0` the first planet is on the X+ axis. All of the planets are identical to each other.

The return is a list of entries describing the assembly:
- ["sun", teeth, profile_shift, spin]
- ["rings", [fixed_teeth, output_teeth], [fixed_shift, output_shift], [fixed_spin, output_spin]]
- ["planets", [teeth1, teeth2], [profile_shift1, profile_shift2], spins, positions, angles]
- ["ratio", realized_signed_ratio]
- ["mod", [mod1, mod2]]
- ["carrier", sun_carrier_ratio, carrier_spin]

Use the returned spins and positions for manual assembly or [`attach_gear()`](#module-attach_gear) and [`gear_carrier_frame()`](#module-gear_carrier_frame) for driven assembly.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`n`                  | Number of identical compound planets; a positive integer.
`max_teeth`          | Maximum tooth count on every gear, including both rings; integer from 12 through 4096.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`sun_ring`           / `ring_sun`           / `sun_carrier`        / `carrier_sun`        / `carrier_ring`       / `ring_carrier`       | Signed ratio of the named shafts, with the first ring fixed. Supply one finite nonzero scalar or two same-sign interval endpoints.
`sun_carrier`        | Sun rotation / carrier rotation, with the first ring fixed.
`carrier_sun`        | Carrier rotation / sun rotation, with the first ring fixed.
`carrier_ring`       | Carrier rotation / output-ring rotation, with the first ring fixed.
`ring_carrier`       | Output-ring rotation / carrier rotation, with the first ring fixed.
`ring_sun`           | Output-ring rotation / sun rotation, with the first ring fixed.
`sun_ring`           | Sun rotation / output-ring rotation, with the first ring fixed.
`mod`                / `circ_pitch`         / `diam_pitch`         | Shared normal tooth size fixing both layers equally. Supply only one and do not combine with numbered sizes.
`mod1`               / `circ_pitch1`        / `diam_pitch1`        | Normal tooth size for the sun, first planet, and fixed ring. Supply only one. Calculated when only layer 2 is specified.
`mod2`               / `circ_pitch2`        / `diam_pitch2`        | Normal tooth size for the second planet and output ring. Supply only one. Calculated when only layer 1 is specified.
`auto_size_range`    | Inclusive factors for calculated/supplied normal tooth size, measured with resolved modules. Applies only to a calculated layer. Default: [0.5,2]
`min_teeth`          | Minimum sun and planet tooth count; integer at least 4 and no greater than max_teeth. Both rings have at least 12 teeth. Default: 8
`uniform`            | Require exactly equally spaced planets. Default: false
`exact`              | Require an exact reconstructed scalar ratio, with no approximate fallback. Default: false
`max_diam`           | Inclusive maximum enclosing diameter, including both rings' backing. Default: no diameter limit
`backing`            | Shared positive radial ring backing thickness. Numbered values override it. Default: each ring's tooth height
`backing1`           | Positive radial backing thickness for the fixed ring. Default: backing, or the fixed ring's tooth height
`backing2`           | Positive radial backing thickness for the output ring. Default: backing, or the output ring's tooth height
`helical`            | Shared default for the layer-specific helix angles. Default: 0
`helical1`           | Sun and fixed-ring helix angle, strictly between -90 and 90 degrees. Default: helical
`helical2`           | Output-ring helix angle, strictly between -90 and 90 degrees. Default: helical
`gear_spin`          | Rotation of the selected driving member (sun, output ring, or carrier), in degrees. Default: 0

**Example 1:** Construct a reversing Wolfrom gear assembly with a sun/ring ratio of 60.  Watch the purple ring carefully.

<img align="left" alt="wolfrom\_planetary() Example 1" src="images/gears/wolfrom_planetary.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=90;  $gear_steps=16;  $backlash=0.1;
    h=10;
    data=wolfrom_planetary(3,90,mod1=1.5,min_teeth=18,
             sun_ring=-60,exact=false,uniform=true,gear_spin=480*$t);
    sun=data[0]; ring=data[1]; planets=data[2]; mod=data[4][1];
    up(1.5*h) color_this("royalblue")
        linear_extrude(1) stroke(planets[4],width=1,closed=true);
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h,gear_spin=sun[3]);
    for(j=[0:1]) up(j*h)
        color_this(j==0?"lightblue":"plum")
        ring_gear(mod=mod[j],teeth=ring[1][j],profile_shift=ring[2][j],thickness=h,gear_spin=ring[3][j]);
    move_copies(planets[4]) zrot(planets[3][$idx])
        color_this("coral")
        spur_gear(mod=mod[0],teeth=planets[1][0],profile_shift=planets[2][0],thickness=h)
            align(TOP) color_this("mediumseagreen")
            spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1]);

**Example 2:** The same sun-driven assembly constructed with [`attach_gear()`](#module-attach\_gear).

<img align="left" alt="wolfrom\_planetary() Example 2" src="images/gears/wolfrom_planetary_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64;  $gear_steps=8;  $backlash=0.1;
    h=10;
    data=wolfrom_planetary(3,90,mod1=1.5,min_teeth=18,sun_ring=-60,exact=true,uniform=true);
    sun=data[0]; rings=data[1]; planets=data[2]; mod=data[4][1];
    ratio = data[5][1];
    gear_spin(480*$t)
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h)
        gear_carrier_frame(ratio) {
            up(1.5*h) color_this("royalblue")
                linear_extrude(1) stroke(planets[4],width=1,closed=true);
            attach_gear(planets[5],phase=planets[3])
            let(i=$idx)
            color_this("coral") spur_gear(teeth=planets[1][0],profile_shift=planets[2][0]) {
                if(i==0) attach_gear(180) color_this("lightblue")
                    ring_gear(teeth=rings[1][0],profile_shift=rings[2][0]);
                align(TOP) color_this("mediumseagreen")
                spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1])
                    if(i==0) attach_gear(180) color_this("plum")
                        ring_gear(teeth=rings[1][1],profile_shift=rings[2][1]);
            }
        }

**Example 3:** Non-reversing output selected from an interval, with separate helix angles and ring backing on the layers.  The calculated ratio is 60.

<img align="left" alt="wolfrom\_planetary() Example 3" src="images/gears/wolfrom_planetary_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64; $gear_steps=16;  $backlash=0.1;
    h=15;
    data=wolfrom_planetary(3,90,mod1=1.5,min_teeth=18,sun_ring=[59.5,60.5],uniform=true,
        helical1=20,helical2=-15,backing1=3,backing2=2);
    ratio = data[5][1];
    sun=data[0]; rings=data[1]; planets=data[2]; mod=data[4][1];
    gear_spin(120)
    spur_gear(mod=mod[0],teeth=sun[1],profile_shift=sun[2],thickness=h,helical=20)
        gear_carrier_frame(ratio) {
            up(1.5*h+1) recolor("royalblue")
                linear_extrude(1) stroke(planets[4],width=1,closed=true);
            attach_gear(planets[5],phase=planets[3])
            let(i=$idx)
            recolor("coral") spur_gear(teeth=planets[1][0],profile_shift=planets[2][0]) {
                if(i==0) attach_gear(180) recolor("lightblue")
                    ring_gear(teeth=rings[1][0],profile_shift=rings[2][0],backing=3);
                align(TOP) recolor("mediumseagreen")
                spur_gear(mod=mod[1],teeth=planets[1][1],profile_shift=planets[2][1],helical=15)
                    if(i==0) attach_gear(180) recolor("plum")
                        ring_gear(teeth=rings[1][1],profile_shift=rings[2][1],backing=2);
            }
        }

---

## Section: Gear Attachment

Gear modules propagate construction parameters such as gear type, tooth size and tooth number,
which enables child gear modules to inherit those parameters and construct a compatible
gear that will mate with the parent.
Child gears inherit tooth size and applicable matching gear dimensions and parameters unless you explicitly provide them.
For spur gears helical angles are chosen to be equal and opposite in sign, and the herringbone
form inherits.  Bevel gears propagate their teeth counts and numerous parameters.
Crown face width maps to pinion thickness and vice versa. Worm-pair dimensions also
propagate in the obvious fashion. For bevel gears profile shift inherits the negative of the parent value.
A spur gear child of a crown gear inherits the profile shift from its parent. Other gear types
do not inherit profile shift.  Settings like bore, backing, backlash, and finishing settings do not inherit.

You can use [`attach_gear()`](#module-attach_gear) to attach a child gear to a parent gear in a designated location
so that the teeth mesh properly.  You can drive a chain of gears built using nested [`attach_gear()`](#module-attach_gear)
calls by using [`gear_spin()`](#module-gear_spin) before the first gear in the chain (or [`gear_travel()`](#module-gear_travel) if the first gear is a rack).
The specified driving motion propagates to the gear chain, making gear animations a simple matter.
Each gear in the chain carries its ordinary children with its rotation or travel,
so it can have a child gear that shares a shaft, with the two rotating together.
To create children like that use the usual [`attach()`](attachments.scad#module-attach) or [`align()`](attachments.scad#module-align) modules, or simply
make the gear a child of its parent.

The gear assembly necessarily proceeds pairwise in a tree-like fashion, with each
gear constructed to mate properly with its parent.  If a gear meets an earlier gear
in the chain then it is your responsibility to ensure that the mesh is compatible.

### Module: attach\_gear()

**Synopsis:** Positions a gear as a child of another gear with proper tooth mesh

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [ring\_gear()](#module-ring_gear), [rack()](#functionmodule-rack), [crown\_gear()](#functionmodule-crown_gear), [bevel\_gear()](#functionmodule-bevel_gear), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear)

**Usage:** Attaching to a spur gear, ring gear, or a spur gear to a crown parent

- PARENT() attach_gear([angle], [dir=], [shift=]) CHILD_GEAR();

**Usage:** Attaching a spur gear to a rack

- rack() attach_gear([pos=], [rack_inset=], [shift=]) spur_gear(...);

**Usage:** Attaching a bevel gear to a parent bevel gear:

- bevel_gear(..) attach_gear([angle], [dir=]) bevel_gear();

**Usage:** Attaching a crown gear to a parent spur gear

- spur_gear()attach_gear([angle], [dir=], [shift=], [crown_pos=]) crown_gear();

**Usage:** Attaching a worm to a parent (worm gear or worm face gear)

- PARENT() attach_gear([angle], [dir=], [shift=]) CHILD_GEAR();

**Usage:** Attaching a worm gear to a parent worm

- worm() attach_gear([angle], [dir=]) worm_gear();

**Usage:** Attaching a worm face gear to a worm

- worm(...) attach_gear([angle], [dir=], [shift=], [worm_face_pos=]) worm_face_gear();

**Usage:** Selecting a rotary gear's ordinary-child frame

- PARENT() attach_gear([angle], phase=, [dir=], [pos=], [shift=]) CHILD_GEAR();

**Description:** 

Places a child gear relative to its parent with meshing teeth, and propagates motion to the child
specified using [`gear_spin()`](#module-gear_spin) (or [`gear_travel()`](#module-gear_travel) for racks).
The child gear must be compatible with the parent, which will happen automatically if you
allow its parameters to inherit from the parent as described above.

Gear placement is defined before the drive rotation or travel is applied.
You specify the location of a child gear on the parent in one of two ways, using the
`angle` parameter or the `dir` parameter.  For planar arrangements of parallel axis gears attachment
angles and directions use the common reference frame defined by the first gear.  Angle is measured counterclockwise from X+
in that reference frame.
A gear_carrier_frame() establishes a new reference for its planetary branch. Those placement directions
rotate with the carrier; a coaxial carrier-output gear instead starts a stationary-axis output branch.
If you provide a list of angles then a copy of the child gear will be placed
at each angle.  Alternatively `dir=` is a direction vector lying in the XY plane or a list
of direction vectors.  The children will appear in the directions of the listed vectors.
The vector magnitude is ignored.

Rack coordinates have the X axis along the length of the rack and the Y axis pointing toward the teeth.
The position `pos=` selects a mounting location along the rack's X axis, with zero at its center.
An ordinary rack does not affect the coordinate system for the rotary gears, which all reference the first gear.
A chain starting with a rack uses the rack to establish that reference.
A rack attached in a skew mesh establishes a new coordinate frame and subsequent rotary gears use this new rotated frame.

**Figure 6.1.1:** A planar gear assembly.  Gear A is the root gear that defines the coordinate system, here aligned with the global coordinates.  The other rotary gears share the same coordinate system, and the diagrams show how their angles are interpreted to define the placement of the next gear.  The rack center is placed **approximately** at the specified point because it has to match the teeth of the parent gear.  The Rack's coordinate system is defined by its length and is **not** the same as the coordinate frame of the rotary gears.  But gear D, which is attached to the rack, again has the coordinate system of the root rotary gear.

<img align="left" alt="attach\_gear() Figure 6.1.1" src="images/gears/figure_6_1_1.png" width="640" height="480">

<br clear="all" />


A worm, bevel, crown, or skew mesh establishes a new local frame for its child. Subsequent
placements use that child's X and Y axes, with Z along its shaft.
When meshing spur gears if you do not give `helical` then the helical angle is chosen to create a parallel
axis configuration, but if you give the helical value for the child, the child gear mates with its parent at
the appropriate skew angle.   If you place the gear in the original planar coordinate system
and then rotate it around the line that connects the gear centers the result is the new skewed
coordinate system.

**Figure 6.1.2:** The blue parent gear lies in the XY plane and the black line shows the rotational axis, the line between the two gear centers.  The yellow gear starts with the same coordinate system as the blue one but then rotates around the black axis, resulting in the coordinate system shown below with X in red and Y in green.

<img align="left" alt="attach\_gear() Figure 6.1.2" src="images/gears/figure_6_1_2.png" width="480" height="360">

<br clear="all" />


For either order of a worm pair, the child's X+ points away from the parent
shaft and its Y+ is parallel to the parent's shaft, in the parent's Z+ direction. The parent engagement
is on the child's X- side.

**Figure 6.1.3:** For a worm parent, the child worm gear's X+ (red) points away from the worm shaft and its Y+ (green) follows the worm's shaft (in the Z+ direction).

<img align="left" alt="attach\_gear() Figure 6.1.3" src="images/gears/figure_6_1_3.png" width="480" height="360">

<br clear="all" />

**Figure 6.1.4:** For a worm gear parent, the child worm's X+ (red) points away from the worm gear shaft and its Y+ (green) follows the worm gear's shaft (in the Z+ direction).

<img align="left" alt="attach\_gear() Figure 6.1.4" src="images/gears/figure_6_1_4.png" width="480" height="360">

<br clear="all" />


A worm face gear pair uses the same convention: the child's X+ points away from the parent shaft and
its Y+ is parallel to the parent shaft.  A worm engages with its worm face gear parent on its Y- side.

**Figure 6.1.5:** A worm child of a worm face gear has the child worm's X+ (red) pointing away from the worm face gear shaft, with the child worm's Y+ (green) following the worm face gear shaft (in the Z+ direction)

<img align="left" alt="attach\_gear() Figure 6.1.5" src="images/gears/figure_6_1_5.png" width="480" height="360">

<br clear="all" />

**Figure 6.1.6:** A worm face gear child has its X+ axis pointing away from the worm and its Y+ axis aligned with the worm's shaft (Z+ axis)

<img align="left" alt="attach\_gear() Figure 6.1.6" src="images/gears/figure_6_1_6.png" width="480" height="360">

<br clear="all" />

**Figure 6.1.7:** For a crown gear parent the spur gear has its Z+ axis pointing outward, the X+ axis (red) is tangent to the crown gear and the Y+ axis (green) points opposite the crown gear's shaft (in the Z- direction).

<img align="left" alt="attach\_gear() Figure 6.1.7" src="images/gears/figure_6_1_7.png" width="480" height="360">

<br clear="all" />

**Figure 6.1.8:** With a crown gear child the Y+ axis (green) points toward the parent spur gear and the X+ axis (red) is on its right side as seen from above the crown gear.

<img align="left" alt="attach\_gear() Figure 6.1.8" src="images/gears/figure_6_1_8.png" width="480" height="360">

<br clear="all" />


For bevel gears, the child's Y+ is the projection of the parent's Z+ direction
onto the plane of the bevel gear. With perpendicular shafts,
its Y+ follows the parent's Z+.   The parent engagement is on Y-.

**Figure 6.1.9:** The bevel gear child has its Y+ axis (in green) defined by the projection of the parent Z+ onto the face of the child gear.   The Z+ axis points up towards the teeth, and the X+ axis is determined by the other two.

<img align="left" alt="attach\_gear() Figure 6.1.9" src="images/gears/figure_6_1_9.png" width="480" height="360">

<br clear="all" />


For attaching a spur gear to a rack give `pos=`, which gives the position of the child
on the rack, with zero at the rack center.
When the rack is the child the usual `angle` or `dir` parameters identify the engagement point
on the parent.  By default the rack engages
as near as possible to its midpoint while forming a correct mesh.
Adding LEFT or RIGHT to the rack's anchor selects engagement near the specified end,
and in this case, `rack_inset=` controls the number of teeth inward to shift
from the very end.

The thickness of gears inherits but if you create gears with differing thickness they
will align on their centers by default.  You can give `anchor=TOP` or `anchor=BOT` to
align the child at the top or bottom face respectively (side faces for racks).  For racks, whose native position
is different you can also give FWD or BACK to align the rack front or back side with the top or bottom of the pinion.
For more control over positioning you can use the `shift=` parameter, which adjusts the position of the child
spur gear or rack perpendicular to the gear's face.  This adjustment is relative to the alignment
you specify using the gear's anchor parameter.  For helical gears, shifting the gear also
requires adjusting its rotation for proper tooth mesh, so you cannot make this adjustment with
a direct translation in those cases.  Herringbone gears and skew helicals require center alignment.

Worm drive pairs inherit the shared worm diameter, worm starts, pressure angle and for
globoids, the teeth counts and working length.  They can be nested in either order and
the child is automatically rotated 90° to create the proper mesh.  The child
cannot have any anchor but CENTER.  The engagement point is determined by `angle` or `dir=`.
You can shift the child in a a cylindrical worm drive using the `shift=` parameter, which
moves the child in the direction of the worm's shaft.

For worm face drive in either order inheritance propagates the necessary parameters.
The engagement point on the parent is determined by `angle` or `dir=`.
You can use `shift=` to shift the child in the direction of the worm's shaft.
A worm face gear can engage with the worm in four positions, given that the shaft offset is fixed. To flip the worm to the lower position change
to `left_handed=true`.  To control sideways position of the worm use `worm_face_pos=LEFT` or `worm_face_pos=RIGHT` (the default).

A crown gear parent uses `angle` to choose the spur gear location around its toothed ring.
The spur gear is positioned with its top face pointed radially outward.  With a spur gear parent
and a crown child, `crown_pos=DOWN` or `UP` selects whether the crown center extends
down toward the spur gear's Z- axis or UP towards Z+.  Crown gears require mating spur
gears with zero helical angle.  A spur gear child inherits its thickness from
the crown face; a child crown inherits its face width from the spur gear's thickness.
The spur gear is centered on the face width of the crown gear by default.  You can
give `shift=` to move the child gear radially outwoard relative to the parent gear.

Bevel gears inherit tooth counts, `shaft_angle`, `face_width`, `spiral`, and `cutter_radius`,
and take opposite handedness and opposite profile shift. Backing, bore, and body thickness are not inherited.
The `angle` parameter to `attach_gear()` selects the position where the gears mate;
the `drive_angle` and `shaft_angle` parameters specify the angle between the shafts of
the two bevel gears.  A bevel child accepts only the default "pitchbase" anchor.

Motion of the top level parent provided by [`gear_spin()`](#module-gear_spin) (or for racks, [`gear_travel()`](#module-gear_travel)) propagates
through the entire gear chain automatically.  You can animate the entire assembly by simply
changing the top level parameter.  Each gear and its regular attachments will move
in accordance with the driven gear motion.  If a gear in the chain meets a previous gear, it is your
responsibility to ensure that it meshes correctly.
If you apply `gear_spin` to any child the spin applies on top of the above positioning,
which will lead to an incorrect mesh if your spin is not an even multiple of a tooth angle.

When you provide multiple angles or directions the `$idx` variable indexes them in the
order you give them, and `$ang` also provides the angle, or for racks, `$pos` provides
the position.

Several variables starting with `$gear` are provided inside the child gear that you
create using `attach_gear()`.  The `$gear_contact_dir` and `$gear_contact_angle`
variables give the direction and angle to the nominal engagement point
to the parent in the current child reference frame (which will change as the child rotates).
For external spur pairs it points toward the parent shaft.  For a pinion inside a parent ring
it points outward toward the ring teeth.  Actual tooth contact moves as the gears turn, so
this does not identify the actual point of contact.
For a rack the direction is the toothed-side, UP (Z+) for 3D racks and BACK (Y+) for 2D racks.  A root gear has no parent engagement
and reports undef.

You can also extract the gear ratio.  For a rotational input, `$gear_ratio` is the
(output angle)/(input angle) and `$gear_travel_ratio` is (output distance)/(input angle).
For a travel input, `$gear_ratio` is (output angle)/(input distance) and
`$gear_travel_ratio` is (output distance)/(input distance).  The angles are measured
in degrees and the distances in model units.  A rack has zero angular gain and a rotating
gear has zero travel distance.  When the direction reverses the ratio will be negative.

For placing gear shafts or shaft holes with automatically generated gears, you can use
`$gear_chain_locs` and `$gear_chain_axes`.  The first one contains the locations of
the gear centers in the gear chain, starting at the root gear and working up to the current gear.
For racks it gives the pitch-line origin. The second gives shaft-axis unit vectors
in the same order, or undef for racks. Both lists use the current child frame.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`angle`              | Placement angle in degrees, or a list of angles. Default: 0 for a non-rack parent when `dir` is omitted.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`phase`              | Zero-drive angular orientation, in degrees, of the attached rotary gear's ordinary-child frame in the stationary assembly reference.  Scalar or one value per placement. Does not rotate the teeth or affect meshing. Default: preserve the existing child frame.
`dir`                | One 2D/3D direction vector, or a list of direction vectors, in the parent's stationary XY plane. Magnitude is ignored.
`pos`                | Child gear mounting position along a parent rack's X axis (scalar or list). Default: 0
`shift`              | Signed distance to shift child gear or worm along the parent shaft for parallel 3D spur and ring gear pairs, along the pinion shaft for a 3D rack and pinion pair or for cylindrical worms or worm face gears. Default: 0
`rack_inset`         | Nonnegative integer pitch count added inward from the most extreme mesh-compatible position at a child rack placed with LEFT or RIGHT. Default: 1
`crown_pos`          | UP or DOWN in the spur parent's shaft frame, selecting where a child crown extends. Only for spur parent with crown child. Default: DOWN
`worm_face_pos`      | RIGHT or LEFT, selects the offset side for a worm-face child of a cylindrical worm.  Default: RIGHT.

**Side Effects:** 

- `$idx` is set to the zero-based placement index for each child copy.
- `$ang` is set to the resolved placement angle, or undef for a rack parent.
- `$pos` is set to the along-rack mounting position or the specified worm-face axial position; otherwise undef.
- Sets internal variables requesting mating placement and gear inheritance.
- `$gear_rotation` is set inside the child gear to the total gear rotation of a rotating gear resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_angle_offset` is set inside the child gear to its angular tooth-alignment offset in degrees, including meshing alignment and local `gear_spin`.
- `$gear_angle_offset` includes the offset relative to any explicitly selected `phase=` child frame.
- `$gear_ratio` is set inside the child gear to the signed angular gain: (output degrees)/(input degrees) for rotational input, or (output degrees)/(input travel) for travel input in model units.
- `$gear_travel` is set inside the child rack to the displacement in model units of the rack resulting from [`gear_spin()`](#module-gear_spin) or [`gear_travel()`](#module-gear_travel) applied to the gear chain root.
- `$gear_travel_offset` is set inside the child rack to the local `gear_travel`, in model units.
- `$gear_travel_ratio` is set inside the child rack to signed linear gain: (out travel)/(input rotation) for rotational input, or (output travel)/(input travel) for travel input.
- `$gear_input` is set inside the child gear to "rotation" (degrees), "travel" (model units), or undef for an undriven chain.
- `$gear_contact_dir` is set inside the child gear to the nominal engagement direction with the parent in the current child frame.
- `$gear_contact_angle` is set inside the child gear to the corresponding engagement angle in degrees in the current child frame.
- `$gear_chain_locs` is set inside the child gear to a list of gear center coordinates (pitch-line origins for racks) in the current child frame, with the root gear first and the current gear last.
- `$gear_chain_axes` is set inside the child gear to a list of shaft-axis unit vectors (`undef` for racks) in the current child frame, with the root gear first and the current gear last.

**Example 1:** Three attached spur gears with different sizes using `$idx`.

<img align="left" alt="attach\_gear() Example 1" src="images/gears/attach_gear.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_spin(360*$t)  // For animation
    color_this("lightblue")
    spur_gear2d(mod=2,teeth=24)
      attach_gear([0,120,240])
        spur_gear2d(teeth=16+5*$idx);

<br clear="all" /><br/>

**Example 2:** Attach a rack to a spur gear, starting at the left edge of the rack (relative to the rack, so it looks like the right below)

<img align="left" alt="attach\_gear() Example 2" src="images/gears/attach_gear_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_spin(-90*$t)  // For animation
    color_this("lightblue")
    spur_gear2d(mod=2,teeth=14)
      attach_gear(90,rack_inset=2)
        rack2d(teeth=15,anchor=LEFT);

<br clear="all" /><br/>

**Example 3:** A rack drives two stationary-axis pinions.

<img align="left" alt="attach\_gear() Example 3" src="images/gears/attach_gear_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    rack2d(mod=4,teeth=20,spin=-45)
        attach_gear(pos=[-45,45])
          spur_gear2d(teeth=14);

<br clear="all" /><br/>

**Example 4:** A matched bevel child inherits its pair definition.

<img align="left" alt="attach\_gear() Example 4" src="images/gears/attach_gear_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    bevel_gear(mod=2,teeth=20,mate_teeth=30,face_width=6)
        recolor("lightblue")attach_gear(90) bevel_gear();

<br clear="all" /><br/>

**Example 5:** An internal-like bevel pair

<img align="left" alt="attach\_gear() Example 5" src="images/gears/attach_gear_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_spin(30*sin(360*$t))
       bevel_gear(mod=2,teeth=35,mate_teeth=15,shaft_angle=135,
                  face_width=5,spiral=35,backing=4,backlash=.2)
         color_this("lightblue")
         attach_gear(90) bevel_gear(backing=4,backlash=.2);

<br clear="all" /><br/>

**Example 6:** A crown child extending toward the spur's positive shaft end.

<img align="left" alt="attach\_gear() Example 6" src="images/gears/attach_gear_6.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_spin(360*$t)
    spur_gear(mod=2,teeth=20,thickness=6)
        recolor("lightblue")
        attach_gear(90,crown_pos=UP) crown_gear(teeth=40);

<br clear="all" /><br/>

**Example 7:** Place a helical child 4 units below the top of its parent

<img align="left" alt="attach\_gear() Example 7" src="images/gears/attach_gear_7.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64;
    spur_gear(mod=2,teeth=24,thickness=28,helical=25,backlash=.1,slices=24)
        attach_gear(25,shift=-4)
            recolor("lightblue") spur_gear(teeth=36,thickness=14,anchor=TOP,backlash=.1,slices=36);

**Example 8:** A two-level compound train changes tooth size on the common shaft before driving its next mate.

<img align="left" alt="attach\_gear() Example 8" src="images/gears/attach_gear_8.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=36;
    gear_spin(30*$t)
    spur_gear(mod=2,teeth=24,thickness=6,shaft_diam=4)
        attach_gear(0)
            recolor("lightblue") spur_gear(teeth=36,shaft_diam=4)
                attach(TOP,BOT)
                    recolor("orange") spur_gear(mod=1,teeth=18,thickness=5,shaft_diam=4)
                        attach_gear(90)
                            recolor("gold") spur_gear(teeth=36,shaft_diam=4);

**Example 9:** A crossed-helical input drives a coaxial cylindrical worm and a second compound spur stage.

<img align="left" alt="attach\_gear() Example 9" src="images/gears/attach_gear_9.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48; $gear_steps=12;
    gear_spin(90*sin(360*$t))
    spur_gear(mod=1,teeth=24,thickness=8,helical=20,profile_shift=0,backlash=.1,slices=24)
        attach_gear(0)
            recolor("lightblue") spur_gear(teeth=36,helical=30,profile_shift=0,backlash=.1,slices=32)
                attach(TOP,BOT)
                    recolor("gold") worm(mod=1,d=14,l=38,starts=3)
                        attach_gear(dir=FRONT)
                            recolor("orange") worm_gear(teeth=30,thickness=6,backlash=.1,slices=8)
                                attach(TOP,BOT)
                                    recolor("lightgreen") spur_gear(mod=1,teeth=20,thickness=4,helical=0)
                                        attach_gear(25)
                                            recolor("pink") spur_gear(teeth=40)
                                               echo($gear_ratio);   // Prints 0.03333333

**Example 10:** An asymmetric globoid stage followed by a two-level helical output with axial clearance.

<img align="left" alt="attach\_gear() Example 10" src="images/gears/attach_gear_10.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48;
    gear_spin(90*sin(360*$t))
    globoid_worm(mod=2,d=24,l=35,mate_teeth=55,starts=5,pressure_angle=[45,5],
                 rounding=.2,mesh_tol=.08)
        attach_gear(dir=FRONT)
            recolor("lightblue") globoid_worm_gear(thickness=12,backlash=.15,rounding=.2,mesh_tol=.08)
                attach(TOP,BOT)
                    // The compound is a new tooth family: give its scalar pressure angle explicitly.
                    recolor("orange") spur_gear(mod=1,teeth=24,thickness=6,pressure_angle=20,
                                             helical=20,profile_shift=0,backlash=.1,slices=20)
                        attach_gear(-25,shift=3)
                            recolor("gold") spur_gear(teeth=36,helical=-20,profile_shift=0,backlash=.1,slices=24);

**Example 11:** The left hand image shows a worm face gear attached with `worm_face_pos=LEFT` and the right hand image shows `worm_face_pos=RIGHT` (the default).

<img align="left" alt="attach\_gear() Example 11" src="images/gears/attach_gear_11.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    xcopies(n=2,spacing=330)
       worm(mod=3,worm_diam=45,worm_length=85)
           attach_gear(dir=BACK,worm_face_pos=$idx ? LEFT:RIGHT) recolor("lightblue")
               worm_face_gear(teeth=47,shaft_offset=58);

**Example 12:** A skew rack starts near the LEFT end.

<img align="left" alt="attach\_gear() Example 12" src="images/gears/attach_gear_12.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_spin(-30*(1-cos(360*$t)))
        spur_gear(mod=2,teeth=24,thickness=10,helical=17.5,backlash=.15,slices=32)
            attach_gear(90,rack_inset=2)
                recolor("lightblue") rack(teeth=12,thickness=10,helical=22.5,anchor=LEFT,backlash=.15);

**Example 13:** A pinion rolling along a fixed rack is created by canceling the rack travel with an opposite movement

<img align="left" alt="attach\_gear() Example 13" src="images/gears/attach_gear_13.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    travel=12*sin(360*$t);
    left(travel) gear_travel(travel)
        rack2d(mod=1.5,teeth=32)
            attach_gear(pos=0)
                recolor("lightblue") spur_gear2d(teeth=20,profile_shift=0) {
                    // Ordinary children of this automatically driven pinion follow its rotation.
                    color("red") right(6) circle(d=3,$fn=16);
                }

**Example 14:** The same method creates a pinion rolling around a fixed spur gear.

<img align="left" alt="attach\_gear() Example 14" src="images/gears/attach_gear_14.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    spin=30;
    zrot(-spin) gear_spin(spin)
        spur_gear2d(mod=1.5,teeth=36) {
            recolor("black") right(8) circle(d=3,$fn=16);
            attach_gear(0)
                recolor("lightblue") spur_gear2d(teeth=18,profile_shift=0) {
                    color("red") right(5) circle(d=2.5,$fn=16);
                }
        }

**Example 15:** Planetary gear with fixed carrier, built from ring inward.  Helical angle is handled automatically.

<img align="left" alt="attach\_gear() Example 15" src="images/gears/attach_gear_15.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=1;
    helical=25;
    spin = 10;
    gear_data = planetary_gears(mod=mod, n=4, max_teeth=82, sun_ring=3, helical=helical);
    gear_spin(spin)
    ring_gear(mod=mod, teeth=gear_data[1][1], profile_shift=gear_data[1][2], helical=helical, backing=2)
      attach_gear(gear_data[2][5])
        color_this("red")
        spur_gear(teeth=gear_data[2][1], profile_shift=gear_data[2][2])
          if ($idx==0)
            attach_gear(180)
              spur_gear(teeth=gear_data[0][1], profile_shift=gear_data[0][2]);

**Example 16:** Planetary gear with fixed sun: build from the sun to the ring and counter-rotate the whole assembly to zero out the sun's rotation

<img align="left" alt="attach\_gear() Example 16" src="images/gears/attach_gear_16.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_data = planetary_gears(mod=1, n=3, max_teeth=28, ring_carrier=1.341);
    spin = 30;
    zrot(-spin) gear_spin(spin)
    spur_gear2d(mod=1, teeth=gear_data[0][1], profile_shift=gear_data[0][2])   //sun
      attach_gear(gear_data[2][5])
        color_this("green")
        spur_gear2d(teeth=gear_data[2][1],profile_shift=gear_data[2][2])
          if($idx==0)
            attach_gear(180)ring_gear2d(teeth=gear_data[1][1], profile_shift=gear_data[1][2],backing=2);

**Example 17:** Planetary gear with fixed ring: build from the ring inward and counter-rotate to zero out the ring's rotation.

<img align="left" alt="attach\_gear() Example 17" src="images/gears/attach_gear_17.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    mod=1;
    gear_data = planetary_gears(mod=mod, n=5, max_teeth=70, sun_carrier=3.6);
    spin=20;
    zrot(-spin) gear_spin(spin)
    ring_gear2d(mod=mod, teeth=gear_data[1][1], profile_shift=gear_data[1][2], backing=2)
      attach_gear(gear_data[2][5])
        color_this("purple")
        spur_gear2d(teeth=gear_data[2][1], profile_shift=gear_data[2][2])
          if ($idx==0)
            attach_gear(180)
              spur_gear2d(teeth=gear_data[0][1], profile_shift=gear_data[0][2]);

**Example 18:** Two gear-cam cartridges with different phases.  Undoing the cartridge's in-plane rotation keeps the follower and guides parallel to the stationary mounting axes.

<img align="left" alt="attach\_gear() Example 18" src="images/gears/attach_gear_18.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=64;
    $gear_steps=20;
    $backlash=0.15;
    input_angle=540*$t;
    installed_phase=[-5,85];
    cam_radius=10;
    eccentricity=5;
    gear_spin(input_angle)
      recolor("gold")
      spur_gear(mod=2,teeth=24,thickness=6)
        attach_gear([0,180],phase=installed_phase)
        let(cartridge_index=$idx)
        recolor("cornflowerblue")
        spur_gear(teeth=36,thickness=6) {
            align(TOP)
            recolor("mediumseagreen")
            spur_gear(mod=1.5,teeth=18,thickness=6) {
                // Components of the manufactured cartridge, all in its rotating frame.
                align(TOP) recolor("dimgray") cuboid([10,7,6])
                  align(TOP) right(eccentricity)
                      recolor("darkorange")
                        cyl(r=cam_radius,h=4){
                          align(TOP,RIGHT,inset=2)
                        recolor("crimson") cyl(d=2.5,h=2);
                      }
                // Move the guide in Y as the eccentric cam turns, but NEVER rotate
                // the stationary guide rails with the cartridge. Because these
                // parts are here, the gear's attachment determines their X center.
                let(cam_angle=installed_phase[cartridge_index]+$gear_rotation,
                    cam_top=cam_radius+eccentricity*sin(cam_angle))
                  up(11)zrot(-cam_angle) {
                     back(cam_top) recolor("slategray") {
                           cuboid([30,4,4],anchor=FWD);
                           cuboid([4,24,4],anchor=FWD);
                     }
                     xcopies(spacing=17*2)
                        back(25)
                            recolor("silver") cuboid([3,36,3],anchor=CTR);
                }
            }
        }

---

### Module: gear\_spin()

**Synopsis:** Drives a rotary gear chain by an angle.

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [gear\_travel()](#module-gear_travel), [attach\_gear()](#module-attach_gear)

**Usage:** 

- gear_spin(angle) gear_1() attach_gear() gear_2() ...

**Description:** 

Supplies a rotary input for the assembly. Normally, the first gear turns by this angle and passes motion through [`attach_gear()`](#module-attach_gear).
Before constructing the first gear, [`gear_motion()`](#function-gear_motion) can capture the input for a carrier, and [`gear_shaft()`](#module-gear_shaft) can select a different
motion for that first gear. For example, the central gear can stay fixed while its carrier follows the input.
Ordinary geometry directly beneath this module is not rotated; it is a motion source, not a replacement for zrot().
The root's `anchor`, `spin`, and `orient` place its reference frame normally.  Adding another `gear_spin()` or a [`gear_travel()`](#module-gear_travel) into
the gear chain is not permitted.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`angle`              | Angle to rotate the gear

**Side Effects:** 

- Sets internal variables requesting rotational drive for the root gear.

**Example 1:** The central gear is driven and transfers it's motion to the child

<img align="left" alt="gear\_spin() Example 1" src="images/gears/gear_spin.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_spin(360*$t)
        spur_gear2d(mod=2,teeth=12) {
            color("red") right(6) circle(d=3,$fn=16);
            attach_gear(0) spur_gear2d(teeth=12)
                color("blue") right(6) circle(d=3,$fn=16);
         }

<br clear="all" /><br/>

---

### Module: gear\_travel()

**Synopsis:** Drives a rack driven gear chain by a linear displacement.

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [gear\_spin()](#module-gear_spin), [attach\_gear()](#module-attach_gear)

**Usage:** 

- gear_travel(distance) rack() attach_gear() gear() ...

**Description:** 

Applies translation to its child rack.  This translation propagates through a chain of gears constrcuted with tested [`attach_gear()`](#module-attach_gear) invocations.
Child gears placed with [`attach_gear()`](#module-attach_gear) remain at their mounting locations and rotate according to the rack travel.
Adding another `gear_travel()` or a [`gear_spin()`](#module-gear_spin) into the gear chain is not permitted.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`distance`           | Mechanical displacement in model units.

**Side Effects:** 

- Sets internal variables requesting linear drive for the root rack.

**Example 1:** A sliding rack drives a fixed-axis pinion.

<img align="left" alt="gear\_travel() Example 1" src="images/gears/gear_travel.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    gear_travel(30*sin(360*$t))
        rack2d(mod=4,teeth=12)
            attach_gear(pos=0) spur_gear2d(teeth=10);

<br clear="all" /><br/>

---

### Module: gear\_carrier\_frame()

**Synopsis:** Establishes a rotating support for a parallel-axis gear branch.

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [attach\_gear()](#module-attach_gear), [gear\_spin()](#module-gear_spin), [planetary\_gears()](#function-planetary_gears), [stepped\_planetary()](#function-stepped_planetary)

**Usage:** 

- PARENT_GEAR gear_carrier_frame(ratio) CHILDREN;
- PARENT_GEAR gear_carrier_frame(0) CHILDREN;   // Stationary carrier

**Usage:** Carrier motion from another shaft in the same drive

- PARENT_GEAR gear_carrier_frame(motion) CHILDREN;

**Description:** 

Builds a rotating gear support either as a rotational gain from the parent gear or using a precalculated gear motion from [`gear_motion()`](#function-gear_motion).
When you give a ratio value the carrier rotation is the parent rotation divided by the specified value.
A positional motion record from [`gear_motion()`](#function-gear_motion) follows another shaft; a positional 0 holds the carrier stationary.  This is useful for planetary gear assemblies or other
assemblies where a gear rotates around another gear instead of rotating on a fixed shaft.

The carrier's `gearspin=0` X+ and Y+ axes are aligned with the parent's starting reference frame, so attached gears use those axes for placement.
Non-gear objects inside the frame move with the carrier.  Use [`gear_exit_carrier()`](#module-gear_exit_carrier) at a central output to leave the carrier and resume a fixed-axis gear train.

The supported parent is a spur or ring. Automatic mates within the moving branch must have parallel axes, and
gear stacking must be coaxial.
Place this module directly under its gear.
Nested moving carrier frames, racks in the planetary branch, bevel/crossed-axis planets, and an independently
driven carrier with a separate root input are not supported.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`ratio`              / `motion`             | If a ration, (parent rotation)/(carrier rotation).  If zero then fixed motion.  Or give a motion from [`gear_motion()`](#function-gear_motion).

**Side Effects:** 

- `$gear_rotation` is set to carrier angular displacement in degrees inside the frame.
- `$gear_ratio` is set to carrier angular gain: degrees per degree of rotational input, or degrees per model-unit travel input.
- `$gear_angle_offset` is set to zero in the tooth-aligned carrier frame.
- `$gear_input` retains the original chain input kind.
- `$gear_contact_dir` and `$gear_contact_angle` are re-expressed in the carrier frame.
- `$gear_chain_locs` and `$gear_chain_axes` are re-expressed in the carrier frame; no gear is added to their histories.

**Example 1:** A moving arm traces an ellipse.

<img align="left" alt="gear\_carrier\_frame() Example 1" src="images/gears/gear_carrier_frame.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48;  $gear_steps=8;
    pen_radius=20; mod=6;
    spacing=gear_dist(mod=mod,teeth1=12,teeth2=6);
    arm_points=[[0,0],[spacing/2,-0.65*spacing-4],[spacing,0]];
    major=spacing+pen_radius;
    minor=spacing-pen_radius;
    assert(minor>0,"\nKeep the pen offset shorter than the arm");
    up(10) recolor("lightgray")
      linear_extrude(height=1) stroke(ellipse([major,minor]),closed=true);
    gear_spin(720*$t)
    spur_gear(mod=mod,teeth=12,thickness=6,helical=0)
        gear_carrier_frame(2) {
            recolor("slategray")down(5) linear_extrude(height=4,center=true)stroke(arm_points, width=8);
            attach_gear(0)
            recolor("mediumseagreen")
            spur_gear(teeth=6,thickness=6){
                up(5) recolor("darkorange") cyl(d=10,h=4);
                up(7) right(pen_radius/2) recolor("darkorange")
                    cuboid([pen_radius+6,5,3]);
                up(9) right(pen_radius) recolor("crimson") cyl(d=3,h=6);
            }
        }

**Example 2:** The teal blue input gear and connected shaft drives the carrier with its six purple gears, while a gear train reverses the drive direction and then drives the ring gear in the opposite direction.  The planetary assembly thus receives two different inputs, one on the ring and one on the carrier, and produces output on the red sun gear.  The construction proceeds from the input gear, through the reversal gear chain, to the ring, the planets, and then the sun, with the sun ready to pass its output on to further gears.  The gear ratio of 6 is calculated and displayed.

<img align="left" alt="gear\_carrier\_frame() Example 2" src="images/gears/gear_carrier_frame_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48; $gear_steps=12; $backlash=0.1;
    drive_teeth=18; upper_teeth=24; idler_teeth=12; planet_mod=1.08;
    train_mod=9/gear_dist(mod=1,teeth1=upper_teeth,teeth2=idler_teeth);
    sun_teeth=24; planet_teeth=18; ring_teeth=60;
    planet_angles=[0,60,120,180,240,300];
    orbit=gear_dist(mod=planet_mod,teeth1=sun_teeth,teeth2=planet_teeth);
    pin_r=outer_radius(mod=planet_mod,teeth=ring_teeth,internal=true)+1;
    sun_color = "#D95C5C";ring_color = "#70B85A";drive_color = "#48C8E8";planet_color = "#9B70C0";
    gear_spin(60*$t) recolor(drive_color)
      spur_gear(mod=1,teeth=drive_teeth,thickness=4) {   // Drive gear
        align(TOP) cyl(d=4,h=25);
        let(carrier_motion=gear_motion())
        attach_gear(0)
          recolor("orange") spur_gear(teeth=drive_teeth)
            align(TOP) cyl(d=4,h=4)
            align(TOP) spur_gear(mod=train_mod,teeth=upper_teeth)
            attach_gear(180) recolor("yellow") spur_gear(teeth=idler_teeth)
            attach_gear(180) recolor(ring_color) spur_gear(teeth=upper_teeth,shaft_diam=6) {
               align(TOP) tube(od=8,wall=1,h=11)
               align(TOP){
                 tube(od=10,wall=2,h=2)
                   zrot_copies([for(a=planet_angles) a+30]) {
                      attach(RIGHT,LEFT,overlap=2) cuboid([pin_r-3,2,2]);
                      right(pin_r) down(1) cyl(d=2,h=12,anchor=BOT);
                   }
               }
               up(24)  // Up to ring gear layer
                  ring_gear(mod=planet_mod,teeth=ring_teeth,backing=2)
                    gear_carrier_frame(carrier_motion) {
                      // Create carrier frame arms
                      recolor(drive_color) {
                        down(6) cyl(d=8,h=2);
                        down(3)
                          zrot_copies(planet_angles)
                            right(orbit) cyl(d=3,h=8)
                            align(LEFT,BOT,overlap=2) cuboid([orbit,2,2]);
                      }
                      // Create planet gears
                      attach_gear(planet_angles)
                         recolor(planet_color) spur_gear(teeth=planet_teeth,shaft_diam=3.6)
                           if($idx==0) attach_gear(180)
                              // Create sun gear
                              recolor(sun_color)
                                spur_gear(teeth=sun_teeth) {
                                   echo(gear_ratio=$gear_ratio);
                                   align(BOT,RIGHT,inset=3) recolor("white") cyl(d=2,h=1/2);
                                }
                    }
            }
      }

---

### Module: gear\_exit\_carrier()

**Synopsis:** Takes a central output from a carrier branch into a fixed-axis gear train.

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [gear\_carrier\_frame()](#module-gear_carrier_frame), [gear\_motion()](#function-gear_motion), [gear\_shaft()](#module-gear_shaft), [attach\_gear()](#module-attach_gear)

**Usage:** 

- OUTPUT_GEAR gear_exit_carrier() CHILDREN;

**Description:** 

Continues a central carrier-branch output as a fixed-axis shaft, retaining its rotation.
Its ordinary children turn with the shaft, and subsequent [`attach_gear()`](#module-attach_gear) placements use
the stationary center as mounting reference.
Call it directly beneath the central output gear.

**Side Effects:** 

- Leaves the current carrier context while retaining shaft motion, gain, tooth alignment, and spatial histories.

---

### Module: gear\_shaft()

**Synopsis:** Establishes a separate coaxial shaft with a specified motion.

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [gear\_motion()](#function-gear_motion), [gear\_carrier\_frame()](#module-gear_carrier_frame), [gear\_exit\_carrier()](#module-gear_exit_carrier)

**Usage:** 

- PARENT_GEAR gear_shaft([motion]) CHILD_GEAR();

**Usage:** Start with a stationary or motion-connected shaft

- gear_spin(angle) gear_shaft([motion]) FIRST_GEAR();

**Description:** 

Starts a separate coaxial shaft for the following gear. By default, the new shaft stays stationary even when the enclosing gear turns.
To make it follow another shaft, give a previous gear rotation from [`gear_motion()`](#function-gear_motion).
The selected motion replaces rather than adds to inherited motion.
The new shaft has zero initial tooth phase and its gear begins a new tree.
Supply the new gear's tooth size explicitly.
Construct the new gear directly beneath this module. From a carrier branch, first use [`gear_exit_carrier()`](#module-gear_exit_carrier).
The new coaxial spur/ring shaft inherits the original drive input and mounting frame.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`motion`             | Motion returned by [`gear_motion()`](#function-gear_motion), or 0 for a stationary shaft. Default: 0

**Side Effects:** 

- Starts a separate shaft context without changing the original drive identity or gain units.
- Resets inherited tooth dimensions, initial phase, and spatial histories for the next gear.

**Example 1:** Without `gear_shaft()` (left) both gears turn together as a stacked unit. With `gear_shaft()` (right) the upper gear stays fixed while the lower gear turns.

<img align="left" alt="gear\_shaft() Example 1" src="images/gears/gear_shaft.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48; $gear_steps=12; $backlash=0.1;
    xdistribute(32) {
        gear_spin(360*$t)
        spur_gear(mod=2,teeth=12,thickness=4) {
            align(TOP,RIGHT) recolor("crimson") cyl(d=2,h=1);
            align(TOP) recolor("mediumseagreen")
            spur_gear(mod=2,teeth=10,thickness=4)
                align(TOP,RIGHT,inset=3) recolor("crimson") cyl(d=2,h=1);
        }
        gear_spin(360*$t)
        spur_gear(mod=2,teeth=12,thickness=4) {
            align(TOP,RIGHT) recolor("crimson") cyl(d=2,h=1);
            gear_shaft()
            align(TOP) recolor("mediumseagreen")
            spur_gear(mod=2,teeth=10,thickness=4)
                align(TOP,RIGHT,inset=3) recolor("crimson") cyl(d=2,h=1);
        }
    }

**Example 2:** Without `gear_shaft()` (left) the two gears rotate together as a unit. With `gear_shaft()` (right) the central gear stays fixed and the equal-sized planet turns twice for each arm revolution.

<img align="left" alt="gear\_shaft() Example 2" src="images/gears/gear_shaft_2.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $fn=48; $gear_steps=12;
    spacing=gear_dist(mod=2,teeth1=12,teeth2=12);
    xdistribute(55) {
        gear_spin(360*$t)
        let(arm_motion=gear_motion())
        spur_gear2d(mod=2,teeth=12)
            gear_carrier_frame(motion=arm_motion) {
                attach_gear(0)
                    recolor("mediumseagreen") spur_gear2d(teeth=12)
                        right(7) recolor("crimson") circle(d=2);
                stroke([[0,0],[spacing,0]],width=2,color="royalblue");
            }
        gear_spin(360*$t)
        let(arm_motion=gear_motion())
        gear_shaft()
        spur_gear2d(mod=2,teeth=12)
            gear_carrier_frame(motion=arm_motion) {
                attach_gear(0)
                    recolor("mediumseagreen") spur_gear2d(teeth=12)
                        right(7) recolor("crimson") circle(d=2);
                stroke([[0,0],[spacing,0]],width=2,color="royalblue");
            }
     }

---

### Function: gear\_motion()

**Synopsis:** Captures a shaft's motion for another shaft or a carrier.

**Topics:** [Gears](Topics#gears), [Attachments](Topics#attachments)

**See Also:** [gear\_shaft()](#module-gear_shaft), [gear\_carrier\_frame()](#module-gear_carrier_frame), [gear\_exit\_carrier()](#module-gear_exit_carrier), [gear\_spin()](#module-gear_spin)

**Usage:** 

- motion = gear_motion();

**Description:** 

Returns the current shaft's rotation so another shaft or carrier can follow it.
Before the first gear inside [`gear_spin()`](#module-gear_spin), it returns that input rotation.   Use the returned data object as input to  [`gear_shaft()`](#module-gear_shaft) or [`gear_carrier_frame()`](#module-gear_carrier_frame).
Capture it with let() inside the source gear's scope, as subsequent scopes will change the motion.

---

## Section: Computing Gear Dimensions

These functions provide gear dimensions and mating distances. Use [`outer_radius()`](#function-outer_radius)
for the tooth-tip envelope and [`pitch_radius()`](#function-pitch_radius) for the reference pitch circle.
For mating placement, use [`gear_dist()`](#function-gear_dist), [`gear_dist_skew()`](#function-gear_dist_skew), [`worm_dist()`](#function-worm_dist),
or [`globoid_worm_dist()`](#function-globoid_worm_dist) as appropriate.

### Function: circular\_pitch()

**Synopsis:** Returns tooth size expressed as "circular pitch".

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
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.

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

**Synopsis:** Returns tooth size expressed as "diametral pitch".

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
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.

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
diameter of a straight-tooth gear divided by its tooth count. For example, a straight-tooth gear with a pitch
diameter of 40 mm and 20 teeth has a module of 2 mm. For `circ_pitch` and `mod` this
calculation preserves the model's length unit. Diametral pitch is based on inches, so
the module is returned in millimeters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.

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

Calculates the reference pitch radius. Unshifted external gears with parallel axes
mesh at the sum of their pitch radii; an unshifted ring/pinion pair uses the difference.
Use [`gear_dist()`](#function-gear_dist) for placement with profile shift or spacing backlash.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | The number of teeth on the gear.
`helical`            | The helical angle (from vertical) of the teeth on the gear.  Default: 0

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.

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
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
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

Calculates the actual radius of the roots of the teeth.  The root radius is usually given as a straight forward calculation, but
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
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
`profile_shift`      | Profile shift factor x.  Default: "auto"
`pressure_angle`     | Pressure angle.  Default: 20
`clearance`          | If given, sets the clearance between meshing teeth.  Default: module/4
`backlash`           | Tooth-thinning backlash of the gear whose root is measured; use the same value as in the gear constructor. Default: $backlash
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

- value = bevel_pitch_angle(teeth, mate_teeth, [drive_angle|shaft_angle=]);

**Description:** 

Returns the pitch cone angle for a bevel gear with a given number of teeth, designed
for a mate with a possibly different tooth count, and with the specified shaft angle between the gears.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth that this gear has.
`mate_teeth`         | Number of teeth that the matching gear has.
`drive_angle`        / `shaft_angle`        | Angle between the shafts.  Default: 90.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    ang = bevel_pitch_angle(teeth=18, mate_teeth=30);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="bevel\_pitch\_angle() Example 2" src="images/gears/bevel_pitch_angle_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    t1 = 13; t2 = 19; pitch=5;
    pang = bevel_pitch_angle(teeth=t1, mate_teeth=t2);
    zrot_copies([0,pang])
       stroke([[0,0,0], [0,-20,0]],width=0.3,color="black");
    stroke(arc(n=10,r=3, angle=[270,270+pang]),width=0.3);
    #bevel_gear(
        circ_pitch=5, teeth=t1, mate_teeth=t2,
        spiral=0, cutter_radius=1000,
        slices=12, anchor="apex", orient=BACK
    );

---

### Function: gear\_dist()

**Synopsis:** Returns the distance between two gear centers for spur gears or parallel axis helical gears.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [pitch\_radius()](#function-pitch_radius), [outer\_radius()](#function-outer_radius)

**Usage:** As a Function

- value = gear_dist(mod=|circ_pitch=|diam_pitch=, teeth1, teeth2, [helical], [profile_shift1], [profile_shift2], [internal1=], [internal2=], [pressure_angle=], [backlash=]);

**Description:** 

Calculate the distance between the centers of two spur gears or helical gears with parallel axes,
taking into account profile shifting and helical angle.  You can give the helical angle as either positive or negative.
If you set one of the tooth counts to zero then that gear is treated as a rack and the distance returned is the
distance between the rack's pitch line and the gear's center.  If you set internal1 or internal2 to true then the
specified gear is a ring gear;  the returned distance is still the distance between the centers of the gears.
For a regular gear and ring gear to be compatible the ring gear must have more teeth and at least as much profile shift
as the regular gear.  Ring gear profile shifts default to zero.  Spur gears have automatic profile shifting that may
give a nonzero value by default.

The backlash parameter computes the distance offset that produces a total backlash of `2*backlash` in the
two gear mesh system.  This is equivalent to giving the same backlash argument to both gears.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth1`             | Total number of teeth in the first gear.  If given 0, we assume this is a rack or worm.
`teeth2`             | Total number of teeth in the second gear.  If given 0, we assume this is a rack or worm.
`helical`            | The value of the helical angle (from vertical) of the teeth on the two gears (either sign).  Default: 0
`profile_shift1`     | Profile shift for gear 1.  Default: 0  if `internal1=true`, otherwise "auto".
`profile_shift2`     | Profile shift for gear 2.  Default: 0  if `internal2=true`, otherwise "auto".

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | The module of the gear (pitch diameter / teeth)
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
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
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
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

Compute the corrected skew angle between the axes of two profile shifted helical gears.  When profile shifting is zero, or when one of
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

**Example 1:** These gears are auto profile shifted and as a result, do not mesh at the sum of their helical angles, but at 2.5° more.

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
`diam_pitch`         | The diametral pitch, or number of teeth per inch of pitch diameter.  The diametral pitch is a completely different thing than the pitch diameter.
`circ_pitch`         | Normal circular pitch.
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
value to allow small undercutting, and only activate the profile shift for more extreme cases. It is common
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

### Function: worm\_dist()

**Synopsis:** Returns the center spacing between a cylindrical worm and its worm gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_dist()](#function-globoid_worm_dist)

**Usage:** As a Function

- value = worm_dist([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam|d=, [worm_starts=|starts=], [profile_shift=], [pressure_angle=], [backlash=]);

**Description:** 

Returns the center spacing between a cylindrical worm and its mating worm gear, produced by [`worm()`](#module-worm) and
[`worm_gear()`](#functionmodule-worm_gear). Use the same tooth size, `teeth`, `worm_diam` (or `worm_root_diam`), `worm_starts`,
`pressure_angle`, and `profile_shift` as the worm and worm gear. The default automatic
profile shift must agree with the worm gear's setting.  Positive backlash
moves the gears apart, targeting a total pitch-circle backlash of `2*backlash`.

Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch` or inherit it.
Positive `backlash` creates play by moving the axes farther apart. Use this or
tooth thinning, not both, to get the requested space.  For a double-enveloping
pair, use [`globoid_worm_dist()`](#function-globoid_worm_dist) instead.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of worm gear teeth.
`worm_diam`          / `d`                  | Worm pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_starts`        / `starts`             | Number of worm starts. Inherits when available. Default: 1
`profile_shift`      | Worm-gear profile-shift coefficient. Profile shift is not inherited. Default: "auto"
`pressure_angle`     | Normal pressure angle in degrees. Inherits from the parent when omitted.  Default: 20
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.
`backlash`           | Increase spacing for total nominal worm gear backlash 2*backlash. Default: 0

---

### Function: globoid\_worm\_dist()

**Synopsis:** Returns the center spacing between a globoid worm and its worm gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [worm\_dist()](#function-worm_dist)

**Usage:** 

- value = globoid_worm_dist([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam|d=, [worm_starts=|starts=]);

**Description:** 

Returns the center spacing between a globoid worm gear pair produced by [`globoid_worm()`](#functionmodule-globoid_worm) and [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear).
Use the same tooth size, `teeth`, `worm_diam` (or `worm_root_diam`), and `worm_starts` as the worm gear.
The spacing is independent of `worm_length` and `pressure_angle`. Backlash is
set on the worm gear, not by increasing this distance. For a cylindrical pair,
use [`worm_dist()`](#function-worm_dist) instead.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of worm gear teeth.
`worm_diam`          / `d`                  | Worm throat pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_starts`        / `starts`             | Number of starts. Inherits when available. Default: 1
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.

---

### Function: worm\_outer\_radius()

**Synopsis:** Returns the nominal outside radius of a cylindrical worm.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_root\_radius()](#function-worm_root_radius), [globoid\_worm\_outer\_radius()](#function-globoid_worm_outer_radius)

**Usage:** 

- r = worm_outer_radius([mod=|circ_pitch=|diam_pitch=], [d|worm_diam=]);

**Description:** 

Returns the nominal outside radius of [`worm()`](#module-worm) before thread-end tapering
and crest rounding. The radius is the worm pitch radius plus the normal module.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  / `worm_diam`          | Worm pitch diameter. Inherits when available. Default: 15

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.

**Example 1:** A cylindrical worm inside its nominal envelope.

<img align="left" alt="worm\_outer\_radius() Example 1" src="images/gears/worm_outer_radius.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; d=24; L=35;
    worm(mod=m,d=d,l=L);
    %cyl(r=worm_outer_radius(mod=m,d=d),l=L);

<br clear="all" /><br/>

---

### Function: worm\_root\_radius()

**Synopsis:** Returns the root radius of a cylindrical worm.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm()](#module-worm), [worm\_outer\_radius()](#function-worm_outer_radius), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius)

**Usage:** 

- r = worm_root_radius([mod=|circ_pitch=|diam_pitch=], d|worm_diam=, [clearance=], [pressure_angle=], [backlash=], [starts=|worm_starts=]);

**Description:** 

Returns the root radius of a cylindrical worm produced by [`worm()`](#module-worm).  Use the same pitch diameter, tooth size,
`clearance`, `pressure_angle`, `backlash`, and start count as the worm.
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`. If you don't give a tooth
size, it is inherited from the parent gear if available; otherwise, an error is displayed.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  / `worm_diam`          | Worm pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`clearance`          | Requested extra thread-root depth, as supplied to [`worm()`](#module-worm); the returned radius accounts for converging flanks. Inherits from a parent worm() or worm_gear() when omitted. Default: module/4
`pressure_angle`     | Normal pressure angle in degrees. Default: inherited from the parent gear if available, 20 otherwise.
`backlash`           | Gap between two meshing teeth, as supplied to [`worm()`](#module-worm). Default: $backlash
`starts`             / `worm_starts`        | Number of worm starts. Inherits when available. Default: 1

**Example 1:** Shaft through a cylindrical worm.

<img align="left" alt="worm\_root\_radius() Example 1" src="images/gears/worm_root_radius.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; d=24; L=35;
    shaft_r=worm_root_radius(mod=m,d=d,starts=5);
    worm(mod=m,d=d,l=L,starts=5);
    cyl(r=shaft_r,l=L+30,$fn=96);

<br clear="all" /><br/>

---

### Function: globoid\_worm\_max\_length()

**Synopsis:** Returns the maximum supported globoid worm length.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius), [globoid\_worm\_outer\_radius()](#function-globoid_worm_outer_radius)

**Usage:** 

- length = globoid_worm_max_length([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam|d=, [worm_starts=|starts=], [clearance=]);

**Description:** 

Returns the maximum supported length for [`globoid_worm()`](#functionmodule-globoid_worm) and its
mating [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear). The returned number can be used directly as
the working length on both parts. Specifying `worm_length="max"`
selects the same value.

Use the same tooth size, mating tooth count, worm diameter, start count, and
clearance as the pair. Specify tooth size using `mod`, `circ_pitch`, or
`diam_pitch`, or inherit it from a parent gear.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the mating worm gear, at least 12. Inherits when available.
`worm_diam`          / `d`                  | Worm throat pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_starts`        / `starts`             | Number of worm starts. Inherits when available. Default: 1
`clearance`          | Nominal root allowance. Inherits from a parent globoid worm or globoid worm gear when available. Default: module/4

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    L = globoid_worm_max_length(mod=2, teeth=55, d=24, starts=5);
    globoid_worm(mod=2, d=24, length=L, mate_teeth=55, starts=5);

<br clear="all" /><br/>

---

### Function: globoid\_worm\_root\_radius()

**Synopsis:** Returns the root radius of a globoid worm at an axial position.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [worm\_root\_radius()](#function-worm_root_radius), [globoid\_worm\_outer\_radius()](#function-globoid_worm_outer_radius), [globoid\_worm\_max\_length()](#function-globoid_worm_max_length)

**Usage:** 

- r = globoid_worm_root_radius([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam|d=, [worm_length=|l=|length=|h=|height=], [z=], [worm_starts=|starts=], [clearance=]);

**Description:** 

Returns the nominal root radius of [`globoid_worm()`](#functionmodule-globoid_worm) at the axial
location `z=`, measured from the worm's center. The radius is
smallest at `z=0` and increases toward either end of the hourglass.
Use the same `teeth`, `worm_diam`, start count, tooth size, and `clearance`
as the worm. Instead of `z=` you can specify `worm_length=` to get the
radius at the end of the worm.  Giving `length="max"` uses selects the maximum
supported worm length.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the mating worm gear, at least 12. Inherits when available.
`worm_diam`          / `d`                  | Worm throat pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`circ_pitch`         | Normal circular pitch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_length`        / `l`                  / `length`             / `h`                  / `height`             | Worm length, or "max" for the maximum supported length. Inherits when available.
`z`                  | Local axial position measured from the worm's center. Default: `worm_length/2` if worm_length is given or inherited.
`worm_starts`        / `starts`             | Number of starts on the worm. Inherits when available. Default: 1
`clearance`          | Nominal extra root-depth allowance at the throat, as supplied to [`globoid_worm()`](#functionmodule-globoid_worm). Inherits from a parent globoid worm or globoid worm gear when available. Default: module/4

**Example 1:** Add end shafts to a globoid worm

<img align="left" alt="globoid\_worm\_root\_radius() Example 1" src="images/gears/globoid_worm_root_radius.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=35;
    extension=20;
    shaft_r=globoid_worm_root_radius(mod=m,N,d,worm_starts=s, worm_length=L);
    globoid_worm(mod=m,d,L,teeth=N,starts=s)
      attach([BOT,TOP],BOT)
        cyl(r=shaft_r,l=extension,$fn=96);

**Example 2:** Create a hole in the globoid worm with a safe wall thickness at the center (z=0)

<img align="left" alt="globoid\_worm\_root\_radius() Example 2" src="images/gears/globoid_worm_root_radius_2.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=35;
    wall = 2;  // 2 unit minimum wall thickness
    shaft_r=globoid_worm_root_radius(mod=m,N,d,worm_starts=s,z=0)-wall;
    difference(){
      globoid_worm(mod=m,d,L,teeth=N,starts=s);
      cyl(r=shaft_r,l=2*L,$fn=96);
    }

---

### Function: globoid\_worm\_outer\_radius()

**Synopsis:** Returns the nominal outer radius of a globoid worm at an axial position.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius), [globoid\_worm\_max\_length()](#function-globoid_worm_max_length), [globoid\_worm\_gear\_radius\_bound()](#function-globoid_worm_gear_radius_bound)

**Usage:** 

- r = globoid_worm_outer_radius([mod=|circ_pitch=|diam_pitch=], teeth, worm_diam|d=, [worm_length=|l=|length=|h=|height=], [z=], [worm_starts=|starts=], [clearance=]);

**Description:** 

Returns the nominal outer radius of [`globoid_worm()`](#functionmodule-globoid_worm) at the axial
location `z=`, measured from the worm's center. The radius is
smallest at `z=0` and increases toward either end of the hourglass.
Use the same `teeth`, `worm_diam`, start count, tooth size, and `clearance`
as the worm. Instead of `z=` you can specify `worm_length=` to get the
radius at the end of the worm.  Giving `length="max"` uses selects the maximum
supported worm length.

The radius ignores end taper and crest rounding.
Use the same tooth count, diameter, and starts as the
worm. The clearance is used when calculating the maximum length.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the mating worm gear, at least 12. Inherits when available.
`worm_diam`          / `d`                  | Worm throat pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_length`        / `l`                  / `length`             / `h`                  / `height`             | Working length, or "max" for the maximum supported length. Inherits when available.
`z`                  | Local axial position from the worm's middle plane. Default: half the supplied or inherited working length.
`worm_starts`        / `starts`             | Number of worm starts. Inherits when available. Default: 1
`clearance`          | Nominal root allowance used for the working-length limit. Inherits from a parent globoid worm or globoid worm gear when available. Default: module/4

**Example 1:** A nominal enclosing cylinder around a long globoid worm.

<img align="left" alt="globoid\_worm\_outer\_radius() Example 1" src="images/gears/globoid_worm_outer_radius.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=60;
    r=globoid_worm_outer_radius(mod=m, teeth=N, d=d, starts=s, length=L);
    globoid_worm(mod=m, d=d, length=L, mate_teeth=N, starts=s);
    %cyl(r=r+0.5, l=L);

---

### Function: globoid\_worm\_radius\_bound()

**Synopsis:** Returns a taper-aware upper bound on the outside radius of a globoid worm.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_outer\_radius()](#function-globoid_worm_outer_radius), [globoid\_worm\_root\_radius()](#function-globoid_worm_root_radius), [globoid\_worm\_max\_length()](#function-globoid_worm_max_length)

**Usage:** 

- r = globoid_worm_radius_bound([mod=|circ_pitch=|diam_pitch=], [teeth], [worm_diam|d=], [worm_length=|l=|length=|h=|height=], [worm_starts=|starts=], [pressure_angle=], [clearance=], [lead_in=], [rounding=], [mesh_tol=], [steps=]);

**Description:** 

Returns an upper bound on the outer radius of the entire worm produced by [`globoid_worm()`](#functionmodule-globoid_worm) taking
    into account the thread termination and tapering.
Use this radius to size a cylindrical space around the whole worm. Unlike
[`globoid_worm_outer_radius()`](#function-globoid_worm_outer_radius), which returns a nominal radius at an axial
position or length, this calculation accounts for the reduced thread height
and width near the ends.
    .
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it
from a parent gear. The tooth count, throat pitch diameter, and working
length must also be supplied or inherited. Give the same pressure angle,
clearance, lead-in, rounding, and surface-detail tolerance as the worm.  Handedness does not change the bound.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of teeth on the mating worm gear, at least 12. Inherits when available.
`worm_diam`          / `d`                  | Worm pitch diameter at the throat. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_length`        / `l`                  / `length`             / `h`                  / `height`             | Working worm length, or "max" for the maximum supported length. Inherits when available.
`worm_starts`        / `starts`             | Number of worm starts. Inherits when available. Default: 1
`pressure_angle`     | Normal pressure angle, or [pa_bot, pa_top] pair, in degrees. Inherits when available. Default: 20
`clearance`          | Nominal extra root depth at the throat. Inherits from a parent globoid worm or globoid worm gear when available. Default: module/4
`lead_in`            | Length of the thread taper at each end, or zero for an abrupt cutoff. Does not inherit. Default: 2*module+clearance
`rounding`           | Maximum crest and root rounding, matching the worm. Does not inherit. Default: 0
`mesh_tol`           | Surface-detail tolerance used by the worm. Used here only to reproduce its thread-end inset. Does not inherit. Default: module/100
`steps`              | Positive integer number of conservative taper intervals. Default: 32

**Example 1:** Size a cylindrical space around a tapered globoid worm.

<img align="left" alt="globoid\_worm\_radius\_bound() Example 1" src="images/gears/globoid_worm_radius_bound.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=60; pa=20;
    r=globoid_worm_radius_bound(mod=m, teeth=N, d=d, starts=s,
                                length=L, pressure_angle=pa);
    globoid_worm(mod=m, d=d, length=L, mate_teeth=N, starts=s,
                 pressure_angle=pa);
    %cyl(r=r+0.5, l=L);

<br clear="all" /><br/>

---

### Function: worm\_gear\_radius\_bound()

**Synopsis:** Returns an upper bound on the outside radius of a cylindrical worm gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_gear()](#functionmodule-worm_gear), [worm\_dist()](#function-worm_dist), [globoid\_worm\_gear\_radius\_bound()](#function-globoid_worm_gear_radius_bound)

**Usage:** 

- r = worm_gear_radius_bound([mod=|circ_pitch=|diam_pitch=], teeth, [thickness], worm_diam=|d=, [worm_starts=|starts=], [pressure_angle=], [profile_shift=]);

**Description:** 

Returns an upper bound on the outside radius of [`worm_gear()`](#functionmodule-worm_gear).  The worm
may be smaller than the bound due to tip trimming.

Use the same tooth size, tooth count, worm diameter, start count, thickness,
pressure angle, and profile shift as the worm gear.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of worm gear teeth, greater than 7. Inherits from a parent worm gear when available.
`thickness`          | Full axial thickness. Inherits thickness from any parent that provides it. Default: worm_diam/2

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_diam`          / `d`                  | Mating worm pitch diameter. Inherits when available.
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`worm_starts`        / `starts`             | Number of worm starts. Inherits when available. Default: 1
`pressure_angle`     | Normal pressure angle in degrees. Inherits when available. Default: 20
`profile_shift`      | Worm-gear profile-shift coefficient. Profile shift is not inherited. Default: "auto"
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.

**Example 1:** Size a cylindrical space around a worm gear.

<img align="left" alt="worm\_gear\_radius\_bound() Example 1" src="images/gears/worm_gear_radius_bound.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; t=12;
    r=worm_gear_radius_bound(mod=m, teeth=N, thickness=t, worm_diam=d, starts=s);
    worm_gear(mod=m, teeth=N, thickness=t, worm_diam=d, worm_starts=s);
    %cyl(r=r+0.5, l=t);

---

### Function: globoid\_worm\_gear\_radius\_bound()

**Synopsis:** Returns an upper bound on the outside radius of a globoid worm gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear), [globoid\_worm\_outer\_radius()](#function-globoid_worm_outer_radius), [globoid\_worm\_max\_length()](#function-globoid_worm_max_length), [worm\_gear\_radius\_bound()](#function-worm_gear_radius_bound)

**Usage:** 

- r = globoid_worm_gear_radius_bound([mod=|circ_pitch=|diam_pitch=], teeth, [thickness], worm_diam=|d=, [worm_length=|l=|length=|h=|height=], [worm_starts=|starts=], [clearance=]);

**Description:** 

Returns an upper bound on the outside radius of [`globoid_worm_gear()`](#functionmodule-globoid_worm_gear).
The bound uses the full-height outer envelope,
before minimum-tip trimming, crowning, rounding, and chamfering, which can
all shrink the size of the worm gear.

Use the same tooth size, tooth count, worm diameter, start count, working
length, and gear thickness as the pair. Giving `worm_length="max"` selects
the same supported length as the constructors, using the supplied clearance.
Specify tooth size using `mod`, `circ_pitch`, or `diam_pitch`, or inherit it
from a parent gear.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Number of worm gear teeth, at least 12. Inherits when available.
`thickness`          | Full axial thickness. Inherits thickness from any parent that provides it. Default: worm_diam/2

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_diam`          / `d`                  | Mating worm throat pitch diameter. Inherits when available.
`worm_root_diam`     | Gives the worm root diameter, e.g. to ensure adequate space for a shaft.  An alternative to worm_diam or d.
`mod`                | Normal module; specify only one tooth-size measure.
`circ_pitch`         | Normal circular pitch.
`diam_pitch`         | Normal diametral pitch, teeth per inch.
`worm_length`        / `l`                  / `length`             / `h`                  / `height`             | Working worm length, or "max" for the maximum supported length. Inherits when available.
`worm_starts`        / `starts`             | Number of worm starts. Inherits when available. Default: 1
`clearance`          | Nominal root allowance used for the working-length limit. Inherits from a parent globoid worm or globoid worm gear when available. Default: module/4

**Example 1:** Size a cylindrical space around a globoid worm gear.

<img align="left" alt="globoid\_worm\_gear\_radius\_bound() Example 1" src="images/gears/globoid_worm_gear_radius_bound.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; N=55; d=24; s=5; L=35; t=12;
    r=globoid_worm_gear_radius_bound(mod=m, teeth=N, thickness=t, d=d, starts=s, length=L);
    globoid_worm_gear(mod=m, teeth=N, thickness=t, worm_diam=d, worm_starts=s, worm_length=L);
    %cyl(r=r+0.5, l=t);

---

### Function: globoid\_worm\_pressure\_angle\_limit()

**Synopsis:** Returns the permitted pressure-angle limit with the other flank fixed.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [globoid\_worm()](#functionmodule-globoid_worm), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear)

**Usage:** 

- limit = globoid_worm_pressure_angle_limit(angle, teeth=, worm_diam=, mod=|circ_pitch=|diam_pitch=, [worm_starts=], [clearance=]);

**Description:** 

Returns the maximum pressure angle, for one flank of an
asymmetric globoid when the other flank angle is given.
Keep the chosen angle below this limit.

Clearance reduces the available tip and root space, so pass the clearance used
for the actual pair. The limit also depends on tooth count, tooth size, worm
diameter and start count. It does not depend on worm length or handedness.

Returns undef if no positive angle can satisfy this profile check with the
other angle fixed. In that case change the other angle, clearance or dimensions.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`angle`              | Pressure angle of a tooth flank, strictly between 0 and 90 degrees.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`teeth`              / `mate_teeth`         | Number of teeth on the mating wheel; integer at least 12. Inherits when available.
`worm_diam`          / `d`                  | Worm pitch diameter at the throat. Inherits when available.
`worm_root_diam`     | Nominal minimum throat root diameter; alternative to worm_diam or d.
`mod`                / `circ_pitch`         / `diam_pitch`         | Matching normal tooth size; inherits when available.
`worm_starts`        / `starts`             | Worm start count; inherits when available. Default: 1.
`clearance`          | Matching root-clearance allowance. Default: inherited from a globoid parent or module/4.

**Example 1:** Limit the first flank while retaining the second.

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; n=20; d=16; s=1; c=.5; fixed_angle=.1;
    limit=globoid_worm_pressure_angle_limit(fixed_angle,mod=m,teeth=n,
                                           worm_diam=d,worm_starts=s,clearance=c);
    assert(is_def(limit),"Revise the fixed angle or dimensions");
    pa=[min(45,.999*limit),fixed_angle];
    globoid_worm(mod=m,teeth=n,d=d,starts=s,pressure_angle=pa,
                 clearance=c,worm_length="max");

<br clear="all" /><br/>

---

### Function: worm\_face\_dist()

**Synopsis:** Returns the vertical distance between a worm face gear and a worm.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_face\_gear()](#functionmodule-worm_face_gear), [worm\_face\_gear\_worm\_pos()](#function-worm_face_gear_worm_pos), [worm\_face\_gear\_worm\_spin()](#function-worm_face_gear_worm_spin)

**Usage:** 

- height = worm_face_dist([worm_diam|d=]);
- height = worm_face_dist(worm_root_diam=, mod=|circ_pitch=|diam_pitch=, [clearance=]);

**Description:** 

Returns half the cylindrical worm's pitch diameter. This is the distance along the face-gear
shaft from its "pitchplane" anchor to the worm axis, perpendicular to that axis.
Shaft offset is a separate dimension, available from worm_face_gear_info(). Backing and tooth thinning do not
change this mounting height. This helper does not supply axial centering or tooth phase.

Alternatively, supply worm_root_diam instead of worm_diam or d. It specifies a nominal
minimum worm-core diameter and resolves to worm_diam = worm_root_diam + 2*(module + clearance).
Cylindrical valleys that close early can leave a larger actual core.
An explicit root diameter overrides an inherited pitch diameter; explicit diameter alternatives
are mutually exclusive. Use the same clearance for the worm, wheel and placement helpers.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`worm_diam`          / `d`                  | Worm pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_root_diam`     | Positive nominal minimum worm-core diameter; alternative to worm_diam or d. Uses tooth size and clearance; does not cut a bore.
`mod`                / `circ_pitch`         / `diam_pitch`         | Normal tooth size, required or inherited when worm_root_diam is supplied.
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    height = worm_face_dist(20);  // 10

<br clear="all" /><br/>

---

### Function: worm\_face\_gear\_info()

**Synopsis:** Resolves the dimensions and manual placement of a worm face drive.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_face\_gear()](#functionmodule-worm_face_gear), [worm\_face\_gear\_radius\_bound()](#function-worm_face_gear_radius_bound), [worm\_face\_gear\_worm\_pos()](#function-worm_face_gear_worm_pos), [worm\_face\_gear\_worm\_spin()](#function-worm_face_gear_worm_spin)

**Usage:** 

- info = worm_face_gear_info(teeth, worm_diam, mod=|circ_pitch=|diam_pitch=, [shaft_offset=], [gear_diam=], [face_width=], [worm_starts=], [pressure_angle=], [left_handed=], [clearance=], [backlash=], [min_tip=], [shift=], [angle=], [gear_spin=]);

**Description:** 

Returns a struct containing the resolved layout, without constructing a mesh.
Use struct_val(info,key) to retrieve a value. The same sizing parameters and
inheritance rules apply as for worm_face_gear(). Undefined shaft_offset and
gear_diam are calculated automatically. Explicit dimensions are preserved.
Pass the same clearance, backlash and min_tip to the gear and this helper.

The keys are "gear_diam" (outside diameter), "shaft_offset", "face_width",
"band_radius" (middle of the radial tooth band), "mesh_center", "worm_pos", "worm_spin",
"thread_span" and "overlap". The first three dimensions can be passed back
to worm_face_gear() to reuse the layout without repeating the sizing search.

The `worm_pos` and `worm_spin` parameters give the manual placement in the face gear's
pitch-plane frame. Translate to "worm_pos", rotate about Z by angle-90, then
yrot(90) the worm and give it the returned "worm_spin" as its `gear_spin`.
The "mesh_center" is a point on the worm axis at the midpoint of the required axial
working span. It is independent of shift and worm length, and is not a tooth-contact
point. With shift=0, worm_pos equals mesh_center. Positive shift moves worm_pos
along the worm's Z+ shaft. Both positions include the mounting angle.
thread_span is the conservative interval on the worm's native Z axis that
must have full-height threads. Allow additional length for its tapered ends.
attach_gear() checks both end coverage and opposite-side separation.

overlap is the band's projected axial width divided by the worm's axial
thread pitch. It is a geometric overlap estimate, not a loaded contact ratio
or a strength rating. See worm_face_gear() for the automatic sizing criteria.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Face-gear tooth count, required or inherited from a face gear.
`worm_diam`          | Mating worm pitch diameter; inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_root_diam`     | Nominal minimum worm-core diameter; alternative to worm_diam.
`mod`                / `circ_pitch`         / `diam_pitch`         | Matching normal tooth size; inherits when available.
`shaft_offset`       | Nonnegative shaft-axis separation; inherits from a face gear, otherwise calculated.
`gear_diam`          | Wheel outside diameter; inherits from a face gear, otherwise calculated.
`face_width`         | Radial tooth-band width; inherits from a face gear, otherwise three axial thread pitches.
`worm_starts`        | Worm start count. Default: inherited or 1.
`pressure_angle`     | Matching scalar or ordered pressure-angle pair. Default: inherited or 20.
`left_handed`        | Worm handedness. Default: inherited or false.
`clearance`          | Matching root clearance. Default: inherited or module/4.
`backlash`           | Matching circumferential tooth thinning. Default: inherited from a face gear or $backlash.
`min_tip`            | Matching minimum circumferential tooth-tip chord. Default: inherited from a face gear or 0.4*module.
`shift`              | Signed distance to move the worm along its native Z+ shaft from centered engagement, as for a worm child in attach_gear(). Default: 0.
`angle`              | Mounting azimuth as for a face-gear parent in attach_gear(). Default: 90.
`gear_spin`          | Face-gear tooth rotation. Default: 0.

**Example 1:** Resolve once, then build a manually positioned pair.

<img align="left" alt="worm\_face\_gear\_info() Example 1" src="images/gears/worm_face_gear_info.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=3; n=47; d=45;
    info=worm_face_gear_info(teeth=n,mod=m,worm_diam=d,backlash=.2);
    worm_face_gear(teeth=n,mod=m,worm_diam=d,backlash=.2,
        gear_diam=struct_val(info,"gear_diam"),
        shaft_offset=struct_val(info,"shaft_offset"),
        face_width=struct_val(info,"face_width"));
    move(struct_val(info,"worm_pos")) yrot(90)
        worm(mod=m,d=d,l=120,gear_spin=struct_val(info,"worm_spin"));

---

### Function: worm\_face\_gear\_radius\_bound()

**Synopsis:** Returns the outside radius of a worm face gear.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_face\_gear()](#functionmodule-worm_face_gear), [worm\_face\_dist()](#function-worm_face_dist)

**Usage:** 

- radius = worm_face_gear_radius_bound(teeth, worm_diam, mod=|circ_pitch=|diam_pitch=, [shaft_offset=], [gear_diam=], [worm_starts=], [face_width=], [pressure_angle=], [clearance=], [backlash=], [min_tip=]);

**Description:** 

Returns the actual outer radius of the radial tooth band, including every tip. Use the same
tooth count, tooth size, worm parameters, shaft_offset, gear_diam and face_width as worm_face_gear().
Pass matching clearance, backlash, min_tip and handedness because they affect automatic sizing.
Body backing does not affect this radius. The bound is independent of tessellation.

Alternatively, supply worm_root_diam instead of worm_diam. It specifies a nominal
minimum worm-core diameter and resolves to worm_diam = worm_root_diam + 2*(module + clearance).
Cylindrical valleys that close early can leave a larger actual core.
An explicit root diameter overrides an inherited pitch diameter; explicit diameter alternatives
are mutually exclusive. Use the same clearance for the worm, wheel and placement helpers.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Face-gear tooth count.
`worm_diam`          | Worm pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_root_diam`     | Positive nominal minimum worm-core diameter; alternative to worm_diam. Uses tooth size and clearance; does not cut a bore.
`mod`                / `circ_pitch`         / `diam_pitch`         | Matching normal tooth size; inherits when available.
`shaft_offset`       | Distance between the shafts; inherits from a face gear or is computed.
`gear_diam`          | Actual outside diameter; inherits from a face gear or is computed.
`left_handed`        | Matching handedness; affects automatic sizing with asymmetric pressure angles.
`worm_starts`        | Worm start count. Inherits when available. Default: 1.
`face_width`         | Radial band width, with the same default as worm_face_gear().
`pressure_angle`     | Matching normal pressure angle. Default: inherited or 20.
`clearance`          | Matching root clearance. Default: inherited or module/4.
`backlash`           | Matching wheel tooth thinning. Default: $backlash.
`min_tip`            | Same positive circumferential tip-width setting as the gear. Default: 0.4*module.

---

### Function: worm\_face\_gear\_worm\_pos()

**Synopsis:** Returns the worm center for manual worm-face placement.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_face\_gear()](#functionmodule-worm_face_gear), [worm\_face\_dist()](#function-worm_face_dist), [worm\_face\_gear\_worm\_spin()](#function-worm_face_gear_worm_spin)

**Usage:** 

- center = worm_face_gear_worm_pos(teeth, worm_diam, mod=|circ_pitch=|diam_pitch=, [shaft_offset=], [gear_diam=], [worm_starts=], [pressure_angle=], [left_handed=], [shift=]);

**Description:** 

Use the same shaft_offset, gear_diam, face_width, clearance, backlash and min_tip as the wheel.
Undefined dimensions are resolved by the same automatic sizing search as worm_face_gear().
Returns [axial_position, shaft_offset, worm_diam/2] in the face gear's pitch-plane frame.
With shift=0 the worm center is at the midpoint of the required working span.
Positive shift moves the worm along its native Z+ shaft, negative toward Z-.
The reference does not depend on worm length or surface sampling.
This is the canonical angle=90 placement, with the worm oriented by yrot(90), so its native
Z+ shaft becomes X+. For a different angle, rotate the position and orientation together
about the face-gear axis by angle-90. Use worm_face_gear_worm_spin() for matching tooth phase.
This reference-position helper does not check finite worm length or end-taper coverage;
attach_gear() performs those checks when it has both completed gear specifications.

Alternatively, supply worm_root_diam instead of worm_diam. It specifies a nominal
minimum worm-core diameter and resolves to worm_diam = worm_root_diam + 2*(module + clearance).
Cylindrical valleys that close early can leave a larger actual core.
An explicit root diameter overrides an inherited pitch diameter; explicit diameter alternatives
are mutually exclusive. Use the same clearance for the worm, wheel and placement helpers.

pressure_angle accepts the same scalar or [pa_bot,pa_top] pair as worm_face_gear().
Use the same ordered pair on both gears; the placement and phase formulas remain
valid for asymmetric teeth and either handedness.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Face-gear tooth count.
`worm_diam`          | Worm pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_root_diam`     | Positive nominal minimum worm-core diameter; alternative to worm_diam. Uses tooth size and clearance; does not cut a bore.
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.
`mod`                / `circ_pitch`         / `diam_pitch`         | Matching normal tooth size; inherits when available.
`shaft_offset`       | Distance between shaft axes; inherits from a face gear or is computed.
`gear_diam`          | Matching outside diameter; inherits from a face gear or is computed.
`face_width`         | Matching radial band width; inherits from a face gear or defaults to three axial thread pitches.
`backlash`           | Matching wheel tooth thinning. Default: inherited from a face gear or $backlash.
`min_tip`            | Matching minimum tip chord. Default: inherited from a face gear or 0.4*module.
`worm_starts`        | Number of worm starts. Default: inherited or 1.
`pressure_angle`     | Matching normal pressure angle. Default: inherited or 20.
`left_handed`        | Worm handedness. Default: inherited or false.
`shift`              | Signed distance to move the worm along its native Z+ shaft from centered engagement, as for a worm child in attach_gear(). Default: 0.

---

### Function: worm\_face\_gear\_worm\_spin()

**Synopsis:** Returns the worm tooth phase for manual worm-face placement.

**Topics:** [Gears](Topics#gears), [Parts](Topics#parts)

**See Also:** [worm\_face\_gear()](#functionmodule-worm_face_gear), [worm\_face\_gear\_worm\_pos()](#function-worm_face_gear_worm_pos), [worm\_face\_dist()](#function-worm_face_dist)

**Usage:** 

- phase = worm_face_gear_worm_spin(teeth, worm_diam, mod=|circ_pitch=|diam_pitch=, [shaft_offset=], [gear_diam=], [worm_starts=], [pressure_angle=], [left_handed=], [shift=], [angle=], [gear_spin=]);

**Description:** 

Use the same shaft_offset, gear_diam, face_width, clearance, backlash and min_tip as the wheel.
Undefined dimensions are resolved by the same automatic sizing search as worm_face_gear().
Returns the matching worm gear_spin in degrees, reduced by whole worm-thread periods.
Coordinates follow worm_face_gear_worm_pos(). angle is the mounting azimuth around the
face-gear axis, and gear_spin is the FACE GEAR's tooth rotation. The result includes
the start-count ratio, handedness, mounting azimuth and axial shift compensation.

Alternatively, supply worm_root_diam instead of worm_diam. It specifies a nominal
minimum worm-core diameter and resolves to worm_diam = worm_root_diam + 2*(module + clearance).
Cylindrical valleys that close early can leave a larger actual core.
An explicit root diameter overrides an inherited pitch diameter; explicit diameter alternatives
are mutually exclusive. Use the same clearance for the worm, wheel and placement helpers.

pressure_angle accepts the same scalar or [pa_bot,pa_top] pair as worm_face_gear().
Use the same ordered pair on both gears; the placement and phase formulas remain
valid for asymmetric teeth and either handedness.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`teeth`              | Face-gear tooth count.
`worm_diam`          | Worm pitch diameter. Inherits when available.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`worm_root_diam`     | Positive nominal minimum worm-core diameter; alternative to worm_diam. Uses tooth size and clearance; does not cut a bore.
`clearance`          | Root-depth allowance used when worm_root_diam is supplied. Default: inherited from the matching worm family, otherwise module/4.
`mod`                / `circ_pitch`         / `diam_pitch`         | Matching normal tooth size; inherits when available.
`shaft_offset`       | Distance between shaft axes; inherits from a face gear or is computed.
`gear_diam`          | Matching outside diameter; inherits from a face gear or is computed.
`face_width`         | Matching radial band width; inherits from a face gear or defaults to three axial thread pitches.
`backlash`           | Matching wheel tooth thinning. Default: inherited from a face gear or $backlash.
`min_tip`            | Matching minimum tip chord. Default: inherited from a face gear or 0.4*module.
`worm_starts`        | Number of worm starts. Default: inherited or 1.
`pressure_angle`     | Matching normal pressure angle. Default: inherited or 20.
`left_handed`        | Worm handedness. Default: inherited or false.
`shift`              | Signed distance to move the worm along its native Z+ shaft from centered engagement, as for a worm child in attach_gear(). Default: 0.
`angle`              | Mounting azimuth, as with a face-gear parent in attach_gear(). Default: 90.
`gear_spin`          | Face-gear tooth rotation in degrees. Default: 0.

**Example 1:** Manual placement with the two helpers.

<img align="left" alt="worm\_face\_gear\_worm\_spin() Example 1" src="images/gears/worm_face_gear_worm_spin.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    m=2; n=40; d=20; e=35; p=3;
    worm_face_gear(mod=m, teeth=n, worm_diam=d, shaft_offset=e,
                   face_width=8, backing=3, backlash=.15);
    center=worm_face_gear_worm_pos(mod=m, teeth=n, worm_diam=d, shaft_offset=e, shift=p, face_width=8, backlash=.15);
    phase=worm_face_gear_worm_spin(mod=m, teeth=n, worm_diam=d, shaft_offset=e, shift=p, face_width=8, backlash=.15);
    move(center) yrot(90) worm(mod=m, d=d, starts=1, l=65, gear_spin=phase);

---

### Constant: $backlash

**Synopsis:** Sets the default tooth-thinning allowance for gear constructors.

**Topics:** [Gears](Topics#gears)

**See Also:** [spur\_gear()](#functionmodule-spur_gear), [rack()](#functionmodule-rack), [worm()](#module-worm), [worm\_gear()](#functionmodule-worm_gear), [globoid\_worm\_gear()](#functionmodule-globoid_worm_gear)

**Usage:** 

- $backlash = allowance;

**Description:** 

Supplies the default for omitted `backlash` arguments on gear constructors and
tooth-profile radius queries. An explicit argument, including zero, takes precedence.
The allowance uses the same model-unit tooth-thinning convention as each constructor.
Both members of a straight spur pair using 0.1 contribute a total nominal 0.2 of play.
A globoid pair applies this allowance on its worm gear.
The spacing helpers use their explicit `backlash` arguments independently.
A scoped assignment can set a common allowance for an assembly or one branch.
Default: 0

**Example 1:** A shared allowance with a local override.

<img align="left" alt="$backlash Example 1" src="images/gears/backlash.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/gears.scad>
    $backlash=0.1;
    spur_gear2d(mod=2,teeth=24)
        attach_gear(0) spur_gear2d(teeth=36,backlash=0);

<br clear="all" /><br/>

---

