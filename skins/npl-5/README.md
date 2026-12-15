# npl-5 — Nokia 5140 (NPL-5)

Two looks, `blue` and `red`, each a front; `blue` is the product's default (`npl-5/blue`). Made and measured as
[the skins' README](../README.md) says.

| Look | View | Picture | Pixels | Nokia's original, as the Internet Archive captured it |
|---|---|---|---|---|
| `blue` | front | `blue-front.webp` | 924 × 2008 | `5140_front_lowres.jpg` from Nokia Switzerland's press archive, 924 × 2008 ([captured 21 August 2004](https://web.archive.org/web/20040821044744/http://www.nokia.ch/pool/pics/about_nokia/press/photo/phones/jpeg/5140_front_lowres.jpg)) |
| `red` | front | `red-front.webp` | 649 × 1333 | `5140_Front01_lowres.jpg` from the press photo bank, 649 × 1333 ([captured 18 November 2003](https://web.archive.org/web/20031118023555/http://nds2.photos.nokia.com:80/press/photo/phones/jpeg/5140_Front01_lowres.jpg)) |

## Credit and terms

**Credit:** Nokia press image, 2004. **Terms**, as the press banks printed them: "Press Use Only. Copyright ©
Nokia, 2004. These pictures are intended for press use only. The pictures must not be altered in any way."

Nokia's other two pictures of the 5140 are angled and are not used.

The blue front's recipe takes colours within 28 of white as ground (`tolerance`): under the phone's foot, beside the
connector, the photo's ground turns a light grey, up to 27 from white, which the usual 8 leaves as bright specks.
The red front's recipe cuts one such speck away beside the foot's left corner (`holes`).

## Screens, frames and scales

Each screen's edges are the half-way crossings of the luma on rows and columns across the display \[C\]. Each frame
reaches up to 16 pixels around the phone \[S\]. Each scale is over the phone's published 106.5 mm \[D\]. The blue
front's frame and scale are those of its outline with the specks, 6 rows longer at the foot: they stay, so that the
phone keeps its place and its size.

| View | Screen (x, y, width, height) | Measured | Frame | Scale (pixels per mm) |
|---|---|---|---|---|
| blue front | `[223, 473, 503, 494]` | 503.6 × 491.7 pixels, about 3.8 photo pixels a phone pixel, square within 2 %; set by eye so that nothing of the photo's screen shows beside it \[S\] | `[43, 42, 858, 1925]` | `17.77` (1,893 pixels) |
| red front | `[182, 285, 331, 331]` | 330.1 × 329.4 pixels, about 2.5 photo pixels a phone pixel; one more row below, where the photo's screen still shows | `[57, 0, 583, 1283]`, 7 pixels above the phone (the picture's top) | `11.83` (1,260 pixels) |

## Keys

Each front places the 5140's 25 keys \[C\]: the two soft keys, Send and End, the five-way key (four directions and its
centre, `select`), the twelve keypad keys, and the volume rocker, the push-to-talk key and the power key on the sides.

- **Fitted** \[C\]: the keypad's caps by their own straight sides, rounded corners and curves, the others as fair
  splines, each symmetric pair one shape mirrored. The five-way key's ring round `select` is one cap, fitted as an
  outline and a hole and cut into its keys along the gaps between them. `select`, in the ring's hole, is a spline on the
  dark oval's edge, its own mirror image. The red front's other keys are the blue's, mapped by the similarity that best
  aligns the two pictures' keys (scale 0.6596, turned 0.24°), then fitted.
- **Set by hand** \[S\], pinned on both fronts: `#` on its cap's edge right of the deep gap beside 0, and `*` its mirror
  image; 2, 5, 8, Send, End and the two soft keys, redrawn on the blue photo in the skin editor. On the red front the
  soft keys are the blue's, mapped by the similarity that registers the two fronts' soft keys (under a pixel apart on
  average); 2, 5, 8, Send and End are the blue's, mapped by the affine map that best aligns the two photos' other keys
  and placed as on the blue.
- **Below the threshold** \[C\], where one mirrored shape stands for two caps the picture shows a little apart, or the
  score takes a lit rim or a shading line for the edge. On the blue front: 1 and 3, 3's corner tighter than 1's (the
  face outline on both within 2.5 pixels); the five-way key's ring, its lower right along the groove's lit outer wall.
  On the red front: 4 and 6, 4's corner rounder than 6's (within 3 pixels); 7 and 9, 7's cap a little wider at its left
  than 9's mirror.
- **Side keys** \[S\], shown as bumps on the rims: the volume rocker on the left rim, `volup` its upper half and
  `voldown` its lower, split at the rocker's notch (Nokia's angled press photos show its + above its −); the
  push-to-talk key on the right rim (the product catalog: on the right side); the power key on the top's raised cap.

## Lights

The torch lights on both fronts when the phone lights it: an emitter for the board's light `torch` on the lens at the
face's upper left, around its white LED. On the blue front the LED is at (260, 215) and the lens about 110 pixels
across, the light its inner 60 and the glow 40 pixels \[D\]. The red front's is the blue's, mapped as its keys are, its
glow 27 pixels \[S\].
