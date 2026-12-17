# rh-64 — Nokia 1600 (RH-64)

Two looks, both silver and from the front: `silver`, Nokia's own picture of the phone and the product's default
(`rh-64/silver`), and `silver-worn`, a photograph of a used one. Made and measured as [the skins' README](../README.md)
says, but for one thing: each picture was prepared before it was cut out.

| Look | View | Picture | Pixels | Nokia's picture |
|---|---|---|---|---|
| `silver` | front | `silver-front.webp` | 811 × 1845 | the cover picture of Nokia's user guide for Hong Kong, Nokia 1600 in English, document 9239688, issue 2, the file `9239688_1600_UG_HK_en.pdf` of 2005 ([captured 24 May 2006](http://web.archive.org/web/20060524132259id_/http://nds2.nokia.com:80/files/support/china/phones/guides/9239688_1600_UG_HK_en.pdf)): the silver 1600 straight from the front, its display on, 437 × 945 |
| `silver-worn` | front | `silver-worn-front.webp` | 957 × 2048 | [Nokia 1600, Silber - 2](https://commons.wikimedia.org/wiki/File:Nokia_1600,_Silber_-_2.jpg), 8600 × 5733, a used silver 1600 on a dark ground, its display off: the 1676 × 3588 pixels round it |

It is the largest straight front of Nokia's found: the phone is 391 × 908 pixels in it, with nothing in front of it. The
same render in Nokia's press picture `1600_2_lowres.jpg`, from which this look was first made, is about 210 × 485, with a
second phone leaning on it. The guide for China, document 9239687, holds the same picture, byte for byte.

## Credit and terms

`silver`: Nokia user guide image, 2005, with what was changed. Terms, word for word from the guide's page i:
"Copyright © 2005 Nokia. All rights reserved. Reproduction, transfer, distribution or storage of part or all of the
contents in this document in any form without the prior written permission of Nokia is prohibited."

`silver-worn`: Photo: DYVER, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), via Wikimedia Commons.
Changed, as [below](#what-was-changed-on-the-photograph). The photographer's own work, taken on 1 September 2025; the
file names HOLY-DYVR as its author and copyright holder. A picture made from it carries the same licence: whoever passes
it on passes the credit, the licence's link and the list of changes on with it, under CC BY-SA 4.0.

## What was changed on Nokia's picture

1. Its colours were turned from CMYK to sRGB. The guide keeps the picture as CMYK without a colour profile. It went
   through the print profile Coated FOGRA39 (relative colorimetric, black point compensation), as the 2300's front from
   its guide did. Then each channel was scaled by one factor in linear light (1, 0.951 and 0.936), so that the casing
   and the keys have the hue of Nokia's press picture of the silver 1600 \[S\].
2. The marks for Chinese input were painted out: the strokes on the keys 1 to 5, and the 中 on the # key. The European
   1600 has none of them. Each was filled in from its surroundings and given the grain of the plastic round it.
3. Four signs were moved to where the European keypad has them, as Nokia's press picture shows it \[S\]: the voicemail
   sign on 1 and the letters on 2 up by 6 pixels (of the 437), the letters on 3 up by 7, and the ⇧ on # to the right by 6
   and up by 1. The guide's keypad sets them lower, to make room for the strokes. Each keeps its own pixels.
4. It was enlarged to twice its size by a plain filter (Lanczos). That adds no detail. It gives the cut a finer edge.
5. It was cut out along the front's outline, 0.6 pixels (of the 437) inside its edge: where the picture falls away from
   the page's white, half-way \[C\].
6. The display's field round its cells was painted as the black frame round it. The guide shows the display taller than
   its cells, Nokia's start-up screen over the whole field; the live screen takes only the cells. Each column of the
   field takes the frame's colour just above it and just below it, blended down the column as the frame's gloss runs,
   and the frame's grain.
7. The screen was replaced by the live one: the cells' rectangle was cut out.

Every step is a script beside the original, outside the public repositories; it makes the prepared picture again byte
for byte.

## What was changed on the photograph

1. It was cut out along the phone's outline, 1 pixel inside its edge: where the phone's grey sides fall away to the dark
   ground, the luminance 14 above the ground's own level in each row (the ground is lighter at the top of the photo than
   at its foot) \[C\]. Where a side wall reaches past the foot's shadow in a thin sliver, the outline goes round it
   \[S\]: the phone's shape was opened and closed by a disc of 13 pixels. The foot's underside lies in the phone's
   shadow, as dark as the ground; the cut follows the front's lower edge there.
2. The display's glass round its cells was painted as the frame round it. The cells sit at the foot of the window in the
   cover and take its width; above them the photograph shows a band of the glass, in the cover's shade, and the live
   screen takes only the cells. The window and the 10 pixels round it, where its edge fades into the frame, were filled
   smoothly from the frame all round it, and given the frame's grain.
3. It was reduced to 957 × 2048 by the recipe.
4. The screen was replaced by the live one: the cells' rectangle was cut out.

## Screen, frame and scale

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

`silver`:

| | Manifest | Measured |
|---|---|---|
| Screen | `[166, 479, 472, 337]` (x, y, width, height) | the display's 98 × 70 cells. Nokia's picture shows the display's light field taller than the cells are (478.0 × 414.6 pixels across its middle, between the half-way crossings of its edges \[C\]): the cells take its width, in their proportions, in the middle of its height \[D\]. Its right side leans in by 4 pixels towards the foot, so the cells take the width the field has at their foot, in whole pixels inside it: 472 of the 478. The rest of the field is painted as the frame, and only the cells are cut, as on the other colour phones |
| Frame | `[0, 0, 811, 1845]` | the outline on the cutout and 16 pixels (8 of the 437) round it \[S\] |
| Scale | `17.43` (pixels per mm) | the phone's 1,812 pixels over its published 104 mm \[D\] |

`silver-worn`:

| | Manifest | Measured |
|---|---|---|
| Screen | `[190, 476, 575, 411]` | the window in the cover is 1008 × 770 pixels of the photo (the half-way crossings of the bezel's dark and the glass's grey) \[C\]; below a darker band at its top, where the cover throws a shade, the glass's lit part is 1008 × 700: 96 × 68 cells at 10.5 pixels each, the cover hiding the outer cells \[D\]. The 98 × 70 cells take the window's width, in their proportions, at its foot \[D\]. The rest of the window is painted as the frame, and only the cells are cut, as on the other colour phones |
| Frame | `[0, 0, 957, 2048]` | the outline and 16 pixels round it \[S\] |
| Scale | `19.36` | the phone's 2,013 pixels over its published 104 mm \[D\] |

## Keys

The picture places all 20 keys of the 1600 \[C\]: the two soft keys, Send and End (End is also the power key), the
four directions of the Navi key and the twelve keypad keys.

- `silver`, fitted \[C\]: each soft key sits above Send or End on one rocker, fitted as a cap and cut along the ridge between
  them, the two rockers one shape mirrored. The Navi key is one cap, its four directions cut along its diagonals. The
  keypad is six pieces, each two keys high (1 and 4, 2 and 5, 3 and 6, 7 and `*`, 8 and 0, 9 and `#`), each fitted as a
  cap and cut along its ridge; the outer pieces of a row are one shape mirrored, the middle one its own mirror image.
- `silver`, the piece of 8 and 0, set by hand \[S\]: the fit put its sides in the grooves beside it, on the outer pieces'
  edges, so that 8 shared pixels with 7 and 9. It is the fitted shape narrowed about its middle by 0.932, its sides on its
  own walls (x 317.5 and 499.5), and pinned.
- `silver`, below the threshold \[C\]: the outer pieces of the keypad, of 1 and 4, 3 and 6, 7 and `*`, and 9 and `#`. Each
  outline lies on its cap's edge, checked at 3×; where an outer piece meets the middle one, the groove between them
  holds both pieces' edges, and the keys' edges are soft in the picture.
- `silver-worn`, fitted and then made symmetric by hand \[S\]: the same pieces, fitted the same way on the photograph's
  caps \[C\]. The photograph shows the phone turned by 0.7° and its keypad not quite symmetric, so the right pieces as
  fitted were up to 9 pixels from the left ones' mirror images. The left pieces and the left halves of the middle ones
  are kept as fitted; the right pieces are their mirror images about the keypad's axis, each middle piece its left half
  and that half's mirror image, and the cuts between keys lie square to the axis. The piece of 2 and 5 was lowered at
  its top onto the edge of the keypad's opening, where the other pieces end (the fit had put it on the frame above),
  and it and the piece of 8 and 0 are narrowed about the axis by 0.985, to keep clear of the outer pieces. All are
  pinned. On the right the outlines lie a few pixels off their caps' edges at most, checked at 3×.
- Plugs (the charger, the headset, its button and the SIM card) are inputs that no picture places.
