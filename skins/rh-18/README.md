# rh-18 — Nokia 1100 (RH-18)

One look, `light-grey`, from the front: Nokia's own picture of the phone and the product's default (`rh-18/light-grey`).
Made and measured as [the skins' README](../README.md) says, but for one thing: the picture was prepared before it was
cut out.

| Look | View | Picture | Pixels | Nokia's picture |
|---|---|---|---|---|
| `light-grey` | front | `light-grey-front.webp` | 881 × 2048 | the front on page 2 of Nokia's user guide for Taiwan, Nokia 1100 (RH-38) in traditional Chinese, the file `Rh-38_1100_zh_TW.pdf` ([captured 11 December 2004](https://web.archive.org/web/20041211133627id_/http://nds2.nokia.com:80/files/support/china/phones/guides/Rh-38_1100_zh_TW.pdf)): the light grey 1100 straight from the front, its display on |

It is the largest straight front of Nokia's found: the phone is 1,651 × 3,847 pixels in it, reduced here to about
876 × 2,042. Nokia's press photos show the phone at a sixth of that. The guide is the RH-38's, the 1100 made for
China, Taiwan and South-East Asia, whose keymat carries the marks for Chinese input. Its front is the RH-18's in
Nokia's press photos but for those marks \[S\]; whether the two bodies differ in anything else is not known \[U\].

## Credit and terms

Nokia user guide image, 2003, with what was changed. Terms, word for word from the guide: "Copyright © 2003 Nokia。版權所有，
翻印必究。" (all rights reserved; reproduction prohibited).

## What was changed on Nokia's picture

1. Its colours were turned from CMYK to sRGB. The guide keeps the picture as CMYK without a colour profile. It went
   through the print profile Coated FOGRA39 (relative colorimetric, black point compensation), as the 2300's guide
   picture did. No press photo of the light grey 1100 is at hand to balance its white against, so its colours are as
   the profile gives them.
2. The eleven marks of the Taiwanese edition were painted out: the Zhuyin for Chinese input on the keys 1 to 9 and 0,
   and the 中 on the # key. The RH-18 has none of them. Each was filled in from its surroundings and given the grain
   of the plastic round it. The key labels and the space mark on 0 are as they were.
3. It was reduced to 2,048 pixels high and cut out of its white ground by the recipe.
4. The screen was replaced by the live one: the display's window was cut out up to the bevel round it, over the
   window's dark inner wall on the right.

Every step is a script beside the original, outside the public repositories. It makes the prepared picture again byte
for byte.

## Screen, frame and scale

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

| | Manifest | Measured |
|---|---|---|
| Screen | `[180, 508, 508, 397]` (x, y, width, height) | the display's 96 × 65 cells at the glass's pitch, 0.274 × 0.316 mm: 26.3 × 20.5 mm, 507 × 396 pixels at the picture's scale \[D\]. The window in the picture runs from x 132 to 753 and from y 477 to 948, between the bevel and the glass \[C\]; the cells lie in it 2.5 mm from its left edge and 1.6 mm from its top, as the 2300's do \[S\]. Nokia's picture draws the cells taller, filling the window; a real 1100's idle screen fills its window as the 2300's does \[S\]. The window is the hole, so the glass shows round the cells all over it |
| Frame | `[0, 0, 881, 2048]` | the outline on the cutout (x 2 to 878, y 3 to 2044) and 16 pixels round it, less where the picture ends \[S\] |
| Scale | `19.26` (pixels per mm) | the phone's 2,042 pixels over its 106 mm \[D\] (the service manual's size: 106 × 45.5 × 19.6 mm) |

## Keys

The picture places all 17 keys of the 1100 \[C\]: the Menu key under the display (`select`), C (`clear`), the two
scroll keys (`up`, `down`), the twelve keypad keys and the power key.

- Fitted \[C\] as fair splines in the keypad's plane, its axis turned 0.38° from the picture's: 1 and 3, 4 and 6, 7 and
  9, `*` and `#`, each pair one shape mirrored; 2, 5, 8, 0 and `select` each its own mirror image.
- Set by hand \[S\], pinned: the power key, C, `up` and `down`, boxes square to the keypad's plane on their caps'
  edges, each its own mirror image; `up` the mirror image of the power key and `down` of C.
- Below the threshold \[C\]: `select` and every keypad key but 2. The picture is a print render of a rubber keymat: the
  caps' edges are soft, their lower edges fade into the lit rims under them, and the score takes a rim or the shading
  across a face for the edge. Each outline lies on average under 1.6 pixels from the edge the score finds.
- Plugs (the charger, the headset, its button and the SIM card) are inputs that no picture places.

## Lights

The torch lights when the phone lights it: an emitter for the board's light `torch` on the phone's top edge, where its
white LED shines out, from 40 to 60 % of the edge's length \[S\], its glow 64 pixels.
