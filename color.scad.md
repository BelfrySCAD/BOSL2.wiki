# LibFile: color.scad

HSV and HSL conversion, rainbow() module for coloring multiple objects.
The recolor() and color_this() modules allow you to change the color
of previously colored attachable objects.

To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>

## File Contents

1. [Section: Coloring Objects](#section-coloring-objects)
    - [`recolor()`](#module-recolor) – Sets the color for attachable children and their descendants. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`color_this()`](#module-color_this) – Sets the color for children at the current level only. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`rainbow()`](#module-rainbow) – Iterates through a list, displaying children in different colors. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`color_overlaps()`](#module-color_overlaps) – Shows ghostly children, with overlaps highlighted in color. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

2. [Section: Setting Object Modifiers](#section-setting-object-modifiers)
    - [`highlight()`](#module-highlight) – Sets # modifier for attachable children and their descendents. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`highlight_this()`](#module-highlight_this) – Apply # modifier to children at a single level. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`ghost()`](#module-ghost) – Sets % modifier for attachable children and their descendents. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`ghost_this()`](#module-ghost_this) – Apply % modifier to children at a single level. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

3. [Section: Colorspace Conversion](#section-colorspace-conversion)
    - [`hsl()`](#functionmodule-hsl) – Sets the color of children to a specified hue, saturation, lightness and optional alpha channel value. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>
    - [`hsv()`](#functionmodule-hsv) – Sets the color of children to a hue, saturation, value and optional alpha channel value. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>


## Section: Coloring Objects


### Module: recolor()

**Synopsis:** Sets the color for attachable children and their descendants. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Attachments](Topics#attachments)

**See Also:** [color\_this()](#module-color_this), [hsl()](#functionmodule-hsl), [hsv()](#functionmodule-hsv)

**Usage:** 

- recolor([c]) CHILDREN;

**Description:** 

Sets the color for attachable children and their descendants, down until another [`recolor()`](#module-recolor)
or [`color_this()`](#module-color_this).  This only works with attachables and you cannot have any color() modules
above it in any parents, only other [`recolor()`](#module-recolor) or [`color_this()`](#module-color_this) modules.  This works by
setting the special `$color` variable, which attachable objects make use of to set the color.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`c`                  | Color name or RGBA vector.  Default: The default color in your color scheme.

**Side Effects:** 

- Changes the value of `$color`.
- Sets the color of child attachments.

**Example 1:** 

<img align="left" alt="recolor() Example 1" src="images/color/recolor.png" width="320" height="240">

    include <BOSL2/std.scad>
    cuboid([10,10,5])
      recolor("green")attach(TOP,BOT) cuboid([9,9,4.5])
        attach(TOP,BOT) cuboid([8,8,4])
          recolor("purple") attach(TOP,BOT) cuboid([7,7,3.5])
            attach(TOP,BOT) cuboid([6,6,3])
              recolor("cyan")attach(TOP,BOT) cuboid([5,5,2.5])
                attach(TOP,BOT) cuboid([4,4,2]);

<br clear="all" /><br/>

---

### Module: color\_this()

**Synopsis:** Sets the color for children at the current level only. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Attachments](Topics#attachments)

**See Also:** [recolor()](#module-recolor), [hsl()](#functionmodule-hsl), [hsv()](#functionmodule-hsv)

**Usage:** 

- color_this([c]) CHILDREN;

**Description:** 

Sets the color for children at one level, reverting to the previous color for further descendants.
This works only with attachables and you cannot have any color() modules above it in any parents,
only recolor() or other color_this() modules.  This works using the `$color` and `$save_color` variables,
which attachable objects make use of to set the color.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`c`                  | Color name or RGBA vector.  Default: the default color in your color scheme

**Side Effects:** 

- Changes the value of `$color` and `$save_color`.
- Sets the color of child attachments.

**Example 1:** 

<img align="left" alt="color\_this() Example 1" src="images/color/color_this.png" width="320" height="240">

    include <BOSL2/std.scad>
    cuboid([10,10,5])
      color_this("green")attach(TOP,BOT) cuboid([9,9,4.5])
        attach(TOP,BOT) cuboid([8,8,4])
          color_this("purple") attach(TOP,BOT) cuboid([7,7,3.5])
            attach(TOP,BOT) cuboid([6,6,3])
              color_this("cyan")attach(TOP,BOT) cuboid([5,5,2.5])
                attach(TOP,BOT) cuboid([4,4,2]);

<br clear="all" /><br/>

---

### Module: rainbow()

**Synopsis:** Iterates through a list, displaying children in different colors. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [List Handling](Topics#list-handling), [Debugging](Topics#debugging)

**See Also:** [hsl()](#functionmodule-hsl), [hsv()](#functionmodule-hsv)

**Usage:** 

- rainbow(list,[stride],[maxhues],[shuffle],[seed]) CHILDREN;

**Description:** 

Iterates the list, displaying children in different colors for each list item.  The color
is set using the color() module, so this module is not compatible with [`recolor()`](#module-recolor) or
[`color_this()`](#module-color_this).  This is useful for debugging regions or lists of paths.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`list`               | The list of items to iterate through.
`stride`             | Consecutive colors stride around the color wheel divided into this many parts.
`maxhues`            | max number of hues to use (to prevent lots of indistinguishable hues)
`shuffle`            | if true then shuffle the hues in a random order.  Default: false
`seed`               | seed to use for shuffle

**Side Effects:** 

- Sets the color to progressive values along the ROYGBIV spectrum for each item.
- Sets `$idx` to the index of the current item in `list` that we want to show.
- Sets `$item` to the current item in `list` that we want to show.

**Example 1:** 

<img align="left" alt="rainbow() Example 1" src="images/color/rainbow.png" width="320" height="240">

<br clear="all" />

    include <BOSL2/std.scad>
    rainbow(["Foo","Bar","Baz"]) fwd($idx*10) text(text=$item,size=8,halign="center",valign="center");

**Example 2:** 

<img align="left" alt="rainbow() Example 2" src="images/color/rainbow_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    rgn = [circle(d=45,$fn=3), circle(d=75,$fn=4), circle(d=50)];
    rainbow(rgn) stroke($item, closed=true);

<br clear="all" /><br/>

---

### Module: color\_overlaps()

**Synopsis:** Shows ghostly children, with overlaps highlighted in color. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Debugging](Topics#debugging)

**See Also:** [rainbow()](#module-rainbow), [debug\_vnf()](vnf.scad#module-debug_vnf)

**Usage:** 

- color_overlaps([color]) CHILDREN;

**Description:** 

Displays the given children in ghostly transparent gray, while the places where the
they overlap are highlighted with the given color.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`color`              | The color to highlight overlaps with.  Default: "red"

**Example 1:** 2D Overlaps

<img align="left" alt="color\_overlaps() Example 1" src="images/color/color_overlaps.png" width="320" height="240">

    include <BOSL2/std.scad>
    color_overlaps() {
        circle(d=50);
        left(20) circle(d=50);
        right(20) circle(d=50);
    }

<br clear="all" /><br/>

**Example 2:** 3D Overlaps

<img align="left" alt="color\_overlaps() Example 2" src="images/color/color_overlaps_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    color_overlaps() {
        cuboid(50);
        left(30) sphere(d=50);
        right(30) sphere(d=50);
        xcyl(d=10,l=120);
    }

<br clear="all" /><br/>

---

## Section: Setting Object Modifiers


### Module: highlight()

**Synopsis:** Sets # modifier for attachable children and their descendents. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Attachments](Topics#attachments), [Modifiers](Topics#modifiers), [Debugging](Topics#debugging)

**See Also:** [highlight\_this()](#module-highlight_this), [ghost()](#module-ghost), [ghost\_this()](#module-ghost_this), [recolor()](#module-recolor), [color\_this()](#module-color_this)

**Usage:** 

- highlight([highlight]) CHILDREN;

**Description:** 

Sets the `#` modifier for the attachable children and their descendents until another [`highlight()`](#module-highlight) or [`highlight_this()`](#module-highlight_this).
By default, turns `#` on, which makes the children transparent pink and displays them even if they are subtracted from the model.
Give the `false` parameter to disable the modifier and restore children to normal.
Do not mix this with user supplied `#` modifiers anywhere in the geometry tree.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`highlight`          | If true set the descendents to use `#`; if false, disable `#` for descendents.  Default: true

**Example 1:** 

<img align="left" alt="highlight() Example 1" src="images/color/highlight.png" width="320" height="240">

    include <BOSL2/std.scad>
    highlight() cuboid(10)
      highlight(false) attach(RIGHT,BOT)cuboid(5);

<br clear="all" /><br/>

---

### Module: highlight\_this()

**Synopsis:** Apply # modifier to children at a single level. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Attachments](Topics#attachments), [Modifiers](Topics#modifiers), [Debugging](Topics#debugging)

**See Also:** [highlight()](#module-highlight), [ghost()](#module-ghost), [ghost\_this()](#module-ghost_this), [recolor()](#module-recolor), [color\_this()](#module-color_this)

**Usage:** 

- highlight_this() CHILDREN;

**Description:** 

Applies the `#` modifier to the children at a single level, reverting to the previous highlight state for further descendents.
This works only with attachables and you cannot give the `#` operator anywhere in the geometry tree.

**Example 1:** 

<img align="left" alt="highlight\_this() Example 1" src="images/color/highlight_this.png" width="320" height="240">

    include <BOSL2/std.scad>
    highlight_this()
    cuboid(10)
       attach(TOP,BOT)cuboid(5);

<br clear="all" /><br/>

---

### Module: ghost()

**Synopsis:** Sets % modifier for attachable children and their descendents. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Attachments](Topics#attachments), [Modifiers](Topics#modifiers), [Debugging](Topics#debugging)

**See Also:** [ghost\_this()](#module-ghost_this), [recolor()](#module-recolor), [color\_this()](#module-color_this)

**Usage:** 

- ghost([ghost]) CHILDREN;

**Description:** 

Sets the `%` modifier for the attachable children and their descendents until another [`ghost()`](#module-ghost) or [`ghost_this()`](#module-ghost_this).
By default, turns `%` on, which makes the children gray and also removes them from interaction with the model.
Give the `false` parameter to disable the modifier and restore children to normal.
Do not mix this with user supplied `%` modifiers anywhere in the geometry tree.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`ghost`              | If true set the descendents to use `%`; if false, disable `%` for descendents.  Default: true

**Example 1:** 

<img align="left" alt="ghost() Example 1" src="images/color/ghost.png" width="320" height="240">

    include <BOSL2/std.scad>
    ghost() cuboid(10)
      ghost(false) cuboid(5);

<br clear="all" /><br/>

---

### Module: ghost\_this()

**Synopsis:** Apply % modifier to children at a single level. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Attachments](Topics#attachments), [Modifiers](Topics#modifiers), [Debugging](Topics#debugging)

**See Also:** [ghost()](#module-ghost), [recolor()](#module-recolor), [color\_this()](#module-color_this)

**Usage:** 

- ghost_this() CHILDREN;

**Description:** 

Applies the `%` modifier to the children at a single level, reverting to the previous ghost state for further descendents.
This works only with attachables and you cannot give the `%` operator anywhere in the geometry tree.

**Example 1:** 

<img align="left" alt="ghost\_this() Example 1" src="images/color/ghost_this.png" width="320" height="240">

    include <BOSL2/std.scad>
    ghost_this() cuboid(10)
       cuboid(5);

<br clear="all" /><br/>

---

## Section: Colorspace Conversion


### Function/Module: hsl()

**Synopsis:** Sets the color of children to a specified hue, saturation, lightness and optional alpha channel value. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Colors](Topics#colors), [Colorspace](Topics#colorspace)

**See Also:** [hsv()](#functionmodule-hsv), [recolor()](#module-recolor), [color\_this()](#module-color_this)

**Usage:** 

- hsl(h,[s],[l],[a]) CHILDREN;
- rgb = hsl(h,[s],[l],[a]);

**Description:** 

When called as a function, returns the `[R,G,B]` color for the given hue `h`, saturation `s`, and
lightness `l` from the HSL colorspace.  If you supply the `a` value then you'll get a length 4
list `[R,G,B,A]`.  When called as a module, sets the color using the color() module to the given
hue `h`, saturation `s`, and lightness `l` from the HSL colorspace.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`h`                  | The hue, given as a value between 0 and 360.  0=red, 60=yellow, 120=green, 180=cyan, 240=blue, 300=magenta.
`s`                  | The saturation, given as a value between 0 and 1.  0 = grayscale, 1 = vivid colors.  Default: 1
`l`                  | The lightness, between 0 and 1.  0 = black, 0.5 = bright colors, 1 = white.  Default: 0.5
`a`                  | Specifies the alpha channel as a value between 0 and 1.  0 = fully transparent, 1=opaque.  Default: 1

**Side Effects:** 

- When called as a module, sets the color of all children.

**Example 1:** 

<img align="left" alt="hsl() Example 1" src="images/color/hsl.png" width="320" height="240">

    include <BOSL2/std.scad>
    hsl(h=120,s=1,l=0.5) sphere(d=60);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="hsl() Example 2" src="images/color/hsl_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    rgb = hsl(h=270,s=0.75,l=0.6);
    color(rgb) cube(60, center=true);

<br clear="all" /><br/>

---

### Function/Module: hsv()

**Synopsis:** Sets the color of children to a hue, saturation, value and optional alpha channel value. <sup title="Can transform children.">[<abbr>Trans</abbr>]</sup>

**Topics:** [Colors](Topics#colors), [Colorspace](Topics#colorspace)

**See Also:** [hsl()](#functionmodule-hsl), [recolor()](#module-recolor), [color\_this()](#module-color_this)

**Usage:** 

- hsv(h,[s],[v],[a]) CHILDREN;
- rgb = hsv(h,[s],[v],[a]);

**Description:** 

When called as a function, returns the `[R,G,B]` color for the given hue `h`, saturation `s`, and
value `v` from the HSV colorspace.  If you supply the `a` value then you'll get a length 4 list
`[R,G,B,A]`.  When called as a module, sets the color using the color() module to the given hue
`h`, saturation `s`, and value `v` from the HSV colorspace.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`h`                  | The hue, given as a value between 0 and 360.  0=red, 60=yellow, 120=green, 180=cyan, 240=blue, 300=magenta.
`s`                  | The saturation, given as a value between 0 and 1.  0 = grayscale, 1 = vivid colors.  Default: 1
`v`                  | The value, between 0 and 1.  0 = darkest black, 1 = bright.  Default: 1
`a`                  | Specifies the alpha channel as a value between 0 and 1.  0 = fully transparent, 1=opaque.  Default: 1

**Side Effects:** 

- When called as a module, sets the color of all children.

**Example 1:** 

<img align="left" alt="hsv() Example 1" src="images/color/hsv.png" width="320" height="240">

    include <BOSL2/std.scad>
    hsv(h=120,s=1,v=1) sphere(d=60);

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="hsv() Example 2" src="images/color/hsv_2.png" width="320" height="240">

    include <BOSL2/std.scad>
    rgb = hsv(h=270,s=0.75,v=0.9);
    color(rgb) cube(60, center=true);

<br clear="all" /><br/>

---

