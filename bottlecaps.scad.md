# LibFile: bottlecaps.scad

Threaded bottle necks, mating caps, and adapters for beverage bottles and jars.

To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>

## File Contents

1. [Section: Bottle Threading Standards](#section-bottle-threading-standards)
    1. [Subsection: Bottle Neck Anatomy](#subsection-bottle-neck-anatomy)
    2. [Subsection: CETIE and EN Beverage Bottle Threading](#subsection-cetie-and-en-beverage-bottle-threading)
    3. [Subsection: PCO Beverage Bottle Threading](#subsection-pco-beverage-bottle-threading)
    4. [Subsection: PCF Threading](#subsection-pcf-threading)
    5. [Subsection: SPI Threading](#subsection-spi-threading)
    6. [Subsection: Mason Jars and GPI Glass Threading](#subsection-mason-jars-and-gpi-glass-threading)
    7. [Subsection: GF316 / GME21.00 Glass Threading](#subsection-gf316--gme2100-glass-threading)
    8. [Subsection: Thread Taper Construction](#subsection-thread-taper-construction)
    9. [Subsection: Supported Types](#subsection-supported-types)
    10. [Subsection: Visual Index](#subsection-visual-index)
    

2. [Section: Bottle Threading](#section-bottle-threading)
    - [`bottle_cap()`](#module-bottle_cap) – Creates a cap for a named bottle threading. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`bottle_neck()`](#module-bottle_neck) – Creates a neck for a named bottle threading. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`bottle_cap_spec()`](#function-bottle_cap_spec) – Builds a reusable cap specification.
    - [`bottle_neck_spec()`](#function-bottle_neck_spec) – Builds a reusable neck specification.
    - [`bottle_adapter()`](#module-bottle_adapter) – Creates an adapter with two neck or cap ends. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

3. [Section: Compatibility Interfaces](#section-compatibility-interfaces)
    - [`pco1810_neck()`](#module-pco1810_neck) – Creates a neck for a PCO1810 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`pco1810_cap()`](#module-pco1810_cap) – Creates a cap for a PCO1810 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`pco1881_neck()`](#module-pco1881_neck) – Creates a neck for a PCO1881 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`pco1881_cap()`](#module-pco1881_cap) – Creates a cap for a PCO1881 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`sp_neck()`](#module-sp_neck) – Creates an SPI threaded bottle neck. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`sp_cap()`](#module-sp_cap) – Creates an SPI threaded bottle cap. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`sp_diameter()`](#function-sp_diameter) – Returns the tabulated thread-crest diameter of an SP bottle neck.
    - [`mason_neck()`](#module-mason_neck) – Creates a GPI glass neck using separate size and series arguments. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`mason_cap()`](#module-mason_cap) – Creates a GPI glass-threaded cap using separate size and series arguments. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

4. [Section: Generic Bottle Threading](#section-generic-bottle-threading)
    - [`generic_bottle_neck()`](#module-generic_bottle_neck) – Creates a generic threaded bottle neck. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`generic_bottle_cap()`](#module-generic_bottle_cap) – Creates a generic threaded bottle cap. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`bottle_thread_profile()`](#function-bottle_thread_profile) – Converts a measured thread cross-section into a normalized thread profile.

5. [Section: Legacy Adapters](#section-legacy-adapters)
    1. [Subsection: Migration Examples](#subsection-migration-examples)
    
    - [`bottle_adapter_neck_to_cap()`](#module-bottle_adapter_neck_to_cap) – Creates a legacy bottle adapter. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`bottle_adapter_cap_to_cap()`](#module-bottle_adapter_cap_to_cap) – Creates a legacy bottle adapter. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>
    - [`bottle_adapter_neck_to_neck()`](#module-bottle_adapter_neck_to_neck) – Creates a legacy bottle adapter. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>


## Section: Bottle Threading Standards

Bottle necks for a wide range of glass and plastic bottles have threadings defined
by numerous different standards. Typically the standards specify the neck geometry
but do not specify the mating cap geometry, which is often proprietary to individual manufacturers.
The BOSL2 library provides bottle neck models based on the published standards
and mating caps designed for BOSL2 to fit with the bottle necks.
The including threading designs feature continuous single and multi-start threads that
mate to continuous threaded caps.  Bottles whose metal lids have lugs instead of threads

## Subsection: Bottle Neck Anatomy

The mouth is the opening at the top of the neck. Its rim and nearby surfaces provide the sealing
contact for a cap or liner.  The thread crest is the tip of a ridge and the root is where the
thread joins the neck or cap wall.

The support ring is a flange below the threads used to support and handle the container
during manufacturing and filling.  The tamper bead is a ridge below the threads and above the support
ring if one is present.
A tamper-evident cap may have a drop band positioned below the tamper bead and connected to the
cap by small breakable bridges.
On first opening, the tamper bead prevents the drop band from rising with the cap, breaking
the bridges and leaving the band on the neck below the tamper bead.
Not all bottles have these features.  When a neck design specifies a support ring or tamper
bead, the model includes these features, but you can suppress them with `support=false` or `tamper=false`.

Vent slots interrupt the threads to allow gas to escape before the cap disengages
from the threads. They are commonly found on bottles intended for carbonated beverages.
You can suppress them with `vents=false`.

**Figure 1.1.1:** Neck anatomy. The cap's tamper-evident band is a separate closure component.

<img align="left" alt="Bottle Neck Anatomy Figure 1.1.1" src="images/bottlecaps/figure_1_1_1.png" width="640" height="480">

<br clear="all" />

## Subsection: CETIE and EN Beverage Bottle Threading

These threadings are common on PET plastic bottles for water, juice, soft drinks and other beverages.
Many use two or three start threads for rapid opening and closing with a partial turn.  The threads
typically have a rounded asymmetric profile, and the necks have a tamper bead and a support ring.
The specifications are published by the Centre International Technique de l’Embouteillage (CETIE)
or as European Standards (EN).  You can specify these thread types using
the standard document identifier or using a name based on its outer diameter, inner diameter
and number of starts.

## Subsection: PCO Beverage Bottle Threading

The PCO (Plastic Closure Only) family of threadings was developed for PET bottles containing
carbonated beverages and using tamper-evident plastic caps (in contrast to earlier
standards using metal caps).  The threads have vent
slots to allow pressure to escape during opening.  The BOSL2 library supports two
widely used 28mm designs, PCO1810 and PCO1881, whose specifications
are published by the International Society of Beverage Technologists (ISBT)
in drawings 1165362-2 and 3784253-21.  See
[ISBT Threadspecs catalog](https://www.isbt.com/resources/isbt-threadspecs).
The PCO1881 standard specifies a shorter, lighter-weight design compared to PCO1810.
Both use a wider lip above the thread-root cylinder. Mating cap tips must leave room to pass over
that lip. The PCO1810 standard specifies a gradual transition at the upper end of the thread, which is
approximated in the model by clipping the thread.

## Subsection: PCF Threading

The [ISBT PCF hot-fill drawings](https://www.isbt.com/resources/isbt-threadspecs) describe
necks used with beverage closures, including juice, fruit-drink,
tea, and sports-drink packaging. They have nominal diameters of 33mm, 38mm and 43mm.
Most of these designs use two-start threads with asymmetric profiles
having 10° locking flanks and either 30° or 45° trailing flanks.
The PCF-38P-4 design uses a single-start thread.

The drawings specify the threads and tamper bead but allow manufacturer-specific
geometry below the bead. The models use a straight tube in this region.

## Subsection: SPI Threading

These general purpose single start threadings are widely used on glass and plastic bottles for food, cosmetics,
pharmaceuticals and household products.  The threadings are identified by a nominal thread
diameter in millimeters followed by a series number, e.g. 28-410.
The SPI (Society of the Plastics Industry) SP-400, SP-410, and SP-415 drawings are available in the
[ISBT catalog](https://www.isbt.com/resources/isbt-threadspecs). The SP-425 and SP-444 threads
are described in ASTM D2911-94.
The 400 series has one turn, 410 has one and a half turns, and 415 has two turns. The longer series have taller necks.
The 425 series is a compact threading for the 13 mm and 15 mm necks and the 444 series is a taller threading compared
to the 400 series, with 1.125 turns.  The SP-444A series, which has a pouring lip, is not supported.

The standard specifies two thread forms, L and M.  The L thread form is symmetric with 30° flanks.
The M form is a modified buttress form, with a 45° trailing flank and a 10° locking flank. It may be possible
for caps and necks with mismatched forms to mate, but ideally the cap and neck should have the same thread form.

## Subsection: Mason Jars and GPI Glass Threading

The Glass Packaging Institute (GPI) specifies thread forms for glass bottles, including
the home canning Mason Jar thread form.  Like the SPI threading, these threads have
a diameter and a series number.  The BOSL2 library supports the 460 series for home-canning Mason
jars and the 450 series, which is described in the standard
as "Deep continuous thread".   The dimensions for these
threadings are from GPI drawings 4536 and 4614.  The 460 series specifies the regular (70-460)
and wide mouth (86-460) Mason jar threadings.  The 70-450 thread is almost identical to 70-460,
so caps are likely to be interchangeable between these two, and container companies often
list mason jar caps as 70-450 or they add a G somewhere, possibly a reference to glass, and
offer 70G-450 or 70-450G cap.  Standards govern necks whereas caps are proprietary, so the cap
makers can do whatever they want.  The wide mouth mason threading has deeper threads than
the 86-450 threading, so caps are less likely to be interchangeable.

For the 450 series only one thread profile is available for the 132 mm diameter.
For the other three sizes you can choose the "standard" profile, which is fully rounded,
or the B profile, which has a narrower thread with a flat crest and according to the standard
is "preferred for plastic closures".  The default is the standard profile.
For the 460 series, each size has two thread profiles.
The 70mm size has the A profile and the narrower B profile.  The 86mm size
has the wider D profile and narrower C profile.  The default chooses the wider profile,
A for 70mm and D for 86mm.  These profiles change the shape of the thread but do
not alter the thread pitch.

These necks use one full turn plus circular end tapers.  The standard does not specify
the neck ID: the default creates a 2mm neck wall under the threads.  The support ring is called
a "transfer bead" in these standards and as usual can be omitted with `support=false`.

## Subsection: GF316 / GME21.00 Glass Threading

The CETIE GME21.00 standard follows the British Glass GF316 for continuous-thread glass
necks in sizes from 43mm to 90mm. These relatively tall necks are mainly intended for plastic caps and dry
products, particularly coffee.  These are single start threads with symmetric rounded profiles
and one full depth turn plus tapered ends.

## Subsection: Thread Taper Construction

Thread ends taper using a circular arc with two different specification methods.
You can give the radius of the circular arc used
for the taper with `lead_in_radius`.  The actual length is determined by the intersection point of the
taper circle with the thread root circle.  Many bottle threading standards specify tapering in this manner.
Alternatively, `lead_in` directly specifies the circumferential length of the taper and
the appropriate radius is computed for you.
Positive `lead_in`  values extend the run, negative values taper within it, and zero disables tapering.

**Figure 1.8.1:** The same taper specified by circumferential length (left) or circle radius (right). The yellow arc follows the taper.

<img align="left" alt="Thread Taper Construction Figure 1.8.1" src="images/bottlecaps/figure_1_8_1.png" width="640" height="480">

<br clear="all" />


Tapering can be done in two ways: recession and scaling.  With `lead_in_shape="recession"` (the default)
the thread recedes progressively into its base without changing its shape.  This means that root rounding
gets buried.  Inspection of threads suggested that this was the typical form because thread crests
stayed the same width all the way to the base.  The alternative is  `lead_in_shape="scaling"` where the section
shrinks in height and width along the taper.  This tend to preserve root roundings and may
give a more attractive thread.  You can select either shape in combination with either length control method.


**Figure 1.8.2:** Circular scaling (left) and recession (right), using the identical trapezoidal threads.

<img align="left" alt="Thread Taper Construction Figure 1.8.2" src="images/bottlecaps/figure_1_8_2.png" width="640" height="480">

<br clear="all" />

**Figure 1.8.3:** Rounded Mason thread ends with recession show the root fillet disappearing at the taper.

<img align="left" alt="Thread Taper Construction Figure 1.8.3" src="images/bottlecaps/figure_1_8_3.png" width="480" height="360">

<br clear="all" />

**Figure 1.8.4:** Rounded Mason thread ends with scaling show the root fillet continuing into the taper.

<img align="left" alt="Thread Taper Construction Figure 1.8.4" src="images/bottlecaps/figure_1_8_4.png" width="480" height="360">

<br clear="all" />

## Subsection: Supported Types

With so many standards, it may be difficult to determine which ones matches a bottle
in hand.  The tables below may help identify the most likely candidates.
Measure the diameter over the thread crests and the neck ID just below the rounded mouth. Count
independent thread starts and determine how many turns (or degrees) the threads cover.
Pitch is the distance between adjacent threads.  Some standards specify this spacing in
threads per inch (TPI) instead.  Take note of vents in the threads on your bottle.

The quoted names and aliases below are accepted by the `type` argument of [`bottle_cap()`](#module-bottle_cap),
[`bottle_neck()`](#module-bottle_neck), [`bottle_cap_spec()`](#function-bottle_cap_spec), and [`bottle_neck_spec()`](#function-bottle_neck_spec). The CETIE names have the form
`<thread OD>/<neck ID>-starts`.  This table is sorted by thread OD. All lengths are in millimeters. The height is
measured from the mouth of the bottle to the underside of the support ring.

Type | Aliases | Thread OD | Root OD | Neck ID | Starts | Pitch / TPI | Vents | Height
---- | ------- | --------- | ------- | ------- | ------ | ----------- | ----- | -------
`"25/22-3"` | `"gme30.39"` | 24.90 | 23.40 | 21.83 | 3 | 1.73 mm |  | 9.50
`"26/22-3"` | `"en16594"` | 25.84 | 24.24 | 21.74 | 3 | 2.167 mm |  | 12.00
`"26/22-1"` | `"gme30.40"` | 26.44 | 24.20 | 21.74 | 1 | 2.30 mm | 6 | 15.06
`"pco1881"` |  | 27.40 | 24.20 | 21.72† | 1 | 2.70 mm | 4 | 17.00
`"pco1810"` |  | 27.43 | 24.51 | 21.74 | 1 | 8 TPI | 4 | 21.00
`"29/25-3"` | `"en16592"`, `"29/25-3-standard"` | 29.40 | 27.60 | 25.10 | 3 | 2.167 mm |  | 12.60
`"29/25-3-light"` | `"gme30.44"` | 29.40 | 27.10 | 25.10 | 3 | 2.167 mm |  | 12.60
`"32/26-2"` | `"gme30.31"` | 31.80 | 29.30 | 26.50 | 2 | 2.70 mm | 4 | 15.85
`"32/27-2"` | `"gme30.36"` | 31.80 | 29.50 | 27.00 | 2 | 2.70 mm | 6 | 14.90
`"pcf-33p-1"` |  | 31.88 | 29.49 | 24.54 | 2 | 8 TPI |  |  |
`"pcf-38p-2"` |  | 37.06 | 34.67 | 29.72 | 2 | 8 TPI |  |  |
`"pcf-38p-4"` |  | 37.06 | 34.67 | 29.72 | 1 | 6 TPI |  |  |
`"37/32-2"` | `"gme30.29"` | 37.10 | 34.80 | 32.40 | 2 | 3.63 mm | 4 | 17.55
`"pcf-38p-1"` |  | 37.19 | 34.80 | unspecified‡ | 2 | 7 TPI |  |  |
`"38/33-3"` | `"gme30.25"` | 38.00 | 36.00 | 33.40 | 3 | 3.00 mm |  | 16.50
`"pcf-43p-1"` |  | 41.63 | 39.24 | unspecified‡ | 2 | 7 TPI |  |  |
`"47/41-3"` | `"gme30.43"` | 47.25 | 44.80 | 41.10 | 3 | 3.40 mm |  | 19.50

† PCO1881 ID is measured 4 mm below the mouth; the drawing also specifies 21.67 mm at 14 mm.

‡ PCF-38P-1 and PCF-43P-1 leave the mouth ID to the manufacturer. Their model defaults are
30.00 mm and 34.00 mm respectively, with a cylindrical interior below the rounded lip.

The SP thread names have the form `sp<diam>-<series>` using the nominal diameter and the
series number.  For example, "sp20-410" has a nominal 20mm diameter and is series 410.
Series 400 defaults to one turn, 410 to 1.5 turns, 415 to two turns, and 444 to 1.125 turns.
Series 425 is specfiied as at least 2 turns with a bead or at least 1.5 turns without a bead.  The library
produces 2 turns by default in either case.  All of the SP forms have one start.
Append L or M to specify the profile; L is the default.  Series 444 supports L only.
The table lists the supported diameters with their teeth per inch and the supported series.

Nominal OD (mm) | Thread OD (mm) | TPI | Supported Series
--------------- | -------------- | --- | ----------------
13              | 12.90          | 12  | 415, 425
15              | 14.61          | 12  | 415, 425
18              | 17.68          | 8   | 400, 410, 415
20              | 19.69          | 8   | 400, 410, 415
22              | 21.69          | 8   | 400, 410, 415
24              | 23.67          | 8   | 400, 410, 415
24              | 23.67          | 6   | 444
28              | 27.38          | 6   | 400, 410, 415, 444
30              | 28.37          | 6   | 400
33              | 31.83          | 6   | 400, 415, 444
35              | 34.34          | 6   | 400
38              | 37.19          | 6   | 400, 444
40              | 39.75          | 6   | 400
43              | 41.63          | 6   | 400, 444
45              | 43.82          | 6   | 400, 444
48              | 47.12          | 6   | 400, 444
51              | 49.54          | 6   | 400
53              | 52.06          | 6   | 400, 444
56              | 54.04          | 6   | 444
58              | 56.05          | 6   | 400, 444
60              | 59.04          | 6   | 400
63              | 62.06          | 6   | 400, 444
66              | 65.06          | 6   | 400
70              | 69.05          | 6   | 400
70              | 69.91          | 4   | 444
73              | 72.30          | 6   | 444
75              | 73.55          | 6   | 400, 444
77              | 76.64          | 6   | 400
83              | 82.56          | 5   | 400, 444
89              | 88.73          | 5   | 400
100             | 99.56          | 5   | 400
110             | 109.56         | 5   | 400
120             | 119.55         | 5   | 400

The GPI threads all have one start and 4 tpi.
The  optional profile suffixes supported by each type appear in the table.
They are explained in [Mason Jars and GPI Glass Threading](#subsection-mason-jars-and-gpi-glass-threading).

Type | Aliases | Suffix | Thread OD (mm) | Root OD (mm) | Height (mm)
---- | ------- | ------ | -------------- | ------------ | -------------
`"gp70-460"`  | `"mason"` | A (default),B | 69.850 | 66.675 | 16.510
`"gp86-460"`  | `"mason-wide"` | C,D (default)  | 86.360 | 81.610 | 17.323
`"gp70-450"`  |  | B | 69.850 | 66.675 | 16.459
`"gp86-450"`  |  | B | 86.360 | 83.185 | 17.577
`"gp96-450"`  |  | B | 95.199 | 92.024 | 17.729
`"gp132-450"` |  |   | 131.267 | 127.254 | 19.787

Height is measured from the mouth to the upper surface of the support ring at the thread crest diameter.
The thread form for the 450 series is the standard form, which doesn't have a letter suffix.

The GF316 bottles have single-start threads with one full depth turn plus tapered ends.

Type | Aliases | Thread OD (mm) | Root OD (mm) | Pitch (mm)
---- | ------- | -------------- | ------------ | ----------
`"gf316-43"` | `"gme21.00-43"` | 41.525 | 39.125 | 4.25
`"gf316-48"` | `"gme21.00-48"` | 47.025 | 44.625 | 4.25
`"gf316-53"` | `"gme21.00-53"` | 52.025 | 49.625 | 4.25
`"gf316-58"` | `"gme21.00-58"` | 56.025 | 53.625 | 4.25
`"gf316-60"` | `"gme21.00-60"` | 59.025 | 56.625 | 4.25
`"gf316-66"` | `"gme21.00-66"` | 65.025 | 62.625 | 4.25
`"gf316-70"` | `"gme21.00-70"` | 69.025 | 66.625 | 4.25
`"gf316-80"` | `"gme21.00-80"` | 79.150 | 76.150 | 5.10
`"gf316-83"` | `"gme21.00-83"` | 82.500 | 79.500 | 5.10
`"gf316-90"` | `"gme21.00-90"` | 89.750 | 86.750 | 5.10

## Subsection: Visual Index

The visual index below shows representives of every threading type at the same scale.

**Figure 1.10.1:** Beverage necks (Part 1/2): compact finishes and PCO

<img align="left" alt="Visual Index Figure 1.10.1" src="images/bottlecaps/figure_1_10_1.png" width="640" height="480">

<br clear="all" />

**Figure 1.10.2:** Beverage necks (part 2/2): remaining CETIE / EN finishes.

<img align="left" alt="Visual Index Figure 1.10.2" src="images/bottlecaps/figure_1_10_2.png" width="640" height="480">

<br clear="all" />

**Figure 1.10.3:** PCF Threading.

<img align="left" alt="Visual Index Figure 1.10.3" src="images/bottlecaps/figure_1_10_3.png" width="640" height="480">

<br clear="all" />

**Figure 1.10.4:** SP threading (all but one with support enabled).

<img align="left" alt="Visual Index Figure 1.10.4" src="images/bottlecaps/figure_1_10_4.png" width="640" height="480">

<br clear="all" />

**Figure 1.10.5:** Glass and Mason threading: representative GPI-450 and GF316 sizes, regular and wide-mouth Mason.

<img align="left" alt="Visual Index Figure 1.10.5" src="images/bottlecaps/figure_1_10_5.png" width="640" height="480">

<br clear="all" />

## Section: Bottle Threading


### Module: bottle\_cap()

**Synopsis:** Creates a cap for a named bottle threading. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- bottle_cap(type, [wall], [texture], ...) [ATTACHMENTS];

**Description:** 

Creates a cap for a threading in [Supported Types](#subsection-supported-types), with its opening pointed up.
The selected `type` supplies the threading, including its position in the cap relative to the top.
You can change the cap height using `height=` which extends or shrinks the shell of the cap while preserving the
thread geometry.  A shorter shell must still contain the threading.
Set `top_wall=0` for an open sleeve.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Threading name from [Supported Types](#subsection-supported-types).
`wall`               | Side wall thickness. Default: 2
`texture`            | Surface `texture`: "none", "knurled", "sharp_knurled", "ribbed", "sharp_ribbed", or "hex_faces". Default: "none"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`height`             | Interior `height`. Omit to use the `height` provided for `type`.
`top_wall`           | Thickness of the top of the cap, or zero for an open sleeve.  Default: `wall`
`clearance`          | Radial distance to shift the cap threads outward, in addition to `$slop`. Default: determined by `type` (0 for non-SP threadings).
`lead_in`            | Common circumferential taper length at the thread root. Positive extends the run; negative tapers within it; zero disables it. Alternative to `lead_in_radius`.
`lead_in1`           | Lower-end length override, before orientation.
`lead_in2`           | Upper-end length override, before orientation.
`lead_in_radius`     | Common circular taper radius, as an alternative to length. Radius-defined ends extend the run.
`lead_in_radius1`    | Lower-end circular radius override, before orientation.
`lead_in_radius2`    | Upper-end circular radius override, before orientation.
`lead_in_shape`      | Section adjustment at both ends: `"recession"` or `"scaling"`. Default: `"recession"`
`anchor`             | Attachment anchor. Default: BOTTOM
`spin`               | Rotation about Z after anchoring. Default: 0
`orient`             | Direction of the opening after anchoring and `spin`. Default: UP
`$slop`              | Additional radial manufacturing clearance. Default: 0

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"inside-top" | Interior surface of the top panel, or its reference plane for an open sleeve.
"thread-top" | Thread edge nearest the closed end.
"thread-bottom" | Thread edge nearest the opening.

**Example 1:** 

<img align="left" alt="bottle\_cap() Example 1" src="images/bottlecaps/bottle_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    bottle_cap("pcf-38p-1", wall=2.4);

<br clear="all" /><br/>

**Example 2:** A thicker side wall with an independently specified top thickness.

<img align="left" alt="bottle\_cap() Example 2" src="images/bottlecaps/bottle_cap_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    bottle_cap("pco1881", wall=3, top_wall=1);

<br clear="all" /><br/>

**Example 3:** An open threaded sleeve for a regular-mouth Mason jar.

<img align="left" alt="bottle\_cap() Example 3" src="images/bottlecaps/bottle_cap_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    bottle_cap("mason", top_wall=0);

<br clear="all" /><br/>

**Example 4:** Default cap on the left and taller cap on the right.  Increasing height extends the skirt without moving the threads.

<img align="left" alt="bottle\_cap() Example 4" src="images/bottlecaps/bottle_cap_4.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    for (i=[0:1])
        translate([45*i,0,0])
            back_half()
                bottle_cap("38/33-3", height=i==0 ? undef : 25);

**Example 5:** An SP-425 M cap, shown in cutaway.

<img align="left" alt="bottle\_cap() Example 5" src="images/bottlecaps/bottle_cap_5.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn=72;
    back_half() bottle_cap("sp15-425m",lead_in_shape="scaling");

<br clear="all" /><br/>

---

### Module: bottle\_neck()

**Synopsis:** Creates a neck for a named bottle threading. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- bottle_neck(type, [wall], ...) [ATTACHMENTS];

**Description:** 

Creates a neck for a threading in [Supported Types](#subsection-supported-types), with its mouth at the top.
The selected `type` supplies the thread, lip and exterior outline.
The `tamper` and `support` switches control the presenceof a tamper bead or support ring if one is included in the type.
If the type does not include these features, setting these switches to `true` has no effect.  For SP threading the support
ring is off by default and can be enabled with `support=true`.
The  `base` adjustment extends (or if negative, shortens) the bottom of the selected neck.
You can suppress vents by setting `vents=false` or you can add (or move) them by giving vents as a list of angles where vents should be
cut, in which case `vent_width` must be set, either by the type or using that parameter.
You can override the type's value for the interior diameter using either `wall` or `id`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Threading name from [Supported Types](#subsection-supported-types).
`wall`               | Radial wall thickness at `neck_od`, as an alternative to `id`. Omit both to use the `type`'s interior.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`id`                 | Neck inside diameter for a cylindrical interior.
`tamper`             | Include the selected retaining bead. Default: true
`support`            | Include or omit the selected support ring. Default: the threading's normal configuration (false for SP).
`vents`              | List of angles in degrees where vertical vent slots are cut through the threads, with each slot centered on its angle. Set to `false` for no slots. Omit to retain the selected slots.
`vent_width`         | Width of each vent slot in mm at the thread root. Required when slots are requested.
`base`               | Length to extend the neck at its bottom. Negative values shorten the neck without cutting into the threads. Default: 0
`lead_in`            | Common circumferential taper length at the thread root. Positive extends the run; negative tapers within it; zero disables it. Alternative to `lead_in_radius`.
`lead_in1`           | Lower-end length override, before orientation.
`lead_in2`           | Upper-end length override, before orientation.
`lead_in_radius`     | Common circular taper radius, as an alternative to length. Radius-defined ends extend the run.
`lead_in_radius1`    | Lower-end circular radius override, before orientation.
`lead_in_radius2`    | Upper-end circular radius override, before orientation.
`lead_in_shape`      | Section adjustment at both ends: `"recession"` or `"scaling"`. Default: `"recession"`
`turns`              | Override the selected full-depth thread run. SP-425 defaults to 2.
`anchor`             | Attachment anchor. Default: `BOTTOM`
`spin`               | Rotation about Z after anchoring. Default: 0
`orient`             | Direction of the mouth after anchoring and `spin`. Default: UP

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"support-ring" | Underside datum of the selected support ring, when present.
"thread-top" | Upper thread edge after trimming.
"thread-bottom" | Lower thread edge.
"tamper-top" | Top of the retaining `bead` when present.
"tamper-bottom" | Bottom of the retaining `bead` when present.

**Example 1:** 

<img align="left" alt="bottle\_neck() Example 1" src="images/bottlecaps/bottle_neck.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    bottle_neck("38/33-3", wall=2, tamper=false);

<br clear="all" /><br/>

**Example 2:** An SP neck with the M thread profile and the optional support bead enabled.

<img align="left" alt="bottle\_neck() Example 2" src="images/bottlecaps/bottle_neck_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    bottle_neck("sp63-400M", wall=2, support=true);

<br clear="all" /><br/>

**Example 3:** A cylindrical 28 mm bore and an extended base, without the support ring or tamper bead.

<img align="left" alt="bottle\_neck() Example 3" src="images/bottlecaps/bottle_neck_3.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    bottle_neck("38/33-3", id=28, base=12,
        support=false, tamper=false);

<br clear="all" /><br/>

**Example 4:** Four added vent slots in a neck that normally has no vents.

<img align="left" alt="bottle\_neck() Example 4" src="images/bottlecaps/bottle_neck_4.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    bottle_neck("38/33-3", vents=[0,90,180,270], vent_width=2);

<br clear="all" /><br/>

**Example 5:** The same neck with default features, support off, tamper off, and both off. Only the feature switches change.

<img align="left" alt="bottle\_neck() Example 5" src="images/bottlecaps/bottle_neck_5.png" width="640" height="480">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    positions = [[-28,20],[28,20],[-28,-30],[28,-30]];
    labels = ["Default", "Support off", "Tamper off", "Both off"];
    supports = [true,false,true,false];
    tampers = [true,true,false,false];
    for (i=[0:3]) {
        p = positions[i];
        translate([p.x,p.y*cos(65),p.y*sin(65)])
            bottle_neck("38/33-3", support=supports[i], tamper=tampers[i]);
        rotate([65,0,0]) translate([p.x,p.y-9.5,60])
            color("black") linear_extrude(.02)
                text(labels[i],size=3.8,font="Arial",halign="center",valign="top");
    }

**Example 6:** SP-425 with its two-turn default and a shorter beadless alternative.

<img align="left" alt="bottle\_neck() Example 6" src="images/bottlecaps/bottle_neck_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn=72;
    left(12) bottle_neck("sp15-425",support=true);
    right(12) bottle_neck("sp15-425",support=false,turns=1.5);

**Example 7:** SP-400 and SP-444 are not interchangeable (SP-400 on the left, SP-444 on the right)

<img align="left" alt="bottle\_neck() Example 7" src="images/bottlecaps/bottle_neck_7.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn=72;
    fwd(45) bottle_neck("sp70-400",support=true);
    back(45) bottle_neck("sp70-444",support=true);

**Example 8:** Mason recession (left) and fuller scaling (right) with shorter tapers.

<img align="left" alt="bottle\_neck() Example 8" src="images/bottlecaps/bottle_neck_8.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn=128;
    left(42) bottle_neck("mason",lead_in_radius=8.5);
    right(42) bottle_neck("mason",lead_in_radius=8.5,lead_in_shape="scaling");

---

### Function: bottle\_cap\_spec()

**Synopsis:** Builds a reusable cap specification.

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- spec = bottle_cap_spec([type], ...);

**Description:** 

Builds a cap specification from a named `type`, another specification, or explicit parameters.
Explicit arguments override `spec`, which overrides the selected `type`. If you give `type`,
set it to one of the [Supported Types](#subsection-supported-types).

You can supply the required parameters explicitly to build an entirely custom threading or you can
inherit them from `type` or `spec` and then provide overrides to modify an existing threading.
A threading design requires:
* `height`
* `wall`
* `pitch`
* Exactly two of `thread_od`, `neck_od`, and `thread_depth`. If you replace any of these values then you must give two of them explicitly: none of them will be inherited.
* `clearance`
* `turns` or `turn_angle` to specify the amount of thread.
* `thread_top_gap` or `thread_helix_offset` to specify where the threads start relative to the inside top surface of the cap. The former measures to the edge of the thread and the latter measures to axial coordinate zero of the profile.
* `lead_in` or `lead_in_radius`.

You can supply `profile` to define the shape of the threads as a list of [axial, radial] point pairs
normalized by `pitch`. Both endpoints must lie at the thread root and bound the axial extent of the
profile. The profile must be narrower than one pitch and its radial extent must match the specified
thread depth. If no profile is supplied or inherited then the profile is a trapezoid and you must give
`flank_angle`.

Bottle adapters use `mate_id` to determine the corresponding neck inner diameter for the threading. This parameter
is optional. If you override the thread dimensions, pitch, number of starts, profile, flank angle or handedness then
it will not be inherited.

Choose `lead_in_shape="recession"` (the default) or `"scaling"` for both thread ends.
Give a circular `lead_in_radius` or a circumferential `lead_in` length, with numbered overrides
for lower end 1 and upper end 2. Positive lengths extend the run; negative lengths taper within it.
Zero length disables that end. A specific end overrides a common or inherited dimension.
See [Thread Taper Construction](#subsection-thread-taper-construction) for the two methods.

Without `thread_reference_d`, radial zero in the profile is at `neck_od` before clearance is applied.
A supplied `thread_reference_d` puts radial zero on that diameter instead and permits negative radial coordinates.
The threads are shifted radially outward by `clearance + $slop`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Threading name.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`spec`               | Cap specification, overrides `type`.
`wall`               | Sidewall thickness.
`top_wall`           | Thickness of the cap top, or zero for an open sleeve. Default: `wall`
`texture`            | Surface texture: `"none"`, `"knurled"`, `"sharp_knurled"`, `"ribbed"`, `"sharp_ribbed"`, or `"hex_faces"`. Default: `"none"`
`height`             | Interior height of the cap.
`thread_od`          | Diameter at the thread roots before clearance.
`neck_od`            | Diameter at the thread tips before clearance.
`thread_depth`       | Radial thread depth. Supply exactly two of `thread_od`, `neck_od`, and `thread_depth`.
`clearance`          | Radial distance to shift the cap threads outward, in addition to `$slop`.
`mate_id`            | Mating neck inside diameter for the default adapter passage.
`pitch`              | Axial distance between adjacent threads in mm.
`starts`             | Number of thread starts. Default: 1
`turns`              | Revolutions per thread start, excluding any added end tapers.
`turn_angle`         | Angular travel per thread start in degrees, as an alternative to `turns`.
`left_handed`        | Create left-handed threads. Default: `false`
`thread_phase`       | Rotation of the threading about Z, in degrees. Default: 0
`thread_top_gap`     | Axial distance from the inside top surface to the nearest edge of the thread profile at the wall.
`thread_helix_offset` | Axial distance from the inside top surface to the helix reference endpoint. Alternative to `thread_top_gap`.
`profile`            | Normalized `[axial, radial]` thread cross-section. Both endpoints lie at the root.
`thread_reference_d` | Diameter at radial coordinate zero of a supplied thread profile.
`flank_angle`        | Flank angle in degrees from the radial direction for a generated trapezoid. Ignored when a `profile` is supplied or inherited.
`lead_in`            | Common circumferential taper length at the thread root. Positive extends the run; negative tapers within it; zero disables it. Alternative to `lead_in_radius`.
`lead_in1`           | Lower-end length override, before orientation.
`lead_in2`           | Upper-end length override, before orientation.
`lead_in_radius`     | Common circular taper radius, as an alternative to length. Radius-defined ends extend the run.
`lead_in_radius1`    | Lower-end circular radius override, before orientation.
`lead_in_radius2`    | Upper-end circular radius override, before orientation.
`lead_in_shape`      | Section adjustment at both ends: `"recession"` or `"scaling"`. Default: `"recession"`

**Example 1:** 

<img align="left" alt="bottle\_cap\_spec() Example 1" src="images/bottlecaps/bottle_cap_spec.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    s = bottle_cap_spec("38/33-3", wall=3, top_wall=0);
    generic_bottle_cap(spec=s);

<br clear="all" /><br/>

---

### Function: bottle\_neck\_spec()

**Synopsis:** Builds a reusable neck specification.

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- spec = bottle_neck_spec([type], ...);

**Description:** 

Builds a neck specification from a named `type`, another specification, or explicit parameters.
Explicit arguments override `spec`, which overrides the selected `type`. If you give `type`,
set it to one of the [Supported Types](#subsection-supported-types).

You can supply the required parameters explicitly to build an entirely custom threading or you can
inherit them from `type` or `spec` and then provide overrides to modify an existing threading.
A threading design requires:
* `body_profile` or both `height` and `neck_od`.
* `wall`, `id`, or `inside_profile` to specify the neck interior.
* `root_d`, and `thread_od` for a trapezoidal thread, or `profile` with either `root_d` or  `thread_reference_d`.
* `thread_od` if `profile` is not supplied.
* `pitch`
* `turns` or `turn_angle` to specify the amount of thread.
* `thread_top_gap` or `thread_helix_offset` to specify where the threads start relative to the mouth. The former measures to the edge of the thread and the latter measures to axial coordinate zero of the profile.
* `lead_in` or `lead_in_radius`.

You can supply `profile` to define the shape of the threads as a list of [axial, radial] point pairs
normalized by `pitch`. Both endpoints must lie at the thread root and bound the axial extent of the
profile. The profile must be narrower than one pitch and its radial extent must match the thread
depth `(thread_od - root_d) / 2`. Without a `thread_od`, the profile determines the thread depth.
If no profile is supplied or inherited then the profile is a trapezoid and you must give `flank_angle`.

You can define the shape of the neck in two ways. The most general method is to
provide `body_profile`, and optionally any of `support_profile`, `inside_profile` and `tamper`.
These profiles provide a list of [radial, axial] points in millimeters tracing out the unthreaded
geometry of the neck exterior body, support ring, interior, and tamper bead.
Axial zero is at the bottom of the neck, with positive values toward the mouth.
The body profile starts at axial zero and proceeds in nondecreasing axial order to the mouth.
Its last point of the profile determines the neck height and its minimum radius determines `neck_od`.
The interior profile must span the same height.
The support ring profile and tamper profile are unioned with the body and can be toggled using
`support=false` or `tamper=false` when the specification is used.
Both profiles must overlap the body and leave the interior opening unobstructed.
If `inside_profile` is omitted then the interior is cylindrical with diameter determined by `id`
or `wall`. In this case `wall` specifies the minimum wall thickness.
You can also provide `tamper` as a triple as described below.

The second method to define the neck geometry is with neck parameters which specify its dimensions
and optional support ring and tamper bead dimensions. You must provide `neck_od` and `height`,
which specifies the height above the support ring. You can round or chamfer the mouth using
either `lip_r` or `lip_chamfer`.

If you want a support ring then use `support_d` to specify its outside diameter and `support_h`
to specify its thickness. The `support_chamfer` value gives the size of a 45 degree chamfer on
both outer edges of the support ring. Alternatively you can round one or both edges using
`support_r` which can be a rounding radius or a pair of rounding radii `[r_bot, r_top]`.
Either radius can be 0 for a sharp edge or `"auto"` for automatically computed rounding based
on the support and neck size.   You cannot combine these parameters with `body_profile`.
You can disable an inherited support ring with `support=false`.

You can add a tamper bead with a flat underside, vertical outer face, and 45 degree top slope.
You specify its dimensions with `tamper = [bottom_depth, diameter, face_height]`, where `bottom_depth`
is the distance from the mouth to the underside of the tamper bead, `diameter` is the outer
diameter of the bead, and `face_height` is the vertical height of the outer face.
You can disable an inherited tamper bead with `tamper=false`.

To create vents set `vents` to a list of angles where each vent should be centered and supply
or inherit `vent_width`. You can set `vents=false` to disable inherited vents.

The signed `base` adjustment adjusts the neck, extending the bottom as a tube for positive values or
clipping the bottom for negative values. You can clip lower neck features but you cannot clip any threads.

Choose `lead_in_shape="recession"` (the default) or `"scaling"` for both thread ends.
Give a circular `lead_in_radius` or a circumferential `lead_in` length, with numbered overrides
for lower end 1 and upper end 2. Positive lengths extend the run; negative lengths taper within it.
Zero length disables that end. A specific end overrides a common or inherited dimension.
See [Thread Taper Construction](#subsection-thread-taper-construction) for the two methods.

The `root_d` parameter gives the thread root diameter. By default, radial zero in a
supplied thread profile is at the thread root. You can instead use `thread_reference_d`
to specify the diameter at radial coordinate zero, in which case `root_d` is
calculated from the profile. If you also supply `root_d`, it must match the calculated value.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Threading name.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`spec`               | Neck specification, overrides `type`.
`wall`               | Radial neck-wall thickness, as an alternative to `id`. With `body_profile`, this is the minimum wall thickness.
`id`                 | Inside diameter of a cylindrical neck interior. Alternative to `wall`.
`inside_profile`     | Interior `[radius, height]` path in mm spanning the body height. Supplying `wall` or `id` replaces an inherited interior profile.
`neck_od`            / `neck_d`             | Outside diameter of a dimensional neck body. Cannot be supplied with `body_profile`. `neck_d` is an argument synonym; specifications use `neck_od`.
`root_d`             | Diameter at the thread roots. Calculated from `thread_reference_d` and `profile` when both are supplied.
`thread_od`          | Outside diameter of the thread crests. Calculated from `root_d` and `profile` when a profile supplies the depth.
`height`             | Neck height above the support ring. Cannot be supplied with `body_profile`.
`body_profile`       | Exterior `[radius, height]` path in mm from bottom to mouth. The minimum radius determines `neck_od`, and the last point determines body height.
`base`               | Length to extend the neck at its bottom. Negative values shorten the neck without cutting into the threads. Default: `0`
`support`            | Include or omit the support ring. Omit to retain the inherited choice, or use the dimensional ring for a fresh definition.
`support_anchor_z`   | Axial position of the "support-ring" anchor measured from the nominal bottom of the neck. Default: lowest point of the support ring.
`support_d`          | Support-ring outside diameter for a dimensional neck. Default: `0`
`support_h`          | Axial support-ring thickness for a dimensional neck. Required for a projecting support ring.
`support_r`          | Outer-edge rounding radius, or `[bottom, top]` radii. A number rounds both equally. `"auto"` requests automatic rounding. Default: `0`
`support_chamfer`    | 45-degree chamfer size on both outer support-ring edges, as an alternative to `support_r`. Default: `0`
`support_profile`    | Separate support-ring outline as `[radius, height]` points in mm. Negative heights extend the body below its nominal bottom when the ring is enabled.
`lip_r`              | Rounding radius on the outside mouth edge, for a dimensional neck. Default: `0`
`lip_chamfer`        | 45-degree chamfer size on the outside mouth edge, as an alternative to `lip_r`. Default: `0`
`tamper`             | Retaining bead: `false`, `true` to keep an inherited bead, `[bottom_depth, diameter, face_height]`, or a path of `[radius, height]` points in mm. Default: `false`
`vents`              | List of angles in degrees where vertical vent slots are cut through the threads, with each slot centered on its angle. Set to `false` for no slots. Default: `false`
`vent_width`         | Straight-line width in mm between the radial sides of each vent slot at the thread root. Required when slots are requested.
`pitch`              | Axial distance between adjacent threads in mm. The lead is `pitch * starts`.
`starts`             | Number of thread starts. Default: `1`
`turns`              | Revolutions per thread start, excluding any added end tapers.
`turn_angle`         | Angular travel per thread start in degrees, as an alternative to `turns`.
`left_handed`        | Create left-handed threads. Default: `false`
`thread_phase`       | Rotation of the threading about Z, in degrees. Default: `0`
`thread_top_gap`     | Axial distance from the mouth to the upper edge of the thread profile where it meets the neck.
`thread_helix_offset` | Axial distance from the mouth to the helix reference endpoint. Alternative to `thread_top_gap`.
`thread_top_trim`    | Clip the threading above this distance below the mouth.
`profile`            | Normalized `[axial, radial]` thread cross-section. Both endpoints lie at the root.
`thread_reference_d` | Diameter at radial coordinate zero of a supplied thread profile. Determines `root_d` together with `profile`.
`flank_angle`        | Flank angle in degrees from the radial direction for a generated trapezoid. Ignored when a `profile` is supplied or inherited.
`lead_in`            | Common circumferential taper length at the thread root. Positive extends the run; negative tapers within it; zero disables it. Alternative to `lead_in_radius`.
`lead_in1`           | Lower-end length override, before orientation.
`lead_in2`           | Upper-end length override, before orientation.
`lead_in_radius`     | Common circular taper radius, as an alternative to length. Radius-defined ends extend the run.
`lead_in_radius1`    | Lower-end circular radius override, before orientation.
`lead_in_radius2`    | Upper-end circular radius override, before orientation.
`lead_in_shape`      | Section adjustment at both ends: `"recession"` or `"scaling"`. Default: `"recession"`

**Example 1:** 

<img align="left" alt="bottle\_neck\_spec() Example 1" src="images/bottlecaps/bottle_neck_spec.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    s = bottle_neck_spec("pcf-33p-1", wall=2, tamper=false);
    generic_bottle_neck(spec=s);

<br clear="all" /><br/>

---

### Module: bottle\_adapter()

**Synopsis:** Creates an adapter with two neck or cap ends. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- bottle_adapter(neck1=|cap1=, neck2=|cap2=, [transition=], [extension=], ...) [ATTACHMENTS];

**Description:** 

Creates an adapter from two threaded ends joined back to back.
Give either `neck1` or `cap1` to specify the bottom end and either `neck2` or `cap2` to specify the top end.
Each end accepts a threading name from
[Supported Types](#subsection-supported-types) or a bottle specification structure created using
[`bottle_neck_spec()`](#function-bottle_neck_spec) or [`bottle_cap_spec()`](#function-bottle_cap_spec).

The end names describe the geometry of the adapter, not the parts it connects.
A neck end has external theads and mates with a matching cap or internally threaded part.  A cap end
has internal threads and screws onto a matching bottle neck.  Thus two cap ends connect two bottles.
In between the threaded ends sections is a central usually conical transition and two optional cylindrical extensions.
The length of the conical transition is `transition`, and `extension` gives the lengths of the two
cylindrical lengths, either as a pair `[bottom, top]` or a scalar to set both the same.
Set `transition=0` for an abrupt step between unequal connector diameters. With both extensions
also zero, the threaded ends join directly and their cross sections must overlap.

The connector normally matches each end's outside diameter. Give `max_wall` to limits the wall thickness.
(This doesn't affect the walls at the ends, which is determined by the end specifications.)

A neck passage defaults to the inside diameter at the bottom of that neck. A cap passage defaults
to `mate_id` from its specification; a custom cap needs `mate_id` or an explicit passage diameter.
The passage is cut through each cap top, leaving a surrounding seating rim unless `top_wall=0`.
A passage smaller than a neck inner diameter or cape sleeve leaves an internal step at that joint.
This internal step needs connector material to form the step, so the connector must have positive
length when you create such a constricting passage.


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`neck1`              | Neck at bottom, a name or neck specification.
`cap1`               | Cap at bottom, a name or cap specification.
`neck2`              | Neck at top, a name or neck specification.
`cap2`               | Cap at top, a name or cap specification.
`taper_len`          | Axial length of the tapered portion of the connector, excluding the straight sections. Default: 5
`max_wall`           | Maximum radial wall thickness of the connector. Default: match the outside diameters of the connected parts.
`passage_d1`         | Passage diameter at bottom. Default: neck base ID or cap `mate_id`
`passage_d2`         | Passage diameter at top. Default: neck base ID or cap `mate_id`
`taper_lead_in`      | Length of the straight connector sections, given as a scalar or a [bottom, top] pair. Default: 0
`anchor`             | Attachment anchor for the overall adapter. Default: CENTER
`spin`               | Rotation about Z after anchoring. Default: 0
`orient`             | Direction of end 2 after anchoring and `spin`. Default: UP
`$slop`              | Additional radial manufacturing clearance in cap ends. Default: 0

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"end1" | Outward-facing opening plane at Z-.
"end2" | Outward-facing opening plane at Z+.
"connector1" | Connection plane at the bottom of the connector, facing Z-.
"connector2" | Connection plane at the top of the connector, facing Z+.

**Example 1:** A cap end and a neck end joined by an 8 mm transition. The cutaway exposes the cap seating rim and tapered passage.

<img align="left" alt="bottle\_adapter() Example 1" src="images/bottlecaps/bottle_adapter.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    back_half()
        bottle_adapter(cap1="pco1881", neck2="38/33-3", transition=8);

**Example 2:** The same cap/neck adapter with 2 mm and 5 mm cylindrical extensions around the transition, shown in cutaway.

<img align="left" alt="bottle\_adapter() Example 2" src="images/bottlecaps/bottle_adapter_2.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    back_half()
        bottle_adapter(cap1="pco1881", neck2="38/33-3",
            transition=8, extension=[2,5]);

**Example 3:** Two cap ends joined directly, with no connector length. The cutaway shows the passage through both cap tops.

<img align="left" alt="bottle\_adapter() Example 3" src="images/bottlecaps/bottle_adapter_3.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    back_half()
        bottle_adapter(cap1="pco1881", cap2="pco1881",
            transition=0, extension=0);

**Example 4:** Two equal cap ends separated by a straight connector: zero transition and a 6 mm extension at each end. Shown in cutaway.

<img align="left" alt="bottle\_adapter() Example 4" src="images/bottlecaps/bottle_adapter_4.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    back_half()
        bottle_adapter(cap1="pco1881", cap2="pco1881",
            transition=0, extension=6);

**Example 5:** Two cap ends for coupling two existing bottle necks of different types. The cutaway shows the tapered passage; max\_wall limits the connector wall independently of the cap walls.

<img align="left" alt="bottle\_adapter() Example 5" src="images/bottlecaps/bottle_adapter_5.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    back_half()
        bottle_adapter(cap1="pco1881", cap2="38/33-3",
            transition=8, max_wall=2);

**Example 6:** An adapter made from two externally threaded neck ends, for mating with two matching caps or internally threaded parts. This is not a coupler for two existing bottle necks.

<img align="left" alt="bottle\_adapter() Example 6" src="images/bottlecaps/bottle_adapter_6.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    bottle_adapter(neck1="sp28-400", neck2="38/33-3", transition=8);

**Example 7:** A connector passage smaller than the neck bores. The cutaway shows the internal steps created by setting both passage diameters to 18 mm.

<img align="left" alt="bottle\_adapter() Example 7" src="images/bottlecaps/bottle_adapter_7.png" width="480" height="360">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    $fn = 72;
    lower = bottle_neck_spec("sp28-400", wall=2, support=true);
    upper = bottle_neck_spec("38/33-3", id=24,
        support=false, tamper=false);
    back_half()
        bottle_adapter(neck1=lower, neck2=upper, transition=8,
            passage_d1=18, passage_d2=18);

---

## Section: Compatibility Interfaces

These supported interfaces use the same threading definitions as [`bottle_cap()`](#module-bottle_cap) and [`bottle_neck()`](#module-bottle_neck)
while accepting family-specific arguments. Use the common constructors for selection by threading name.
The entries below explain their equivalent selections and any parameter translations.
These interfaces remain supported. The retiring adapters are listed in [Legacy Adapters](#section-legacy-adapters).

### Module: pco1810\_neck()

**Synopsis:** Creates a neck for a PCO1810 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- pco1810_neck([wall]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same PCO threading definitions as [`bottle_neck()`](#module-bottle_neck).
`wall` selects the cylindrical interior. The historical `"tamper-ring"` `anchor` is retained.
For example, the corresponding named selection is `bottle_neck("pco1810")`.
See [PCO Threading](#subsection-pco-threading) for the family explanation. This interface remains supported.

Creates a PCO1810 neck with the specified rounded thread and neck outline. See [PCO
Threading](#subsection-pco-threading) and [Supported Types](#subsection-supported-types). An explicit
`wall` replaces the shaped interior with a cylindrical inside surface.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Neck `wall` thickness. Omit to use the interior specified by the neck drawing.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`anchor`             | Translate so `anchor` point is at origin (0,0,0). See [anchor](attachments.scad#subsection-anchor).  Default: "support-ring"
`spin`               | Rotate this many degrees around the Z axis after `anchor`.  See [spin](attachments.scad#subsection-spin). Default: 0
`orient`             | Vector to rotate top toward, after `spin`.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"support-ring" | Underside of the support ring when that datum is present.
"thread-top" | Upper edge of the thread, after any trim.
"thread-bottom" | Lower edge of the thread profile.
"tamper-ring" | Top of the retaining-`bead` channel.

**Example 1:** 

<img align="left" alt="pco1810\_neck() Example 1" src="images/bottlecaps/pco1810_neck.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    pco1810_neck();

<br clear="all" /><br/>

---

### Module: pco1810\_cap()

**Synopsis:** Creates a cap for a PCO1810 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- pco1810_cap([h], [r|d], [wall], [texture]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same PCO threading definitions as [`bottle_cap()`](#module-bottle_cap).
Creates a PCO1810 mating cap with the selected `wall` thickness and outside `texture`. See [PCO
Threading](#subsection-pco-threading) and [Supported Types](#subsection-supported-types). The h argument
is total `height`; it includes a top `wall` equal to the side `wall`. Specifying r or d determines that `wall`
thickness from the cavity diameter.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`h`                  | Total `height`, including the top `wall`. Default: specified interior `height` plus resolved `wall`
`r`                  | Outside radius; sets `wall` thickness when supplied. Default: derived from `wall`
`d`                  | Outside diameter; sets `wall` thickness when supplied. Default: derived from `wall`
`wall`               | Side and top-wall thickness. Default: 2, or derived from r/d
`texture`            | Surface `texture`: "none", "knurled", "sharp_knurled", "ribbed", "sharp_ribbed", or "hex_faces". Default: "none"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`anchor`             | Translate so `anchor` point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `BOTTOM`
`spin`               | Rotate this many degrees around the Z axis after `anchor`. See [spin](attachments.scad#subsection-spin)  Default: 0
`orient`             | Vector to rotate top toward, after `spin`. See [orient](attachments.scad#subsection-orient). Default: `UP`
`$slop`              | Additional radial manufacturing clearance. Default: 0

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"inside-top" | Inside surface of the closed end, or its reference plane for `top_wall=0`.
"thread-top" | Thread edge nearest the closed end.
"thread-bottom" | Thread edge nearest the opening.

**Example 1:** 

<img align="left" alt="pco1810\_cap() Example 1" src="images/bottlecaps/pco1810_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    pco1810_cap();

<br clear="all" /><br/>

---

### Module: pco1881\_neck()

**Synopsis:** Creates a neck for a PCO1881 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- pco1881_neck([wall]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same PCO threading definitions as [`bottle_neck()`](#module-bottle_neck).
Creates a PCO1881 neck with the specified rounded thread and neck outline. See [PCO
Threading](#subsection-pco-threading) and [Supported Types](#subsection-supported-types). An explicit
`wall` replaces the shaped interior with a cylindrical inside surface.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Neck `wall` thickness. Omit to use the interior specified by the PCO standard.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`anchor`             | Translate so `anchor` point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: "support-ring"
`spin`               | Rotate this many degrees around the Z axis after `anchor`.  See [spin](attachments.scad#subsection-spin). Default: 0
`orient`             | Vector to rotate top toward, after `spin`.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"support-ring" | Underside of the support ring when that datum is present.
"thread-top" | Upper edge of the thread, after any trim.
"thread-bottom" | Lower edge of the thread profile.
"tamper-ring" | Top of the retaining-`bead` channel.

**Example 1:** 

<img align="left" alt="pco1881\_neck() Example 1" src="images/bottlecaps/pco1881_neck.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    pco1881_neck();

<br clear="all" /><br/>

---

### Module: pco1881\_cap()

**Synopsis:** Creates a cap for a PCO1881 standard bottle. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- pco1881_cap(wall, [texture]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same PCO threading definitions as [`bottle_cap()`](#module-bottle_cap).
Creates a PCO1881 mating cap with the selected `wall` thickness and outside `texture`. See [PCO
Threading](#subsection-pco-threading) and [Supported Types](#subsection-supported-types).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Side and top-wall thickness in mm. Default: 2
`texture`            | Surface `texture`: "none", "knurled", "sharp_knurled", "ribbed", "sharp_ribbed", or "hex_faces". Default: "none"

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`anchor`             | Translate so `anchor` point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `BOTTOM`
`spin`               | Rotate this many degrees around the Z axis after `anchor`. See [spin](attachments.scad#subsection-spin). Default: 0
`orient`             | Vector to rotate top toward, after `spin`.  See [orient](attachments.scad#subsection-orient).  Default: `UP`
`$slop`              | Additional radial manufacturing clearance. Default: 0

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"inside-top" | Inside surface of the closed end, or its reference plane for `top_wall=0`.
"thread-top" | Thread edge nearest the closed end.
"thread-bottom" | Thread edge nearest the opening.

**Example 1:** 

<img align="left" alt="pco1881\_cap() Example 1" src="images/bottlecaps/pco1881_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    pco1881_cap();

<br clear="all" /><br/>

---

### Module: sp\_neck()

**Synopsis:** Creates an SPI threaded bottle neck. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- sp_neck(diam, type, wall|id=, [style=], [bead=]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same SP threading definitions as [`bottle_neck()`](#module-bottle_neck).
Creates an externally threaded SP bottle or jar neck. Supply `wall` or `id` to set its interior; `bead` adds a
ring below the threads. See [SPI Threading](#subsection-spi-threading) and [Supported
Types](#subsection-supported-types).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Nominal thread diameter in mm. See [Supported Types](#subsection-supported-types).
`type`               | Thread series: 400, 410, 415, 425, or 444. See [Supported Types](#subsection-supported-types).
`wall`               | Radial `wall` thickness; supply `wall` or `id`.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`id`                 | Neck inside diameter in mm, as an alternative to `wall`.
`style`              | Either "L" or "M" to specify the thread `style`.  Default: "L"
`bead`               | if true apply a `bead` to the neck.  Default: false
`anchor`             | Translate so `anchor` point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `BOTTOM`
`spin`               | Rotate this many degrees around the Z axis after `anchor`.  See [spin](attachments.scad#subsection-spin). Default: 0
`orient`             | Vector to rotate top toward, after `spin`.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Example 1:** 

<img align="left" alt="sp\_neck() Example 1" src="images/bottlecaps/sp_neck.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    sp_neck(48,400,2,style="M");

<br clear="all" /><br/>

---

### Module: sp\_cap()

**Synopsis:** Creates an SPI threaded bottle cap. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- sp_cap(diam, type, wall, [style=], [top_adj=], [bot_adj=], [texture=], [$slop=]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same SP threading definitions as [`bottle_cap()`](#module-bottle_cap).
Creates a mating SP cap. The radial cavity allowance is 10% of thread depth plus `$slop`. The `top_adj` parameter reduces
the space above the threading and `bot_adj` shortens the skirt below it. Both adjustments affect the seated
position. See [SPI Threading](#subsection-spi-threading) and [Supported
Types](#subsection-supported-types).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Nominal thread diameter in mm. See [Supported Types](#subsection-supported-types).
`type`               | Thread series: 400, 410, 415, 425, or 444. See [Supported Types](#subsection-supported-types).
`wall`               | Radial `wall` thickness. Default: 2

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`style`              | Either "L" or "M" to specify the thread `style`.  Default: "L"
`top_adj`            | Amount to reduce top space in the cap, which means it doesn't screw down as far.  Default: 0
`bot_adj`            | Amount to reduce extension of cap at the bottom, which also means it doesn't screw down as far.  Default: 0
`texture`            | Surface `texture`: "none", "knurled", "sharp_knurled", "ribbed", "sharp_ribbed", or "hex_faces". Default: "none"
`$slop`              | Increase inner diameter by `2 * $slop`.
`anchor`             | Translate so `anchor` point is at origin (0,0,0).  See [anchor](attachments.scad#subsection-anchor).  Default: `BOTTOM`
`spin`               | Rotate this many degrees around the Z axis after `anchor`.  See [spin](attachments.scad#subsection-spin). Default: 0
`orient`             | Vector to rotate top toward, after `spin`.  See [orient](attachments.scad#subsection-orient).  Default: `UP`

**Example 1:** 

<img align="left" alt="sp\_cap() Example 1" src="images/bottlecaps/sp_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    sp_cap(48,400,2,style="M");

<br clear="all" /><br/>

---

### Function: sp\_diameter()

**Synopsis:** Returns the tabulated thread-crest diameter of an SP bottle neck.

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- true_diam = sp_diameter(diam,type)

**Description:** 

Returns the tabulated thread-crest diameter for a nominal SP diameter and series. The supported
combinations and their thread extent are in [Supported Types](#subsection-supported-types).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Nominal thread diameter in mm. See [Supported Types](#subsection-supported-types).
`type`               | Thread series: 400, 410, 415, 425, or 444. See [Supported Types](#subsection-supported-types).

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    echo(sp_diameter(48,400));

<br clear="all" /><br/>

---

### Module: mason\_neck()

**Synopsis:** Creates a GPI glass neck using separate size and series arguments. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- mason_neck(diam, type, [wall], [id=], [style=], [bead=]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper for [`bottle_neck()`](#module-bottle_neck) using the GPI glass definitions.
See [Mason Jars and GPI Glass Threading](#subsection-mason-jars-and-gpi-glass-threading)
for the series and profiles, and [Supported Types](#subsection-supported-types) for dimensions.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Nominal glass-threading size. See [Supported Types](#subsection-supported-types).
`type`               | GPI series, 450 or 460.
`wall`               | Radial neck wall thickness, as an alternative to `id`.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`id`                 | Cylindrical neck inside diameter, as an alternative to `wall`.
`style`              | GPI profile letter: A/B for 70-460, C/D for 86-460, or B for 70/86/96-450. Omit to use the selected size's default.
`bead`               | Include the separate transfer bead. Default: true
`anchor`             | Attachment anchor. Default: `BOTTOM`
`spin`               | Rotation about Z after anchoring. Default: 0
`orient`             | Direction of the mouth. Default: `UP`

**Example 1:** 

<img align="left" alt="mason\_neck() Example 1" src="images/bottlecaps/mason_neck.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    mason_neck(70,460,wall=2,style="B");

<br clear="all" /><br/>

---

### Module: mason\_cap()

**Synopsis:** Creates a GPI glass-threaded cap using separate size and series arguments. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- mason_cap(diam, type, [wall], [style=], [top_adj=], [bot_adj=], [texture=]) [ATTACHMENTS];

**Description:** 

Compatibility wrapper using the same GPI cap definitions as [`bottle_cap()`](#module-bottle_cap).
See [Mason Jars and GPI Glass Threading](#subsection-mason-jars-and-gpi-glass-threading)
and [Supported Types](#subsection-supported-types).

The `top_adj` parameter moves the thread toward the inside top; `bot_adj` shortens the skirt at its opening.
These adjustments must leave the complete thread inside the shell. Use [`bottle_cap_spec()`](#function-bottle_cap_spec)
and [`generic_bottle_cap()`](#module-generic_bottle_cap) for other custom construction choices.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Nominal glass-threading size. See [Supported Types](#subsection-supported-types).
`type`               | GPI series, 450 or 460.
`wall`               | Cap side and top-wall thickness. Default: 2

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`style`              | GPI profile letter: A/B for 70-460, C/D for 86-460, or B for 70/86/96-450. Omit to use the selected size's default.
`top_adj`            | Axial displacement of the thread toward the inside top. Default: 0
`bot_adj`            | Reduction in skirt height. Default: 0
`texture`            | Exterior texture: `"none"`, `"knurled"`, `"sharp_knurled"`, `"ribbed"`, `"sharp_ribbed"`, or `"hex_faces"`. Default: `"none"`
`anchor`             | Attachment anchor. Default: `BOTTOM`
`spin`               | Rotation about Z after anchoring. Default: 0
`orient`             | Direction of the opening. Default: `UP`
`$slop`              | Additional radial printing clearance. Default: 0

**Example 1:** 

<img align="left" alt="mason\_cap() Example 1" src="images/bottlecaps/mason_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    mason_cap(86,460,wall=2,style="C");

<br clear="all" /><br/>

---

## Section: Generic Bottle Threading

Construct threadings from dimensions and profiles or from a bottle specification structure.
Named types are listed in [Supported Types](#subsection-supported-types).

### Module: generic\_bottle\_neck()

**Synopsis:** Creates a generic threaded bottle neck. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- generic_bottle_neck([wall], [id=], [neck_od=|neck_d=], ...) [ATTACHMENTS];

**Description:** 

Creates an externally threaded neck with its mouth at the top.
You can supply the neck parameters directly or inherit them from `spec` and then provide overrides.
Use [`bottle_neck_spec()`](#function-bottle_neck_spec) to create a specification, including one based on a named threading.
Unlike the specification maker, this module supplies legacy defaults for omitted dimensions and features.

A complete threading design requires the following choices, either supplied, inherited, or filled in by
the defaults:
* `body_profile`, or both `height` and `neck_od`.
* `wall`, `id`, or `inside_profile` to specify the neck interior.
* `root_d`, or `thread_reference_d` if a `profile` is supplied.
* `thread_od` if no `profile` is supplied.
* `pitch`.
* `turns` or `turn_angle` to specify the amount of thread.
* `thread_top_gap` or `thread_helix_offset` to specify where the threads start relative to the mouth. The former measures to the edge of the thread and the latter measures to axial coordinate zero of the profile.
* `lead_in` or `lead_in_radius`.

You can supply `profile` to define the shape of the threads as a list of [axial, radial] point pairs
normalized by `pitch`. Both endpoints must lie at the thread root and bound the axial extent of the
profile. The profile must be narrower than one pitch and its radial extent must match the thread
depth `(thread_od - root_d) / 2`. Without a `thread_od`, the profile determines the thread depth.
If no profile is supplied or inherited then the profile is a trapezoid defined by `flank_angle`.

You can define the shape of the neck in two ways. The most general method is to
provide `body_profile`, and optionally any of `support_profile`, `inside_profile` and `tamper`.
These profiles provide a list of [radial, axial] points in mm tracing out the unthreaded
geometry of the neck exterior body, support ring, interior, and tamper bead.
Axial zero is at the nominal bottom of the neck, with positive values toward the mouth.
The body profile starts at axial zero and proceeds in nondecreasing axial order to the mouth.
Its last point determines the neck height and its minimum radius determines `neck_od`.
The interior profile must span the same height. If `inside_profile` is omitted then the
interior is cylindrical with diameter determined by `id` or `wall`. In this case `wall`
specifies the minimum wall thickness. Supplying `wall` or `id` replaces an inherited interior profile.
The support ring and tamper bead profiles are unioned with the body. Both must overlap the
body and leave the interior opening unobstructed. You can disable either feature with
`support=false` or `tamper=false`.
Replacing `body_profile` removes inherited dimensional neck parameters and separate support
and tamper outlines.  Dimensional neck parameters cannot
be supplied with `body_profile`, even if the profile is inherited.

The second method to define the neck geometry is with `neck_od` and `height`, which specifies
the height above the support ring. You can round or chamfer the mouth using either `lip_r` or
`lip_chamfer`. If you want a support ring then use `support_d` to specify its outside diameter
and `support_h` to specify its thickness. The `support_chamfer` value gives the size of a 45 degree
chamfer on both outer edges of the support ring. Alternatively you can round one or both edges
using `support_r`, which can be a radius or a pair of radii `[r_bot, r_top]`. Either radius can
be 0 for a sharp edge or `"auto"` for automatically computed rounding.
These parameters cannot be used with `body_profile`.

You can add a tamper bead with a flat underside, vertical outer face, and 45 degree top slope.
You specify its dimensions with `tamper = [bottom_depth, diameter, face_height]`, where `bottom_depth`
is the distance from the mouth to the underside of the bead, `diameter` is the outer diameter,
and `face_height` is the vertical height of the outer face. You can also supply the tamper profile
directly, using the same coordinates as `body_profile`.

To create vents set `vents` to a list of angles where each vent should be centered and supply or
inherit `vent_width`, or use its default. You can set `vents=false` to disable inherited vents.

The signed `base` adjustment adjusts the neck, extending the bottom as a tube for positive values or
clipping the bottom for negative values. You can clip lower neck features but you cannot clip any threads.

Thread shape can be `lead_in_shape="recession"` (the default) or `"scaling"`.
The amount of lead_in is given by the
`lead_in_radius` or a circumferential `lead_in` length.
Positive lengths extend the run; negative lengths taper within it.
Zero length disables lead in.
See [Thread Taper Construction](#subsection-thread-taper-construction) for details on the two methods.
Automatic negative `lead_in` lengths are limited to one quarter of the circumferential run
at each end.

Without `thread_reference_d`, radial zero in the profile is at the neck's thread-root diameter `root_d`.
A supplied `thread_reference_d` puts radial zero on that diameter instead and permits negative radial coordinates.
The reference diameter and profile determine `root_d`.
If you also supply `root_d`, it must match the calculated value. Lead-in lengths are measured
around the thread root diameter.
The thread roots must overlap the body throughout the threaded region.
Thread root backing is automatic. Very coarse facet settings may be increased when needed
to fit the backing within the wall.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Radial neck-wall thickness, as an alternative to `id`. With `body_profile`, this is the minimum wall thickness.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`id`                 | Inside diameter of a cylindrical neck interior. Alternative to `wall`. Default: interior-profile reference when supplied, otherwise `21.74`
`inside_profile`     | Interior `[radius, height]` path in mm spanning the body height. Supplying `wall` or `id` replaces an inherited interior profile.
`spec`               | Neck specification. Explicit arguments override its values.
`neck_od`            / `neck_d`             | Outside diameter of a dimensional neck body. Cannot be supplied with `body_profile`. `neck_d` is an argument synonym; specifications use `neck_od`. Default: `26.19`
`root_d`             | Diameter at the thread roots. Calculated from `thread_reference_d` and `profile` when both are supplied. Otherwise default: `neck_od - 0.8 * neck_od / 26.19`
`thread_od`          | Outside diameter of the thread crests. Calculated from `root_d` and `profile` when a profile supplies the depth. Default without a `profile`: `27.4`
`height`             | Neck height above the support ring. Cannot be supplied with `body_profile`. Default: `17`
`body_profile`       | Exterior `[radius, height]` path in mm from bottom to mouth. The minimum radius determines `neck_od`, and the last point determines body height.
`base`               | Length to extend the neck at its bottom. Negative values shorten the neck without cutting into the threads. Default: `0`
`support`            | Include or omit the support ring. Omit to retain the inherited choice, or use the dimensional ring for a fresh definition.
`support_anchor_z`   | Axial position of the "support-ring" anchor measured from the nominal bottom of the neck. Default: lowest point of the support ring.
`support_d`          | Support-ring outside diameter for a dimensional neck. Default: `33`
`support_h`          | Axial support-ring thickness for a dimensional neck. Default: `max(1, height / 17)`
`support_r`          | Outer-edge rounding radius, or `[bottom, top]` radii. A number rounds both equally. `"auto"` requests automatic rounding. Default: `[0,"auto"]`; `round_supp=true` selects `"auto"`
`round_supp`         | Compatibility switch for calculated support rounding: `true` rounds both outer edges; `false` rounds the top only. Alternative to `support_r`. Default: `false`
`support_chamfer`    | 45-degree chamfer size on both outer support-ring edges, as an alternative to `support_r`. Default: `0`
`support_profile`    | Separate support-ring outline as `[radius, height]` points in mm. Negative heights extend the body below its nominal bottom when the ring is enabled.
`lip_r`              | Rounding radius on the outside mouth edge, for a dimensional neck. Default: `0.58 * neck_od / 26.19` when it fits, otherwise `0`
`lip_chamfer`        | 45-degree chamfer size on the outside mouth edge, as an alternative to `lip_r`. Default: `0`
`tamper`             | Retaining bead: `false`, `true` to keep an inherited bead, `[bottom_depth, diameter, face_height]`, or a path of `[radius, height]` points in mm. Default: `false`
`vents`              | List of angles in degrees where vertical vent slots are cut through the threads, with each slot centered on its angle. Set to `false` for no slots. Default: `[62,118,242,298]`
`vent_width`         | Straight-line width in mm between the radial sides of each vent slot at the thread root. Default: `1.82 * neck_od / 26.19`. Used when slots are requested.
`pitch`              | Axial distance between adjacent threads in mm. The lead is `pitch * starts`. Default: `2.7`
`starts`             | Number of thread starts. Default: `1`
`turns`              | Revolutions per thread start, excluding any added end tapers. Default: `0.6167 * (height - pitch - lip_r) / (pitch * starts)`
`turn_angle`         | Angular travel per thread start in degrees, as an alternative to `turns`.
`left_handed`        | Create left-handed threads. Default: `false`
`thread_phase`       | Rotation of the threading about Z, in degrees. Default: `0`
`thread_top_gap`     | Axial distance from the mouth to the upper edge of the thread profile where it meets the neck. Default: calculated to leave a small space above the threads below the lip rounding
`thread_helix_offset` | Axial distance from the mouth to the helix reference endpoint. Alternative to `thread_top_gap`.
`thread_top_trim`    | Clip the threading above this distance below the mouth.
`profile`            | Normalized `[axial, radial]` thread cross-section. Both endpoints lie at the root.
`thread_reference_d` | Diameter at radial coordinate zero of a supplied thread profile. Determines `root_d` together with `profile`.
`flank_angle`        | Flank angle in degrees from the radial direction for a generated trapezoid. Ignored when a `profile` is supplied or inherited. Default: `15`
`lead_in`            | Common circumferential taper length at the thread root. Positive extends the run; negative tapers within it; zero disables it. Alternative to `lead_in_radius`.
`lead_in1`           | Lower-end length override, before orientation.
`lead_in2`           | Upper-end length override, before orientation.
`lead_in_radius`     | Common circular taper radius, as an alternative to length. Radius-defined ends extend the run.
`lead_in_radius1`    | Lower-end circular radius override, before orientation.
`lead_in_radius2`    | Upper-end circular radius override, before orientation.
`lead_in_shape`      | Section adjustment at both ends: `"recession"` or `"scaling"`. Default: `"recession"`
`anchor`             | Attachment anchor. Default: `BOTTOM`
`spin`               | Rotation about Z after anchoring. Default: `0`
`orient`             | Direction of the opening after anchoring and `spin`. Default: `UP`

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"support-ring" | Support-ring reference plane, when the ring is present.
"thread-top" | Upper thread edge after trimming.
"thread-bottom" | Lower thread edge.
"tamper-top" | Top of the retaining `bead` when present.
"tamper-bottom" | Bottom of the retaining `bead` when present.

**Example 1:** 

<img align="left" alt="generic\_bottle\_neck() Example 1" src="images/bottlecaps/generic_bottle_neck.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    generic_bottle_neck(wall=2,neck_od=36,thread_od=39,height=15,support_d=42,
        pitch=3.2,starts=3,turn_angle=360,support_r=[0,"auto"],vents=false);

---

### Module: generic\_bottle\_cap()

**Synopsis:** Creates a generic threaded bottle cap. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- generic_bottle_cap([wall], [texture], ...) [ATTACHMENTS];

**Description:** 

Creates an internally threaded cap with its top panel toward Z- and opening toward Z+.
The total cap height is `height + top_wall`. Set `top_wall=0` for an open sleeve.
You can supply the cap parameters directly or inherit them from `spec` and then provide overrides.
Use [`bottle_cap_spec()`](#function-bottle_cap_spec) to create a specification, including one based on a named threading.
Unlike the specification maker, this module supplies legacy defaults for omitted dimensions.

A complete threading design requires the following choices, either supplied, inherited, or filled in by
the defaults in Arguments:
* `height` (required, with no default).
* `wall`.
* `pitch`.
* Exactly two of `thread_od`, `neck_od`, and `thread_depth` (required, with no defaults). If you replace any of
  these values then you must give two of them explicitly: none of them will be inherited.
* `clearance`.
* `turns` or `turn_angle` to specify the amount of thread.
* `thread_top_gap` or `thread_helix_offset` to specify where the threads start relative to the inside top surface of the cap. The former measures to the edge of the thread and the latter measures to axial coordinate zero of the profile.
* `lead_in` or `lead_in_radius`.

You can supply `profile` to define the shape of the threads as a list of [axial, radial] point pairs
normalized by `pitch`. Both endpoints must lie at the thread root and bound the axial extent of the
profile. The profile must be narrower than one pitch and its radial extent must match the specified
thread depth.
If no profile is supplied or inherited then the profile is a trapezoid defined by `flank_angle`.

Bottle adapters use `mate_id` to determine the corresponding neck inner diameter for the threading. This parameter
is optional. If you override the thread dimensions, pitch, number of starts, profile, flank angle or handedness then
it will not be inherited.

Thread shape can be `lead_in_shape="recession"` (the default) or `"scaling"`.
The amount of lead_in is given by the
`lead_in_radius` or a circumferential `lead_in` length.
Positive lengths extend the run; negative lengths taper within it.
Zero length disables lead in.
See [Thread Taper Construction](#subsection-thread-taper-construction) for details on the two methods.
Automatic negative `lead_in` lengths are limited to one quarter of the circumferential run
at each end.

Without `thread_reference_d`, radial zero in the profile is at `neck_od` before clearance is applied.
A supplied `thread_reference_d` puts radial zero on that diameter instead and permits negative radial coordinates.
The threads are shifted radially outward by `clearance + $slop`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Sidewall thickness. Default: `2`
`texture`            | Surface texture: `"none"`, `"knurled"`, `"sharp_knurled"`, `"ribbed"`, `"sharp_ribbed"`, or `"hex_faces"`. Default: `"none"`

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`top_wall`           | Thickness of the cap top, or zero for an open sleeve. Default: `wall`
`spec`               | Cap specification. Explicit arguments override its values.
`height`             | Interior height of the cap.
`thread_od`          | Diameter at the thread roots before clearance.
`neck_od`            | Diameter at the thread tips before clearance.
`thread_depth`       | Radial thread depth. Supply exactly two of `thread_od`, `neck_od`, and `thread_depth`.
`clearance`          | Radial distance to shift the cap threads outward, in addition to `$slop`. Default: `0.2`
`tolerance`          | Deprecated alias for `clearance`. Do not supply both.
`mate_id`            | Mating neck inside diameter for the default adapter passage.
`pitch`              | Axial distance between adjacent threads in mm. The lead is `pitch * starts`. Default: `2.7`
`starts`             | Number of thread starts. Default: `1`
`turns`              | Revolutions per thread start, excluding any added end tapers. Default: `(height - pitch) / (pitch * starts)`
`turn_angle`         | Angular travel per thread start in degrees, as an alternative to `turns`.
`left_handed`        | Create left-handed threads. Default: `false`
`thread_phase`       | Rotation of the threading about Z, in degrees. Default: `0`
`thread_top_gap`     | Axial distance from the inside top surface to the nearest edge of the thread profile at the wall. Default: `pitch / 2 + pitch * min(column(profile, 0))`
`thread_helix_offset` | Axial distance from the inside top surface to the helix reference endpoint. Alternative to `thread_top_gap`.
`profile`            | Normalized `[axial, radial]` thread cross-section. Both endpoints lie at the root.
`thread_reference_d` | Diameter at radial coordinate zero of a supplied thread profile.
`flank_angle`        | Flank angle in degrees from the radial direction for a generated trapezoid. Ignored when a `profile` is supplied or inherited. Default: `15`
`lead_in`            | Common circumferential taper length at the thread root. Positive extends the run; negative tapers within it; zero disables it. Alternative to `lead_in_radius`.
`lead_in1`           | Lower-end length override, before orientation.
`lead_in2`           | Upper-end length override, before orientation.
`lead_in_radius`     | Common circular taper radius, as an alternative to length. Radius-defined ends extend the run.
`lead_in_radius1`    | Lower-end circular radius override, before orientation.
`lead_in_radius2`    | Upper-end circular radius override, before orientation.
`lead_in_shape`      | Section adjustment at both ends: `"recession"` or `"scaling"`. Default: `"recession"`
`anchor`             | Attachment anchor. Default: `BOTTOM`
`spin`               | Rotation about Z after anchoring. Default: `0`
`orient`             | Direction of the opening after anchoring and `spin`. Default: `UP`
`$slop`              | Additional radial manufacturing clearance. Default: `0`

**Named Anchors:** 

Anchor Name | Position
----------- | --------
"inside-top" | Interior top-panel surface, or its reference plane for an open sleeve.
"thread-top" | Thread edge nearest the top panel.
"thread-bottom" | Thread edge nearest the opening.

**Example 1:** 

<img align="left" alt="generic\_bottle\_cap() Example 1" src="images/bottlecaps/generic_bottle_cap.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    generic_bottle_cap(neck_od=25,thread_od=27.4,height=12,wall=2);

---

### Function: bottle\_thread\_profile()

**Synopsis:** Converts a measured thread cross-section into a normalized thread profile.

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- profile = bottle_thread_profile(points, pitch, [internal=]);

**Description:** 

Converts a measured axial cross-section in [radial, axial] millimeters to the [axial, radial]
coordinates normalized by `pitch` that thread_helix() and the generic bottle constructors use. The axial
extent is centered at zero. For a cap, the axial direction is reflected and the radial origin moves from
the `wall` to the inward thread tip.

List the points from bottom to top as the thread sits on an upright bottle. Both endpoints are at the
root with radial coordinate zero. Neck offsets extend outward and are positive; cap offsets extend
inward and are negative. The result is the nominal `profile` used before construction overlap is added.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`points`             | Measured [radial, axial] points, including both root edges.
`pitch`              | Axial distance between adjacent threads.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`internal`           | True for a cap `profile` with negative radial offsets. Default: false

**Example 1:** 

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    profile = bottle_thread_profile([[0,0],[1.2,.4],[1.2,.9],[0,1.9]],3.63);

<br clear="all" /><br/>

---

## Section: Legacy Adapters

To improve flexibility and usability, these adapter modules have been replaced by [`bottle_adapter()`](#module-bottle_adapter),
and will be removed in July 2027.  The legacy modules list the top first and the bottom second, so
when translating them the first adapter listed becomes end 2 for [`bottle_adapter()`](#module-bottle_adapter) and the second listed
end becomes end 1.

Legacy call | New bottom | New top
----------- | -------------- | --------------
bottle_adapter_neck_to_cap | `cap1` from old cap arguments | `neck2` from old neck arguments
bottle_adapter_cap_to_cap | `cap1` from old end 2 | `cap2` from old end 1
bottle_adapter_neck_to_neck | `neck1` from old end 2 | `neck2` from old end 1

Legacy parameter | Migration
---------------- | ---------
d | `transition = d - 2 * min(taper_lead_in, d/2)`.
`taper_lead_in` | `extension = min(taper_lead_in, d/2)` at each end.
`cap_h`, `cap_h1`, `cap_h2` | `height` in the corresponding bottle_cap_spec()
`cap_thread_depth`, `cap_thread_depth1`, `cap_thread_depth2` | `thread_depth` in that cap specification
`cap_neck_od`, `cap_neck_od1`, `cap_neck_od2` | `neck_od` in that cap specification
`cap_thread_pitch`, `cap_thread_pitch1`, `cap_thread_pitch2` | `pitch` in that cap specification
`cap_thread_taper` | `flank_angle` in the cap specification
`cap_wall` | `wall` and `top_wall` in the cap specification
`texture` | Apply to each cap specification
`tolerance` | `clearance` in each cap specification
`neck_d`, `neck_od1`, `neck_od2` | `neck_od` in the neck specification
`neck_id`, `neck_id1`, `neck_id2` (neck ends) | `id` in the neck specification
`neck_thread_od`, `thread_od1`, `thread_od2` | `thread_od` in the neck specification
`neck_h`, `height1`, `height2` | `height` in the neck specification
`neck_thread_pitch`, `thread_pitch1`, `pitch2` | `pitch` in the neck specification
`neck_support_od`, `support_od1`, `support_od2` | `support_d` in the neck specification
`cap_neck_id` (mixed adapter) | `passage_d1`
`wall` (neck-containing adapters) | Connector `max_wall`; check the support-ring outline separately
`wall` (cap-to-cap) | `wall` and `top_wall` in both cap specifications; choose connector `max_wall` separately
`neck_id` (cap-to-cap) | This argument was ignored. Set `passage_d1` and `passage_d2` explicitly.

Some of the old connector characteristics different somewhat from the new ones.  The converisons
should produce a comparable, but not necessariliy identical part.

## Subsection: Migration Examples

These examples translate dimensions and preserve which end faces the top and bottom.  In the new
module, the geometry of the parts is entirely contained in the end specifications and
`passage_d1` and `passage_d2` control only the adapter passage.

**Neck to cap**
```scad
// Previous call: bottle_adapter_neck_to_cap(d=8);
// Preserve the dimensional intent. The new generic threads and connector
// are not claimed to be an exact geometric copy of the retiring implementation.
c = bottle_cap_spec(wall=2,height=11.2,neck_od=25.5,thread_depth=1.6,
    pitch=2.7,clearance=.2,mate_id=21.4,
    flank_angle=15, turns=1, thread_top_gap=.5, lead_in=-1);
n = bottle_neck_spec(neck_od=24.8,id=21.4,thread_od=27.6,height=17,
    support_d=31.5,pitch=2.7,
    root_d=24.8, flank_angle=15, lead_in=-2, thread_top_gap=.5, turns=1, support_h=1, support_r=[0,"auto"]);
bottle_adapter(cap1=c,neck2=n,transition=8);
```

**Cap to cap**
```scad
// Previous call: bottle_adapter_cap_to_cap(d=8,cap_neck_od2=32);
// The old first cap was above the second, so reverse their end numbers.
a = bottle_cap_spec(wall=2,height=11.2,neck_od=25.5,thread_depth=1.6,
    pitch=2.7,clearance=.2,
    flank_angle=15, turns=1, thread_top_gap=.5, lead_in=-1);
b = bottle_cap_spec(spec=a,neck_od=32,thread_depth=1.6);
// The old neck_id argument was ignored; its computed passage was 23.9 mm.
bottle_adapter(cap1=b,cap2=a,transition=8,passage_d1=23.9,passage_d2=23.9);
```

**Neck to neck**
```scad
// Previous call: bottle_adapter_neck_to_neck(d=8,neck_od2=30,
//     neck_id2=26,thread_od2=32,support_od2=35);
a = bottle_neck_spec(neck_od=24.8,id=21.4,thread_od=27.6,height=17,
    support_d=33,pitch=2.7,
    root_d=24.8, flank_angle=15, lead_in=-2, thread_top_gap=.5, turns=1, support_h=1, support_r=[0,"auto"]);
b = bottle_neck_spec(neck_od=30,id=26,thread_od=32,height=17,
    support_d=35,pitch=2.7,
    root_d=30, flank_angle=15, lead_in=-2, thread_top_gap=.5, turns=1, support_h=1, support_r=[0,"auto"]);
bottle_adapter(neck1=b,neck2=a,transition=8);
```

### Module: bottle\_adapter\_neck\_to\_cap()

**Synopsis:** Creates a legacy bottle adapter. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- bottle_adapter_neck_to_cap(...) [ATTACHMENTS];

**Description:** 

Creates the original adapter geometry. This module is deprecated and will be removed in July 2027.
Use [`bottle_adapter()`](#module-bottle_adapter). See the BOSL2 wiki for migration help.
The Legacy Adapters tables above map end parameters and record preserved quirks.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Maximum radial connector thickness; omission matches the end exteriors. Also controls support rounding.
`texture`            | Cap `texture`. Default: "none"
`cap_wall`           | Cap side and top thickness. Default: 2
`cap_h`              | Cap interior `height`. Default: 11.2
`cap_thread_depth`   | Cap thread depth. Default: 1.6
`tolerance`          | Cap radial clearance. Default: 0.2
`cap_neck_od`        | Cap nominal thread-tip diameter. Default: 25.5
`cap_neck_id`        | Passage through the cap top. Default: `neck_id`
`cap_thread_taper`   | Cap flank angle. Default: 15
`cap_thread_pitch`   | Cap `pitch`. Default: 2.7
`neck_d`             | Neck body diameter. Default: 24.8
`neck_id`            | Neck interior diameter. Default: 21.4
`neck_thread_od`     | Nominal neck thread diameter. Default: 27.6
`neck_h`             | Neck height above `support`. Default: 17
`neck_thread_pitch`  | Neck `pitch`. Default: 2.7
`neck_support_od`    | Support ring diameter; 0 requests none. Automatic enlargement can occur at d=0.
`d`                  | Back-plane separation. Default: 0
`taper_lead_in`      | Straight connector portion at each end. Default: 0
`anchor`             | Overall attachment `anchor`. Default: CENTER
`spin`               | Overall Z rotation. Default: 0
`orient`             | Neck direction. Default: UP

**Example 1:** 

<img align="left" alt="bottle\_adapter\_neck\_to\_cap() Example 1" src="images/bottlecaps/bottle_adapter_neck_to_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    bottle_adapter_neck_to_cap();

<br clear="all" /><br/>

---

### Module: bottle\_adapter\_cap\_to\_cap()

**Synopsis:** Creates a legacy bottle adapter. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- bottle_adapter_cap_to_cap(...) [ATTACHMENTS];

**Description:** 

Creates the original adapter geometry. This module is deprecated and will be removed in July 2027.
Use [`bottle_adapter()`](#module-bottle_adapter). See the BOSL2 wiki for migration help.
The Legacy Adapters tables above map end parameters and record preserved quirks.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wall`               | Shared cap side and top thickness and connector sizing. Default: 2
`texture`            | Shared cap `texture`. Default: "none"
`cap_h1`             | Upper cap interior `height`. Default: 11.2
`cap_thread_depth1`  | Upper cap thread depth. Default: 1.6
`tolerance`          | Shared cap radial clearance. Default: 0.2
`cap_neck_od1`       | Upper cap nominal thread-tip diameter. Default: 25.5
`cap_thread_pitch1`  | Upper cap `pitch`. Default: 2.7
`cap_h2`             | Lower cap interior `height`. Default: `cap_h1`
`cap_thread_depth2`  | Lower cap thread depth. Default: `cap_thread_depth1`
`cap_neck_od2`       | Lower cap nominal thread-tip diameter. Default: `cap_neck_od1`
`cap_thread_pitch2`  | Lower cap `pitch`. Default: `cap_thread_pitch1`
`d`                  | Back-plane separation. Default: 0
`neck_id`            | Ignored. The passage is calculated from the two cap dimensions.
`taper_lead_in`      | Straight connector portion at each end, clipped to d/2. Default: 0
`anchor`             | Overall attachment `anchor`. Default: CENTER
`spin`               | Overall Z rotation. Default: 0
`orient`             | Upper cap opening direction. Default: UP

**Example 1:** 

<img align="left" alt="bottle\_adapter\_cap\_to\_cap() Example 1" src="images/bottlecaps/bottle_adapter_cap_to_cap.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    bottle_adapter_cap_to_cap();

<br clear="all" /><br/>

---

### Module: bottle\_adapter\_neck\_to\_neck()

**Synopsis:** Creates a legacy bottle adapter. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup>

**Topics:** [Bottles](Topics#bottles), [Threading](Topics#threading)

**Usage:** 

- bottle_adapter_neck_to_neck(...) [ATTACHMENTS];

**Description:** 

Creates the original adapter geometry. This module is deprecated and will be removed in July 2027.
Use [`bottle_adapter()`](#module-bottle_adapter). See the BOSL2 wiki for migration help.
The Legacy Adapters tables above map end parameters and record preserved quirks.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  | Back-plane separation. Default: 0
`neck_od1`           | Upper neck body diameter. Default: 24.8
`neck_id1`           | Upper neck interior diameter. Default: 21.4
`thread_od1`         | Upper neck nominal thread diameter. Default: 27.6
`height1`            | Upper neck `height` above `support`. Default: 17
`support_od1`        | Upper support ring diameter. Default: 33
`thread_pitch1`      | Upper neck `pitch`. Default: 2.7
`neck_od2`           | Lower neck body diameter. Default: `neck_od1`
`neck_id2`           | Lower neck interior diameter. Default: `neck_id1`
`thread_od2`         | Lower neck nominal thread diameter. Default: `thread_od1`
`height2`            | Lower neck `height` above `support`. Default: `height1`
`support_od2`        | Lower support ring diameter. Default: `support_od1`
`pitch2`             | Lower neck `pitch`. Default: `thread_pitch1`
`taper_lead_in`      | Straight connector portion at each end, clipped to d/2. Default: 0
`wall`               | Maximum radial connector thickness; omission matches end exteriors.
`anchor`             | Overall attachment `anchor`. Default: CENTER
`spin`               | Overall Z rotation. Default: 0
`orient`             | Upper neck direction. Default: UP

**Example 1:** 

<img align="left" alt="bottle\_adapter\_neck\_to\_neck() Example 1" src="images/bottlecaps/bottle_adapter_neck_to_neck.png" width="320" height="240">

    include <BOSL2/std.scad>
    include <BOSL2/bottlecaps.scad>
    bottle_adapter_neck_to_neck();

<br clear="all" /><br/>

---

