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

- The centre of the blue mark on the navigation key is (573.67, 1204.30) \[C\]. This is the mean of the centres
  of the blue pixels in the dish, with blue above 160 and at least 36 above red on a scale of 255.
- The navigation key and the 2, 5, 8 and 0 keys have a dark side to the left of the lit face \[C\]. Their outlines
  include that side. The right edge is the outer edge of the lit face. Its reflection about x = 573.67 gives the
  left edge, just inside the chrome strip \[D\]. The top and foot of each key follow the bow of the keypad.
- The outer columns, including the soft keys and Send and End, use the same axis. Each pair shares one shape
  with matching corner radii \[C\]. The two sides of the photograph differ in lighting. The inner edges of
  the right column include the dark band next to the bright face, as those of the centre column do \[D\].
- The navigation key is one cap, 254 pixels wide at the top and 245 near the foot. The cap has no grooves.
  Its centre, `select`, is a rounded square 100 pixels across on the blue mark. The four directions fill the
  rest of the cap, divided along its diagonals with two pixels between neighbouring targets \[C\]. The cap has
  a hole with the outline of `select`, so a press on it lights an edge of its own.
- `*` and `#` \[C\], pinned: one piece, the bottom row's corners joined under the 0 key's chrome U, where neither this
  photo nor Nokia's angled one shows a seam; a cap traced on the picture as the keys are, made symmetric about the
  keypad's axis as the pairs are, its outer corners smooth curves, and cut into the two keys at the axis.
- Volume keys \[S\]: on the left side (the product catalog: *The volume keys are on the left side*; Nokia's angled
  press photo of the graphite 6230 shows the rocker there), shown on the front as the strip the rocker makes out of the
  left rim over rows 288–562. `volup` is the upper half and `voldown` the lower, each a target from the frame's edge
  to as far in over the side, so its middle, where the app marks the key, runs along the strip. The bump on the right
  rim is the loudspeaker.
- Power key \[S\]: on the top's middle (the product catalog: the power key on top), a target 91 pixels long on the
  phone's axis, 16 pixels above and below the top's rim.
