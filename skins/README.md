# Skins

The built-in skin packages, one folder per phone, named by its type designator in lower case. Each holds a manifest,
`skin.json` ([`ngfxe.skin/5`](https://github.com/defteame/ngfxe/blob/main/docs/formats/skin.md)), its pictures and a
README. The manifests and the READMEs are the project's own (MPL-2.0); the pictures are Nokia's, under the terms each
README quotes ([`NOTICE.md`](../NOTICE.md)).

## Pictures

Each picture is cut out of a Nokia original: the Internet Archive's capture byte for byte, or the file inside a captured
ZIP. The originals are kept unaltered, outside the public repositories; the manifest records each by its SHA-256 and
pixel size.

`ngfxe skin cutout` makes each picture by its manifest's recipe (`cutout`): by default the white ground made transparent
(tolerance 8), a 3-pixel edge freed of it and, on a front, the display's glass cut through. A README names any other
step. The picture is a lossless WebP with an alpha channel, at most 4,096 pixels long, optimised losslessly. With the
originals at hand, `cargo xtask skins check --originals DIR` makes each picture again and compares it pixel for pixel
([ngfxe's rule for cutouts](https://github.com/defteame/ngfxe/blob/main/docs/decisions.md#skin-cutouts)).

## Measurements

\[C\], \[S\] and \[D\] are ngfxe's
[evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).

- **Screen:** the phone's view in phone pixels: on the five colour phones the whole 130 × 130 glass, the firmware's
  128 × 128 picture with a one-pixel border round it. Its rectangle is the glass's edges, the half-way crossings of the
  averaged edge profiles unless a README says otherwise, rounded outward to cover the whole display.
- **Frame:** the phone's outline and 16 pixels around it \[S\], less where the picture ends.
- **Scale:** pixels per millimetre, the phone's length on the picture over its published length \[D\], so the views of a
  look stand at one size.
- **Keys:** `cargo xtask skins fit` finds each cap's edge along its outline's normals and fits the outline onto it
  \[C\]. A cap (`caps`) is fitted whole and cut into its keys. A `pinned` outline is set by hand: the fit never moves
  it, and the check does not hold it to the threshold. An outline below the threshold passes only if
  [`fit-list.json`](fit-list.json) lists it; the package's Keys section says why (each checked at 3×).
- **Side and top keys**, which a front shows only edge on, are placed on the rim. A target widened over the ground is
  there for a pointer to hit.
- **Plugs** (the charger, a headset and its button, the SIM holder) are inputs that no picture places.
