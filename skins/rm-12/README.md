<!-- SPDX-License-Identifier: MPL-2.0 -->

# rm-12 — Nokia 7710 (RM-12)

One front view, `rm-12/silver`. Made and measured as [the skins' README](../README.md) says.

| View | Picture | Pixels | Nokia's original, as the Internet Archive captured it |
|---|---|---|---|
| front | `silver-front.webp` | 2035 × 1355 | the only JPEG, 4070 × 2710 and in CMYK, in the press photo bank's `7710_01.zip` ([captured 28 October 2005](http://web.archive.org/web/20051028140433id_/http://nds2.photos.nokia.com:80/press/photo/phones/zip/7710_01.zip)) |

## Credit and terms

**Credit:** Nokia press image, 2004. **Terms**, as the press photo bank's page of the 7710 printed them ([captured 4
February
2005](http://web.archive.org/web/20050204053019/http://www.nokia.com:80/nokia/0,8764,33325,00.html?appId=7710)):
"Copyright © Nokia, 2004. These pictures are intended for media use only. The pictures must not be altered in any way."

The recipe converts the photo from CMYK through the colour profile it embeds, reduces it to half (`reduce`,
area-averaged) and cuts it out with a 4-pixel edge (`band`): the photo's edge is soft, and a narrower one left a light
line on a dark page \[C\].

## Screen, frame and scale

- **Scale:** `14.5` pixels per mm, 1,938 pixels of width over 133.7 mm (Nokia, *RM-12 General Information*, issue 1, p.
  6).
- **Frame:** `[33, 125, 1970, 1092]`, 16 pixels around the phone \[S\].
- **The photo's own screen** is a drawing laid into the picture: 2,449 × 1,225 pixels of the original, its upper edge 11
  pixels lower on the right, over the glass's rounded corners \[C\]. It is 84.5 mm wide. The real display is 80.64 mm
  (Nokia, *RM-12 Troubleshooting Instructions*, issue 1, p. 65). The whole drawing is cut away (`holes`), following the
  frame at its corners.
- **The screen** is `[460, 397, 1200, 600]`, 82.8 mm wide, in the middle of that window \[S\]. The glass beside it, up
  to 14 pixels, is black (`shade`) \[S\]; the credit says so.

## Keys

All thirteen keys of the application processor and the power key are placed, every outline pinned. The phone's two sides
are not alike, so no key mirrors another.

- **The six tiles** \[C\]: the pad, menu and home on the left, the two application keys and back on the right. Each side
  follows the middle of the dark gap round its tile, 0.75 pixels inside it, as one parabola.
- **The pad:** the press is the raised button with its ring, 97 pixels across \[C\]. The directions take the whole tile
  and meet along lines from its corners \[S\].
- **The top edge** \[S\], left to right: call, end, voice. The service manual's photos show the three symbols in that
  order on the two pieces that stand out of the rim (*RM-12 Disassembly Instructions*, issue 1, p. 5 and 6). Call and
  end share the longer piece, halved here. Both pieces stand out of the back's outline in the user's guide (English, p.
  13), at these places within 9 pixels \[C\]. Each target runs along the rim, 13 pixels out over the ground and 20 in
  over the phone.
- **The power key** \[C\] is on the right side, flush with it, and no straight front shows it. Its middle, row 714, is
  taken from three of Nokia's pictures, by the places of the front's keys in the first two: the guide's drawing of that
  side (p. 13) gives row 718 to 731, the service manual's photo of it (p. 4) 700 to 710, and the board's drawing, by the
  switch (*7710 schematics*, 4.0, p. 15), about 691. It is thus beside the lower application key, within about 1.5 mm.
  Its target is as long as the drawn key, 110 pixels, and as wide as those on the top.
