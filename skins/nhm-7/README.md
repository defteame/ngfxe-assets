# nhm-7 — Nokia 8310 (NHM-7)

Two looks, both blue and both from the front: `blue`, Nokia's own picture of the phone and the product's default
(`nhm-7/blue`), and `blue-museum`, a real phone in a museum's photo. Made and measured as
[the skins' README](../README.md) says, but for two things: each photo was prepared before it was cut out, and the
keypad's light has a picture of its own.

| Look | View | Picture | Pixels | The photo |
|---|---|---|---|---|
| `blue` | front | `blue-front.webp` | 928 × 2029 | Nokia's picture 8310-01, 500 × 1039, as Forum Nokia held it ([captured 8 July 2003](https://web.archive.org/web/20030708074744id_/http://ncsp.forum.nokia.com:80/downloads/nokia/devices/images/8310/8310-01-f-500x1039.jpg)), with its keypad's light taken out |
| `blue` | front, the keypad's light on | `blue-front-keypad-lit.webp` | 928 × 2029 | the same as Nokia shows it, with the light on |
| `blue-museum` | front | `blue-museum-front.webp` | 801 × 1737 | the third phone from the left in the upper row of the National Museum of Norway's photo of fourteen 8310s, 7284 × 5289 ([the phone's page](https://www.nasjonalmuseet.no/samlingen/objekt/NMK.2008.0028.003)): the 1000 × 1900 pixels round it |
| `blue-museum` | front, the keypad's light on | `blue-museum-front-keypad-lit.webp` | 801 × 1737 | the same, with the light added ([Light](#light)) |

## Credit and terms

**`blue`** is credited "Nokia press image", with what was changed. Forum Nokia's download server gave no terms beside
the picture. Nokia's press photo bank held the same picture as 02_8310, and its pages say of their pictures: "These
pictures are intended for press use only. The pictures must not be altered in any way." Why it is here all the same is
in [`NOTICE.md`](../../NOTICE.md).

**`blue-museum`:** Photo: Frode Larsen / The National Museum (Nasjonalmuseet),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The phone: Nokia 8310, 2001, by Nokia Design Team, Eero
Miettinen, Nokia Oy. Changed, as [below](#what-was-changed-on-the-museums-photo).

The licence stands in the download box on the phone's page, read on 15 December 2026: "Fotolisens: Fri bruk (Creative
Commons - Attribution CC-BY)", with a link to version 4.0. The museum's
[page about copyright](https://nasjonalmuseet.no/en/collection/about-the-collection/about-copyright) asks for the name
of the artist, the title of the work, the photographer and "the National Museum", for a link to the licence, and for a
word on what was changed. Whoever passes these two pictures on passes all of that on with them.

## What was changed on Nokia's picture

1. It was enlarged to twice its size by a plain filter (Lanczos). That adds no detail. It gives the cut, the window and
   the shade a finer edge, which can be seen on a mobile phone's screen.
2. The keypad's light was taken out, for the phone with its light off ([Light](#light)).
3. It was cut out along the phone's outline: where the picture falls away from its white ground \[C\], and by hand along
   the two volume keys, which are as white as the ground \[S\]. The cut runs 0.9 pixels (of the 500) inside the edge.
   The next pixel inside, where the white still shows through, takes the colour of the phone beside it.
4. The screen was replaced by the live one: its window was cut out, and a shade laid over the glass ([Shade](#shade)).

Nothing else was retouched. The lit picture is the photo itself, enlarged and cut the same way and kept only where the
light falls.

## What was changed on the museum's photo

1. The colours went from the photo's Adobe RGB (1998) to sRGB. Nothing else was done to colour or tone.
2. The phone was straightened: its sides leaned by 1.0 degree and its rows by 0.3. Its height was stretched by 2.8 %
   (and its width narrowed by 0.3 %), until the screen's cells had their own shape, 0.32 × 0.42 mm \[C\].
3. It was cut out of the larger picture, down to the front's own lower edge. The photo also shows a strip of the phone's
   bottom, which is left out.
4. The cut runs 1.2 pixels inside the photo's edge, so that nothing of the background is left. A pixel the cut crosses
   takes the colour of the phone's pixel beside it.
5. The screen was replaced by the live one: its window was cut out, and the frame's shade on the glass laid back over it
   ([Shade](#shade)).

Nothing was retouched: the small marks on the covers are in the photo.

Both prepared pictures stand on a plain green ground. They are the `original`s the manifest names. The recipe cuts each
out (`ground` `#00ff00`, `band` 1), cuts the window through (`holes`) and lays the shade over it (`shade`).

## Shade

The glass lies a little below the frame, and in the museum's photo the frame throws a shade on it. The cut takes that
away with the photo's own screen, so the recipe's `shade` lays one over the live screen, in plain black. It is lighter
than the photo's on purpose: the glass still lies under its frame, and the screen stays bright up to its edges. How much
light is left on the glass of `blue-museum`, against its middle:

| Pixels from the edge | 3 | 10 | 22 | 40 | 60 | 87 |
|---|---|---|---|---|---|---|
| top, in the photo \[C\] | 0.54 | 0.64 | 0.77 | 0.88 | 0.95 | 0.99 |
| top, under the recipe's shade | 0.77 | 0.79 | 0.88 | 0.95 | 0.98 | 1 |
| left, in the photo \[C\] | 0.70 | 0.82 | 0.84 | 0.87 | 0.90 | 0.95 |
| left, under the recipe's shade | 0.85 | 0.89 | 0.93 | 0.96 | 0.98 | 1 |

On the right the photo's glass has 0.93 of the light at the edge and all of it 30 pixels in; the recipe leaves 0.96 at
the edge. At the bottom, between the words that stand there, the photo has 0.98 from 10 pixels up, and the recipe gives
no shade. At the very edge the shade covers 24 % at the top, 17 % on the left and 5 % on the right. It runs out over the
photo's distances, but it ends sooner on the left, where the photo's light falls off over the whole glass. One shade
serves for the light off and on \[S\].

`blue` has the same shade over the same millimetres \[S\]. In Nokia's picture the screen was put in by hand and has next
to none: 0.89 of the light 3 pixels (of the 500) below the frame, 0.97 at 6 \[C\].

## Light

A `lit` picture belongs to the light `keypad`: the apps fade it in over the phone as the light comes on. It is
transparent wherever the light changes nothing.

**`blue`:** Nokia's picture shows the light on, so the lit picture is the photo's own, and the light was taken out of
the other one. Between the keys, where the glow hides the cover, the cover is filled in: in the colour it has at its two
sides, where no light reaches \[C\], a little darker and bluer towards the middle \[S\], with the shading beside a key
as the unlit sides of keys 1, 3, 4 and 6 have it \[C\]. Over the four lamps a trace of blue stays, as on the unlit phone
of the museum's photo. The keys' figures are a little greyer and their caps a little less blue than with the light on
\[S\].

**`blue-museum`:** the museum's phone is unlit, and its lit picture is ngfxe's own: the phone's picture with a light
added to it, in linear light. Where the light falls, how strong it is and what colour it has was read off Nokia's
picture, less the colour its cover has where no light reaches, and carried onto this phone key by key \[C\]. Under the
keys, which hide the cover, it is filled in from around them, and how much the figures on the keys light up is a choice
\[S\].

## Screen, frame and scale

| | `blue` | `blue-museum` |
|---|---|---|
| Screen (x, y, width, height) | `[195, 494, 543, 407]`: the whole 84 × 48 cells, 6.46 × 8.48 pixels each, set into the window as below \[S\] | `[166, 437, 452, 339]`: the whole 84 × 48 cells, by the dots of the photo's own screen, two fits that differ by 0.8 pixels at most \[C\]. A cell is 5.38 × 7.06 pixels |
| Window, the recipe's `holes` | the glass's edge, set by hand at 4× \[S\]: 31 pixels of glass left of the cells, 32 right, 24 above and 17 below, in the middle of each edge | the glass's edge, set by hand at 3× \[S\]: 23 to 26 pixels of glass left of the cells, 15 to 17 right, 35 above and 12 below |
| Frame | `[0, 0, 928, 2029]`: the whole picture, the outline and 16 pixels around it \[S\] | `[0, 0, 801, 1737]`: the same |
| Scale, pixels per mm | `20.58`: the phone's 1,996 pixels over its published 97 mm \[D\] | `17.57`: the phone's 1,704 pixels over the same |

The screen in Nokia's picture was put in by hand. Its dots, 3.33 × 4.39 pixels of the 500-wide photo each by the
pattern's own period \[C\], fill 0.92 of the window's width and 0.94 of its height. On the museum's real phone they fill
0.92 and 0.88 \[C\], with more glass above than below, and Nokia's photo of the 8390, whose front has the same shape,
shows more glass above too. So the live screen on `blue` is 3 % smaller than the picture's own and stands a little
lower: it fills 0.89 and 0.91.

## Keys

Each picture places 21 of the inputs the board names: the two soft keys, Send and End, the two scroll keys, the twelve
keypad keys, the two volume keys and the power key. Every outline is set by hand on its photo, checked enlarged, and
pinned \[S\]: the keys' white and chrome rims give the fit more than one edge each.

- Scroll keys: one cap, cut across its waist into its two keys.
- Volume keys \[C\]: on the left edge, over rows 191–535 of `blue` and 165–467 of `blue-museum`, the upper one `volup`
  and the lower one `voldown` (the user's guide, p. 18 \[D\]), each widened by 16 to 20 pixels on both sides. The long
  edges keep the key's own slant, so the mark an app draws in the middle between them lies on the key.
- Power key \[D\]: on the top towards the right-hand end, as the drawing in the user's guide shows it (p. 18); the
  photos show no more than the rim there. Its target is on the rim over x 627–755 of `blue` and 540–651 of
  `blue-museum`, the drawn key and some 10 pixels either side, with upright ends, again for the mark.
