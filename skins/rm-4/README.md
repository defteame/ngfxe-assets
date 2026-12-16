# rm-4 — Nokia 2300 (RM-4)

One look, `white`, from the front: Nokia's own picture of the phone and the product's default (`rm-4/white`). Made and
measured as [the skins' README](../README.md) says, but for one thing: the picture was prepared before it was cut out.

| Look | View | Picture | Pixels | Nokia's picture |
|---|---|---|---|---|
| `white` | front | `white-front.webp` | 756 × 1632 | the cover picture of Nokia's user guide for China, Nokia 2300 (RM-5) in simplified Chinese, document 9310052, edition 1, the file `2300_UG_PRC_updated_150104.pdf` of 15 January 2004 ([captured 31 May 2004](https://web.archive.org/web/20040531121346id_/http://www.nokia.com.cn:80/mobile/2300/2300_UG_PRC_updated_150104.pdf)): the white 2300 straight from the front, its display on |

It is the largest straight front of Nokia's found: the phone is 667 × 1,546 pixels in it. Nokia's press photos show the
same phone at a third of that.

## Credit and terms

Nokia user guide image, 2004, with what was changed. Terms, word for word from the guide's page i: "版权所有 © 2003-2004
诺基亚。保留所有权利。在未经诺基亚事先书面许可的情况下，严禁以任何形式复制、传递、分发和存储本文档中的任何内容。" Its English
edition says the same: "Copyright © 2004 Nokia. All rights reserved. Reproduction, transfer, distribution or storage of
part or all of the contents in this document in any form without the prior written permission of Nokia is prohibited."

## What was changed on Nokia's picture

1. Its colours were turned from CMYK to sRGB. The guide keeps the picture as CMYK without a colour profile. It went
   through the print profile Coated FOGRA39 (relative colorimetric, black point compensation): of the profiles at hand,
   the one that came closest to Nokia's press photos. Then its white was balanced: each channel scaled by one factor in
   linear light (1, 0.990 and 0.914), so that the casing beside the keys has the hue of the white phone's casing in
   Nokia's press photo \[S\].
2. The six marks of the Chinese edition were painted out: the strokes for Chinese input on the keys 1 to 5, and the 中
   on the # key. The RM-4 has none of them. Each was filled in from its surroundings and given the grain of the plastic
   round it. The key labels are as they were.
3. It was cut out of its white ground by the recipe.
4. The screen was replaced by the live one: the display's window was cut out up to the bevel round it, over the
   window's dark inner wall on the left.

Every step is a script beside the original, outside the public repositories. It makes the prepared picture again byte
for byte.

## Screen, frame and scale

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

| | Manifest | Measured |
|---|---|---|
| Screen | `[186, 442, 381, 298]` (x, y, width, height) | the display's 96 × 65 cells at the glass's pitch, 0.274 × 0.316 mm: 26.3 × 20.5 mm, 381 × 298 pixels at the picture's scale \[D\]. The window in the picture runs from x 151 to 600.5 and from y 418.5 to 775.5, between the bevel and the glass \[C\]; the cells lie in it 2.4 mm from its left edge and 1.6 mm from its top, as a real phone's do \[S\]. The window is the hole, so the glass shows round the cells all over it |
| Frame | `[28, 26, 699, 1578]` | the outline on the cutout (x 44 to 710, y 42 to 1587) and 16 pixels round it \[S\] |
| Scale | `14.45` (pixels per mm) | the phone's 1,546 pixels over its 107 mm \[D\] (the service manual's size: 107 × 46 × 21 mm) |

## Keys

The picture places all 19 keys of the 2300 \[C\]: the Navi key under the display (`select`), C (`clear`), the four
directions of the pad below it, the twelve keypad keys and the power key.

- Fitted \[C\]: C, a round key; the pad as one cap, its four directions cut along its diagonals; the keypad as six
  pieces, each two keys high (1 and 4, 2 and 5, 3 and 6, 7 and `*`, 8 and 0, 9 and `#`), each fitted as a cap and cut
  along its ridge.
- The Navi key is drawn by hand over the whole lens, from the tips of its rim to its foot below the light, and pinned
  \[S\]: the fit finds only the dish inside it.
- Made symmetric about the keypad's middle line \[S\], as the phone is: each right outline as the fit left it, the
  left one its mirror image, and each outline of the middle column (the pad and the middle pieces) the mean of it
  and its mirror image, the pad's from its right half. The picture is not quite symmetric: the outer pieces
  meet the middle ones differently on its two sides. So a left key's inner corner lies up to about 2 mm from where the
  picture shows it.
- The power key is the clear key's outline mirrored about the same line \[S\]: a key of that name keeps the place it is given.
- Below the threshold \[C\]: the pieces of 1 and 4, 2 and 5, 3 and 6, and 8 and 0. Each outline lies on its cap's edge
  or its partner's mirror image, checked at 3×. Where an outer piece meets the middle one, the edge the fit finds is the
  middle piece's rim, and the printed keys' edges are soft.
- Plugs (the charger, the headset, its button and the SIM card) are inputs that no picture places.
