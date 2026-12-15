# nhm-7 — Nokia 8310 (NHM-7)

One look, `blue`, from the front, the product's default (`nhm-7/blue`). Made and measured as
[the skins' README](../README.md) says, but for three things: the photo is a museum's and free to use, it was prepared
before it was cut out, and the keypad's light has a picture of its own.

| Look | View | Picture | Pixels | The photo |
|---|---|---|---|---|
| `blue` | front | `blue-front.webp` | 801 × 1737 | the third phone from the left in the upper row of the National Museum of Norway's photo of fourteen 8310s, 7284 × 5289 ([the phone's page](https://www.nasjonalmuseet.no/samlingen/objekt/NMK.2008.0028.003)): the 1000 × 1900 pixels round it |
| `blue` | front, the keypad's light on | `blue-front-keypad-lit.webp` | 801 × 1737 | the same, with the light added ([Light](#light)) |

## Credit and terms

Photo: Frode Larsen / The National Museum (Nasjonalmuseet),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The phone: Nokia 8310, 2001, by Nokia Design Team, Eero
Miettinen, Nokia Oy. Changed, as [below](#what-was-changed).

The licence stands in the download box on the phone's page, read on 15 December 2026: "Fotolisens: Fri bruk (Creative
Commons - Attribution CC-BY)", with a link to version 4.0. The museum's
[page about copyright](https://nasjonalmuseet.no/en/collection/about-the-collection/about-copyright) asks for the name
of the artist, the title of the work, the photographer and "the National Museum", for a link to the licence, and for a
word on what was changed. Whoever passes these pictures on passes all of that on with them.

## What was changed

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

The prepared picture stands on a plain green ground. It is the `original` the manifest names. The recipe cuts it out
(`ground` `#00ff00`, `band` 1), cuts the window through (`holes`) and lays the shade over it (`shade`).

## Shade

The glass lies a little below the frame, and in the photo the frame throws a shade on it. The cut takes that away with
the photo's own screen, so the recipe's `shade` lays one over the live screen, in plain black. It is lighter than the
photo's on purpose: the glass still lies under its frame, and the screen stays bright up to its edges. How much light is
left on the glass, against its middle:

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

## Light

`blue-front-keypad-lit.webp` is the `lit` picture of the light `keypad`: the apps fade it in over the phone as the light
comes on. It is transparent wherever the light changes nothing, and it is ngfxe's own: the picture above with a light
added to it, in linear light. Where the light falls, how strong it is and what colour it has was read off Nokia's press
photo of a lit 8310
([captured 8 July 2003](https://web.archive.org/web/20030708074744id_/http://ncsp.forum.nokia.com:80/downloads/nokia/devices/images/8310/8310-01-f-500x1039.jpg)),
less the colour its cover has where no light reaches, and carried onto this phone key by key \[C\]. Under the keys, which
hide the cover, it is filled in from around them, and how much the figures on the keys light up is a choice \[S\].

## Screen, frame and scale

| | Manifest | Measured |
|---|---|---|
| Screen | `[166, 437, 452, 339]` (x, y, width, height) | the whole 84 × 48 cells, by the dots of the photo's own screen: two fits that differ by 0.8 pixels at most \[C\]. A cell is 5.38 × 7.06 pixels |
| Window | the recipe's `holes` | the glass's edge, set by hand at 3× \[S\]: 23 to 26 pixels of glass left of the cells, 15 to 17 right, 35 above and 12 below |
| Frame | `[0, 0, 801, 1737]` | the whole picture: the outline and 16 pixels around it \[S\] |
| Scale | `17.57` (pixels per mm) | the phone's 1,704 pixels over its published 97 mm \[D\] |

## Keys

The picture places 21 of the inputs the board names: the two soft keys, Send and End, the two scroll keys, the twelve
keypad keys, the two volume keys and the power key. Every outline is set by hand on the straightened photo, checked at
3×, and pinned \[S\]: the keys' white and chrome rims give the fit more than one edge each.

- Scroll keys: one cap, cut across its waist into its two keys.
- Volume keys \[C\]: on the left edge over rows 165–467, the upper one `volup` and the lower one `voldown` (the user's
  guide, p. 18 \[D\]), each widened about 20 pixels out over the ground and 16 in. The long edges keep the key's own
  slant, so the mark an app draws in the middle between them lies on the key.
- Power key \[D\]: on the top towards the right-hand end, as the drawing in the user's guide shows it (p. 18); the photo
  shows no more than the rim there. Its target is on the rim over x 540–651, the drawn key and some 10 pixels either
  side, with upright ends, again for the mark.
