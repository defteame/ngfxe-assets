# rm-30 — Nokia 6020 (RM-30)

Two looks, both from the front: `graphite`, the product's default (`rm-30/graphite`), and `silver`, the two colours of
Nokia's press photos. Made and measured as [the skins' README](../README.md) says, but for two things: each photo was
prepared before it was cut out, and the keypad's light has a picture of its own.

| Look | View | Picture | Pixels | Nokia's photo, 1804 × 3892 and in CMYK, as the Internet Archive captured it |
|---|---|---|---|---|
| `graphite` | front | `graphite-front.webp` | 949 × 2048 | the JPEG in Nokia Switzerland's `6020_03.zip` ([captured 4 November 2005](http://web.archive.org/web/20051104072119id_/http://www.nokia.ch:80/pool/pics/about_nokia/press/photo/phones/zip/6020_03.zip)) |
| `graphite` | front, the keypad's light on | `graphite-front-keypad-lit.webp` | 949 × 2048 | the same, with the light added ([Light](#light)) |
| `silver` | front | `silver-front.webp` | 949 × 2048 | the JPEG in `6020_04.zip` ([captured 4 November 2005](http://web.archive.org/web/20051104073016id_/http://www.nokia.ch:80/pool/pics/about_nokia/press/photo/phones/zip/6020_04.zip)) |
| `silver` | front, the keypad's light on | `silver-front-keypad-lit.webp` | 949 × 2048 | the same, with the light added |

The phone, its screen and its side keys lie at the same pixels on both photos; the keypads are 3 to 5 pixels apart.
There is no view of the back: the largest picture of it found among Nokia's is 111 × 266 pixels.

## Credit and terms

Credit: "Nokia press image, 2004", with what was changed. Terms: not known. The pictures come from Nokia Switzerland's
press photo archive, whose
[page of the 6020](http://web.archive.org/web/20041109100949/http://www.nokia.ch:80/french/about_nokia/press/fotoarchiv_6020.html)
offers them for download and for print, under "© Nokia", with no terms of their own.

## What was changed on Nokia's photos

1. The colours went from the photo's CMYK to sRGB, through the colour profile it embeds. Nothing else was done to
   colour or tone.
2. It was reduced to 949 × 2048, area-averaged, as the web app ships every built-in package.
3. It was cut out along the phone's outline: where the photo falls half way from its white ground to the phone's own
   colour, and 0.8 pixels inside that \[C\]. On the right side, from row 1215 to row 1395, a dark seam thinner than a
   pixel runs into the ground; there the cut runs up to 1.5 pixels further in. A pixel the cut crosses takes the colour
   of the phone's pixel beside it.
4. Small flaws were retouched. Two red specks on the right rim, 7 and 3 pixels large and in both photos, and eight
   small dark ones of 2 to 3 pixels on the silver phone's case, seven of them at its foot, were covered with the phone's
   own pixels from just beside them. The white highlight on the right shoulder, which meets the white ground, was
   darkened to its rim's grey; left white it stood as a bright line on a dark page.
5. The screen was replaced by the live one: it was cut out, with one pixel around it, where the photo's own screen still
   shines into the frame.

The recipe alone could not do this \[C\]. With its usual 3-pixel edge it takes half of the pale rim over the left
shoulder for ground, and with a 1-pixel edge it leaves a light line along the dark side keys. So the prepared pictures
stand on a plain green ground. They are the `original`s the manifest names, and the recipe cuts each out (`ground`
`#00ff00`, `band` 1) and the screen through (`holes`).

## Light

A `lit` picture belongs to the light `keypad`: the apps fade it in over the phone as the light comes on. It is
transparent wherever the light changes nothing. Both are ngfxe's own: the phone's picture with a light added to it, in
linear light. No picture of a lit 6020 was found, so the light is drawn from what is known of it. A photo of a real one
would correct it.

- Where it comes from \[D\]: two white LEDs at the lower end of the board, below the last row of keys (Nokia's service
  schematics, version 2.0, pages 9 and 10). They shine up into the sheet under the keys, so the light is a fifth weaker
  at the soft keys than at the lowest row \[S\].
- What it lights \[S\]: the characters, each in the colour of its own print, and faintly the dark gaps at the keys'
  feet. The graphite phone's pale characters turn a cold white. The silver phone's are dark blue and turn a bright blue:
  a review of a silver 6020, which the product catalog goes by, found its keys lit in blue \[D\].
- The caps themselves stay as they are, but for a trace of light around each character.

## Screen, frame and scale

| | Manifest | Measured |
|---|---|---|
| Screen | `[213, 477, 494, 494]` (x, y, width, height) | the display's whole glass, 130 × 130 pixels on the picture, 3.8 picture pixels each, rounded outward \[C\]. Its edges lie at columns 213.1 and 707.0 and rows 477.3 and 970.7, on both photos alike |
| Frame | `[54, 48, 814, 1917]` | the outline on the picture (columns 71–851, rows 64–1948) and 16 pixels around it \[S\] |
| Scale | `17.78` (pixels per mm) | the phone's 1,884 pixels over its published 106 mm \[D\] |

## Keys

Each picture places the board's 25 keys, all but the plugs: the two soft keys, the stick's four directions and its
press, Send and End, the twelve keypad keys, the two volume keys, the push-to-talk key and the power key. The two
photos' keypads lie 3 to 5 pixels apart, so each look has outlines of its own.

- Traced on the pictures \[C\]: the soft keys, Send and End, 0 to 9, `*` and `#`. Each side of a cap lies on its
  outer edge: where the brightness, its darker flanks and its lit lip taken with the cap, makes its last fall into the
  dark of the gap, at the half-way point of that fall, read every pixel along the outline (a pixel's middle half a pixel
  past its corner). Each outline is fitted to those points: its sides smooth bows, its corners rounded as the photo
  shows them, and the curved outer corners of `*` and `#` smooth curves. ngfxe's fit reads the brightest step instead,
  so on the flanked sides it scores these lower. These outlines are pinned, and the fit leaves them as they are.
- Made symmetric \[D\]: each keypad has an upright axis where the middles of the pairs' sides and of the keys in the
  middle column fit best, at column 460.9 on the graphite phone and 458.4 on the silver one. Each pair (the soft keys,
  Send and End, 1 and 3, 4 and 6, 7 and 9, `*` and `#`) is the average of its two traces mirrored about that axis, point
  for point, and 2, 5, 8 and 0 are symmetric about it. Where rounding the points leaves less room for a curve
  on one side, the smaller of the two radii is used on both. The lower corners of 0 are rounded and `*`'s lower inner
  corner has no notch. On the graphite photo the keypad is not quite symmetric: the left sides of 2, 5 and 8 and the
  inner sides of 7, 9, `*` and `#` lie up to about 3.5 pixels from the edges it shows. On the silver one they stay
  within about 1.5 pixels.
- The stick \[C\]: its square plate is one cap, its sides on the plate's edges, with the button in the middle as its
  hole, which presses the stick (`select`): a square with 17-pixel corners where the button's edge falls fastest. The
  plate is cut along the lines between the corners of the two into the four directions, 2 pixels apart. The plate, the
  button and the four directions are symmetric about the keypad's axis too.
- On the rims \[S\]: the volume keys on the left (rows 594–738 and 745–876), the push-to-talk key on the right (rows
  582–740) and the power key on top (columns 406–518), where the photos show them edge on. The power key's width is
  taken from Nokia's angled photos. Each is widened as far over the ground as over the case for a pointer to hit, so
  that its middle, where the app draws the key's mark, lies on the key.
