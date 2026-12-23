# rh-37 — Nokia 3220 (RH-37)

Four looks: `blue`, the product's default (`rh-37/blue`); `red`; `fun-shell-red`, the red Xpress-on Fun Shell; and
`nfc-shell`, the NFC Shell. Made and measured as [the skins' README](../README.md) says.

| Look | View | Picture | Pixels | Nokia's original, as the Internet Archive captured it |
|---|---|---|---|---|
| `blue` | front | `blue-front.webp` | 874 × 1240 | `3220_05_lowres.jpg`, the press photo bank's low-resolution JPEG, 874 × 1240 ([captured 20 October 2005](https://web.archive.org/web/20051020154129id_/http://nds2.photos.nokia.com/press/photo/phones/jpeg/3220_05_lowres.jpg)) |
| `red` | front | `red-front.webp` | 874 × 1240 | `3220_04_lowres.jpg`, 874 × 1240 ([captured 20 October 2005](http://web.archive.org/web/20051020154041id_/http://nds2.photos.nokia.com/press/photo/phones/jpeg/3220_04_lowres.jpg)) |
| `fun-shell-red` | front | `fun-shell-red-front.webp` | 874 × 1240 | `CC_140D_02_lowres.jpg`, the Fun Shell in red and white, 874 × 1240 ([captured 12 September 2004](http://web.archive.org/web/20040912115345id_/http://nds2.photos.nokia.com:80/press/photo/accessories/jpeg/CC_140D_02_lowres.jpg)) |
| `fun-shell-red` | back | `fun-shell-red-back.webp` | 874 × 1240 | `CC_140D_04_lowres.jpg`, the Fun Shell's back, 874 × 1240 ([captured 20 October 2005](http://web.archive.org/web/20051020154019id_/http://nds2.photos.nokia.com/press/photo/accessories/jpeg/CC_140D_04_lowres.jpg)) |
| `nfc-shell` | front | `nfc-shell-front.webp` | 2048 × 1543 | `SePe_front_hi_res.jpg`, 3543 × 2669, a rendering in the NFC trial's press kit `Nokia3220wShell.zip` ([captured 24 December 2006](http://web.archive.org/web/20061224062204id_/http://www.nokia-americaspress.com:80/nfc/Nokia3220wShell.zip)): its right-hand phone, the front with the standard blue cover |
| `nfc-shell` | back | `nfc-shell-back.webp` | 2048 × 1543 | the same rendering's left-hand phone: the back in the NFC Shell |
| `nfc-shell` | left | `nfc-shell-left.webp` | 1536 × 2048 | `SePe_connect_hi_res.jpg`, 2657 × 3543, from the same kit: its right-hand phone, the left side square on |

## Credit and terms

**Credit:** Nokia press image, 2004, for the press photo bank's pictures. **Terms**, as the press photo bank printed
them on its 3220 page: "Press Use Only. Copyright © Nokia, 2004. These pictures are intended for press use only. The
pictures must not be altered in any way."

The blue front is cut along an outline, 1 pixel inside the photo's edge (`holes`) \[C\]: its cover is as white as the
photo's ground, and the cut by colour left stairs on its top and light specks at its foot. At the foot the outline runs
straight over a small tab \[S\].

The red front is cut along an outline too, 1 pixel inside the photo's edge (`holes`) \[C\]: its cover's top and foot
are as white as the photo's ground.

The NFC Shell's three pictures are Nokia's renderings, not photographs, from the NFC trial's press kit of 2005, credited
"Nokia press image, 2005": their JPEGs were written on 21 January 2005 \[C: each original's EXIF `DateTime`\]. The kit's
index page was not archived, so their terms are not known.

The recipe first reduces the NFC Shell's renderings to 2,048 pixels on the long edge (`reduce`, area-averaged), because
a phone's browser decodes a picture twice. Its front and back share one rendering of two phones, each with the other
phone cut through as a hole; the left side has the angled back beside it and the picture's last row cut through.

The NFC Shell's front is cut along an outline, 1.2 pixels inside the rendering's edge (`holes`; `ground` names a colour
the rendering doesn't hold). Its clear top is as white as the ground, and the cut by colour ate holes into it. There the
outline follows the faint upper edge that the rendering shows in its full size \[S\].

The phone on that rendering is turned a little, so its screen's glass is no rectangle. The whole glass is cut out (the
last of the `holes`) \[C\], the live display lies square in its middle, and the strips of glass beside it, up to 11
pixels wide on the left and 15 on the right, are black (`shade`) \[S\]; the front's credit says so.

## Screens, frames and scales

Each frame reaches up to 16 pixels around the phone \[S\]. Each scale is over the phone's published 104.5 mm \[D\].

| View | Screen (x, y, width, height) | How the screen was found | Frame | Scale (pixels per mm) |
|---|---|---|---|---|
| blue front | `[275, 279, 320, 320]` | the glass's edges at 275.31, 594.40, 279.42, 598.00: 2.45 photo pixels a phone pixel \[C\] | `[140, 1, 589, 1225]` | `11.42` (1,193 pixels) |
| red front | `[278, 281, 320, 319]` | the glass's edges at 278.46, 597.37, 281.28, 598.81: 2.45 photo pixels a phone pixel, and one more row below, where the photo's screen still shows \[C\] | `[143, 1, 591, 1226]` | `11.44` (1,195 pixels) |
| fun-shell-red front | `[278, 299, 311, 311]` | the blue front's, mapped by the affine that aligns the two pictures' outlines (the shell's screen shows a light message) \[D\], and two more rows below, up to the light message's end \[C\] | `[148, 25, 574, 1192]` | `11.1` (1,160 pixels) |
| fun-shell-red back | — | — | `[148, 21, 575, 1201]` | `11.19` (1,169 pixels) |
| nfc-shell front | `[1367, 396, 388, 390]` | set by eye in the middle of the rendering's glass, which is turned a little; beside it the glass is black \[S\] | `[1215, 77, 668, 1389]` | `13.11` (1,370.5 pixels) |
| nfc-shell back | — | — | `[147, 74, 676, 1423]` | `13.44` (1,404.5 pixels) |
| nfc-shell left | — | — | `[987, 86, 429, 1861]` | `17.64` (1,843 pixels) |

## Keys

The 3220 has 22 keys \[C\]: the two soft keys, Send and End, the five-way key (four directions and its centre,
`select`), the twelve keypad keys and the power key on the top; no volume keys. Each front places all 22, each back the
power key, the left side none.

- **Fitted** \[C\]: every key sits on a cap, one fair spline as convex as the cap, cut into its keys along the crease
  between them. The caps are the rockers (a soft key with Send or End; 1 and 4, 2 and 5, 3 and 6, 7 and `*`, 8 and 0, 9
  and `#`) and the five-way dish, cut along its diagonals and round `select`, its middle. Each pair of caps is one shape
  reflected across the axis of the keypad.
- **The middle button** \[S\], `select`, is a rounded square set by hand at the height of its printed dash, pinned, on
  the axis of the keypad. The dash's middle was measured on each picture from its white pixels \[C\]:
  `(1558.90, 934.95)` on the NFC Shell, `(435.97, 733.72)` on the blue front, `(437.92, 729.39)` on the red and
  `(434.74, 741.30)` on the Fun Shell. The dashes are printed 1.0, 0.1, 1.7 and 0.8 pixels beside the axis. The dish
  has a hole with the outline of `select`, so a press on it lights an edge of its own, and the four directions keep
  one distance from it all round.
- **Redrawn by hand** \[S\] on the blue front in the skin editor, pinned: 2, 5 and their rocker's cap. On the red and
  Fun Shell fronts, 5 is the blue's, mapped by the similarity that registers the blue's outline on that front's (under a
  pixel apart on average); 2 is the blue's, mapped by the affine map that best aligns the two photos' other keys and
  placed as on the blue; and their cap is fitted onto their outer edges within half a pixel \[C\]; all pinned.
- **The NFC Shell's front**, a rendering with its own keymat, is fitted the same way at its own scale. Its 1-and-4 and
  3-and-6 rockers are set by hand \[S\] as fitted on the full-size rendering, one shape mirrored, pinned. Its rocker of
  2 and 5 and their keys are drawn as on the blue cover \[S\], pinned: the top brought up 1.5 pixels into the dark gap
  above the cap and the bottom down 1 pixel to the gap below, each straight along the cap's edge, by moving the
  outlines' control polygons so that their curves stay fair.
- **Power key** \[S\]: on the top rim's middle (the product catalog: the power key on top).
- **Below the threshold** \[C\]. A pair of rockers shares a single outline reflected across the keypad's axis.
  The photo's rims differ in width between the two sides. On the blue front this affects the soft keys' rockers
  and 1 and 4 opposite 3 and 6. On the Fun Shell it affects 1 and 4 opposite 3 and 6, and 7 and star opposite 9
  and hash. In the NFC Shell rendering the turned phone shows the right side of the keys at a different angle.
  The soft keys' rockers, the five-way key and the three bottom rockers share the same axis as the rest of the
  keypad. Their outlines lie a little inside the gap on one side and outside it on the other. The red front's
  bottom three rockers now meet the threshold with the reflected outlines. The photos show no edge round `select`,
  and the NFC Shell rendering shows the dish's middle as a narrow flat bar, wider than the outline and a quarter
  as tall. So the dish's hole is listed on all four fronts.

## Lights

**The four grips** light on every front and back: an emitter per grip for its light (`grip.upper-left`,
`grip.upper-right`, `grip.lower-left`, `grip.lower-right`), shaped as the translucent grip, its glow 24 pixels (28 on
the NFC Shell's reduced pictures). On the blue, red and Fun Shell pictures each grip is traced row by row along its grey
run at the edge, the outer edge 2 pixels out \[D\]. On the NFC Shell renderings the Fun Shell's grips are mapped by the
two frames' affine \[S\], each row's outer edge then set on the rendering's silhouette. On a back the phone's left grip
is the picture's right.

**The Fun Shell's twelve LEDs:** the look `fun-shell-red` wears the part `fun-shell`, and its back places the cover's
strip of LEDs down its middle, `fun-shell.led-1` at the top to `fun-shell.led-12`: a 20-pixel circle at each LED
package's middle, at x 431, one every 43.3 pixels from y 562, its glow 12 pixels \[D\]. The emulated phone never drives
them; the app lights them only when it shows wave messaging (*Wave a message*).
