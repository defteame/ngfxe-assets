<!-- SPDX-License-Identifier: MPL-2.0 -->

# Notice

**Most of this repository, by size, is not the ngfxe project's own.** It is published for preservation and
interoperability, so that ngfxe can show the phones it emulates and the phones in its product catalog, play its
built-in sounds and run the software Nokia's accessories brought into those phones.
[`ATTRIBUTION.yaml`](ATTRIBUTION.yaml) has an entry for each such file: its rights holder, credit, source, date read
(`null` for a skin picture: the capture date in its archive address, or its README, says when), terms and what the
project did to it.

| Files | Whose, and on what terms | What the project did |
|---|---|---|
| `skins/*/*.webp`, but for `skins/nhm-7/blue-museum-*.webp` and `skins/rh-64/silver-worn-*.webp` | Nokia's pictures of its phones, credited "Nokia press image", from Nokia's press sites and press kits. Their terms, as the manifests record them, under the heading "Press Use Only": *"These pictures are intended for press use only. The pictures must not be altered in any way."* Each skin's README quotes them in full. The exceptions are the NFC Shell's three renderings (`skins/rh-37/nfc-shell-*.webp`), whose press kit was archived without the page that would have given its terms, the 3100's front (`skins/rh-19/blue-front.webp`), whose press kit's page gave no terms of its own, the 6020's four pictures (`skins/rm-30/*.webp`), from Nokia Switzerland's press photo archive, whose page gave none either, and the 8310's two pictures (`skins/nhm-7/blue-front.webp`, `blue-front-keypad-lit.webp`), from Forum Nokia's download server, where no terms stood beside them: their terms are not known; and the 2300's front (`skins/rm-4/white-front.webp`) and the 1600's (`skins/rh-64/silver-front.webp`), the cover pictures of Nokia's user guides for China and for Hong Kong, credited "Nokia user guide image", under the guides' own terms: all rights reserved, nothing of them to be copied, passed on, distributed or stored without Nokia's written permission. The 6600's front (`skins/nhl-10/champagne-front.webp`) is made from PhoneDB's copy of Nokia's full-size press photo ([`skins/nhl-10/README.md`](skins/nhl-10/README.md)) | cut each phone out of its background into a lossless WebP with an alpha channel, the screen's glass cut through; nine reduced to 2,048 pixels on their long edge and the 6600's to half its size. On the NFC Shell's front the glass beside the display is made black. On the 6020's two photos small specks and a highlight on the right shoulder were also retouched, and two of its four pictures have the keypad's light added, which is ngfxe's own ([`skins/rm-30/README.md`](skins/rm-30/README.md)). The 8310's was also enlarged to twice its size, its screen's glass shaded at the edges and its keypad's light taken out, to show the phone with the light off; the light is in a picture of its own ([`skins/nhm-7/README.md`](skins/nhm-7/README.md)). The 2300's had its colours turned from CMYK to sRGB and its white balanced to Nokia's press photo, and the six marks of the guide's Chinese edition painted out ([`skins/rm-4/README.md`](skins/rm-4/README.md)). The 1600's had its colours turned from CMYK to sRGB and matched to Nokia's press picture, the marks for Chinese input painted out, the keys 1, 2, 3 and # lettered as on the European keypad and the display's field round its cells painted as the frame, and was enlarged to twice its size ([`skins/rh-64/README.md`](skins/rh-64/README.md)). The 1100's front was cut away from the white ground, the phone seen from the side and the ground shadow, and its screen opened ([`skins/rh-18/README.md`](skins/rh-18/README.md)). The originals are kept unaltered, outside the public repositories |
| `skins/nhm-7/blue-museum-*.webp` | the National Museum of Norway's photo of a Nokia 8310, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): "Photo: Frode Larsen / The National Museum (Nasjonalmuseet). The phone: Nokia 8310, 2001, by Nokia Design Team, Eero Miettinen, Nokia Oy". **Whoever passes these pictures on passes the credit, the licence's link and the list of changes on with them** | straightened, made 2.8 % taller, cut out, the screen's window opened and shaded at its edges. `blue-museum-front-keypad-lit.webp` has the keypad's light added: ngfxe's own, made after Nokia's press photo of the 8310 ([`skins/nhm-7/README.md`](skins/nhm-7/README.md)) |
| `skins/rh-64/silver-worn-*.webp` | DYVER's photograph of a used Nokia 1600 on Wikimedia Commons ([Nokia 1600, Silber - 2](https://commons.wikimedia.org/wiki/File:Nokia_1600,_Silber_-_2.jpg)), under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): "Photo: DYVER, CC BY-SA 4.0, via Wikimedia Commons". The picture made from it carries the same licence. **Whoever passes it on passes the credit, the licence's link and the list of changes on with it** | cut out, the display's glass round its cells painted as the frame, reduced, the screen's window opened ([`skins/rh-64/README.md`](skins/rh-64/README.md)) |
| `product-catalog/*/*/*.webp` | Nokia's press photos and pictures from Nokia's websites. Where the page that offered a picture was captured with Nokia's terms, its row gives them: the press photo bank's pages say *"These pictures are intended for press use only. The pictures must not be altered in any way."* ("media use" on its later pages). The other rows say no terms were recorded, except two pictures from the NFC Shell's press kit, whose terms are not known | a display copy of each (WebP, at most 1,200 pixels on its long edge), nothing else. The originals are kept outside the public repositories |
| the music in `sounds/` | three pieces by Kevin MacLeod (incompetech.com), under CC BY 4.0: "Monkeys Spinning Monkeys", "Sneaky Snitch" and "Scheming Weasel (faster version)", each credited with its source and changes in [`sounds/CREDITS.md`](sounds/CREDITS.md). **Whoever passes the sounds on passes that file with them** | cut, faded, levelled, resampled and coded as Ogg Opus and a call's speech frames, file by file as `sounds/CREDITS.md` says |
| `device-content/*/*/apps/*/original/`, `device-content/*/*/memory/` | the software of Nokia's accessories as Nokia distributed it (each file's vendor is in its row); no terms recorded | nothing: archived byte for byte |

