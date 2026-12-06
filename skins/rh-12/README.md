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

- **Fitted** \[C\]: the keypad's caps by their own straight sides, rounded corners and curves, `*` and `#` as fair
  splines. Each symmetric pair is one shape mirrored in the keypad's plane, and each key of the middle column is its own
  mirror image. The navigation key is a cap, one fair spline, its four directions cut along its diagonals and round
  `select`, its centre square as measured.
- **Below the threshold** \[C\]: every face key but 2, 5, 8 and 0, and the navigation key. Their outlines lie on the
  keys' dark faces, and the score finds the edge on the lit rim below a cap or the black line above it, 2 to 3 pixels
  off the face. Each symmetric pair is one mirrored shape (the soft keys, Send and End, 1 and 3, 4 and 6, 7 and 9, `*`
  and `#`), and the navigation key's foot runs along the lit rim below it.
- **Volume keys** \[S\]: on the left side (the product catalog: *The volume keys are on the left side*; Nokia's angled
  press photo of the graphite 6230 shows the rocker there), shown on the front as the left rim's light strip over rows
  290–560. `volup` is the upper half and `voldown` the lower, each from the frame's edge to 16 pixels in over the side.
  The bump on the right rim is the loudspeaker.
- **Power key** \[S\]: on the top's middle (the product catalog: the power key on top).
