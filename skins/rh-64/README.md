# rh-64 — Nokia 1600 (RH-64)

One look, `silver`, from the front, the product's default (`rh-64/silver`). Made and measured as
[the skins' README](../README.md) says, but for one thing: the picture was prepared before it was cut out.

| Look | View | Picture | Pixels | Nokia's picture |
|---|---|---|---|---|
| `silver` | front | `silver-front.webp` | 451 × 1004 | `1600_2_lowres.jpg`, 474 × 550, of Nokia Austria's press photo archive ([captured 27 April 2006](http://web.archive.org/web/20060427122327id_/http://www.nokia.at:80/pool/pics/about_nokia/press/photo/phones/jpeg/1600_2_lowres.jpg)): the silver 1600 from the front, with another seen from the side |

It is the only picture of Nokia's found that shows the 1600 straight from the front. The archive names a print-size
copy, of which no archived copy was found.

## Credit and terms

Credit: Nokia press image, 2005, with what was changed. Terms: not known. Nokia Austria's
[press photo archive](http://web.archive.org/web/20060420181436/http://www.nokia.at:80/german/about_nokia/press/fotoarchiv.html)
offered its pictures for download and for print with no terms of their own, and its
[legal page](http://web.archive.org/web/20060418004237/http://www.nokia.at:80/german/copyright.html) reserves every
right it doesn't grant.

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

## Screen, frame and scale

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

| | Manifest | Measured |
|---|---|---|
| Screen | `[95, 262, 259, 185]` (x, y, width, height) | the display's 98 × 70 cells. Nokia's picture shows the display's light field taller than the cells are (257.4 × 223.4 pixels, between the half-way crossings of its edges \[C\]): the cells take its width, in their proportions, in the middle of its height \[D\]. The window cut is the whole field, so the glass shows above and below them |
| Frame | `[0, 0, 451, 1004]` | the outline on the cutout and 16 pixels (8 of the 474) round it \[S\] |
| Scale | `9.33` (pixels per mm) | the phone's 970 pixels over its published 104 mm \[D\] |

## Keys

The picture places all 20 keys of the 1600 \[C\]: the two soft keys, Send and End (End is also the power key), the
four directions of the Navi key and the twelve keypad keys.

- Fitted \[C\]: each soft key sits above Send or End on one rocker, fitted as a cap and cut along the ridge between
  them, the two rockers one shape mirrored. The Navi key is one cap, its four directions cut along its diagonals. The
  keypad is six pieces, each two keys high (1 and 4, 2 and 5, 3 and 6, 7 and `*`, 8 and 0, 9 and `#`), each fitted as a
  cap and cut along its ridge; the outer pieces of a row are one shape mirrored, the middle one its own mirror image.
- Below the threshold \[C\]: the two rockers and the pieces of 1 and 4 and of 3 and 6. Each outline lies on its cap's
  edge, checked at 3×; the picture is small (a key is about 80 × 50 pixels after the enlargement) and its keys' edges
  are soft.
- Plugs (the charger, the headset, its button and the SIM card) are inputs that no picture places.
