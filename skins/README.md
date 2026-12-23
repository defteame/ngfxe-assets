# Skins

The built-in skin packages, one folder per phone, named by its type designator in lower case. Each holds a manifest,
`skin.json` ([`ngfxe.skin/5`](https://github.com/defteame/ngfxe/blob/main/docs/formats/skin.md)), its pictures and a
README. The manifests and the READMEs are the project's own (MPL-2.0). The pictures are Nokia's, under the terms each
README quotes, except those of two second looks: the 8310's is made from a photo of the National Museum of Norway under
CC BY 4.0 ([`nhm-7`](nhm-7/README.md)), the 1600's from DYVER's photo under CC BY-SA 4.0, a licence its picture keeps
([`rh-64`](rh-64/README.md); [`NOTICE.md`](../NOTICE.md)).

## Pictures

Each of Nokia's pictures is cut out of its original: the Internet Archive's capture byte for byte, or the file inside a
captured ZIP. The originals are kept unaltered, outside the public repositories; the manifest records each by its
SHA-256 and pixel size. The 6020's two originals and the 8310's two are worked copies of their photos on a plain green
ground: their READMEs name every step, and the photos as they were fetched are kept beside them. The 2300's is a
worked copy of the cover picture inside a captured user guide (a PDF); its README names every step too. The 6600's is
PhoneDB's copy of Nokia's full-size press photo, byte for byte: only a small one survives from Nokia's page.

`ngfxe skin cutout` makes each picture by its manifest's recipe (`cutout`): by default the white ground made transparent
(tolerance 8), a 3-pixel edge freed of it and, on a front, the display's glass cut through. A README names any other
step. The picture is a lossless WebP with an alpha channel, at most 4,096 pixels long, optimised losslessly. With the
originals at hand, `cargo xtask skins check --originals DIR` makes each picture again and compares it pixel for pixel
([ngfxe's rule for cutouts](https://github.com/defteame/ngfxe/blob/main/docs/decisions.md#skin-cutouts)).

A light can have a picture of its own (`lit`, named `<look>-<view>-<light>-lit.webp`): the view's picture with that
light on, the same size, transparent wherever the light changes nothing. The apps fade it in as the light comes on. The
keypads of the 6020 and the 8310 have one for each look.

## Measurements

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

- **Screen:** the phone's view in phone pixels: on the colour phones the whole 130 × 130 glass, the firmware's
  128 × 128 picture with a one-pixel border round it. Its rectangle is the glass's edges, the half-way crossings of the
  averaged edge profiles unless a README says otherwise, rounded outward to cover the whole display. On the 8310 and the
  2300 it is the cells alone; the glass around them shows through a window cut a little wider (`holes`).
- **Frame:** the phone's outline and 16 pixels around it \[S\], less where the picture ends.
- **Scale:** pixels per millimetre, the phone's length on the picture over its published length \[D\], so the views of a
  look stand at one size.
- **Keys:** `cargo xtask skins fit` finds each cap's edge along its outline's normals and fits the outline onto it
  \[C\]. A cap (`caps`) is fitted whole and cut into its keys. A `pinned` outline is set by hand: the fit never moves
  it, and the check does not hold it to the threshold. An outline below the threshold passes only if
  [`fit-list.yaml`](fit-list.yaml) lists it; the package's Keys section says why (each checked at 3×).
- **Side and top keys**, which a front shows only edge on, are placed on the rim. A target widened over the ground is
  there for a pointer to hit.
- **Plugs** (the charger, a headset and its button, the SIM holder) are inputs that no picture places.
