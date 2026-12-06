# Device content

What the emulated phones get from neither their firmware nor ngfxe's code, archived byte for byte with its provenance. A
scenario names this folder `{device-content}`; ngfxe's guard holds each archived file to its row of
[`catalogue.tsv`](catalogue.tsv). The archived files are Nokia's software as Nokia distributed it, with no terms
recorded ([`../NOTICE.md`](../NOTICE.md)). This page and the records are MPL-2.0; the JAD attributes an `app.toml`
quotes (its `[jad]`, Nokia's certificate among them) are Nokia's.

## The functional covers' applications

`xpresson-shell-apps/` holds the software of Nokia's functional covers, Xpress-on shells with Java applications in their
memory. On first attach a cover installs *Cover browser*, which then installs the cover's other applications. No
firmware package holds them; ngfxe tests its cover models with them.

| Cover (`<cover>`) | Type | Fits | Installs, by slug | Archived here |
|---|---|---|---|---|
| Nokia Xpress-on Fun Shell (`cc-140d-fun-shell`) | CC-140D | `rh-37` (3220) | `cover-browser`, `wave-message`, `airexpress`, `swampracer` | — |
| Nokia Xpress-on RFID Reader Shell (`cc-197d-rfid-reader-shell`) | CC-197D | `npl-5` (5140) | `cover-browser`, `shortcut`, `recorddata` | — |
| Nokia NFC Shell (`cc-229d-nfc-shell`) | CC-229D | `rh-37` | `cover-browser`, `service-discovery` | — |
| Nokia NFC shell for Payment and Ticketing (`cc-239d-nfc-payment-shell`) | CC-239D | `rh-37` | `cover-browser`, `service-discovery` | — |
| Nokia Field Force NFC Shell (`cc-244d-field-force-nfc-shell`) | CC-244D | `npl-5` | `cover-browser`, `service-discovery` | — |
| Nokia Xpress-on GPS shell (`cc-70d-gps-shell`) | CC-70D | `npl-5` | `cover-browser`, `gps`, `travel-guide` | `gps`: GPS 1.0.28, Nokia's download, three language sets (a JAD and a JAR each) |

## Layout

```text
catalogue.tsv                                     one row per archived file, of every kind
xpresson-shell-apps/<cover>/cover.toml            the cover: its type, name, phones, functions and sources
xpresson-shell-apps/<cover>/apps/<app>/app.toml   one application's record
xpresson-shell-apps/<cover>/apps/<app>/original/  its files exactly as found: the JAD, the JAR
xpresson-shell-apps/<cover>/memory/               a whole memory image of the cover, where one is found
```

`<cover>` is the cover's product type and name in lower case with hyphens; `<app>` is a short slug of the application's
name. A phone is named by its type designator in lower case. Another kind of device content gets its own folder beside
`xpresson-shell-apps/`, laid out the same way.

## The rules

- **Byte for byte.** A file under `original/` or `memory/` is never rebuilt, re-zipped, re-signed or converted, nor are
  its line endings or manifest changed; `.gitattributes` keeps them binary. Two different copies of one application are
  two folders (`<app>`, `<app>-2`), each with its record.
- **Provenance** for every file, in `catalogue.tsv` and its record: where it was found, the archive's copy with its
  timestamp, the date retrieved, its size and SHA-256.
- **Facts only.** The applications are read for facts: what they send and expect over `lcif`, their permissions and
  attributes. Decompiled code is never committed, here or in ngfxe. A record's statements carry ngfxe's
  [evidence tags](https://github.com/defteame/ngfxe/blob/main/CONTRIBUTING.md#evidence-tags).
- **Documents stay out.** A cover's guides and FCC records are Nokia's: recorded as sources by address and SHA-256,
  never committed.
- **Downloads are untrusted.** Each goes into a new, empty folder, and no request carries a person's identity.

## `catalogue.tsv`

Tab-separated, one header row, one row per archived file. A row's file is
`<content>/<accessory>/apps/<app>/original/<file>`, or `<content>/<accessory>/memory/<file>` for a memory image. ngfxe's
checks refuse an archived file with no row, a row whose kind's folder is missing or whose path would leave it, and a
file outside the folder its row names.

| Column | What |
|---|---|
| `content` | the kind of device content, by its folder: `xpresson-shell-apps` |
| `accessory` | the folder under the kind's folder: `cc-70d-gps-shell` |
| `app` | the application's slug, or `-` for a memory image |
| `file` | the file's name under `original/` or `memory/` |
| `kind` | `jad`, `jar`, `memory` or `other` |
| `size` | bytes |
| `sha256` | lowercase hex |
| `source_url` | where it was found |
| `archived_url` | the archive's copy, with its timestamp; `-` if none |
| `retrieved` | the date it was fetched, `YYYY-MM-DD` |

## `cover.toml`

| Key | What |
|---|---|
| `id`, `type`, `name` | the folder's name, Nokia's product type (`CC-70D`), the cover's name |
| `fits` | the phones it fits, by type designator in lower case |
| `fcc_id` | its FCC ID, or `-` where none was found |
| `functions` | what it has: LEDs, a sensor, a reader, its own memory |
| `installs` | the applications it installs, by slug, as found |
| `evidence` | where each fact comes from, with its evidence tag |
| `[[sources]]` | each document read: `what`, `file`, `url`, `archived_url` (or `-`), `retrieved`, `size`, `sha256` |

## `app.toml`

| Key | What |
|---|---|
| `name`, `slug`, `accessory` | the JAD's `MIDlet-Name`, its folder's slug, its cover's folder |
| `role` | `cover-browser`, `application` or `game` |
| `vendor`, `version` | `MIDlet-Vendor` and `MIDlet-Version` |
| `retrieved` | the date its files were fetched |
| `[source]` | `url`, `archived_url` (or `-`) and `how_found`, the search in a sentence |
| `[[files]]` | each file: `name`, `kind`, `size`, `sha256`; a JAD's own attributes in `jad_own` |
| `[jad]` | the attributes the JADs share, verbatim |
| `[facts]` | what was read, with evidence tags: `signed`, the `certificate`, what it does over `lcif`, `notes` |
