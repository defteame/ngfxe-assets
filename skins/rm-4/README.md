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

- Set on the picture and pinned \[C\]: each outline lies on the edge of its cap as a finger would press it, checked at
  4×. C and the power key are round, each on the edge of its face inside its ring. The Navi key covers the whole lens,
  tip to tip along its outer rim. The pad is one cap, its four directions cut from it along its diagonals. The keypad
  is six pieces, each two keys high (1 and 4, 2 and 5, 3 and 6, 7 and `*`, 8 and 0, 9 and `#`), each on its edge, its
  two keys cut from it along its ridge.
- Where an outer piece meets a middle one \[C\]: the outer piece runs under the middle one, so its outline follows the
  middle piece's rim out to the tips that show beside it. Where the two meet on a dark line, they part along its middle.
- Symmetric about the keypad's axis \[C\] (tilted 0.22°): the phone is, and the picture is a pixel or two off, as the
  outer pieces meet the middle ones differently on its two sides. So each pair of pieces and of keys is the mean of the
  two outlines, the right one the left one's mirror image point for point, and C and the power key are one circle,
  mirrored. Each piece and key of the middle column, the Navi key and the pad is its own mirror image, point for point.
  Each piece is one smooth curve, its tips kept as the picture shows them. Each key is cut from its piece along a line
  or a curve, so it lies on the piece's edge and inside it. An outline lies 0.65 px on average from where the picture
  alone set it, 2.9 px at most; the 8 key's left side, which ran 5.7 px inside its piece, is on its edge.
- Plugs (the charger, the headset, its button and the SIM card) are inputs that no picture places.
