# rh-12 — Nokia 6230 (RH-12)

One look, `graphite`, from the front, the product's default (`rh-12/graphite`). Made and measured as
[the skins' README](../README.md) says.

| Look | View | Picture | Pixels | Nokia's original, as the Internet Archive captured it |
|---|---|---|---|---|
| `graphite` | front | `graphite-front.webp` | 1847 × 2048 | the only JPEG, 5651 × 6266 and with no metadata, in the press photo bank's high-resolution ZIP `6230_2_highres.zip` ([captured 28 October 2005](https://web.archive.org/web/20051028142022id_/http://nds2.photos.nokia.com/press/photo/phones/zip/6230_2_highres.zip)) |

## Credit and terms

**Credit:** Nokia press image, 2003. **Terms**, as the press photo bank's page of the 6230 printed them, the page that
offered `6230_2_highres.zip`
([captured 31 October 2003](https://web.archive.org/web/20031031192712/http://www.nokia.com:80/nokia/0,8764,33325,00.html?appId=6230)),
heading first: "Press Use Only. Copyright © Nokia, 2003. These pictures are intended for press use only. The pictures
must not be altered in any way."

**Front only.** The original's second phone is tilted, so it gives no side view. Nokia's other pictures of the 6230 are
angled, group shots or too small: a front of the 6230b is 194 × 320 pixels, under half a picture pixel for each of the
screen's 128.

The recipe adds three steps: `reduce` to 1847 × 2048 (area-averaged), as the web app ships every built-in package; a
hole for the second phone, its edge running down the ground between the two phones; and a second hole for the contact
shadow under the phone, which would show as a grey halo on a dark page.

## Screen, frame and scale

| | Manifest | Measured |
|---|---|---|
| Screen | `[317, 492, 509, 503]` (x, y, width, height) | on the original, a line fitted to each edge's half-way crossings, meeting at (971.8, 1519.3), (2511.2, 1506.8), (980.3, 3040.7) and (2524.1, 3027.9): 1,542 × 1,521 pixels turned 0.46° \[C\]; then the box round those corners in the reduced picture, rounded outward |
| Frame | `[163, 77, 834, 1860]` | the outline on the cutout (columns 179–980, rows 93–1920) and 16 pixels around it \[S\] |
| Scale | `17.75` (pixels per mm) | the phone's 1,828 pixels over its published 103 mm \[D\] |

## Keys

The picture places all 24 keys of the 6230 \[C\]: the two soft keys, Send and End, the navigation key (four directions
and its press, `select`), the twelve keypad keys, the two volume keys and the power key.

- Fitted on the original \[C\]: each cap's edge read at the original's full size as the fit's score reads it, where the
  cap, with its lit lip below and its lit side, falls into the gap round it; each outline a plain shape fitted to that
  edge. The soft keys, Send, End and the side columns' keys are four corners, each rounded; 2, 5 and 8 the same with
  their top and foot arched, about 3 pixels lower in the middle, as the keypad curves.
- Symmetric about x = 580.5 \[C\], the axis of the middle column and of the side keys' inner sides; 2, 5 and 8 are each
  their own mirror image. The photo shows each left key's outer side about 9 pixels further out than its partner's.
  4 and 6, the pair the keypad's axis is found from with the middle column, are one shape mirrored, the mean of their
  two caps', so each outer side lies up to 4 pixels off its cap. The other pairs (the soft keys, Send and End, 1 and 3,
  7 and 9) are pinned: each key on its own cap's edge, the two moved toward each other's mirror image alike, as far as
  a pinned pair's 0.3 mm asks (about 2 pixels at the outer sides).
- Below the threshold \[C\]: 4 and 6, for their outer sides.
- The navigation key \[C\], pinned: one cap, symmetric about its own upright axis (x = 580.7), its sides leaning in from
  241 pixels apart at the top to 231 at the foot, its top a little arched with rounded corners and its foot the lit lip's
  lower edge. The cap shows no grooves: it tilts as one piece. `select` is a rounded square 100 pixels across where the
  cap's diagonals cross, and the four directions are the rest of the cap cut along its diagonals, each 2 pixels from its
  neighbours and from `select`. The dish and its blue mark stand 7 pixels left of the cap's axis in the photo.
- `*` and `#` \[C\], pinned: one piece, the bottom row's corners joined under the 0 key's chrome U, where neither this
  photo nor Nokia's angled one shows a seam; a cap symmetric about the keypad's axis, its half the mean of the two sides'
  shapes, cut into the two keys at the axis.
- `0` \[C\], pinned: its own shape, its top arched, its sides leaning in and each lower corner rounded into the lit lip's
  lower edge as the photo shows it (the left one rounder), within 0.3 mm of its mirror image.
- Volume keys \[S\]: on the left side (the product catalog: *The volume keys are on the left side*; Nokia's angled
  press photo of the graphite 6230 shows the rocker there), shown on the front as the strip the rocker makes out of the
  left rim over rows 288–562. `volup` is the upper half and `voldown` the lower, each a target from the frame's edge
  to as far in over the side, so its middle, where the app marks the key, runs along the strip. The bump on the right
  rim is the loudspeaker.
- Power key \[S\]: on the top's middle (the product catalog: the power key on top), a target 91 pixels long on the
  phone's axis, 16 pixels above and below the top's rim.
