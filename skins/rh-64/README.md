# rh-64 — Nokia 1600 (RH-64)

Two looks, both silver and from the front: `silver`, Nokia's own picture of the phone and the product's default
(`rh-64/silver`), and `silver-worn`, a photograph of a used one. Made and measured as [the skins' README](../README.md)
says, but for one thing: each picture was prepared before it was cut out.

| Look | View | Picture | Pixels | Nokia's picture |
|---|---|---|---|---|
| `silver` | front | `silver-front.webp` | 451 × 1004 | `1600_2_lowres.jpg`, 474 × 550, of Nokia Austria's press photo archive ([captured 27 April 2006](http://web.archive.org/web/20060427122327id_/http://www.nokia.at:80/pool/pics/about_nokia/press/photo/phones/jpeg/1600_2_lowres.jpg)): the silver 1600 from the front, with another seen from the side |
| `silver-worn` | front | `silver-worn-front.webp` | 957 × 2048 | [Nokia 1600, Silber - 2](https://commons.wikimedia.org/wiki/File:Nokia_1600,_Silber_-_2.jpg), 8600 × 5733, a used silver 1600 on a dark ground, its display off: the 1676 × 3588 pixels round it |

It is the only picture of Nokia's found that shows the 1600 straight from the front. The archive names a print-size
copy, of which no archived copy was found.

## Credit and terms

**`silver`:** Nokia press image, 2005, with what was changed. Terms: not known. Nokia Austria's
[press photo archive](http://web.archive.org/web/20060420181436/http://www.nokia.at:80/german/about_nokia/press/fotoarchiv.html)
offered its pictures for download and for print with no terms of their own, and its
[legal page](http://web.archive.org/web/20060418004237/http://www.nokia.at:80/german/copyright.html) reserves every
right it doesn't grant.

**`silver-worn`:** Photo: DYVER, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), via Wikimedia Commons.
Changed, as [below](#what-was-changed-on-the-photograph). The photographer's own work, taken on 1 September 2025; the
file names HOLY-DYVR as its author and copyright holder. A picture made from it carries the same licence: whoever passes
it on passes the credit, the licence's link and the list of changes on with it, under CC BY-SA 4.0.

## What was changed on Nokia's picture

1. It was enlarged to twice its size by a plain filter (Lanczos), as the 8310's was. That adds no detail. It gives the
   cut and the window a finer edge.
2. It was cut out along the front's outline, 0.9 pixels (of the 474) inside its edge: where the phone stands on the
   white ground, where the picture falls away from it \[C\]. The picture shows a second 1600 from the side, leaning on
   the front's right edge, and the phone's shadow under its foot. There the outline is put together from the rows and
   columns beside \[S\]: the right edge through the points where the rim's dark band meets the side view's lighter
   grey, the foot half a pixel under the dark line along it, the lower left corner the lower right one mirrored about
   the phone's middle. So the side view and the shadow are gone.
3. The screen was replaced by the live one: the display's light field, with Nokia's picture on it, was cut out.

Every step is a script beside the original, outside the public repositories; it makes the prepared picture again byte
for byte.

## What was changed on the photograph

1. It was cut out along the phone's outline, 1 pixel inside its edge: where the phone's grey sides fall away to the dark
   ground, the luminance 14 above the ground's own level in each row (the ground is lighter at the top of the photo than
   at its foot) \[C\]. Where a side wall reaches past the foot's shadow in a thin sliver, the outline goes round it
   \[S\]: the phone's shape was opened and closed by a disc of 13 pixels. The foot's underside lies in the phone's
   shadow, as dark as the ground; the cut follows the front's lower edge there.
2. It was reduced to 957 × 2048 by the recipe.
3. The screen was replaced by the live one: the display's window was cut out, and a shade laid over the glass at its top,
   where the cover throws one in the photograph.

## Screen, frame and scale

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

`silver`:

| | Manifest | Measured |
|---|---|---|
| Screen | `[95, 262, 259, 185]` (x, y, width, height) | the display's 98 × 70 cells. Nokia's picture shows the display's light field taller than the cells are (257.4 × 223.4 pixels, between the half-way crossings of its edges \[C\]): the cells take its width, in their proportions, in the middle of its height \[D\]. The window cut is the whole field, so the glass shows above and below them |
| Frame | `[0, 0, 451, 1004]` | the outline on the cutout and 16 pixels (8 of the 474) round it \[S\] |
| Scale | `9.33` (pixels per mm) | the phone's 970 pixels over its published 104 mm \[D\] |

`silver-worn`:

| | Manifest | Measured |
|---|---|---|
| Screen | `[190, 476, 575, 411]` | the window in the cover is 1008 × 770 pixels of the photo (the half-way crossings of the bezel's dark and the glass's grey) \[C\]; below a darker band at its top, where the cover throws a shade, the glass's lit part is 1008 × 700: 96 × 68 cells at 10.5 pixels each, the cover hiding the outer cells \[D\]. The 98 × 70 cells take the window's width, in their proportions, at its foot \[D\]; the window is the hole |
| Frame | `[0, 0, 957, 2048]` | the outline and 16 pixels round it \[S\] |
| Scale | `19.36` | the phone's 2,013 pixels over its published 104 mm \[D\] |

## Keys

The picture places all 20 keys of the 1600 \[C\]: the two soft keys, Send and End (End is also the power key), the
four directions of the Navi key and the twelve keypad keys.

- `silver`, fitted \[C\]: each soft key sits above Send or End on one rocker, fitted as a cap and cut along the ridge between
  them, the two rockers one shape mirrored. The Navi key is one cap, its four directions cut along its diagonals. The
  keypad is six pieces, each two keys high (1 and 4, 2 and 5, 3 and 6, 7 and `*`, 8 and 0, 9 and `#`), each fitted as a
  cap and cut along its ridge; the outer pieces of a row are one shape mirrored, the middle one its own mirror image.
- `silver`, below the threshold \[C\]: the two rockers and the pieces of 1 and 4 and of 3 and 6. Each outline lies on its cap's
  edge, checked at 3×; the picture is small (a key is about 80 × 50 pixels after the enlargement) and its keys' edges
  are soft.
- `silver-worn` \[C\]: the same pieces fitted the same way, on the photograph's caps. The right pieces of the keypad (3 and
  6, 9 and `#`) are set by hand \[S\]: fitted as the left ones' mirror images, they reached over the gap into the middle
  pieces, as the photo's keypad isn't quite symmetric; they are the fitted shapes with their left side moved to the gap's
  middle. Below the threshold \[C\]: the two rockers and the piece of 2 and 5, each on its cap's edge, checked at 3×.
- Plugs (the charger, the headset, its button and the SIM card) are inputs that no picture places.