**Why Nokia's pictures are here.** Nokia offered its press pictures for press use, unaltered. ngfxe is not the press;
each skin picture of Nokia's is a cut-out, ten also reduced, the NFC Shell's front with black glass beside its display,
the 8310's enlarged, the 6020's and the 8310's shown with their keypads' light off and on, and each product catalog
picture is a display copy in another format. They are published so that ngfxe shows each phone as Nokia showed it; the
pages that offered them survive only in the Internet Archive. Each is credited to Nokia with its sources, its terms (or
that they are not known or not recorded) and what was done to it, and no rights are claimed or granted in it. A rights
holder can have one removed at once: see [Takedown](#takedown).

The other sounds in `sounds/` were generated by ngfxe and are dedicated to the public domain under CC0 1.0. Every other
file is the project's own, under the Mozilla Public License 2.0 ([`LICENSE`](LICENSE)): the test media (`test-media/`,
made from synthetic sources by the commands its README gives), the manifests (`skin.json`), the records
(`skins/fit-list.yaml`, `sounds.yaml`, `cover.yaml`, `app.yaml`, `test-media.yaml`), `ATTRIBUTION.yaml`, the sounds'
credits, this notice and the READMEs. A passage a record quotes stays its author's: the JAD attributes each `app.yaml`
quotes verbatim (`jad_shared` and `jad_own`, Nokia's certificate among them) are Nokia's.

Nokia and the names of its phones and accessories are trademarks of their respective holders, used here only to name
what the files show and hold. ngfxe is an independent project and is not affiliated with Nokia.

## Takedown

If you hold the rights to a file here, or act for the holder, and want it removed, open a **Takedown request** with this
repository's issue form (*Issues* → *New issue* → *Takedown request*), naming the file's path or its entry of
`ATTRIBUTION.yaml`. The file is removed from the default branch at once, and no release from the next one on ships it.
The request is answered in the issue. For a picture under `product-catalog/`, the file is also purged from the
repository's history on request.
