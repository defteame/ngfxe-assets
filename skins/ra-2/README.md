<!-- SPDX-License-Identifier: MPL-2.0 -->

# ra-2 — Nokia 9500 (RA-2)

One look, `silver`, with two fronts, the phone closed and the phone open, and the open phone's keyboard by itself, which
an app shows under a large display. Made and measured as [the skins' README](../README.md)
says.

| View | Picture | Pixels | Nokia's original, as the Internet Archive captured it |
|---|---|---|---|
| front, closed | `silver-front-closed.webp` | 894 × 1992 | the only JPEG, 1788 × 3984, in the press photo bank's `9500_front_hires.zip` ([captured 25 April 2006](http://web.archive.org/web/20060425211406id_/http://nds2.photos.nokia.com:80/press/photo/phones/zip/9500_front_hires.zip)) |
| front, open | `silver-front-open.webp` | 2355 × 1539 | the only JPEG, 3532 × 2308, in `9500_open_hires.zip` ([captured 25 April 2006](http://web.archive.org/web/20060425211229id_/http://nds2.photos.nokia.com:80/press/photo/phones/zip/9500_open_hires.zip)) |
| keyboard, open | `silver-keyboard-open.webp` | 2174 × 729 | the same JPEG as the open front's, straightened ([below](#the-keyboard-by-itself)) |

## Credit and terms

**Credit:** Nokia press image, 2004. **Terms**, as the press photo bank's page of the 9500 printed them ([captured 7
February
2005](http://web.archive.org/web/20050207050644/http://www.nokia.com:80/nokia/0,8764,33325,00.html?appId=9500)):
"Copyright © Nokia, 2004. These pictures are intended for media use only. The pictures must not be altered in any way."

The recipe reduces both photos (`reduce`, area-averaged), the closed one to half and the open one to two thirds, and
cuts them out with a 2-pixel edge (`band`). The open phone stands on its own shadow. A hole follows the phone's lower
edge there, 0.9 pixels inside it: down both rounded corners, along the base, round the two feet and through the slit in
the base \[C\]. The keys, the colours and the light are the photographs'.

## Screens, frames and scales

The phone is 148 mm long (Nokia, *RA-2/3 General Information*, issue 1, p. 9). Each frame reaches 16 pixels around the
phone \[S\].

| View | Screen (x, y, width, height) | Frame | Scale (pixels per mm) |
|---|---|---|---|
| closed | `cover`, `[278, 456, 354, 353]`: 27.9 mm wide, its active area is 27.3 (p. 5) | `[86, 56, 749, 1912]` | `12.7`: 1,880 pixels of length |
| open | `main`, `[324, 200, 1621, 498]`: 108.1 mm wide, its active area is 110 (p. 5), and it stands a little further back than the base | `[51, 41, 2251, 1395]` | `14.99`: 2,219 pixels of width |
| keyboard | none | `[0, 0, 2174, 729]`, the whole picture | `16.6`: 2,157 pixels of the keyboard's width |

## Keys, open

All 75 keys that the open phone has are placed, every outline pinned.

- **The keyboard** is one mirror-symmetric shape seen in perspective, fitted to all its grooves at once: 8,982 points on
  the twelve upright grooves, the five level ones and those of the top row. Half of the upright grooves' points lie
  within 0.5 pixels of the photo's own, 95 in 100 within 2 \[C\]. A key's outline runs beside the middle of its groove,
  so each key and its partner across the middle are one shape \[D\].
- **The top row's** eight keys share the width of thirteen, and its two ends have the keyboard's rounded corners \[C\].
- **The joystick** stands on a plate two keys wide and two high. The directions take the whole plate and meet along
  lines from its corners. The press is an ellipse round the dish in the stick's middle, 83 × 48 pixels \[S\]. The white
  ring lies outside it, so a press on the ring is a direction.
- **The four command buttons** beside the display are cut along their grooves \[C\].

## The keyboard by itself

The open phone's photo shows the keyboard from the front, so it looks half as high as it is. This view is that keyboard
laid flat. It starts from a copy of the photo, `silver-keyboard-open-original.png`, made in two steps:

1. The photo is projected onto the keyboard's plane (cubic resampling). The projection is the one that puts the middles
   of the keys where Nokia's straight drawing of the keymat has them (service bulletin SB-015, 28 July 2005): 4 of the
   drawing's 2,155 units off on average \[C\]. From the open front's pixels to this view's it is the matrix
   `[[1.18188, 0.0487993, -280.116], [0.00178291, 2.1602, -1848.4], [7.44096e-07, 6.18962e-05, 1]]`.
2. Everything outside the keyboard's edge is made white.

No sign and no colour is redrawn. The recipe then cuts the copy out as it does the fronts. The keys' outlines are the
open front's under the same projection, so a key is cut along the same groove in both.

## Keys, closed

All 22 keys that the closed phone has are placed, every outline pinned.

- The keypad stands 0.29 degrees off the upright. Its axis runs through the middle of the navigation key \[C\].
- Each row is one plate with a round bite for the middle key or the navigation key. Its two keys are cut at the axis and
  are each other's mirror image there. Only the plate's outer ends differ, as the phone's do: the keypad narrows on its
  right side \[C\].
- The navigation key's press, 86 pixels across, has a hole of its own in the directions' ring \[S\].

## Opening and closing

The lid is taken where a hand lifts it: closed, by the cover's metal at the right of the keypad, across from its hinge;
open, by the lid's edge above the display \[S\]. Each outline follows the case's own edge \[C\] and is clear of every
key. The dark panel at the closed phone's foot is no part of it.
